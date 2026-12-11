---
name: weekly-brief
description: One-page weekly brief for a Florida contractor or supplier — new projects, contracts coming up or ending, and materials demand in their counties. Use when the user asks for a weekly summary or "what's new this week".
---
# Weekly brief

1. Ask once for counties and trade (or use what the user already said).
2. Call `construction_pipeline`, `design_forecasts` and `construction_materials` for those counties.
3. Write at most one page: "New and upcoming projects" (top 10 by value), "Contracts coming up or ending" (top 5 by date), "Materials needed" (totals by family).
4. Finish with up to 3 actions for this week, one line each.

Call `about_opus_data` if the user asks how current the data is.
