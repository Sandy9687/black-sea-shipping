# Black Sea shipping since 2019: what the war changed at each port

Daily commercial ship calls at 46 Black Sea, Sea of Azov and lower Danube ports, and daily Bosporus and Kerch Strait crossings, from January 2019 to December 2026, using public IMF PortWatch data.

Project page: https://sandy9687.github.io/research/black-sea-shipping.html

## Questions

1. How did ship traffic at each country's ports change after Russia's full-scale invasion of Ukraine in February 2022?
2. How much of Ukraine's seaborne exports came back under the Black Sea Grain Initiative (August 2022 to July 2023) and through Ukraine's own corridor (from August 2023)?
3. Which ports gained and lost traffic, and how did strait crossings change?

## Main results

- Ukraine's ports shipped an estimated 7.8 million tonnes a month before the invasion, 3.2 million (40%) under the Grain Initiative and 4.7 million (61%) through its own corridor from October 2023 to September 2024. Dry bulk ships carried 87% of it.
- Ukraine's Danube ports at Izmail and Reni went from 27 calls a month before the invasion to 184 under the Grain Initiative; Izmail had 7 times its prewar traffic in the corridor period.
- Russia's ports had 46% fewer calls a day in the corridor period than before the invasion. Romania, Bulgaria and Georgia stayed close to their prewar levels.
- The Bosporus had 101 crossings a day before the invasion and 97 in the corridor period; the Kerch Strait fell from 50 to 4.
- **Data gap.** From November 2024 the three Greater Odesa ports almost disappear from the data (228 visible calls a month before, under 1 after), while Lloyd's List counted 226 ship calls there in November 2024. Ships bound for these ports are reported to switch AIS off. All period comparisons therefore end on 30 September 2024. A jump in calls at Kerch (Crimea) in the same month is treated as unreliable.
- In the second half of 2026, visible traffic fell at Russian ports and in the Bosporus. The data cannot say whether that is fewer ships or ships that are no longer visible, so it is reported only as visible traffic.

## Data

| Data | Source | Access |
|---|---|---|
| Port list | IMF PortWatch ports database | Public CSV download |
| Daily port calls and trade estimates | IMF PortWatch Daily Ports Data (ArcGIS feature service) | Public, no account |
| Daily strait transits | IMF PortWatch Daily Chokepoints Data | Public CSV download |

Only commercial cargo ships and tankers, aggregated by port and day. No individual ships and no naval or other military vessels are tracked.

## How to run

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace black_sea_shipping.ipynb
```

The first run downloads about 134,000 port-days and caches them in `data/raw/` (not in the repository). PortWatch's shared service sometimes refuses requests when it is busy; the notebook waits and retries, and saves each port as it arrives, so a stopped run resumes where it left off.

## Outputs

- `outputs/calls_by_group_period.csv`, `exports_by_group_period.csv`: averages by country group and period
- `outputs/ukraine_exports_monthly.csv`: Ukraine's monthly export estimates by ship type
- `outputs/port_change.csv`: each port before the invasion and in October 2023 to September 2024
- `outputs/odesa_kerch_monthly.csv`: the data-gap check
- `outputs/strait_transits_monthly.csv`, `visible_calls_by_half_year.csv`
- `outputs/fig_*.png`: charts; the web map is written to the site's `maps/black-sea-ports.html`

## Limits

All counts come from AIS. Ships that switch it off, are jammed or are spoofed are missed or misplaced, so Black Sea counts since 2022 are a lower bound. Tonnage is a model estimate from ship size and draught, not customs data.
