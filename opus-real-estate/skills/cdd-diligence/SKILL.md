---
name: cdd-diligence
description: Diligence on a Florida Community Development District (CDD) — counties, manager, levy and typical charge per lot, lots, homes built and vacant lots. Use when the user names a CDD or community and asks about its fees, build-out or status.
---
# CDD diligence

1. If the user gives a community or partial name, call `cdd_search` with `query` (and `county`, `builder`) and confirm the district.
2. Call `cdd_lookup` with the district `name`, then `cdd_buildout` with the same `name`.
3. Show: district, counties, manager, levy and typical charge per lot, lots charged, homes built, vacant lots, build-out percent.
4. One line on what stands out (high charge per lot, slow build-out, many vacant lots).

If the result is the free sample, say so and give the link the tool returns.
