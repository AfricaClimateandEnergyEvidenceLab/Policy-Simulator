# ACEEL What If Lab: explorer and simulator

Free, interactive demo tools about climate and energy in Africa.

- **[Climate activity explorer](https://africaclimateandenergyevidencelab.github.io/climate-explorer/)** shows which activities release greenhouse gases in each African country.
- **[Policy simulator](https://africaclimateandenergyevidencelab.github.io/climate-explorer/policy-simulator.html)** lets you choose any African country and test how money, crew growth, off-grid power and delays could change when everyone has electricity.

Both are demo versions. Outside experts haven't reviewed them yet, so please don't use them with caution for real decisions.

Made by Francisca Zacharia John, founder of [ACEEL, the African Climate and Energy Evidence Lab](https://www.aceel.org/). Contact: aceel.info@gmail.com

## Files

- `index.html`: the explorer
- `policy-simulator.html`: the simulator
- `data.csv`: the figures used in the explorer, one row per country
- `simulator-data.csv`: the figures used in the simulator, one row per country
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

- Access to electricity in 2014, 2019 and 2024: World Bank, World Development Indicators, EG.ELC.ACCS.ZS, updated December 2026, CC BY 4.0. https://data.worldbank.org/indicator/EG.ELC.ACCS.ZS
- Population: Our World in Data, CC BY 4.0. https://github.com/owid/co2-data

Growth rates and the number of people reached each year were calculated from these figures.

## Simulator: test against the past

Using only figures up to 2019, the "Today's pace" option was used to estimate 2024 for the 48 countries below 95% access in 2019.

- Typical miss: 2.9 percentage points
- Within 10 points: 43 of 48 countries
- Real figure inside the likely range: 33 of 48, when about 38 would be expected

The effects of more money, faster crews and off-grid power haven't been tested.

## Simulator: limits

- It isn't a forecast, and it doesn't judge any government's plan.
- Several inputs are assumptions, including the cost of the last homes, off-grid costs and crew growth. They are marked in the tool.
- It treats each country as one place, and leaves out conflict, power supply, reliability, debt and affordability.
- National figures can differ from the World Bank's.

## AI use

These tools were developed with the assistance of AI.
