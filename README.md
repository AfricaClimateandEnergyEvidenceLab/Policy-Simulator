# ACEEL policy simulator for Africa

When could everyone in your country have electricity? Choose any African country and test how money, crew growth, off-grid power and delays could change the answer, across 1,000 simulated futures.

**[Open the simulator](https://africaclimateandenergyevidencelab.github.io/Policy-Simulator/policy-simulator.html)**

This is a demo version. Outside experts haven't reviewed it yet, so please use it with caution for real decisions.

Made by Francisca Zacharia John, founder of [ACEEL, the African Climate and Energy Evidence Lab](https://www.aceel.org/). Contact: aceel.info@gmail.com

See also the [climate activity explorer](https://africaclimateandenergyevidencelab.github.io/climate-explorer/).

## Files

- `policy-simulator.html`: the whole tool
- `simulator-data.csv`: the figures used, one row per country
- `simulator-preview.png`: picture for the website

## Sources

- Access to electricity in 2014, 2019 and 2024: World Bank, World Development Indicators, EG.ELC.ACCS.ZS, updated December 2026, CC BY 4.0. https://data.worldbank.org/indicator/EG.ELC.ACCS.ZS
- Population: Our World in Data, CC BY 4.0. https://github.com/owid/co2-data

Growth rates and the number of people reached each year were calculated from these figures.

## Test against the past

Using only figures up to 2019, the "Today's pace" option was used to estimate 2024 for the 48 countries below 95% access in 2019.

- Typical miss: 2.9 percentage points
- Within 10 points: 43 of 48 countries
- Real figure inside the likely range: 33 of 48, when about 38 would be expected

The effects of more money, faster crews and off-grid power haven't been tested.

## Limits

- It isn't a forecast, and it doesn't judge any government's plan.
- Several inputs are assumptions, including the cost of the last homes, off-grid costs and crew growth. They are marked in the tool.
- It treats each country as one place, and leaves out conflict, power supply, reliability, debt and affordability.
- National figures can differ from the World Bank's.
