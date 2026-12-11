---
name: contracts-ending
description: List upcoming Florida design, CE&I and PD&E contracts from agency work programs, plus large contracts ending within 12 months. Use when the user wants to know which agency contracts are coming up for selection or about to expire.
---
# Contracts coming up and ending

1. Ask for county or agency and minimum value if not given.
2. Call `design_forecasts` with `county`, `query`, `stage`, `min_value`.
3. Split the answer in two tables: "Coming up" (planned contracts, expected timing) and "Ending within 12 months" (current contract, end date, value).
4. End with the 3 nearest dates.

If the result is the free sample, say so and give the link the tool returns.
