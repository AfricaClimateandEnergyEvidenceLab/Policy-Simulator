# ACEEL What If Lab: explorer and simulator

Free, interactive demo tools about climate and energy in Africa.

- **[Climate activity explorer](https://africaclimateandenergyevidencelab.github.io/climate-explorer/)** shows which activities release greenhouse gases in each African country.
- **[Policy simulator](https://africaclimateandenergyevidencelab.github.io/climate-explorer/policy-simulator.html)** tests how money, crew growth and delays could affect Tanzania's 2030 electricity connection target, across 2,000 simulated futures.

Both are demo versions. Outside experts haven't reviewed them yet, so please don't use them for real decisions.

Made by Francisca Zacharia John, founder of [ACEEL, the African Climate and Energy Evidence Lab](https://www.aceel.org/). Contact: aceel.info@gmail.com

## Files

- `index.html`: the explorer
- `policy-simulator.html`: the simulator
- `data.csv`: the figures used in the explorer, one row per country
- `preview.png` and `simulator-preview.png`: pictures for the website

## Explorer: data sources

- Activities, totals, per-person figures and first land estimate: EDGAR_2026_GHG, © European Union, European Commission, Joint Research Centre, CC BY 4.0. https://edgar.jrc.ec.europa.eu/report_2026
- Second land estimate: Global Carbon Budget, through Our World in Data, CC BY 4.0. https://github.com/owid/co2-data
- Climate vulnerability: ND-GAIN Country Index, University of Notre Dame. https://gain-new.crc.nd.edu/ranking/vulnerability

## Explorer: changes made to the data

Greenhouse gases were added together for each activity. Activity names were simplified. Land figures are averages for 2021 to 2025. Sudan and South Sudan are combined, as in EDGAR.

## Explorer: limits

These are estimates and can differ from national reports. The sliders are simple arithmetic and leave out cost, time and links between activities.

## Simulator: sources

- Connections: EWURA, Electricity Sub-Sector Performance Review Report, June 2026
- Target and planned money: Tanzania's National Energy Compact
- Number of homes: 2022 Population and Housing Census
- Costs: the Compact, the World Bank and ESMAP

Links and exact values are listed in the tool.

## Simulator: limits

- It hasn't been tested on past years.
- Several inputs are assumptions, including crew growth, delays and the share of money actually spent. They are marked in the tool.
- It shows what could happen under those assumptions. It isn't a forecast or a judgement of the government's plan.
- It treats Tanzania as one place, and leaves out power supply, reliability and affordability.

## AI use

These tools were made with help from AI.
