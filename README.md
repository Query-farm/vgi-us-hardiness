<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Look Up USDA Plant Hardiness Zones and Hardy Plants in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-us-hardiness/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-us-hardiness/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-us-hardiness/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-us-hardiness?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/us-hardiness/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-us-hardiness</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

What hardiness zone is a ZIP code or a point in, and which plants survive its winters? This
worker answers both in SQL from two public sources: the 2023 USDA Plant Hardiness Zone Map GIS
datasets from [PRISM / Oregon State University](https://prism.oregonstate.edu/phzm/), and the
[USDA NRCS PLANTS Database](https://plants.usda.gov). Zone values and plant zones are derived
by the worker; this is not the official USDA Plant Hardiness Zone Map.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/us-hardiness/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'us_hardiness' AS us_hardiness (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-us-hardiness@v0.2.0 vgi-us-hardiness-worker'
);

-- Half zones of ZIPs in New York, Portland, Anchorage and Honolulu
SELECT z AS zip, us_hardiness.main.zone_for_zip(z).half_zone AS half_zone
FROM (VALUES ('10001'), ('97201'), ('99501'), ('96813')) v(z)
ORDER BY z;

-- Zone and winter low at Honolulu (downloads the small Hawaii grid on first
-- use)
SELECT p.half_zone, p.min_temp_f
FROM (SELECT us_hardiness.main.zone_for_point(21.3069, -157.8583) AS p);

-- Half zones for a few winter low temperatures in °F
SELECT t AS temp_f, us_hardiness.main.zone_for_temperature(t) AS half_zone
FROM (VALUES (-25.0), (0.0), (5.0), (42.5)) v(t)
ORDER BY t;
```

## Documentation

- **[Orchard: Look Up USDA Plant Hardiness Zones and Hardy Plants](https://query.farm/products/orchard/connectors/us-hardiness/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/us-hardiness/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
