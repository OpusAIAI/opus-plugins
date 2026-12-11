---
name: lending-rates
description: Current supply and borrow rates and utilisation on Aave v3 and Morpho Blue (Ethereum and Base), with the risk terms of each market. Use when the user asks where rates are, compares lending markets, or checks LTV and liquidation thresholds.
---
# Lending rates

1. Call `defi_lending_rates` with `search` for the asset the user names (e.g. USDC, WETH), or no search for the overview.
2. If the user asks about risk or limits, call `lending_market_terms` with the same `search`.
3. Show a table: protocol, chain, market, supply APY, borrow APY, utilisation, and (if fetched) LTV and liquidation threshold.
4. One line on the biggest spread or outlier.

Report data only. Do not recommend positions, trades or allocations.
