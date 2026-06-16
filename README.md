# Blue Whale Energy — Singapore BESS Portfolio · GRIDSCOPE 3D

An interactive 3D flyover of Blue Whale Energy's Singapore behind‑the‑meter C&I battery (BESS) portfolio, built around the **Bring‑Your‑Own‑Capacity (BYOC)** story: how a distributed VPP of nearby batteries on the Jurong Pier substation supplies **DayOne Data Centres** with local congestion relief.

**Live:** https://gabriel-lim.github.io/singapore-bess-flyover/

## What's inside
- **LIVE MAP** — cinematic auto‑tour of all 9 sites with a 3D, WebGL energy‑flow (glowing arcs streaming from the C&I feeders into DayOne).
- **BYOC** — a guided explainer of how the Bring‑Your‑Own‑Capacity model unlocks grid import headroom (DEMAND → FLEET → POUR → UNLOCK).
- **PORTFOLIO** — sortable site table, capacity bar chart, and fleet KPIs.

## Colour key
- **Blue** — VPP feeder BESS (live) · **Sky blue** — standalone BESS (live)
- **Gold** — DayOne anchor (BYOC) · **Amber** — under construction

## Tech
Single self‑contained `index.html` — [MapLibre GL JS](https://maplibre.org/) + [OpenFreeMap](https://openfreemap.org/) (no API key), with a raw‑WebGL custom layer for the 3D energy flow. No build step.

*Telemetry shown (fleet gauge, dispatch log) is illustrative; contracted capacity figures are exact.*
