# GafferGrid
> Hot shop production scheduling that doesn't crack your $4,000 art piece at the annealer

GafferGrid tracks every kiln heat cycle, glory hole temperature, batch glass composition, and annealing schedule in your commercial studio so you stop losing finished work to thermal shock and bad math. It syncs order deadlines against live furnace capacity and flags scheduling conflicts before you gather a gather you can't finish. This is the software every hot shop owner has been building in their head for 20 years while staring at a whiteboard covered in dry-erase marker.

## Features
- Real-time annealing schedule management with configurable hold-time profiles per glass formula
- Conflict detection engine checks 14 scheduling variables before flagging a furnace block as safe
- Native sync with Shopify and custom order management systems for deadline-aware capacity planning
- Batch glass composition tracking with per-melt colorant ratios and COE matching
- Glory hole temperature logging tied directly to production queue. No more eyeballing.

## Supported Integrations
Shopify, Square, QuickBooks Online, ThermoTrack, KilnLink, Salesforce, FurnaceIQ, Stripe, BatchLogix, Google Calendar, MeltMetrics, ShopVault

## Architecture
GafferGrid is built on a microservices backbone — a FastAPI core handles scheduling logic, with a PostgreSQL primary store managing all heat-cycle and order data (yes, relational, because transactions matter and I am not losing a commission piece to an eventual-consistency race condition). Redis handles the real-time temperature telemetry pipeline and long-term sensor history. Every service is containerized and the whole thing deploys from a single compose file because I built this to run in a hot shop, not a data center, and the person operating it is covered in molten glass, not standing at a terminal.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.