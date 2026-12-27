# ACEEL policy simulator for Africa

What would a government policy change? Choose an African country and one of its policies, and compare three things: the country as it is, the country with the policy, at a pace based on past data, and the result if the target is fully met. The table shows electricity, clean cooking, emissions, land and water used for power, and wood used for cooking.

For electricity and clean cooking targets, the simulator also tests whether they can be reached in time, across 1,000 simulated futures. It also gives the year when everyone could have electricity. It shows where the recent pace leads, and how fast people would need to be reached to meet the target. Targets from national energy compacts are in for 35 countries. For the other 19, we used climate plans, government documents and other official sources. Where we found no national target to test, the simulator uses the global goal of modern energy for everyone by 2030.

**[Open the simulator](https://africaclimateandenergyevidencelab.github.io/Policy-Simulator/policy-simulator.html)**

This is a demo version. Outside experts haven't reviewed it yet, so please use it with caution for real decisions.

Made by Francisca Zacharia John, founder of [ACEEL, the African Climate and Energy Evidence Lab](https://www.aceel.org/). Contact: aceel.info@gmail.com

See also the [climate activity explorer](https://africaclimateandenergyevidencelab.github.io/climate-explorer/).

## Files

- `policy-simulator.html`: the whole tool
- `simulator-data.csv`: the figures used, one row per country
- `policy-list.csv`: 1026 policies and 54 national emissions targets, with source links and what the simulator can test for each one
- `simulator-preview.png`: picture for the website

## Sources

- Access to electricity in 2014, 2019 and 2024: World Bank, World Development Indicators, EG.ELC.ACCS.ZS, updated December 2026, CC BY 4.0. https://data.worldbank.org/indicator/EG.ELC.ACCS.ZS
- Access to clean cooking in 2014, 2019 and 2024: World Bank, World Development Indicators, EG.CFT.ACCS.ZS, updated December 2026, CC BY 4.0. https://data.worldbank.org/indicator/EG.CFT.ACCS.ZS
- National targets and policies: national energy compacts and 2026 progress reports, published by the World Bank. https://www.worldbank.org/ext/en/energizingafrica/national-energy-compacts
- Policies for the other 19 countries: climate plans sent to the UN, government documents and development bank reports, linked in `policy-list.csv`. For Djibouti and Libya, we found only news reports.
- Transport, farming, forests, industry and waste policies for all 54 countries: national climate plans sent to the UN. The UN's list of active plans doesn't show Libya's 2026 plan
- National emissions targets: national climate plans. The targets for Mozambique and Sierra Leone come from a published summary: https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2026.1816888/full
- Population: Our World in Data, CC BY 4.0. https://github.com/owid/co2-data

- Electricity made in each country, by source: Our World in Data, from Ember and the Energy Institute, CC BY 4.0. https://github.com/owid/energy-data
- Land used for power: Lovering and others, 2022. https://doi.org/10.1371/journal.pone.0270155
- Water used for power: Macknick and others, 2012, for plants in the United States. https://doi.org/10.1088/1748-9326/7/4/045802
- Emissions from new solar, wind and hydropower: IPCC Fifth Assessment Report, Working Group III, Annex III
- Wood used for cooking, and the share that forests can't grow back: UN climate project documents and UN default values

Growth rates and the number of people reached each year were calculated from these figures.

## Test against the past

Using only figures up to 2019, the recent pace was used to estimate 2024 for the 48 countries below 95% access in 2019.

- Typical miss: 2.9 percentage points
- Within 10 points: 43 of 48 countries
- Real figure inside the likely range: 33 of 48, when about 38 would be expected

The same check for clean cooking covered 47 countries. The typical miss was 1 point, and 34 of 47 real figures were inside the likely range. The World Bank's cooking figures are smooth, modelled estimates, so they are easier to match.

## Limits

- Results "with policy" are based on past progress in African countries. The future can be better or worse, and policies for stoves, power losses and closing coal plants have no past data to compare with.
- It isn't a forecast, and it doesn't judge any government's plan.
- Several inputs are assumptions, such as how much power new users need. They are marked in the tool.
- It treats each country as one place, and leaves out conflict, power supply, reliability, debt and affordability.
- Effects on emissions, land and water are rough estimates from average figures. They cover power production and home cooking only, and leave out power lines, water lost from hydropower reservoirs, farming, wildlife and jobs. They haven't been tested against the past.
- Policies about money or prices, and those without a clear figure, are in the list but their effects can't be calculated.
- A target test looks only at speed. It doesn't show whether the money, fuel or equipment will be there.
- Many plans count improved wood or charcoal stoves as clean cooking. The World Bank doesn't, so those targets can look harder to reach than they are.
- Where a plan gives no year for its current figure, the simulator uses 2024.
- Some documents are old, including those for Cabo Verde, Guinea-Bissau, Mali and South Sudan.
- Savings shown for transport, farming, forests, industry and waste are each plan's own estimates. We haven't calculated or tested them.
- The policy list covers main points, not every policy, and policies may have changed since the plans were published.
- National figures can differ from the World Bank's.

## Use and credit

© 2026 ACEEL.

You're free to use, share and change this tool for non-commercial purposes under the Creative Commons Attribution-NonCommercial 4.0 licence (CC BY-NC 4.0): https://creativecommons.org/licenses/by-nc/4.0/

For commercial use, write to aceel.info@gmail.com.

Please credit it like this, link to the licence, and say if you changed anything:

> ACEEL (2026). Policy Simulator. www.aceel.org. CC BY-NC 4.0

This licence covers our own code, text and design. It doesn't cover the ACEEL name and logo. Data from other publishers keeps its own terms, listed under the data sources above. Don't suggest that ACEEL supports your work or your changes.
