# FatbergWatch
> Grease trap compliance tracking before the city shuts your restaurant down at 6pm on a Friday

FatbergWatch is an early-stage concept for a compliance coordination tool connecting food service operators, licensed grease haulers, and municipal wastewater utilities around fats-oils-grease (FOG) management. The goal is to replace the current patchwork of paper logs, missed pump-out deadlines, and surprise inspections with a shared loop that keeps all three parties in sync.

## Features
- Auto-schedules grease trap pump-out appointments based on trap capacity and local ordinance service intervals
- Generates NSPF-compliant waste manifests for each pump-out event
- Sends violation-risk alerts before scheduled inspections so operators can act rather than react
- Tracks service history per location across operators and haulers
- Surfaces which traps are overdue and by how much

## Integrations
City FOG enforcement database connectivity is part of the concept — the design assumes bidirectional data exchange with municipal wastewater authority systems. No live integrations are wired up in the current prototype.

## Architecture
This is a prototype-stage codebase exploring the data model and workflow logic for a three-sided compliance platform. The structure reflects an early pass at the core domain objects — traps, service events, manifests, and alert rules — without committed infrastructure choices for persistence or deployment.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT