Zero fetches weather data directly from Open-Meteo's S3 bucket using HTTP range requests. Data is decoded in-browser via WASM (`om-file-adapter.ts` → `om-wasm-glue.js`).

## Data Location

Zero uses `data_spatial/ecmwf_ifs/` - spatial snapshots optimized for maps and visualization.

```
https://openmeteo.s3.amazonaws.com/data_spatial/ecmwf_ifs/{year}/{month}/{day}/{run}Z/{timestamp}.om
```

**Example:**
```
https://openmeteo.s3.amazonaws.com/data_spatial/ecmwf_ifs/2025/12/08/0000Z/2025-12-08T0100.om
```

## ECMWF IFS Model

| Property | Value |
|----------|-------|
| Grid | O1280 (octahedral Gaussian) |
| Resolution | ~9 km at equator |
| Points | 6,599,680 |
| Timesteps | Hourly (0-90h), 3-hourly (90h+) |
| Runs | 00Z, 06Z, 12Z, 18Z (4× daily) |
| File size | ~127 MB per timestep |
| Retention | 7 days |

## Variables

Zero uses these variables from each `.om` file:

| Variable | Description |
|----------|-------------|
| `temperature_2m` | 2m temperature (K) |
| `pressure_msl` | Mean sea level pressure (Pa) |
| `wind_u_component_10m` | 10m U-wind (m/s) |
| `wind_v_component_10m` | 10m V-wind (m/s) |
| `precipitation` | Total precipitation (mm) |
| `cloud_cover` | Total cloud cover (%) |

Each file contains ~105 variables total. Zero fetches only needed variables via byte-range requests (~500KB per variable vs 127MB full file).

## O1280 Octahedral Gaussian Grid

The O1280 grid is a reduced Gaussian grid optimized for spectral transforms:

- **2560 latitude circles** (1280 pole-to-equator)
- **Variable longitude points** per latitude (more at equator, fewer at poles)
- **~9 km spacing** maintained globally
- **6,599,680 total points**

Unlike regular lat/lon grids, the octahedral grid provides uniform resolution globally. Zero samples this grid directly in the fragment shader using binary search and lookup tables - no regridding required.

**Grid notation:**
- **OXXX** - octahedral reduced Gaussian (Zero uses O1280)
- **NXXX** - original reduced Gaussian
- **FXXX** - full (regular) Gaussian

![Pasted image 20251208222728](images/Pasted-image-20251208222728.png)

## S3 Bucket Structure

Base URL: `https://openmeteo.s3.amazonaws.com`

### Query Syntax

**List objects (browse):**
```
?list-type=2&prefix=path/&delimiter=/
```

| Parameter | Purpose |
|-----------|---------|
| `list-type=2` | Required for ListObjectsV2 |
| `prefix=` | Filter by path |
| `delimiter=/` | Group into folders |

**Direct download:**
```
https://openmeteo.s3.amazonaws.com/data_spatial/ecmwf_ifs/2025/12/13/0000Z/2025-12-13T0400.om
```

### Hierarchy

```
data_spatial/
  └── ecmwf_ifs/
        └── 2025/12/13/
              └── 0000Z/
                    ├── meta.json
                    ├── 2025-12-13T0000.om
                    ├── 2025-12-13T0100.om
                    └── ...
```

### Metadata Files

**Model latest run:**
```
https://openmeteo.s3.amazonaws.com/data_spatial/ecmwf_ifs/latest.json
```

```json
{
  "completed": true,
  "last_modified_time": "2025-12-13T07:56:01Z",
  "reference_time": "2025-12-13T00:00:00Z",
  "valid_times": ["2025-12-13T00:00Z", "2025-12-13T01:00Z", ...],
  "variables": ["temperature_2m", "precipitation", ...]
}
```

## Discovery Algorithm

Zero's `TimestepService` discovers available data with **5-6 HTTP requests**:

```
1. Fetch latest.json → completed run info
   - reference_time, valid_times[], variables[]

2. S3 list months (1-2 requests)
   - 7-day window from today

3. S3 list oldest day → find firstRun

4. S3 list newest day → find newestRun

5. Check for incomplete run
   - If newestRun > reference_time: list that run's files

6. Generate timesteps (math only)
   - Incomplete: use listed files
   - Completed: use valid_times
   - Older: gap-fill (first 6 hours each)
```

**Key insight:** `latest.json` only updates when a run completes (~4-5h after start). New runs appear in S3 before `latest.json` updates.

**Implementation:** `src/services/timestep-service.ts`

## .om File Format

Open-Meteo's proprietary binary format:

- **Magic bytes:** `OM` (0x4F4D)
- **Chunked:** Supports partial reads via HTTP Range
- **Compressed:** P4NZDEC + LZ4
- **Hierarchical:** Root variable with children (one per weather param)

Zero decodes via WASM - no npm package dependency.

**Format spec:** [github.com/open-meteo/om-file-format](https://github.com/open-meteo/om-file-format)

## Licensing

**CC-BY-4.0** - Free for commercial use with attribution.

Since October 1, 2025, ECMWF provides full IFS at native resolution as open data. Open-Meteo mirrors this on AWS S3 via the AWS Open Data Sponsorship Program.

**Required attribution:**
> Data: ECMWF IFS via Open-Meteo, licensed under CC BY 4.0

**Sources:**
- [ECMWF Open Data Announcement](https://www.ecmwf.int/en/about/media-centre/news/2025/ecmwf-makes-its-entire-real-time-catalogue-open-all)
- [Open-Meteo AWS Registry](https://registry.opendata.aws/open-meteo/)

## Implementation

| File | Purpose |
|------|---------|
| `src/adapters/om-file-adapter.ts` | WASM wrapper, HTTP range fetching |
| `src/adapters/om-wasm-glue.js` | Emscripten-generated WASM loader |
| `src/services/om-service.ts` | Worker pool integration |
| `src/services/timestep-service.ts` | Discovery algorithm |
| `src/services/queue-service.ts` | Download queue management |
