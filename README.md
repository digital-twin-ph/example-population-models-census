# Population models beside a census

A Fieldwork worked example. Three gridded population estimates, **WorldPop**, **GRID3** and **GHS-POP**, are each
totalled over a country's census districts with **Sample a raster at points or over areas**, and set beside the 2022
census as each district's **share of the country**. Two countries: **Botswana** (28 census districts, large and sparsely
settled) and **Rwanda** (30 districts, small and dense). Two additional workflows then triangulate GHS-POP's district
divergences against independent physical indicators of habitation: **Overture Maps (`2026-12-16.0`)** building
footprints and road networks, and **OpenInfraMap / OpenStreetMap** power, telecom, and water utility infrastructure.

| File | What it is |
| --- | --- |
| `fieldwork-project.json.gz` | The Fieldwork project (4 workflows): W1/W2 compare WorldPop, GRID3 and GHS-POP against the 2022 census in Rwanda and Botswana; W3/W4 triangulate GHS-POP gaps against Overture buildings, trunk roads, and OpenInfraMap utilities; targets `publication` and `story-map` (6 chapters, 3 Explore stops with diagrams) |
| `data/botswana_census_2022_districts.csv` | Botswana's 2022 census by district: the district as the census writes it, its name in the boundary file, its population. Statistics Botswana. The pairing census-tables now carries; W1/W2 read census-tables directly |
| `data/rwanda_census_2022_districts.csv` | Rwanda's 2022 census by district: its name and population. NISR. W1/W2 read census-tables directly |
| `data/rwanda_census_ghs_shares.csv` | Rwanda's 30 districts with 2022 census, WorldPop 2025, and GHS-POP 2025 counts, national shares (%), and `ghs_minus_census_pp` (percentage-point gap) |
| `data/botswana_census_ghs_shares.csv` | Botswana's 28 districts with 2022 census, WorldPop 2025, and GHS-POP 2025 counts, national shares (%), and `ghs_minus_census_pp` (percentage-point gap) |
| `data/rwanda_overture_habitation.csv` | Overture Maps `2026-12-16.0` building counts/shares (`5,758,247` buildings) and road lengths/shares (`258,721` segments, `85,292.4 km`) aggregated to Rwanda's 30 ADM2 districts |
| `data/botswana_overture_habitation.csv` | Overture Maps `2026-12-16.0` building counts/shares (`2,484,743` buildings) and road lengths/shares (`327,679` segments, `164,551.2 km`) aggregated to Botswana's 28 ADM2 districts |
| `geo/rwanda_districts_adm2.geojson` | Compact (`0.0005°` topology-preserving) copy of Rwanda's 30 geoBoundaries ADM2 districts used in W3 (verified 0/183 facility assignment mismatches) |
| `geo/botswana_districts_adm2.geojson` | Compact (`0.0005°` topology-preserving) copy of Botswana's 28 geoBoundaries ADM2 districts used in W4 (verified 0/358 facility assignment mismatches) |
| `geo/rwanda_overture_major_roads.geojson` | `1,141` `linemerge`-compacted Overture `2026-12-16.0` trunk/motorway corridors across Rwanda |
| `geo/botswana_overture_major_roads.geojson` | `1,290` `linemerge`-compacted Overture `2026-12-16.0` trunk/motorway corridors across Botswana |
| `geo/rwanda_openinframap_facilities.geojson` | `183` OpenInfraMap-schema OSM utility facilities across 27 of Rwanda's 30 districts (`power=substation|plant`, telecom masts/data centres, water towers/works/wastewater; `454` raw `power=generator` panel arrays excluded) |
| `geo/botswana_openinframap_facilities.geojson` | `358` OpenInfraMap-schema OSM utility facilities across 25 of Botswana's 28 districts (`658` raw `power=generator` panel arrays excluded) |
| `geo/rwanda_openinframap_power_lines.geojson` | `95` high-voltage OpenInfraMap/OSM `power=line` corridors in Rwanda |
| `geo/botswana_openinframap_power_lines.geojson` | `239` high-voltage OpenInfraMap/OSM `power=line` corridors in Botswana |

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

**Notes, Story Map, and Publication draft.** The project preserves all six original practitioner notes verbatim alongside
draft IMRaD notes (marked *Draft for practitioner review*), three structured objectives, citations in References, a
6-chapter Story Map spanning W1–W4, and three Explore stops with diagrams illustrating the four workflows, four landmark
triangulation districts, and four proxy guardrails.

## Independent habitation triangulation (Workflows 3 and 4)

Because WorldPop and GRID3 reproduce census district shares by construction while GHS-POP diverges independently, Workflows
3 (Rwanda) and 4 (Botswana) triangulate GHS-POP's gaps against **Overture Maps (`2026-12-16.0`)** building footprints
(`buildings/building`) and road networks (`transportation/segment`) plus **OpenInfraMap / OpenStreetMap** utility
facilities (`power=substation|plant`, telecom masts, water towers/works, wastewater plants) and high-voltage power lines:

- **Rwanda (`5,758,247` Overture buildings, `85,292.4 km` roads, `183` OpenInfraMap facilities, `95` power lines):**
  Overture building shares track 2022 census shares more closely (`r = 0.853`, L1/2 dissimilarity `5.42%`) than GHS-POP
  (`r = 0.737`, `5.76%`). Across Eastern Province's top three GHS-POP over-counts, buildings side decisively with the
  census: **Nyagatare** (census `4.94%`, buildings `4.88%` [`−0.06 pp`], GHS-POP `6.71%` [`+1.77 pp`]), **Kayonza**
  (`3.45%` vs `3.32%` vs `4.27%`), and **Gatsibo** (`4.16%` vs `4.05%` vs `4.94%`). Fast-growing Kigali suburbs
  **Bugesera** (`5.25%` vs `4.16%`) and **Rwamagana** (`4.62%` vs `3.66%`) show post-2022 construction above 2022 census
  shares, while central Kigali (**Nyarugenge**: `2.16%` buildings vs `2.83%` census) reflects vertical density alongside
  heavy utility concentration (`46/183` = `25.1%` of mapped facilities inside Kigali's three districts).
- **Botswana (`2,484,743` Overture buildings, `164,551.2 km` roads, `358` OpenInfraMap facilities, `239` power lines):**
  Overture buildings (`r = 0.878` vs census) and roads reject GHS-POP's spike in **Lobatse** (census `1.26%`, buildings
  `0.56%`, roads `0.15%`, vs GHS-POP `3.53%`) and back the census in **Serowe Palapye** (census `8.59%`, buildings
  `9.72%`, `30` utilities [`8.4%`], vs GHS-POP `6.24%`). Yet **Gaborone** drops even further in buildings (`4.39%`,
  `−6.05 pp`) than in GHS-POP (`6.35%`, `−4.09 pp`) relative to its `10.44%` census share, demonstrating that vertical
  urban density packs more than twice as many residents per building footprint as rural districts. Meanwhile, **Ngamiland
  Delta** holds `27` off-grid solar `power=plant` facilities (`7.5%` of Botswana's mapped utilities) for just `2,889`
  residents (`0.12%`) even after excluding `658` raw `power=generator` panel arrays—a stark reminder that utility layers
  map assets, not headcount.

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
