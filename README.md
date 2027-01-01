# US Carrier Mobile Hotspot Limits Dataset (2027)

Machine-readable dataset of **mobile hotspot (tethering) data allowances and post-allowance throttle speeds** across 7 major US wireless carriers, verified directly from each carrier's official plan pages and legal terms.

- **Canonical interactive tables & sources:** https://getfastnet.com/hotspot-limits/
- **Hotspot data usage calculator:** https://getfastnet.com/hotspot-limits/calculator
- **Live JSON endpoint:** https://getfastnet.com/hotspot-limits/data.json
- **Live CSV endpoint:** https://getfastnet.com/hotspot-limits/data.csv
- **Last verified:** `2027-01-01`
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Summary Table (Checked January 1, 2027)

| Carrier | Plan | High-Speed Hotspot Included | After Allowance Runs Out | Source Breakdown |
| :--- | :--- | :--- | :--- | :--- |
| **Verizon** | Unlimited Ultimate | 200 GB / month | 6 Mbps (plan terms) or 4 Mbps (hotspot FAQ) | [Verizon sources](https://getfastnet.com/hotspot-limits/verizon) |
| **Verizon** | Unlimited Plus | 30 GB / month | 3 Mbps on 5G UW, 600 Kbps otherwise | [Verizon sources](https://getfastnet.com/hotspot-limits/verizon) |
| **Verizon** | Simplicity Plan | 10 GB / month | 1 Mbps | [Verizon sources](https://getfastnet.com/hotspot-limits/verizon) |
| **Verizon** | Unlimited Welcome | None | — | [Verizon sources](https://getfastnet.com/hotspot-limits/verizon) |
| **AT&T** | Elite 2.0 | 250 GB / month | 128 Kbps | [AT&T sources](https://getfastnet.com/hotspot-limits/att) |
| **AT&T** | Premium 2.0 | 100 GB / month | 128 Kbps | [AT&T sources](https://getfastnet.com/hotspot-limits/att) |
| **AT&T** | Extra 2.0 | 50 GB / month | 128 Kbps | [AT&T sources](https://getfastnet.com/hotspot-limits/att) |
| **AT&T** | AT&T 55+ | 10 GB / month | 128 Kbps | [AT&T sources](https://getfastnet.com/hotspot-limits/att) |
| **AT&T** | Value 2.0 | 3 GB / month | 128 Kbps | [AT&T sources](https://getfastnet.com/hotspot-limits/att) |
| **T-Mobile** | T-Mix Loaded | 250 GB / month | Up to 600 kbps (general policy) | [T-Mobile sources](https://getfastnet.com/hotspot-limits/t-mobile) |
| **T-Mobile** | T-Mix More | 60 GB / month | Up to 600 kbps (general policy) | [T-Mobile sources](https://getfastnet.com/hotspot-limits/t-mobile) |
| **T-Mobile** | T-Mix Standard | None at high speed | Unlimited at 3G speed | [T-Mobile sources](https://getfastnet.com/hotspot-limits/t-mobile) |
| **T-Mobile** | T-Mix Saver | Not stated on plans page | — | [T-Mobile sources](https://getfastnet.com/hotspot-limits/t-mobile) |
| **Visible** | Visible | Unlimited data | Capped at 5 Mbps from the start | [Visible sources](https://getfastnet.com/hotspot-limits/visible) |
| **Visible** | Visible+ | Unlimited data | Capped at 10 Mbps from the start | [Visible sources](https://getfastnet.com/hotspot-limits/visible) |
| **Visible** | Visible+ Pro | Unlimited data | Capped at 15 Mbps from the start | [Visible sources](https://getfastnet.com/hotspot-limits/visible) |
| **Cricket Wireless** | Supreme Unlimited | 50 GB / month | 128 Kbps | [Cricket sources](https://getfastnet.com/hotspot-limits/cricket) |
| **Cricket Wireless** | Smart Unlimited | 15 GB / month | 128 Kbps | [Cricket sources](https://getfastnet.com/hotspot-limits/cricket) |
| **Cricket Wireless** | Select Unlimited | None ($10 add-on for 10 GB) | 128 Kbps | [Cricket sources](https://getfastnet.com/hotspot-limits/cricket) |
| **Cricket Wireless** | Sensible 10GB / Multi-Month | None | — | [Cricket sources](https://getfastnet.com/hotspot-limits/cricket) |
| **Metro by T-Mobile** | $60 plan | 25 GB / month | Slowed (speed unstated) | [Metro sources](https://getfastnet.com/hotspot-limits/metro) |
| **Metro by T-Mobile** | $50 plan | 8 GB / month | Slowed (speed unstated) | [Metro sources](https://getfastnet.com/hotspot-limits/metro) |
| **Metro by T-Mobile** | $35 and $30 plans | 10 GB / month | Slowed (speed unstated) | [Metro sources](https://getfastnet.com/hotspot-limits/metro) |
| **Metro by T-Mobile** | $40 and $25 plans | None listed | — | [Metro sources](https://getfastnet.com/hotspot-limits/metro) |
| **Google Fi** | Unlimited Premium | 50 GB / month | Not stated by Google | [Google Fi sources](https://getfastnet.com/hotspot-limits/google-fi) |
| **Google Fi** | Unlimited Standard | 25 GB / month | Not stated by Google | [Google Fi sources](https://getfastnet.com/hotspot-limits/google-fi) |
| **Google Fi** | Unlimited Essentials | None | — | [Google Fi sources](https://getfastnet.com/hotspot-limits/google-fi) |
| **Google Fi** | Flexible | Uses plan data at $10/GB | 256 kbps after 15 GB | [Google Fi sources](https://getfastnet.com/hotspot-limits/google-fi) |

## Files

- [`data.json`](./data.json): Nested JSON with carrier metadata, official source URLs, plan allowances (`hotspot_gb_per_month` as integer or `null`), and post-allowance speeds.
- [`data.csv`](./data.csv): Flat CSV (`carrier,plan,hotspot_included,hotspot_gb_per_month,after_allowance,checked_on,details`) ready for spreadsheets, pandas, DuckDB, or SQL.

## Methodology

Every figure is verified directly from each carrier's official plan pages and legal disclosures. Where a carrier's own pages conflict (for example, Verizon Unlimited Ultimate's 6 Mbps plan terms vs. 4 Mbps hotspot FAQ) or omit a throttle figure, the dataset explicitly notes the discrepancy rather than guessing.

## License & Attribution

Published under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. You are free to copy, redistribute, and adapt these figures for articles, charts, research, or tools with attribution:

> Data: FastNet, https://getfastnet.com/hotspot-limits/ (checked January 1, 2027, CC BY 4.0).

## Maintained By

Maintained by [FastNet](https://getfastnet.com/) (maker of FastNet Connect for Mac/Windows and ProxyDeck for iPhone). Found a carrier plan change? Open an issue or email `pjiang726@gmail.com`.
