# siege_utilities

A thesaurus of space-time composition tools. Every piece exists to serve one question: **what happened, where, when, and what does proximity imply?**

The library ties events to coordinates in space-time, then extrapolates significances and meanings from placement. Domain packages (political, economic, education, survey, analytics) produce events. Geo locates them. Engines scale them. Reporting presents them.

## The Composition Chain

This is the canonical workflow. Everything starts with geo.

```
address --> geocoder --> GEOID --> boundary provider --> demographic overlay --> choropleth or report
```

An address enters the system. A geocoder (Nominatim, Census Bureau) produces coordinates or FIPS codes. A GEOID places those coordinates in the Census geographic hierarchy. A boundary provider (Census TIGER, GADM, RDH) retrieves the polygon. Demographic data is overlaid. A report or map is generated.

## What This Library Is Not

siege_utilities encodes **domain expertise** -- what data exists, where it lives, how to access it. It is not a domain analysis application. The `political/` package provides DDL and entities; `education/` downloads NCES data. These are building blocks consumed by downstream projects. Analysis belongs in those projects, not here.

## Key Properties

- **29 packages, broad test suite with enforced error-path coverage** -- Python 3.11+ (3.13 is a blocking CI gate, 3.14 runs non-blocking), AGPL-3.0-or-commercial license
- **Engine-agnostic DataFrames** -- same analysis on pandas, DuckDB, Spark+Sedona, or PostGIS without rewriting
- **Pluggable providers** -- boundary sources, geocoders, and data connectors share contracts (same return shape, same failure modes)
- **Errors are never data** -- a failure raises or returns a documented sentinel; nothing hands back an empty frame that a caller mistakes for "no results"
- **Temporal awareness is first-class** -- redistricting plans have effective dates, Census data has vintages, survey data has waves. Not just "where" but "where-when"
- **PEP 562 lazy loading** -- import one piece in a Lambda or notebook without pulling the whole dependency tree

> **4.0.0 (October 2026)** removed the discontinued data.world connector (a breaking change), capped `pandas` below 3.0, and added the dual-source Census client with API-to-bulk fallback and provenance. See the [[Census Data Guide]] and [[Design Patterns]] for what changed and why.

## Guides

| Guide | When to read it |
|---|---|
| [[Getting Started]] | You are installing the library for the first time |
| [[Geocoding and Boundaries]] | You need to place addresses on a map or work with geographic boundaries |
| [[Census Data Guide]] | You are working with Census Bureau data products (Decennial, ACS, PEP) |
| [[Engine Guide]] | You want to run the same analysis at different scales |
| [[Credential Setup]] | You need to configure API keys, database passwords, or 1Password integration |
| [[Databricks Guide]] | You are deploying to Azure Databricks or working with Spark at scale |
| [[Report Generation]] | You are producing PDFs, PowerPoint decks, or maps |
| [[Survey Analysis]] | You are running crosstabs, weighting, or significance tests on polling data |
| [[Political Data]] | You are working with political geography, redistricting, or election data |
