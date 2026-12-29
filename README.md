# Mosquito Alert reports for E4Warning's vector risk portals: data

The [Mosquito Alert](https://www.mosquitoalert.com) reports shown on the country pages of
[E4Warning's vector risk portals](https://e4warning.github.io/vector-risk/):
[Brazil](https://e4warning.github.io/vector-risk/brazil/), [Greece](https://e4warning.github.io/vector-risk/greece/)
and [Jamaica](https://e4warning.github.io/vector-risk/jamaica/). Each country has its own folder, updated every
morning.

## The files

Everything is plain CSV or JSON. In the paths below, `<country>` is `brazil`, `greece` or `jamaica`.

| File | What it holds |
|---|---|
| `data/<country>/reports_ma.csv` | Every report described below, one row per report: the day it was made, in the country's time (`date`; for Brazil, Brasília time); its position, in degrees rounded to four decimals, about 10 m (`lon`, `lat`); its type (`type`: `adult` for an adult mosquito, `bite`, or `site` for a breeding site); and for an adult mosquito, its identification once there is one (`species`: `aegypti`, `albopictus`, `japonicus`, `koreicus`, `culex`, or `other` for anything else; in Greece also `albopictus_cretinus`, for a mosquito that could be placed only in the *Aedes albopictus*/*cretinus* group), who made it (`source`: `expert` for Mosquito Alert's experts, `ai` for its AI with high confidence) and whether the experts have checked the report (`validated`: `true` or `false`). |
| `data/<country>/reports_ma.json` | The same reports at a glance: the rule they follow, the counts by type, by species and by year, the first and the last day, and when they were read from Mosquito Alert's database (`pulled`, UTC). |
| `data/<country>/geo/area.geojson` | The country's outline, inside which the reports are counted. |

The reports are those that Mosquito Alert's [participation page](https://labs.mosquitoalert.com/participation/)
counts: the latest version of each report, adult mosquitoes, bites and breeding sites, checked or not, made since the
app's launch, except those their participants deleted. Nothing in the files identifies a report or the person who
made it, and no photos are included.

## Licence

The files are under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
licence (`LICENSE`). Data: [Mosquito Alert](https://www.mosquitoalert.com). The countries' outlines are from
[Natural Earth](https://www.naturalearthdata.com) (public domain).

## Funding

E4Warning has received funding from the European Union's Horizon Europe programme (grant agreement 101086640). The
content of this repository represents the views of the authors only and is their sole responsibility. The European
Commission does not accept any responsibility for the use that may be made of the information it contains.
