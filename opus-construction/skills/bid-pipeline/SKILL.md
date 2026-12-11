---
name: bid-pipeline
description: Find Florida public construction projects of $1M or more before they go to bid, filtered by county, type and size. Use when the user asks what work is coming up, what to bid on, or what is planned in a county.
---
# Bid pipeline

1. Ask only what is missing: county (or "all Florida"), work type (roads, bridges, water, airports, ports, buildings), minimum value. Default: all Florida, $1M+.
2. Call `construction_pipeline` with `county`, `query` (work type words), `min_value`. Page with `offset` if the user wants more.
3. Show a table: project, agency, county, estimated value, stage, expected letting or ad date. Sort by soonest date, then value.
4. Close with the 3 projects that best match the user's size and type, one line each on why.

If the answer says rows are limited to the free sample, say so in one line and give the link the tool returns for full access. Never invent projects, values or dates.
