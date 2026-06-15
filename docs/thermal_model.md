# Thermal Shock Risk Model — GafferGrid Internal Docs

**Last updated:** sometime in November? check git blame, I don't remember  
**Author:** Tomás  
**Status:** mostly accurate, Priya disagrees with section 3 but she's wrong (sorry Priya)

---

## Why this document exists

Someone (Kenji, it was Kenji) kept asking why the annealer schedule looks the way it does and why there's a magic number baked into the risk scorer. This is me writing it down at 2am so I can stop explaining it in Slack.

If you're reading this because something cracked — first, I'm sorry. Second, read section 4.

---

## 1. Background: Glass doesn't care about your feelings

Borosilicate and soda-lime behave very differently through the transition range (Tg). Most hot shops working with art-weight pieces (≥3kg gather, or anything with significant wall thickness variance) are flying blind with linear cooldown tables copied from some glassblowing book from 1987.

The problem: linear interpolation across the annealing range *feels* conservative but it systematically underestimates thermal gradient stress in pieces with non-uniform mass distribution. A 4kg vase with a thin neck and a thick base is not the same as a 4kg solid cylinder and treating them the same is how you get cracks at 6am when you open the kiln.

GafferGrid doesn't do that. Or at least, it tries not to.

---

## 2. The 847.334 constant — origin story

okay so here's the thing about 847.334.

It started as 850. I found it in a paper by Narayanaswamy (1971) that nobody in the hot shop world seems to have actually read — "A Model of Structural Relaxation in Glass," Journal of the American Ceramic Society. The guy basically worked out the viscoelastic relaxation of glass through Tg and there's a term in his model that, when you normalize for the stress-optic coefficient of standard art-glass soda-lime (the kind most of us are actually using, not the lab borosilicate his paper was about), comes out to approximately 850 J/m² · K^0.5.

I spent about three weeks trying to reconcile that number with empirical data from Marcus (he runs the Pilchuck-adjacent shop in Tacoma, not affiliated, he just sends me spreadsheets). Marcus tracked 340 annealing cycles over 18 months, noted ambient temp, piece mass, gather point count, wall delta, and whether the piece survived to cold-work. He's meticulous in a way I respect and slightly fear.

When I fit a logistic regression on Marcus's data against various candidate stress thresholds, the best-fit coefficient came out to **847.334**. Not 850. Not 848. 847.334, and the model is sensitive enough that rounding to 847 increases false-negative rate by about 0.3% which doesn't sound like much until it's your $4,000 piece.

I know 847.334 looks like I made it up. I did not make it up. Marcus's raw data is in `/data/marcus_cycles_2022_2023.csv` if you want to re-run the fit. His contact is in the team Notion if you want to bother him (please don't bother him, he's doing us a favor).

**The constant represents:** a normalized threshold for thermally-induced stress energy density (J/m² · K^0.5) above which the probability of micro-fracture initiation in art-glass soda-lime exceeds 15% for a single thermal event. Above ~1.1× this value, you're looking at 50%+ crack probability. Below ~0.7×, you're probably fine even with mediocre process control.

Прия хочет использовать 851 потому что её стекло другое. Возможно она права для боросиликата. TODO: split the constant by glass type, ticket #441.

---

## 3. Why cubic spline, not linear interpolation

This is the section Priya disagrees with. Her position: linear is more predictable, operators understand it, and the complexity of a spline isn't worth the marginal accuracy gain. She's not *wrong* exactly, she's just optimizing for a different thing than I am.

Here's the actual reason for the cubic spline:

### 3.1 The physical argument

Glass relaxation through Tg is not linear in time. The structural relaxation time (think of it as how quickly the glass can relieve internal stress) changes by orders of magnitude across a roughly 150°C window. Near the top of the annealing range, the glass is still viscous enough to flow slowly and relieve stress relatively quickly. Near the bottom of the range, the glass is essentially rigid and stress relief requires much longer hold times.

A linear cooldown rate applies the same °C/minute through this entire range. That means you're either:
- cooling too fast at the bottom of the range (dangerous, causes residual stress and delayed breakage — the worst kind because it happens in someone's hands or in shipping)
- or cooling too slow at the top of the range (wastes kiln time and electricity, which adds up)

The cubic spline lets us define the cooldown curve with a shape that respects the physics: steeper gradient (faster cooling acceptable) in the high-viscosity region, shallower gradient (must slow down) approaching the strain point.

### 3.2 The practical argument

We fit the spline to four control points:

| Point | Temperature | Physical meaning |
|-------|-------------|-----------------|
| P0 | Tg + 30°C | Top of anneal range, enter slow cooling |
| P1 | Tg + 10°C | Viscosity transition begins |
| P2 | Tg − 20°C | Structural relaxation effectively frozen |
| P3 | Tg − 80°C | Safe to accelerate cooldown |

The spline through these four points naturally produces a curve that accelerates at the tails and is most conservative (slowest) around Tg ± 15°C, which is exactly where you want it.

I've tried linear. I've tried piecewise linear with a knee. The spline beats both in terms of empirical crack rate on Marcus's data, and it's actually *smoother* to implement in the controller firmware because you're not dealing with discontinuous derivatives at segment boundaries.

Jang-mi (firmware, not glass person but very smart) pointed out that the discontinuous derivative caused a weird oscillation in the PID loop when we used piecewise linear. That alone would have forced the switch even if the accuracy argument wasn't there.

### 3.3 Implementation note

The spline is natural cubic (clamped at P0 and P3, zero second derivative at endpoints). NOT periodic, NOT clamped to match some arbitrary slope. Natural. This matters if you're re-implementing this.

See `src/thermal/anneal_curve.py`, specifically `build_natural_cubic_spline()`. There was a bug in there until February where I had the endpoint conditions wrong and it was actually computing a *clamped* spline with slope=0 at both ends, which is almost right but not quite. Fixed in commit `a3f9c2d`. If your build predates that commit, update.

---

## 4. The full risk model

The risk score R for a given piece in a given cooldown schedule is:

```
R = (σ_thermal / 847.334) × f_geometry × f_mass_gradient
```

where:

- **σ_thermal** = computed stress energy density from the spline-derived cooling rate, integrated over the piece cross-section (approximated as a set of cylindrical shells with varying wall thickness — see `src/thermal/stress_integrator.py`)
- **f_geometry** = geometry correction factor (1.0 for simple cylinders, up to ~2.4 for pieces with thin necks, tabletop bases, or significant protrusions). Entered manually by the operator in GafferGrid's piece descriptor UI.
- **f_mass_gradient** = ratio of maximum to minimum local mass density across the piece, estimated from the same piece descriptor. This is the hardest one to get right and honestly the one I'm least confident in.

R < 0.7: green. Proceed normally.  
0.7 ≤ R < 1.0: yellow. Consider extending hold time at P2 by 15-20%.  
R ≥ 1.0: red. You should regenerate the schedule. The piece is at meaningful crack risk.  
R ≥ 1.4: ¡detén el horno! Stop. Call me or Kenji. This shouldn't happen in normal operation.

---

## 5. Known limitations and things I haven't fixed yet

- The geometry factor table is based on my judgment and Marcus's notes and approximately zero formal FEA. I keep meaning to run some actual finite element simulations. blocked since March 14. Kenji has a license for ANSYS through the university but getting access involves bureaucracy I have not had the energy to deal with.

- We don't currently model gather point stress concentration. If you have a piece with three or more major gather points (like a chandelier element), the actual risk is probably 10-15% higher than R suggests. See issue #78.

- f_mass_gradient assumes the piece has been described accurately. Garbage in, garbage out. The UI warns operators about this but some of them click through it. 할 수 없지.

- Colored glass. Different colorants have meaningfully different stress-optic coefficients and some (certain cadmium yellows, some selenium reds) have Tg values that don't match the nominal soda-lime. Currently we apply a color correction factor you can set in the piece descriptor but it's not well-validated. Priya is working on this when she has time.

- The model was fit on Marcus's Pacific Northwest shop data. Ambient humidity and altitude probably don't affect the physics much but I genuinely don't know. If you're running a shop at elevation (Denver, etc.) and your crack rates don't match predictions, let me know.

---

## 6. References

- Narayanaswamy, O.S. (1971). "A Model of Structural Relaxation in Glass." *Journal of the American Ceramic Society*, 54(10), 491–498.
- Scherer, G.W. (1986). *Relaxation in Glass and Composites.* Wiley. (Chapter 4 especially, on the Narayanaswamy model extensions)
- Marcus's spreadsheet. `/data/marcus_cycles_2022_2023.csv`. Cite him if you ever publish anything using this.
- My own notes from the Bullseye Glass technical library visit, August 2022. Handwritten, not digitized, ask me directly.

---

*// если это сломалось и ты читаешь это в панике — позвони мне, не пиши в Slack*