# Instagram locations das cidades do Brasil · Instagram location pages for Brazilian cities

[Leia em português](README.pt-BR.md)

![Instagram location pages for Brazilian cities: 1.132 of 5,571 cities located and confirmed](docs/img/cover.png)

**pt-BR:** A página de localização do Instagram de cada cidade brasileira, cidade por cidade: **1.132 de 5.571 cidades localizadas e confirmadas em 01/01/2027**, com identificador, endereço da página e endereço dos posts recentes (`/recent/`) de cada uma, chaveadas pelo código IBGE.
**en:** The Instagram location page of every Brazilian city, city by city: **1.132 of 5,571 cities located and confirmed on 2027-01-01**, with the location id, the page URL and the recent-posts URL (`/recent/`) of each one, keyed by IBGE municipality code.

The denominator is always **5,571**: the 5,569 municipalities of IBGE, plus Brasília/DF and Fernando de Noronha. The other **4.439** rows are in the file as `não localizada` (not located yet) and are being filled in continuous updates, largest cities first. A count without a denominator is worth nothing; here every count says *located of 5,571, on which date*.

```text
Irecê, BA        https://www.instagram.com/explore/locations/236153902/irece-bahia-brazil/recent/
Salvador, BA     https://www.instagram.com/explore/locations/111386048885164/recent/
São Paulo, SP    https://www.instagram.com/explore/locations/112047398814697/recent/
Brasília, DF     https://www.instagram.com/explore/locations/112060958820146/recent/
```

`/recent/` is the useful address: it opens the **most recent posts tagged in that city** — local stores, fairs, events, services — instead of a hashtag, which mixes the whole country and does not sort by recency.

## What is inside

| File | Rows | What |
|---|---:|---|
| `cidades.csv` | 5,571 | one row per city: `cidade`, `uf`, `codigo_ibge`, `instagram_location_id`, `slug`, `url`, `url_recentes`, `posts`, `estado`, `data_conferencia` |
| `mundo.csv` | 1,000 | world file under construction, currently 1 country (Nepal): `pais`, `nome`, `link_instagram`, `location_id`, `fonte`, `licenca_fonte`, `estado` |

| State (`estado`) | Rows | Meaning |
|---|---:|---|
| `localizada` | 1.132 | location page found **and confirmed** as category **City**, name and state checked |
| `não localizada` | 4.439 | not found and confirmed yet — never "does not exist", never an invented zero |

## Preview

| cidade | uf | codigo_ibge | instagram_location_id | slug | posts | estado |
|---|---|---:|---|---|---|---|
| Irecê | BA | 2914604 | 236153902 | `irece-bahia-brazil` | 1,3 mi | localizada |
| Salvador | BA | 2927408 | 111386048885164 |  | 21,9 mi | localizada |
| São Paulo | SP | 3550308 | 112047398814697 |  | 110 mi | localizada |
| Brasília | DF | 5300108 | 112060958820146 |  | 13 mi | localizada |
| Fernando de Noronha | PE | 2605459 |  |  |  | não localizada |

A `não localizada` row has the Instagram columns empty. Empty means "not found and confirmed by the method below", including a city whose search was blocked in that round. It is information with a date (`data_conferencia`), not a hole in the table.

## How a city row is structured

One row of `cidades.csv`, Irecê, Bahia — the city this dataset was built for:

```json
{
  "cidade": "Irecê",
  "uf": "BA",
  "codigo_ibge": 2914604,
  "instagram_location_id": 236153902,
  "slug": "irece-bahia-brazil",
  "url": "https://www.instagram.com/explore/locations/236153902/irece-bahia-brazil/",
  "url_recentes": "https://www.instagram.com/explore/locations/236153902/irece-bahia-brazil/recent/",
  "posts": "1,3 mi",
  "estado": "localizada",
  "data_conferencia": "2026-12-28"
}
```

| Column | What it is |
|---|---|
| `cidade` | Municipality name |
| `uf` | State (27 UFs) |
| `codigo_ibge` | IBGE municipality code, the stable key of the row; joins with [municipios-e-estados-do-brasil](https://github.com/CaiqueDourado/municipios-e-estados-do-brasil) |
| `instagram_location_id` | Numeric id of the Instagram location page, copied from the confirmed page |
| `slug` | Trailing part of the URL when the page has one, e.g. `irece-bahia-brazil`; empty on many capital pages |
| `url` | Location page URL |
| `url_recentes` | Recent-posts URL of the city, the address collection actually uses |
| `posts` | Post count shown on the page on the day it was checked, as displayed (`1,3 mi`, `34.5K`); a snapshot, it changes |
| `estado` | `localizada` or `não localizada` |
| `data_conferencia` | Date the row was last checked |

## Where it comes from

This dataset was built for **Onde tem promoção?**, a project that gathers promotions published by local and national stores, with city, benefit and validity checked, so people can save near home without hunting through every group and flyer.

The problem it solves is concrete. A local store announces a promotion on Instagram, tagged with its city. To read a city you need the city's location page — and there is no public list mapping a Brazilian municipality to its Instagram location id. Hashtags do not replace it: in a test across 10 cities, the first 50 hashtag posts yielded **0 usable local promotions in 163 posts read**, and hashtag grids do not sort by recency. The location page's `/recent/` does. In the same test, recent posts yielded usable local promotions in Irecê, while in capitals the local commerce is diluted in the general flow — which is exactly why the list carries every city, so yield can be measured by city size instead of guessed.

It is published because the same list serves any future project that needs to look at a city through Instagram — local promotions, local commerce, local events, local news — without redoing the discovery city by city.

## Use it

```python
import csv

with open("cidades.csv", encoding="utf-8") as f:
    cidades = list(csv.DictReader(f))

localizadas = [c for c in cidades if c["estado"] == "localizada"]
print(len(localizadas), "of", len(cidades))          # 1.132 of 5571, on 2027-01-01

# every located city in Bahia, ready to collect, IBGE code as the key
ba = {c["codigo_ibge"]: c["url_recentes"] for c in localizadas if c["uf"] == "BA"}

# one city
irece = next(c for c in cidades if c["codigo_ibge"] == "2914604")
irece["url_recentes"]
# 'https://www.instagram.com/explore/locations/236153902/irece-bahia-brazil/recent/'
```

```python
import pandas as pd

df = pd.read_csv("cidades.csv", dtype={"codigo_ibge": str})

# coverage by state: located of total, never a bare count
df.assign(ok=df.estado.eq("localizada")).groupby("uf").ok.agg(["sum", "count", "mean"])

# cities still missing, to watch the updates land
df[df.estado == "não localizada"][["cidade", "uf", "codigo_ibge"]]
```

Typical use in a project:

1. Filter by `estado = localizada` and by the states or city list of the project.
2. Keep `codigo_ibge` as the key and `url_recentes` as the source of each city.
3. Collect read-only, spaced out, respecting the platform's limits.
4. Record per city how many useful posts came out, to measure yield by city size before scaling.

## How the data is collected

Search finds a candidate; confirmation decides. A specific business, a store profile, a tourist spot or a neighbourhood named like the city is discarded: only a location page of category **City** enters the list.

```mermaid
flowchart TD
  A["IBGE denominator<br/>5,571 cities<br/>5,569 municipalities + Brasília/DF<br/>+ Fernando de Noronha"] --> B["Queue by population<br/>largest cities first<br/>IBGE 2024 population"]
  B --> C["Public search<br/>site:instagram.com locations &lt;city&gt;<br/>spaced searches, one city at a time"]
  C --> D{"Location candidate<br/>found?"}
  D -- no --> E["Row stays não localizada<br/>with the attempt date<br/>failure never becomes zero"]
  D -- yes --> F["Confirm on Instagram<br/>read-only, no interaction"]
  F --> G{"Category City, and name<br/>matches municipality<br/>and state?"}
  G -- "no: store, neighbourhood<br/>or specific place" --> E
  G -- yes --> H["Write the row<br/>id, slug, url,<br/>url_recentes, posts, date"]
  H --> I["estado = localizada<br/>1.132 of 5,571 on 2027-01-01"]
  C --> J{"Block or captcha<br/>on the search?"}
  J -- yes --> K["Stop the round at once<br/>never solve captcha<br/>never insist<br/>retry in a later round"]
  K --> B
  E --> B
  I --> L["Public CSV updated<br/>in batches, counted as<br/>located of 5,571, with date"]
  L --> M["Used by projects<br/>recent posts per city<br/>read-only collection<br/>yield measured per city"]
```

Step by step:

1. **Closed denominator.** The list starts from the IBGE municipality relation: 5,569 municipalities, plus Brasília/DF and Fernando de Noronha, 5,571 rows. No city enters or leaves the list for convenience; what changes is the state of its row.
2. **Queue by population.** Cities not yet located are tried from largest to smallest, by IBGE 2024 population, so useful coverage grows first. Capitals and the largest cities are already in.
3. **Spaced public search.** Each city is searched with `site:instagram.com locations <city>`, in small, spaced batches. When the main search engine blocks for unusual traffic, the alternative route is another public search engine, always with the same confirmation afterwards.
4. **Confirmation on the page.** A candidate only becomes `localizada` after being opened on Instagram and checked as a location of category **City**, with name, state, id and URL matching. A look-alike candidate is not enough.
5. **Named discards.** A store, mall, bus station, neighbourhood, church or any specific place carrying the city's name is discarded, even when it is the first search result.
6. **A block stops the round.** Captcha or an anti-bot page ends the batch on the spot. Captchas are never solved, searches never insist, and no identity is swapped to get around a limit. The batch retries in a later round, after the block passes.
7. **Every row carries its state and date.** `não localizada` with a date is information; an empty row with no date would be a hole.
8. **Continuous updates in batches.** The public count is always "located of 5,571", with the date of the last update, so nobody mistakes an old snapshot for the current state.

### Hard rules

- **Read-only.** No following, liking, commenting, saving, messaging, signing up, contacting or spending in anyone's name to build this list.
- **URLs are never invented.** Id, slug and URL only enter copied from the confirmed page. Without a confirmed page, the row stays `não localizada`.
- **Failure never becomes zero.** A blocked search, a discarded candidate and a city not found are different states, and none of them proves the page does not exist.
- **Category City or nothing.** A specific place named like the city never substitutes for the city's page, even when it is the only search result.
- **Every number carries denominator and date.** Counts in this repository say of how many cities, and on which day they were checked.

## Coverage by state, 2027-01-01

Counted from the published `cidades.csv`, located over the total cities of each state:

| UF | Located | Total | UF | Located | Total |
|---|---:|---:|---|---:|---:|
| AC | 5 | 22 | PB | 19 | 223 |
| AL | 32 | 102 | PE | 59 | 185 |
| AM | 21 | 62 | PI | 15 | 224 |
| AP | 3 | 16 | PR | 61 | 399 |
| BA | 106 | 417 | RJ | 50 | 92 |
| CE | 60 | 184 | RN | 17 | 167 |
| DF | 1 | 1 | RO | 12 | 52 |
| ES | 21 | 78 | RR | 2 | 15 |
| GO | 42 | 246 | RS | 66 | 497 |
| MA | 51 | 217 | SC | 47 | 295 |
| MG | 116 | 853 | SE | 13 | 75 |
| MS | 16 | 79 | SP | 188 | 645 |
| MT | 22 | 142 | TO | 7 | 139 |
| PA | 73 | 144 | **Brazil** | **1.132** | **5,571** |

Capitals and larger cities entered first, so a state with a large capital tends to have higher proportional coverage at this stage. The queue continues by population until all 5,571 close.

## Limits

- **The list is incomplete:** 1.132 of 5,571 on 2027-01-01 (20.3%), growing in continuous updates. Using it today means using the largest cities first, not a random 20.3%.
- **`não localizada` is not "does not exist".** It is "not found and confirmed by the method above yet", including a city whose search was blocked that round.
- **Post counts are a snapshot.** `posts` is the number shown on the page on the check date, in the page's own format; it changes over time and is empty where it was not read.
- **Instagram can change the page.** Renaming, merging or removing a location is the platform's decision; check the URL before depending on it in production.
- **Yield varies by city size.** In a small city, recent posts reflect local commerce well. In a capital, they mix commerce with general content and the yield per post drops. Measure before scaling collection.
- **No personal data.** The list holds only city, IBGE code and the public URL of the location page. No profile, phone number or person's data enters here.

## Corrections

Found the location page of a `não localizada` city, or a located row pointing at the wrong place? Open an issue with:

- city, state and IBGE code of the row;
- the location page URL you found;
- how you confirmed it is category **City**, and not a store, neighbourhood or specific place.

A correction enters after the same confirmation as the method: page opened, category and name checked. A suggestion without confirmation is recorded as a candidate, not as a fact.

## Related

- [municipios-e-estados-do-brasil](https://github.com/CaiqueDourado/municipios-e-estados-do-brasil): the 5,570 municipalities and 27 states with IBGE and SIAFI codes, area codes, time zones and coordinates; this dataset joins it by `codigo_ibge`.
- [scrapladder](https://github.com/CaiqueDourado/scrapladder): fetching a web page by climbing a ladder of methods, remembering which rung worked on each domain; the same "a block is a rung, not a conclusion" discipline.
- [google-keywords-dataset](https://github.com/CaiqueDourado/google-keywords-dataset): 37,961,526 Google searches with volume, CPC and competition, grouped into search patterns, Brazilian Portuguese first.
- [fipe-ficha-tecnica-veiculos](https://github.com/CaiqueDourado/fipe-ficha-tecnica-veiculos): Brazilian vehicle database, FIPE prices, specifications and which auto parts fit.

## World file under construction

`mundo.csv` is the world sibling of `cidades.csv`, and it is **not** a complete world dataset yet. Current coverage is **1 country, Nepal, with 1,000 unique Instagram location links**, imported on 2027-01-01 from [devsdenepal/navasarga](https://github.com/devsdenepal/navasarga), whose data is published under the MIT license (Copyright (c) 2025 Dev. Gautam Kumar); credit to that project and its author. The source file had 1,904 rows, of which 904 were exact duplicate links, so the import keeps each location once. These rows are places, not only cities, and they are marked in `estado` as imported from the MIT source and **not yet confirmed** in a logged-in Instagram session, unlike the Brazilian rows. Brazil stays in `cidades.csv`, with its denominator of 5,571 cities.

## License

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it, including commercially, with attribution to Caique Dourado and a link to this repository. Code and documentation: MIT, see [LICENSE](LICENSE).

## Author

**Caique Dourado**: 20 years building crawlers, data pipelines and programmatic SEO in .NET and SQL Server. More at [github.com/CaiqueDourado](https://github.com/CaiqueDourado).
