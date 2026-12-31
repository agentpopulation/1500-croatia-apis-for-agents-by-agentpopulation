<p align="center"><img src="assets/banner.svg" width="100%" alt="Croatia: 1,564 API endpoints for AI agents. agentpopulation.com."></p>

# Croatia API endpoints

**1,564 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 18 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Croatia_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 1,564.

Selection rule: rows where `country` is `HR` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Croatia_API_Endpoints_AgentPopulation_part01.csv.gz` | 1,564 |
| `data/Croatia_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Croatia_API_Services_AgentPopulation.csv` | 18 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ArcGIS Online Grada Zagreba (ArcGIS Online) | services8.arcgis.com | 800 |
| GDi Online Zagreb (ArcGIS Online) | services1.arcgis.com | 224 |
| AgrodetGIS (ArcGIS Online) | services-eu1.arcgis.com | 181 |
| Rudarsko-geološko-naftni fakultet Sveučilišta u Zagrebu (ArcGIS Online) | services-eu1.arcgis.com | 92 |
| Ugostiteljsko-turistička škola Osijek (ArcGIS Online) | services4.arcgis.com | 70 |
| Zavod za prostorno uređenje Zagrebačke županije (ArcGIS Online) | services8.arcgis.com | 59 |
| GRAĐEVINSKA TEHNIČKA ŠKOLA RIJEKA (ArcGIS Online) | services4.arcgis.com | 55 |
| Grad Delnice (ArcGIS Online) | services-eu1.arcgis.com | 22 |
| Seizmološka služba Republike Hrvatske (ArcGIS Online) | services-eu1.arcgis.com | 21 |
| dabar.srce.hr | dabar.srce.hr | 7 |

## Examples

- [Croatian Social Science Data Archive](https://data.crossda.hr/oai?verb=ListSets) · data.crossda.hr · 2026-12-26
- [Učenici industrijskih i obrtničkih srednjih škola koji su završili školu](https://services8.arcgis.com/Usi0jGQwMmBUpFjr/arcgis/rest/services/SP_Ucenici_industrijske_i_obrtnicke_srednje_skole/FeatureServer/9/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS Online Grada Zagreba (ArcGIS Online) · 2026-12-19
- [VODNA TIJELA - JEZERA, RIBNJACI](https://services8.arcgis.com/Deh1oSKCNadOoG4A/arcgis/rest/services/Vodna_tijela_eko_kem/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Zavod za prostorno uređenje Zagrebačke županije (ArcGIS Online) · 2026-12-19
- [u zg s a](https://services-eu1.arcgis.com/F7ETZiFBB2drrVJZ/arcgis/rest/services/u_zg_s_a/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Rudarsko-geološko-naftni fakultet Sveučilišta u Zagrebu (ArcGIS Online) · 2026-12-19
- [PJR Voda Tocke](https://services8.arcgis.com/Usi0jGQwMmBUpFjr/arcgis/rest/services/3c_voda_JR_PJR_swipe/FeatureServer/20/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS Online Grada Zagreba (ArcGIS Online) · 2026-12-19

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 1,546, xml 18.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
