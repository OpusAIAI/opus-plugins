---
name: new-communities
description: Find new Florida residential communities from water-management site permits, typically 12-24 months before the first homes, with builder, estimated homes and district. Use when the user asks where new homes are coming, for early leads by county, or for pending permits.
---
# New communities

1. Ask for county (or all Florida), whether only pending permits, and a start date if not given.
2. Call `new_communities_search` with `county`, `query`, `pending_only`, `since`.
3. Show: community, county, builder or developer, estimated homes, permit status and date, district (CDD) if any.
4. Sort by estimated homes, largest first; total homes by county at the end.

Data is aggregate public records with no personal data. If the result is the free sample, say so and give the link the tool returns.
