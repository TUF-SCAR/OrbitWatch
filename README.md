<img src="frontend/public/orbitwatch-mark.svg" alt="" width="52" height="52">

# OrbitWatch

OrbitWatch is a scientific exploration platform for satellite tracking, Earth weather, historical atmospheric reanalysis, and Solar System exploration. It was developed as a Computer Engineering diploma major project by K Rakendu Vadan.

[Open the live application](https://orbitwatch-71g.pages.dev/)

## Features

- **Live Mode** tracks a catalog of 143 satellite identities. Inspect propagated positions, trajectories, and telemetry, or follow an object on the globe. Live Earth combines interactive maps, NOAA GFS weather fields, observed infrared clouds, location weather, Wind Flow, and Natural Events reports. Travel through the Solar System to explore planets, moons, minor bodies, asteroid populations, and the Oort Cloud.
- **Time Explorer** uses the selected date and time for astronomical calculations and SGP4 propagation of eligible archived orbital elements from a separate catalog of 15 satellite identities. Explore published ERA5 weather, Wind Flow, and location readings over reference Earth maps. Weather can use a different source timestamp from the scene.
- **Accounts and My Skywatch.** Register and sign in to save observation locations, manage satellite and celestial watchlists, and get visibility predictions. Set Natural Event notification preferences, review the Notification Centre, and opt in to browser Web Push on supported devices. The interface supports desktop and mobile and includes a robot companion.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Browser | React, JavaScript, Vite, CesiumJS and WebGL. Three.js and model-viewer support selected model previews. Leaflet handles observation-location selection. |
| API and science | Python, FastAPI and Uvicorn. SQLAlchemy and psycopg handle database access, Pydantic validates payloads, Skyfield and SGP4 support propagation and observation calculations, and NumPy and ecCodes process weather data. |
| Persistence | Supabase PostgreSQL stores accounts, orbital archives, and weather metadata. Private Supabase Storage holds validated ERA5 snapshot objects. Backend caches and request gates share provider work across users. |
| Hosting | Cloudflare Pages serves the frontend. AWS EC2 runs the Ubuntu backend behind Caddy HTTPS. systemd manages the API, notification worker, and independent ERA5 campaign. GitHub Actions deploys backend releases through AWS Systems Manager. |

## Architecture

```mermaid
flowchart LR
    subgraph Pages["Cloudflare Pages"]
        Frontend["Vite frontend build"]
    end
    Browser["React / CesiumJS browser"]
    Frontend --> Browser
    Browser -->|"Direct tiles and imagery"| Maps["Permitted map and reference imagery providers"]
    Browser -->|"HTTPS API"| Proxy

    subgraph EC2["AWS EC2 / Ubuntu"]
        Proxy["Caddy"]
        API["FastAPI"]
        Science["Scientific processing and shared caches"]
        Notify["Notification worker"]
        Era["Independent ERA5 worker"]
        Proxy --> API
        API --> Science
        Notify --> Science
    end

    subgraph Supabase["Supabase"]
        DB[("PostgreSQL")]
        Objects[("Private ERA5 object storage")]
    end

    Science --> Providers["Orbital, Live weather, and event providers"]
    Science --> DB
    Science --> Objects
    Notify --> DB
    Notify --> Push["Browser push services"]
    Era --> CDS["Copernicus CDS / ECMWF ERA5"]
    Era --> DB
    Era --> Objects
```

## Data sources

| Purpose | Source and role |
| --- | --- |
| Orbital elements | [Space-Track](https://www.space-track.org/) supplies current and archived elements. [CelesTrak](https://celestrak.org/) is the current-feed fallback. |
| Live weather | [NOAA NOMADS](https://nomads.ncep.noaa.gov/) supplies GFS global modeled fields. [Open-Meteo](https://open-meteo.com/) supplies location weather and observation forecasts. |
| Observed infrared clouds | [EUMETSAT EUMETView](https://view.eumetsat.int/productviewer/productDetails/mumi%3Aworldcloudmap_ir108) supplies the multimission composite through a shared backend cache. EUMETSAT / NOAA / JMA receive credit. The licensed layer uses [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) and the display applies a brightness-to-opacity transformation to emphasize cold clouds. |
| Historical atmosphere | [Copernicus Climate Data Store](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels) distributes ECMWF ERA5 single-level reanalysis. Time Explorer serves validated snapshots already published to the archive. |
| Natural Events | [NASA EONET](https://eonet.gsfc.nasa.gov/), [GDACS](https://www.gdacs.org/) and [USGS](https://earthquake.usgs.gov/earthquakes/feed/) supply reports. [NOAA IBTrACS](https://www.ncei.noaa.gov/products/international-best-track-archive) supplies archived cyclone tracks, with official forecast products from [NHC and CPHC](https://www.nhc.noaa.gov/gis/) where available. |
| Astronomy | [NASA Solar System](https://science.nasa.gov/solar-system/) and [ESO](https://www.eso.org/public/) provide educational references. [JPL Solar System Dynamics](https://ssd.jpl.nasa.gov/), [Horizons](https://ssd.jpl.nasa.gov/horizons/) and the [Small-Body Database](https://ssd.jpl.nasa.gov/tools/sbdb_lookup.html) supply orbital references or elements. Observation predictions use the local JPL DE421 ephemeris. |
| Maps and imagery | [Esri World Imagery](https://www.arcgis.com/home/item.html?id=10df2279f9684e4a9f6a7f08febac2a9) is the default. [Cesium ion](https://cesium.com/ion/) provides configured access to [Google Photorealistic 3D Tiles](https://developers.google.com/maps/documentation/tile/3d-tiles) in Live Mode and Bing Maps. Other choices include [OpenStreetMap](https://www.openstreetmap.org/copyright), optional [CARTO](https://carto.com/basemaps/) styles, and fixed NASA Blue Marble from [NASA EOSDIS GIBS](https://www.earthdata.nasa.gov/data/projects/gibs). The bundled NASA/JPL/USGS Earth texture provides an offline reference fallback. |

## Getting started

Use Git, CPython 3.12, Node.js 24 with npm, and a local PostgreSQL instance with the `psql` client. The commands below use a POSIX shell. On Windows, use the appropriate virtual environment activation script under `.venv/Scripts/`.

```sh
git clone https://github.com/TUF-SCAR/OrbitWatch.git
cd OrbitWatch
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -r backend/requirements.lock
npm ci --prefix frontend
```

**1. Configure a disposable development target.** Create a database named `orbitwatch_dev` and a login named `orbitwatch_dev` that owns it on your local PostgreSQL instance. Review the tracked example files and create an ignored `backend/.env` with development values.

```dotenv
DATABASE_URL=postgresql+psycopg://orbitwatch_dev:REPLACE_WITH_LOCAL_PASSWORD@127.0.0.1:5432/orbitwatch_dev
JWT_SECRET_KEY=REPLACE_WITH_A_LONG_RANDOM_DEVELOPMENT_SECRET
CORS_ALLOWED_ORIGINS=http://127.0.0.1:5173,http://localhost:5173
ORBITWATCH_INGESTION_ENABLED=false
ORBITWATCH_WEATHER_PROVIDER_REQUESTS=false
ORBITWATCH_EVENT_PROVIDER_REQUESTS=false
ORBITWATCH_SMALL_BODY_PROVIDER_REQUESTS=false
ORBITWATCH_INFRARED_ENABLED=false
ORBITWATCH_INFRARED_LICENSE_CONFIRMED=false
```

See the [backend example](backend/.env.example) and [frontend example](frontend/.env.example). Process variables take precedence over `backend/.env`, so verify the effective database target before initialization. For local Vite, set `VITE_API_BASE_URL=http://127.0.0.1:8000` in an ignored `frontend/.env.local` or use the identical built-in default. Cesium ion and CARTO browser keys are optional. Keep database, signing, provider, and private Storage credentials server-side.

**2. Initialize only the disposable database.** Migration 010 expects the Supabase role names `anon` and `authenticated`. If your dedicated local PostgreSQL instance lacks them, create both as `NOLOGIN` roles using its administrator. Apply the base schema, then the checked-in SQL migrations in numerical order as the local database owner. `psql` prompts for the local database password.

```sh
(cd backend && python init_schema.py --create-schema) || exit 1
for migration in backend/migrations/*.sql; do
  psql -X -v ON_ERROR_STOP=1 -h 127.0.0.1 -p 5432 -U orbitwatch_dev \
    -d orbitwatch_dev -f "$migration" || exit 1
done
```

API startup performs readiness checks. Schema changes require a separate, reviewed operation. The commands above are for a fresh local database. Production migrations and workers follow the [deployment guide](docs/DEPLOYMENT.md).

**3. Start the API and frontend in separate terminals.** Activate the virtual environment in the backend terminal and run these commands from the repository root.

```sh
# Backend terminal
cd backend
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

```sh
# Frontend terminal
npm run dev --prefix frontend -- --host 127.0.0.1 --port 5173 --strictPort
```

Open [127.0.0.1:5173](http://127.0.0.1:5173/) and register a local test account. A fresh isolated database starts without archived or live provider data. Use the fixture workflows in [Local verification](docs/TESTING.md) for scientific data and failure cases. Reading a populated historical weather archive also requires its matching private Supabase Storage credentials and objects.

## Scientific accuracy and limitations

- Satellite positions and telemetry are estimates calculated from published orbital elements. Time Explorer chooses the newest valid archived epoch at or before the scene timestamp, with a maximum age of 24 hours. Missing history stays unavailable and never uses current elements. A valid epoch alone cannot account for maneuvers or guarantee positional accuracy.
- ERA5 is reanalysis. Time Explorer uses an exact published match when available, otherwise the closest valid published snapshot, preferring the earlier one on ties. It displays the weather source time independently of the astronomical scene time. The seasonal archive is sparse. Esri and fixed NASA reference maps do not reconstruct historical surface imagery. Earlier dated GIBS experiments are recorded in the [imagery notes](docs/EARTH_IMAGERY.md).
- GFS fields are modeled and their source grid limits detail. Infrared emphasis can miss warm low clouds and can include cold surfaces. Natural Events are informational source reports. Use official authorities for emergency warnings.
- Some celestial positions, surface models, and procedural populations are educational approximations. Observation predictions depend on geometry, source data, location, and weather availability.
- Web Push depends on a secure context, browser and operating-system support, permission, and a configured delivery service. Provider acceptance alone does not confirm that a notification appeared on the device.

## Technical documentation

| Area | References |
| --- | --- |
| Release and operations | [V6 release audit](docs/final-release-audit.md), [deployment and recovery](docs/DEPLOYMENT.md), [local verification](docs/TESTING.md), [maintenance instructions](AGENTS.md) |
| Scientific verification | [Scientific accuracy audit](docs/scientific-accuracy-audit.md), [satellite rendering](docs/SATELLITE_ORBITS.md), [Orbit Trace](docs/ORBIT_TRACE.md), [orbital frames investigation](docs/ORBIT_INVESTIGATION.md), [celestial environment](docs/CELESTIAL_ENVIRONMENT.md) |
| Historical data | [Historical satellites](docs/HISTORICAL_SATELLITES.md), [Time Explorer archive development and ERA5 operations](docs/time-explorer-historical-completion.md) |
| Providers and attribution | [API usage and budgets](docs/API_USAGE.md), [Earth imagery](docs/EARTH_IMAGERY.md), [Live weather](docs/WEATHER.md), [observed clouds](docs/OBSERVED_CLOUDS.md), [Natural Events](docs/NATURAL_EVENTS.md), [asset provenance](docs/ASSETS.md) |
| Development history | [Development journal](docs/FINAL_DAY_DEVLOG.md), [completion assessment](docs/COMPLETION_ASSESSMENT.md), [submission gaps](docs/SUBMISSION_GAPS.md), [earlier implementation checkpoint](docs/IMPLEMENTATION_PROGRESS.md) |

Dated reports describe their recorded revisions. Use the current source and workflow files for implementation details and the release audit for recorded production verification.

## Project status

OrbitWatch V6 completed major development, college submission, and presentation. The project is in maintenance, focused on stability, availability, security, scientific accuracy, provider reliability, and compatibility. The final application release was [`e0ed2e1`](https://github.com/TUF-SCAR/OrbitWatch/commit/e0ed2e1f1ff2c5df945fabc82d60e63c5a659c2b), with final verification recorded in [`843cf55`](https://github.com/TUF-SCAR/OrbitWatch/commit/843cf5580a46244d8f5da8c5b4b784ffc9c2404c).

## Credits and license

**K Rakendu Vadan** created OrbitWatch. Copyright TUF-SCAR. The OrbitWatch source code uses the [MIT License](LICENSE). Third-party imagery, maps, scientific products, and models carry their own terms and credits. See [asset provenance](docs/ASSETS.md), the bundled [Draco license](frontend/public/decoders/draco/LICENSE.txt), and [Draco notice](frontend/public/decoders/draco/NOTICE.txt).
