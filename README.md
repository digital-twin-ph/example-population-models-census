# Population models beside a census

A Fieldwork worked example. Three gridded population estimates, **WorldPop**, **GRID3** and **GHS-POP**, are each
totalled over a country's census districts with **Sample a raster at points or over areas**, and set beside the 2022
census as each district's **share of the country**. Two countries: **Botswana** (28 census districts, large and sparsely
settled) and **Rwanda** (30 districts, small and dense).

| File | What it is |
| --- | --- |
| `fieldwork-project.json.gz` | The Fieldwork project: *Where does each source put Rwanda's people?* and *Where does each source put Botswana's people?* |
| `data/botswana_census_2022_districts.csv` | Botswana's 2022 census by district: the district as the census writes it, its name in the boundary file, its population. Statistics Botswana. The pairing census-tables now carries; the workflows no longer read this file |
| `data/rwanda_census_2022_districts.csv` | Rwanda's 2022 census by district: its name and population. NISR. The workflows no longer read this file |

**The census is read as a workflow anyone builds would read it** (Fieldwork 0.154.0): through Tabular data's **Census
tables**, each country's districts from [census-tables](https://github.com/digital-twin-ph/census-tables) with the name
geoBoundaries gives each district, read wide with the total named *population* and its unit, *persons*, from the data
dictionary. **Append rows** lines the census's names up under the models' `name` by itself, every name matching:
Rwanda's 30 are the census's own; 8 of Botswana's 28 are spelled differently there (*Delta*, *Ngamiland Delta*). Until
then the workflows read the files below, prepared to fit, so they never met what a census in its own spelling meets.
The figures' titles say {country} and {unit}, which each workflow's study area states.

## What it finds

| | Census 2022 | WorldPop 2025 | GRID3 2025 | GHS-POP 2025 |
| --- | --- | --- | --- | --- |
| Botswana, people | 2,359,609 | 2,541,726 | 2,541,726 | 2,764,784 |
| Largest district gap from the census share | | 0.02 points | 0.02 points | 4.09 points |
| Rwanda, people | 13,246,394 | 14,403,490 | 14,403,921 | 14,711,409 |
| Largest district gap from the census share | | 0.01 points | 0.01 points | 1.77 points |

**WorldPop's and GRID3's shares follow the census by construction.** Both spread projected census counts by district
over settlements, so at the census districts their shares are the census's own coming back. GRID3's grid is largely
WorldPop's. **GHS-POP is the independent comparison:** the JRC builds it another way, and it puts people differently.
A share is not a count, a model is not a census, and 2022 is not 2025.

**Side by side.** Each workflow ends in two maps of panels on one scale, so a shade is the same number in every panel:
the four sources' shares by district, two by two; and the three grids' cells in a row, as people per km² of each cell's
area, drawn at no more than 1,000 cells a side. Side by side shows where the sources differ; it does not say which is
right. Needs Fieldwork 0.113.0.

**How far each model is from the census.** Each workflow also takes each model's district share minus the census's,
in percentage points, drawn per model, and adds up the differences above zero: the share of the country's people a
model places in a different district from the census. Rwanda, run end to end: WorldPop 0.0%, GRID3 0.0%, GHS-POP 5.6%.
Botswana, from the same files' district totals: 0.1%, 0.1% and 11.9%. The shares are held to one decimal place, so these
figures are slightly low (5.75% and 12.07% from unrounded shares).

**Zonal statistics.** Each raster step also gives, for every district, its cells' mean, median, standard deviation,
smallest and largest value, how many cells hold people and their share, its area in km² and people per km², each shown
as a table per source.

**Notes.** The project carries the practitioner's notes on what is compared, how, and what it cannot show. Each step
says what it did in Methods, and each source what it is: the two censuses, and WorldPop's, GRID3's and GHS-POP's
citations with their DOIs, which References lists. Needs Fieldwork 0.116.0 for the sources in References.

## The population windows

The six windows the workflows read, one from each source for each country, are carried in `windows/`, gzipped and
named by the digest of the window each holds. Fieldwork fetches a window the first time a workflow needs it, checks
it against that digest, and keeps it on the device; after that the workflow runs offline. The whole rasters they were
cut from, their addresses and digests, and how each window was made are in `provenance.json`.

## Checked

Every district's share from each source equals the share from rasterio's totals over the same files and boundaries
(`rasterio.mask`, cell centres inside), rounded as Fieldwork rounds: 120 for Rwanda, 112 for Botswana. Needs Fieldwork
0.111.0 or later.

Open `fieldwork-project.json.gz` in Fieldwork with **Import**.
