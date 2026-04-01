# GeoNet Pro — Claude Code Project Bible

> This file is read automatically by Claude Code at every session start.
> It contains the full context, architecture, decisions, and implementation
> priorities for the GeoNet Pro Kenya geodetic platform.

---

## What GeoNet Pro Is

GeoNet Pro is a Kenya geodetic network platform — the country's answer to what
NOAA/NGS is to the United States, OS Net is to Great Britain, and LINZ is to
New Zealand. It is being built by **Ecospace** as a significant improvement on
`geodeticengine.com`.

**Core mission:** Make Kenya's geodetic control network digitally accessible to
every licensed surveyor, county government, and developer — including precise
GNSS positioning (OPUS-KE), live RTK corrections via RTK2GO, CORS datum
alignment, and coordinate transformation across all Kenya datum systems.

---

## The Complete Planning Context

Five major documents have been produced for this project. They live in `docs/`:

| File | Contents |
|------|----------|
| `docs/01-implementation-plan.md` | Feature roadmap, UX improvements, tech stack, 6-month plan |
| `docs/02-requirements.md` | 12 requirement domains: human capital, budget (~$84k), legal, data, GNSS, ops |
| `docs/03-strategic-addendum.md` | Ardhisasa reality, community strategy, RIM georeferencing, political landscape, 5-yr sustainability |
| `docs/04-rtklib-teqc.md` | Deep technical analysis of RTKLIB + TEQC, Python integration code, pipeline |
| `docs/05-rtk2go.md` | RTK2GO integration: sourcetable query, CORS publishing, live RTK, datum alignment |

**Read these files when starting any implementation task.**

---

## Technology Stack

```
Frontend:       Next.js 14 (App Router) + TypeScript
Map Engine:     MapLibre GL JS v4+
Backend API:    FastAPI (Python 3.11+)
Geodetic:       PyProj 3.6+ / GDAL 3.8+ / RTKLIB 2.4.3 / TEQC 2019-02-25
Database:       PostgreSQL 16 + PostGIS 3.4 (via Supabase)
Auth + Storage: Supabase (JWT + file storage)
Search:         Meilisearch v1.6+
Job Queue:      Celery + Redis
Hosting:        Vercel (frontend) + Railway (backend + workers)
Email:          Resend (transactional)
GNSS Network:   RTK2GO (free community NTRIP caster, rtk2go.com:2101)
```

---

## GNSS Processing Stack — The Three Tools

### TEQC (Pre-processor — runs FIRST on every upload)
- **Binary:** `/usr/local/bin/teqc`
- **Purpose:** Validate RINEX files, convert 30+ binary formats, fix headers,
  quality check (o/slps ratio, MP1/MP2), decimate to 30s
- **Class:** `services/gnss_preprocessor.py` → `TeqcPreprocessor`
- **Key commands:**
  ```bash
  teqc +meta file.obs               # extract metadata
  teqc +qc file.obs                 # quality check lite
  teqc +qc -nav file.nav file.obs   # quality check full (with nav = MP1/MP2)
  teqc -O.dec 30 file.obs > out.obs # decimate to 30s
  teqc -O.at "JAVAD TRIUMPH-1" file.obs > fixed.obs  # fix antenna type
  ```
- **Quality gate thresholds:** o/slps > 200 (pass), completeness > 75%, MP1 < 1.0m

### RTKLIB (Processor — runs SECOND, after TEQC)
- **Binary:** `/usr/local/bin/rnx2rtkp`
- **Config:** `config/rtklib/static_kenya.conf`
- **Purpose:** Compute precise WGS84 position from rover RINEX + reference RINEX
- **Class:** `services/rtklib_processor.py` → `RTKLibProcessor`
- **Key command:**
  ```bash
  rnx2rtkp -k static_kenya.conf -ti 30 -o solution.pos rover.obs base.obs nav.rnx sp3.sp3 ionex.ionex
  ```
- **Positioning modes used:**
  - `Static` — for OPUS-KE (primary mode, sessions 15min–24h)
  - `PPP-Static` — for remote Kenya, no nearby CORS (Phase 4)
  - `Kinematic` — for survey trajectory processing (Phase 4)
- **Output .pos file columns:** `GPST lat(deg) lon(deg) h(m) Q ns sdn sde sdu ...`
  - Q=1 Fixed (cm accuracy), Q=2 Float (dm accuracy), Q=5 Single (m accuracy)

### RTK2GO (Network — free community NTRIP caster)
- **Host:** `rtk2go.com:2101` (port 2101 only — RTKLIB does not support port 2102)
- **Class:** `services/rtk2go_client.py` → `RTK2GOClient`
- **NTRIP Client login:** username = valid email, password = `none`
- **Three uses in GeoNet Pro:**
  1. **Reference source for OPUS-KE:** Query sourcetable → find Kenya mountpoints
     → download RINEX from nearest station → use as RTKLIB baseline
  2. **Live RTK map:** Show Kenya mountpoints on CORS Registry map with live status
  3. **Publishing Kenya CORS:** Operators use RTKLIB `str2str` to push to RTK2GO
     ```bash
     str2str -in serial://ttyACM0:115200#rtcm3 -out ntrip://PWD@rtk2go.com:2101/MOUNTPT
     ```
- **Sourcetable query:** HTTP GET to `rtk2go.com:2101` returns STR; rows
  - Columns: `STR;name;id;format;format-details;carrier;nav-system;network;country;lat;lon;...`
- **Kenya bounding box:** lat -4.7 to 4.5, lon 33.9 to 41.9

---

## Coordinate Systems — Kenya Specific

```python
# All transformations are server-side (PyProj). Client-side Proj4js is preview only.

COORDINATE_SYSTEMS = {
    "wgs84":      "EPSG:4326",          # WGS84 lat/lon — RTKLIB output
    "utm_36s":    "EPSG:32736",          # UTM Zone 36S (south of equator, most of Kenya)
    "utm_37n":    "EPSG:32637",          # UTM Zone 37N (north of equator, Turkana/Mandera)
    "arc_1960":   "EPSG:4210",           # Arc 1960 — legacy cadastral datum
    "kenref":     "EPSG:XXXX",           # KENREF — modern Kenya national frame (confirm with SoK)
    "cassini":    "custom",              # Cassini Soldner — requires custom false origins per sheet
}

# Cassini Soldner: each Kenya cadastral map sheet has its own false origin.
# Sheet list and false origins are stored in: data/kenya_cassini_sheets.json
# CRITICAL: Use the correct false origin for the cadastral sheet being processed.
# Wrong false origin = wrong coordinates = legal liability.
```

---

## Database Schema — Key Tables

```sql
-- PostGIS schema (Supabase)

-- Control points (SoK network: trig points, traverse points, KENREF pillars)
CREATE TABLE control_points (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    pillar_id TEXT UNIQUE NOT NULL,        -- SoK reference ID e.g. "MB47"
    pillar_type TEXT,                       -- trig | traverse | kenref | benchmark
    order_class INTEGER,                    -- 1=primary, 2=secondary, 3=tertiary
    lat_wgs84 DOUBLE PRECISION,
    lon_wgs84 DOUBLE PRECISION,
    h_ellipsoid DOUBLE PRECISION,
    h_orthometric DOUBLE PRECISION,
    utm_zone TEXT, utm_e DOUBLE PRECISION, utm_n DOUBLE PRECISION,
    cassini_sheet TEXT, cassini_e DOUBLE PRECISION, cassini_n DOUBLE PRECISION,
    condition TEXT DEFAULT 'unknown',       -- intact | damaged | destroyed | unknown
    geom GEOMETRY(POINT, 4326),
    last_verified TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- CORS stations (from RTK2GO + registered operators)
CREATE TABLE cors_stations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    mountpoint TEXT UNIQUE,                 -- RTK2GO mountpoint name
    operator TEXT,
    lat DOUBLE PRECISION, lon DOUBLE PRECISION,
    ntrip_host TEXT DEFAULT 'rtk2go.com',
    ntrip_port INTEGER DEFAULT 2101,
    rtcm_format TEXT,                       -- "RTCM 3.2" etc
    carrier INTEGER,                        -- 0=code, 1=L1, 2=L1+L2
    datum_offset_h DOUBLE PRECISION,        -- horizontal offset from KENREF (m)
    datum_offset_v DOUBLE PRECISION,        -- vertical offset from KENREF (m)
    datum_verified BOOLEAN DEFAULT FALSE,
    is_online BOOLEAN DEFAULT FALSE,
    last_seen TIMESTAMPTZ,
    geom GEOMETRY(POINT, 4326)
);

-- OPUS-KE jobs
CREATE TABLE opus_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES auth.users,
    input_file TEXT,                        -- Supabase storage path
    antenna_type TEXT,
    antenna_height DOUBLE PRECISION,
    marker_name TEXT,
    status TEXT DEFAULT 'queued',           -- queued | preprocessing | fetching | processing | complete | failed
    error_message TEXT,
    -- TEQC quality metrics
    qc_obs_slips_ratio DOUBLE PRECISION,
    qc_completeness_pct DOUBLE PRECISION,
    qc_mp1 DOUBLE PRECISION,
    qc_mp2 DOUBLE PRECISION,
    -- RTKLIB solution
    lat_wgs84 DOUBLE PRECISION, lon_wgs84 DOUBLE PRECISION,
    h_ellipsoid DOUBLE PRECISION, h_orthometric DOUBLE PRECISION,
    utm_zone TEXT, utm_e DOUBLE PRECISION, utm_n DOUBLE PRECISION,
    fix_type TEXT,                          -- Fixed | Float | Single
    sigma_n DOUBLE PRECISION, sigma_e DOUBLE PRECISION, sigma_u DOUBLE PRECISION,
    reference_stations TEXT[],             -- mountpoints/IGS stations used
    -- Metadata
    user_email TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    completed_at TIMESTAMPTZ
);
```

---

## Key Services to Build (Priority Order)

### Phase 2 — GNSS Pipeline (Months 4–6)

```
services/
├── gnss_preprocessor.py     # TeqcPreprocessor class — DONE in docs
├── rtklib_processor.py      # RTKLibProcessor class — DONE in docs
├── rtk2go_client.py         # RTK2GOClient class — DONE in docs
├── igs_downloader.py        # Download IGS SP3, CLK, IONEX, BRDC from CDDIS
├── coordinate_converter.py  # PyProj: WGS84 → UTM → Arc1960 → KENREF → Cassini
└── email_sender.py          # Resend: OPUS-KE result email with PDF attachment

tasks/
└── opus_ke_worker.py        # Celery task orchestrating full 5-stage pipeline
```

### FastAPI Routes to Build

```python
POST /api/v1/opus-ke/submit     # Upload RINEX/binary, queue job
GET  /api/v1/opus-ke/status/{job_id}   # Poll job status
GET  /api/v1/opus-ke/result/{job_id}   # Get result + download links

GET  /api/v1/cors/stations       # List Kenya CORS stations (from DB + RTK2GO live)
GET  /api/v1/cors/nearest?lat=&lon=&max_km=   # Find nearest active CORS
POST /api/v1/cors/register       # Register a new CORS station

GET  /api/v1/controls            # List control points (PostGIS spatial query)
GET  /api/v1/controls/{id}       # Get single control point data sheet
GET  /api/v1/controls/nearest?lat=&lon=&n=   # Find n nearest controls

POST /api/v1/transform/point     # Single coordinate transformation
POST /api/v1/transform/batch     # Batch transformation (queue as Celery job)
```

---

## RTKLIB Configuration — Kenya Static Processing

The file `config/rtklib/static_kenya.conf` must contain:
```ini
pos1-posmode    = static
pos1-navsys     = 7        # GPS+GLONASS+Galileo
pos1-elmask     = 15       # degrees elevation mask
pos1-tropopt    = 2        # Saastamoinen
pos1-ionoopt    = 8        # IONEX TEC map
pos1-armode     = 3        # LAMBDA + ratio test
pos1-thresar1   = 3.0
pos1-sateph     = 2        # precise ephemeris (SP3)
out-solformat   = 0        # lat/lon/height
out-outstat     = 2        # output residuals
```

---

## IGS Data Sources (for OPUS-KE reference data)

```python
IGS_STATIONS = {
    "NAIB": "Nairobi, Kenya  (-1.2, 36.9)",   # Primary reference
    "MALI": "Malindi, Kenya  (-3.0, 40.2)",    # Secondary reference
    "KAMP": "Kampala, Uganda (0.3, 32.6)",     # Tertiary (if NAIB/MALI offline)
}

# RINEX download from IGS CDDIS:
# ftp://gdc.cddis.eosdis.nasa.gov/gnss/data/daily/{YYYY}/{DDD}/{YY}o/NAIB{DDD}0.{YY}o.Z

# Precise orbits (IGS rapid, available 17h after observation):
# https://cddis.nasa.gov/archive/gnss/products/{WWWW}/igr{WWWWD}.sp3.Z
# (WWWW = GPS week, D = day 0-6)

# IONEX TEC maps:
# https://cddis.nasa.gov/archive/gnss/products/ionex/{YYYY}/{DDD}/
```

---

## Kenya Geodetic Domain Knowledge

### The Critical Cassini Soldner Problem
- Kenya's cadastral surveys were done in **Cassini Soldner projection**
- Each map sheet has a different **false origin** (false Northing + Easting)
- Getting the false origin wrong = legally incorrect cadastral coordinates
- False origins are stored in `data/kenya_cassini_sheets.json`
- **Before launch:** Validate all Cassini transformations against ≥20 SoK benchmarks

### Datum Chain
```
Cassini Soldner (legacy cadastral)
    ↕ false origin + Clarke 1880 ellipsoid
Arc 1960 / EPSG:4210 (Kenya/Tanzania datum)
    ↕ 3-parameter Helmert shift
WGS84 / EPSG:4326 (GPS/GNSS output)
    ↕ ITRF realisation
KENREF (modern Kenya national frame, SoK)
    ↕ UTM projection
UTM Zone 36S (EPSG:32736) — south of equator
UTM Zone 37N (EPSG:32637) — north of equator
```

### The CORS Datum Problem (2025 Research Finding)
Private CORS in Kenya show **8.5–11m vertical errors** against SoK benchmarks
because they operate on independent WGS84 datums. GeoNet Pro's CORS datum
alignment service (RTKLIB processing each CORS as a rover against SoK control)
is the technical fix. This is the platform's highest-impact unique capability.

---

## Environment Variables

```env
# .env.local (Next.js) / .env (FastAPI)

# Supabase
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_KEY=

# RTKLIB + TEQC
TEQC_BIN=/usr/local/bin/teqc
RNX2RTKP_BIN=/usr/local/bin/rnx2rtkp
STR2STR_BIN=/usr/local/bin/str2str
RTKLIB_CONF_DIR=/app/config/rtklib
GNSS_WORK_DIR=/tmp/gnss_processing
GEOID_FILE=/app/data/egm2008_kenya.bin

# RTK2GO
RTK2GO_EMAIL=ntrip@geonetpro.ke

# IGS CDDIS
IGS_CDDIS_USER=
IGS_CDDIS_PASS=

# Celery
CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/0

# Email
RESEND_API_KEY=

# App
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_MAPLIBRE_STYLE=
```

---

## Kenya Geographic Constants

```python
KENYA_BBOX = {
    "lat_min": -4.7, "lat_max": 4.5,
    "lon_min": 33.9, "lon_max": 41.9
}

UTM_ZONE_THRESHOLD_LAT = 0.0   # South → Zone 36S, North → Zone 37N

IGS_NAIB_APPROX_POS = {"lat": -1.2202, "lon": 36.8936, "h": 1674.8}
IGS_MALI_APPROX_POS = {"lat": -2.9956, "lon": 40.1942, "h": 14.5}

CASSINI_ELEVATION_FACTOR = 1.0  # Apply scale factor for high-altitude areas
KENYA_MEAN_GEOID_N = 17.5       # Approximate EGM2008 undulation (m) — use full grid
```

---

## Key Institutional Contacts (from planning)

| Institution | Role in GeoNet Pro | Status |
|-------------|-------------------|--------|
| Survey of Kenya (SoK) | Data MOU — control point DB | Phase 1 goal |
| Land Surveyor's Board (LSB) | Professional endorsement | Phase 2 goal |
| World Bank / KGRS | Grant funding, technical validation | Active — submit concept note |
| KISM | Curriculum integration, student beta users | Phase 2 outreach |
| Ardhisasa | API integration for RIM georeferencing | Phase 3 |

---

## Quality Standards — Non-Negotiable

- **Cassini→UTM:** Must achieve ±10cm RMS against ≥20 SoK benchmarks before launch
- **OPUS-KE:** Must achieve ±5cm horizontal against known benchmarks before launch
- **All transformations:** Validated and signed off by licensed geodetic engineer
- **Transformation error protocol:** If a systematic error is discovered post-launch,
  notify ALL affected users and re-deliver corrected results
- **TEQC quality gate:** Never pass data to RTKLIB with o/slps < 100
- **Kenya bounds check:** Alert (not block) if coordinate falls outside Kenya BBOX

---

## Project References

- **geodeticengine.com** — the site being improved upon (Dominic Mathina)
- **RTKLIB** — rtklib.com + github.com/tomojitakasu/RTKLIB (demo5 fork recommended)
- **TEQC** — unavco.org/software/data-processing/teqc (2019-02-25 final release)
- **RTK2GO** — rtk2go.com:2101 (SNIP NTRIP caster by SubCarrier Systems)
- **NOAA OPUS** — geodesy.noaa.gov/OPUS (model for OPUS-KE)
- **OS Net** — ordnancesurvey.co.uk/geodesy-positioning/os-net (model for CORS registry)
- **LINZ** — linz.govt.nz (model for NTv2 grid + bulk API)
- **IGS CDDIS** — cddis.nasa.gov (GNSS data archive for reference stations)
- **EPSG Registry** — epsg.io (coordinate reference system definitions)
