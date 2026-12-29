<p align="center"><img src="assets/banner.svg" width="100%" alt="Mexico: 5,388 API endpoints for AI agents. agentpopulation.com."></p>

# Mexico API endpoints

**5,388 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 75 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Mexico_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 5,388.

Selection rule: rows where `country` is `MX` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Mexico_API_Endpoints_AgentPopulation_part01.csv.gz` | 5,388 |
| `data/Mexico_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Mexico_API_Services_AgentPopulation.csv` | 75 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Universidad Iberoamericana (ArcGIS Online) | services3.arcgis.com | 875 |
| Secretaria de Planeación, Participación y Desarrollo (ArcGIS Online) | services7.arcgis.com | 546 |
| Universidad Nacional Autónoma de México (ArcGIS Online) | services6.arcgis.com | 303 |
| Licenciatura en Geoinformática (ArcGIS Online) | services5.arcgis.com | 290 |
| CONABIO (ArcGIS Online) | services3.arcgis.com | 290 |
| Centro de Investigaciones en Geografia Ambiental UNAM (ArcGIS Online) | services8.arcgis.com | 264 |
| CORPORACIÓN AMBIENTAL DE MÉXICO S.A. DE C.V. (ArcGIS Online) | services8.arcgis.com | 253 |
| El Colegio de Michoacán, A. C. (ArcGIS Online) | services6.arcgis.com | 218 |
| C4 del Estado de Veracruz (ArcGIS Online) | services8.arcgis.com | 187 |
| geonode.sgg.geoint.mx | geonode.sgg.geoint.mx | 184 |

## Examples

- [Repositorio de Acceso Abierto BUAP](https://repositorioinstitucional.buap.mx/oai/request?verb=Identify) · repositorioinstitucional.buap.mx · 2026-12-26
- [e1302 usv250s5l](https://services6.arcgis.com/22AKsu7wi8diaxFG/arcgis/rest/services/Uso_de_Suelo/FeatureServer/6/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Universidad Nacional Autónoma de México (ArcGIS Online) · 2026-12-17
- [BUFFER](https://services3.arcgis.com/5K8VFpF84Ohx1t8C/arcgis/rest/services/Mapa_Analisis_de_sitio_SIG_III_WFL1/FeatureServer/6/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Universidad Iberoamericana (ArcGIS Online) · 2026-12-19
- [Zonificación Primaria](https://services7.arcgis.com/DRM2ftezSpbrLDLB/arcgis/rest/services/Mapa_Visor_Urbano_de_Calvillo_WFL1/FeatureServer/31/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Secretaria de Planeación, Participación y Desarrollo (ArcGIS Online) · 2026-12-20
- [PuntosCriticosdeInundacionLosCulhuacanes](https://services3.arcgis.com/i5O4qWLVp46omHAF/arcgis/rest/services/Mapa_Inundaci%C3%B3n2_WFL1/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · SIGSA (ArcGIS Online) · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 5,061, geojson 184, xml 142, gbfs 1.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
