# Nepal Geo Service — public demo instance

A publicly reachable [Open Geo Service](https://github.com/dhis2/open-geo-service)
instance configured to the Nepal extent, kept online as a stable demo endpoint:

**<https://geoservice.dhis2.org/nepal/>**

Tracked in [CLIM-848](https://dhis2.atlassian.net/browse/CLIM-848).

## What it's for

- **Try Open Geo Service without deploying it.** Browse the STAC catalogue, the map
  viewer and the data endpoints against real data — no local install, no ingest.
- **Test client integrations against a real endpoint.** The
  [GeoLibre plugin](https://github.com/dhis2/geolibre-geoservice-plugin),
  [STAC Browser](https://github.com/radiantearth/stac-browser) and any openEO client just
  need a URL.
- **A stable reference** for docs, screenshots, onboarding and reproducing bug reports.

Nepal's terrain and monsoon climate make it a good showcase for temperature and
precipitation, and the country extent keeps the ingested stores small.

## Connecting

| Client | URL |
| --- | --- |
| Browser, API overview | <https://geoservice.dhis2.org/nepal/> |
| Web app and map viewer | <https://geoservice.dhis2.org/nepal/app/>, <https://geoservice.dhis2.org/nepal/app/map> |
| API docs | <https://geoservice.dhis2.org/nepal/docs> |
| STAC catalogue (STAC Browser, QGIS, pystac) | <https://geoservice.dhis2.org/nepal/stac/catalog.json> |
| openEO (Python client, Web Editor) | `https://geoservice.dhis2.org/nepal` |
| GeoLibre plugin | `https://geoservice.dhis2.org/nepal` as the service URL |
| Datasets and feature collections | `/datasets`, `/collections`, `/features` |
| Icechunk repositories (xarray, GDAL 3.14) | the `icechunk` asset of each raster's STAC collection |

```python
import openeo
connection = openeo.connect("https://geoservice.dhis2.org/nepal")
```

## What it serves

| Dataset | Coverage |
| --- | --- |
| `chirps3_precipitation_monthly` | 1990-01 onwards |
| `era5land_temperature_monthly` | 1990-01 onwards |
| `chirps3_precipitation_monthly_normal_1991_2020`, `era5land_temperature_monthly_normal_1991_2020` | 1991–2020 monthly normals |
| `chirps3_precipitation_monthly_anomaly_1991_2020`, `chirps3_precipitation_monthly_relative_anomaly_1991_2020`, `era5land_temperature_monthly_anomaly_1991_2020` | 1990-01 onwards, against the normals |
| `worldpop_population_global2_100m` | 2015–2030 |
| `nepal_country`, `nepal_provinces`, `nepal_districts` | Overture Maps boundaries, see below |

The monthly datasets are kept current by scheduled sync (see [Ingesting data](#ingesting-data)),
and their anomalies by the recipes in `plugins/rasters/climate_normals.yaml`: when a source
gains a month, the worker recomputes its anomalies over the full coverage.
`GET /data-sources` lists everything this instance could ingest, with parameters.

## Almost entirely stock Open Geo Service

Everything here is built in **except one dataset plugin, one boundary template and the
templates of the normals and anomalies**, so what you see is close to what a stock install
does, with very little instance-specific code to keep working as the core service moves.

The exception is `plugins/rasters/clms_gpp.py` — CLMS Gross Primary Production. It
demonstrates two things no built-in does: a **dekadal** cadence, where the third dekad of a
month is 8 to 11 days long and the STAC step is therefore null rather than a duration, and a
**credentialed S3 source** read with GDAL range requests. Both are patterns instance authors
ask about, and a demo showing only the easy cases does not answer them.

`plugins/vectors/overture_nepal.yaml` adds Nepal's first three administrative levels from
[Overture Maps](https://docs.overturemaps.org/guides/divisions/) divisions, one feature
collection each: `nepal_country` (1 feature), `nepal_provinces` (7) and `nepal_districts`
(77). It configures the built-in `overture` provider and needs no credentials. The data is
ODbL-1.0: © OpenStreetMap contributors, © Overture Maps Foundation.

`plugins/rasters/climate_normals.yaml` describes the 1991–2020 monthly normals and anomalies
of CHIRPS3 precipitation and ERA5-Land temperature. Open Geo Service makes them with its
`climate_normal` and `climate_anomaly` workflows, from a recipe in each template: a normal's
recipe fixes the 1991–2020 reference period, and each anomaly's recipe recomputes it after its
source syncs. With a recipe, each can be created from its data source page or with
`POST /ingestions`, once the datasets it is computed from are there.

The built-in data sources cover ERA5-Land (temperature and precipitation, daily, monthly and
daily-from-hourly), ERA5-HEAT UTCI, CHIRPS3 (daily and monthly), WorldPop and Copernicus DEM.

## A reader

`geoservice.yaml` sets `role: reader`: the public container serves the data folder that the
private worker writes. Visitors can browse and compute; nobody can change anything.

| | |
| --- | --- |
| **Open** | `/collections`, `/stac`, `/datasets`, `/processes`, `/extent`, the web app at `/app/`, and `POST /result` |
| **Refused (503)** | ingestion and sync, schedules, storing process graphs, and batch jobs |

`POST /result` stays open because it is how anyone actually *uses* the instance — it is a
POST only because the process graph travels in the request body, and it cannot publish a
dataset.

`GET /info` reports `role: reader`, and the openEO capabilities document at `GET /?f=json`
omits the endpoints that would refuse, so clients discover the reduced surface rather than
finding it by failing. The web app leaves out its forms.

> **Check this after every deploy:**
>
> ```bash
> make verify BASE=https://geoservice.dhis2.org/nepal
> ```

## Running it

Docker is the only supported way to run this instance. The image is built on
`ghcr.io/dhis2/open-geo-service`, so the service and its dependencies come from
upstream's published build; this repository adds the config, the plugins and their
dependencies.

```bash
make docker-run           # http://127.0.0.1:8003, foreground
make verify               # confirm it is up and a reader
```

No `.env` is needed to serve. `PORT` selects the published host port, and
`GEOSERVICE_BASE_URL` sets the public URL behind a reverse proxy.

`geoservice.yaml`, `plugins/` and `./data` are bind-mounted from the host, so the
first two can be edited without a rebuild. Anything `geoservice.yaml` points at must
also be mounted, or the container will not find it.

`make test` runs the plugin contract checks inside the same image.

To update a deployment to the current upstream build:

```bash
git pull
docker compose build --pull
docker compose up -d
make verify BASE=https://geoservice.dhis2.org/nepal
```

## Ingesting data

The public container is a reader, so ingestion is an operator task, not something a visitor
can trigger: there is no exemption, token or trusted header that could be misconfigured into a
bypass.

Ingest **through a container on the deploy host**, writing to the same data directory the
public container serves. The artifact registry records absolute paths, so a store ingested
anywhere else is recorded at a path the container cannot resolve and is dropped at startup as
a stale artifact. A published store appears on the public instance without a restart.

ERA5-Land needs Copernicus Climate Data Store credentials; CHIRPS3, WorldPop and the Overture
boundaries are public. CLMS GPP needs Copernicus Data Space Ecosystem S3 keys
([register](https://dataspace.copernicus.eu/), then
[generate keys](https://eodata-s3keysmanager.dataspace.copernicus.eu/)):

```bash
ECMWF_DATASTORES_URL=https://cds.climate.copernicus.eu/api
ECMWF_DATASTORES_KEY=<KEY>
CDSE_S3_ACCESS_KEY=<ACCESS-KEY>
CDSE_S3_SECRET_KEY=<SECRET-KEY>
```

**Keep these out of `.env` on the deploy host.** Compose reads `.env` automatically and
`compose.yml` passes the credentials into the public container. Put them in a separate,
owner-only file (for example `worker.env`) that only the ingesting container reads.

### Private writable worker

The hosted demo runs a second Compose project next to the public one: the same image and
data directory, as the instance's one writer, with the scheduler enabled, the credentials from
`worker.env`, and a port bound to `127.0.0.1` only. It is not routed by the reverse proxy,
so it is reachable only through an SSH tunnel:

```bash
ssh -N -L 8013:127.0.0.1:8013 <deploy-host>
# then http://localhost:8013/app/, or the API at http://localhost:8013
```

Its config is `geoservice.yaml` without `role: reader` (the writer is the default role) and
with the scheduler on:

```yaml
scheduler:
  enabled: true
```

The worker is the only process that runs sync schedules; Open Geo Service allows exactly
one scheduling process per data directory. Create the schedules from each dataset's page in the
web app at `/app/`, or with `POST /schedules/sync`. After rebuilding the public image, run
`docker compose up -d` in the worker's project too, and before the public one, so both run the
same build and the writer has upgraded the state database the reader reads.

### Throwaway container

For a one-off ingest without a long-running writable process. One process writes to the data
folder, so stop the worker first; a second writer is refused.

```bash
set -a; . ./worker.env; set +a
docker compose run --rm --no-deps \
  -e CDSE_S3_ACCESS_KEY -e CDSE_S3_SECRET_KEY \
  -e ECMWF_DATASTORES_URL -e ECMWF_DATASTORES_KEY \
  api python -c "
from open_geo_service.ingestions.processes import execute_ingestion
execute_ingestion(dataset_id='era5land_temperature_monthly', start='1990-01', end='2026-09')
"
```

**Ingest a whole range in one call, or tick "Overwrite if already ingested".** Extending an
existing dataset with a second, adjacent ingestion writes the new periods and then fails the
coverage check, leaving the registry pointing at the old range -- the data is in the store
but the catalogue does not advertise it, and nothing after the failure says so. Scheduled
sync is the supported way to extend a dataset.

A supported CLI for ingestion is [CLIM-862](https://dhis2.atlassian.net/browse/CLIM-862).

## Deployment notes

Operating rules for AI coding assistants maintaining the deployment are in
[AGENTS.md](AGENTS.md).

- **Hosting.** The demo runs on an NREC VM behind a Traefik reverse proxy, which terminates
  HTTPS. A host-specific `compose.override.yml` routes the public container through Traefik
  without publishing a port, sets `GEOSERVICE_BASE_URL`, and mounts the data
  directory from a separate data volume. Provisioning is
  [CLIM-857](https://dhis2.atlassian.net/browse/CLIM-857).
- **Pin the image.** The Dockerfile tracks `ghcr.io/dhis2/open-geo-service:main`, and
  that tag moves — upstream rebuilds it on every merge, so a rebuild can change the service
  under you. For anything long-lived, use a release tag (`:0.2.0`, or `:0.2` for its patch
  releases) or pin a digest.
- **Set `GEOSERVICE_BASE_URL`** to the public HTTPS URL, or STAC and openEO links will
  point at the internal host.
- **CORS** is already permissive on the data and STAC routes, which is what browser clients
  (GeoLibre, STAC Browser, the openEO editor) need cross-origin.
- **A reader protects integrity, not availability.** `POST /result` is still an unbounded
  compute endpoint. A public deployment should sit behind a reverse proxy that allowlists
  the open routes — an allowlist, not a denylist, so routes added in a later release aren't
  permitted by default — and applies request timeouts, body-size limits and per-IP rate
  limiting. Tracked as [CLIM-864](https://dhis2.atlassian.net/browse/CLIM-864).
- Restricting execution to specific workflows is [CLIM-863](https://dhis2.atlassian.net/browse/CLIM-863).
