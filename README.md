<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Google Search Console Performance, Sitemaps & Index Status in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-google-search-console/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-google-search-console/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-google-search-console/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-google-search-console?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/google-search-console/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-google-search-console</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

[Google Search Console](https://developers.google.com/webmaster-tools) search performance,
sitemaps and URL index status as ordinary DuckDB tables. The worker is **read-only**: it
requests only the `webmasters.readonly` OAuth scope and refuses any call that would change a
property.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/google-search-console/">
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

ATTACH 'gsc' AS gsc (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-google-search-console@v0.2.1 vgi-google-search-console'
);

-- The sites table and the function behind it return the same rows.
SELECT (SELECT count(*) FROM gsc.main.sites) = (
  SELECT count(*) FROM gsc.main.all_sites()
);

-- Every property is classified as a domain or a URL-prefix property.
SELECT bool_and(property_type IN ('domain', 'url_prefix')) IS NOT FALSE
FROM gsc.main.sites;

-- A date column is a DATE, counts are BIGINT and ratios DOUBLE.
SELECT column_name, column_type
FROM (
  DESCRIBE SELECT * FROM gsc.main.search_analytics(
    '',
    dimensions => ['date']
  )
)
ORDER BY column_name;
```

## Documentation

- **[Orchard: Query Google Search Console Performance, Sitemaps & Index Status](https://query.farm/products/orchard/connectors/google-search-console/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/google-search-console/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
