# Design Patterns

This page names the recurring design patterns siege_utilities is built from, so
that you can extend the library in the grain of the existing code rather than
inventing a parallel style. If [[Getting Started]] is how you *use* the library
and the guides are how you use each *domain*, this is how you *extend* it.

Each pattern is stated the same way: the intent, the forces that pushed the
design there, the shape it takes in the code, and what you must preserve when you
add to it. Where a rule governs the pattern (the `SU-1` errors-are-not-data
contract, the `writing-code` and `writing-tests` house rules), it is named: a
contribution that breaks one of these fails review.

The one-sentence version of the whole library: **domain packages produce events,
geo locates them, engines scale them, reporting presents them, and nothing is
ever allowed to quietly return a wrong answer.** Every pattern below serves some
part of that sentence.

## 1. The layered monolith: imports go DOWN

siege_utilities is one installable package, not a constellation of microlibraries.
What keeps a monolith navigable is a single directional rule: imports only ever
point from a higher layer to a lower one.

- **Foundation** -- `core/`, `config/`, `files/`, `testing/`, `exceptions.py`. Depends on nothing else in the library.
- **Ingestion** -- `data/`, `geo/`, `distributed/`, `databricks/`, `git/`. Consumes Foundation only.
- **Analysis and output** -- `reporting/`, `survey/`, `analytics/`, `admin/`, `hygiene/`. Consumes the two layers below.

`core/` cannot import `reporting/`. When a helper would create an upward edge, it
belongs in a lower layer instead. When you add a capability, the first question is
always "what layer is this?" -- and the answer tells you where the file goes.

## 2. Deferred public surface: PEP 562 lazy loading

You can `import siege_utilities` in a Lambda or a notebook without dragging in
GDAL, Spark, and DuckDB. That is deliberate. Each package's `__init__.py` keeps a
`_LAZY_IMPORTS` registry mapping a public name to the submodule that defines it,
and a module-level `__getattr__` (PEP 562) imports the submodule only on first
access.

```python
# siege_utilities/some_package/__init__.py
_LAZY_IMPORTS = {"fetch_boundaries": ".boundaries", "GeocodeResult": ".geocode"}

def __getattr__(name):
    if name in _LAZY_IMPORTS:
        import importlib
        module = importlib.import_module(_LAZY_IMPORTS[name], __name__)
        return getattr(module, name)
    raise AttributeError(f"module {__name__!r} has no attribute {name!r}")
```

`from pkg import symbol` behaves identically whether the import is eager or lazy.
The catch: the registry is a second source of truth, so it has to stay in sync
with the real module paths. A stale entry is a broken public API, and CI checks
the registry on every run (`scripts/check_lazy_imports.py`).

## 3. Optional-dependency gating

A geospatial helper can reference shapely while still importing cleanly on a
machine that has no shapely -- and then fail with a message that tells you what to
install, not a bare `NameError` three calls deep.

```python
try:
    import shapely
    SHAPELY_AVAILABLE = True
except ImportError:
    SHAPELY_AVAILABLE = False

def build_polygon(coords):
    if not SHAPELY_AVAILABLE:
        raise RuntimeError("shapely required; install with: pip install 'siege_utilities[geo]'")
    return shapely.geometry.Polygon(coords)
```

Every public call site of a gated symbol checks the flag first (house rule
`writing-code:8`). Returning `None` when the dependency is missing is allowed only
when a no-op is the *documented* contract; otherwise it is an `SU-1` violation (see
pattern 4). See [[Getting Started]] for the extras that back each flag.

## 4. Errors are not data (SU-1)

This is the load-bearing contract of the whole library. A function must never
return a valid-shaped empty value to signal failure: not `pd.DataFrame()`, not
`[]`, not `{}`, not `0.0`, not an undocumented `None`. Those let a caller consume
a failure as if it were "no data found," and the corruption surfaces far
downstream where it is expensive to trace.

On an error path a function does exactly one of: raise; return a *documented*
sentinel the caller pattern-matches (an `Optional[T]` whose docstring says `None`
means failure); or clean up in `finally`.

```python
demographics = tract_lookup.get(tract_id)
if demographics is None:
    raise CensusAPIError(f"unknown tract_id={tract_id!r}")   # not: return {}
```

A function uses one failure mechanism, and sibling methods share it
(`writing-code:13`). Every `except` block is exercised by a test that forces it to
fire (`writing-tests:5`). The Summary File reader in pattern 10 is the worked
example: a corrupt record *raises*; it never returns a misaligned or NaN row.

## 5. Engine-agnostic DataFrames: protocol plus backend dispatch

The same analysis runs on pandas, DuckDB, Spark+Sedona, or PostGIS without
rewriting the caller. A backend-neutral operation surface (aggregations, joins,
spatial ops) dispatches to a per-engine implementation; you pick the engine by
data scale and deployment, and the operation set is identical across them.

The rule that keeps this honest: a capability the validator *advertises* must be
*implemented* by every backend it gates. If the validator accepts an aggregation
name that one engine cannot actually compute, the caller passes validation and
then dies inside the engine -- the validator lied (`writing-code:10`). See the
[[Engine Guide]] for the engine selection story and the operation surface.

## 6. The provider pattern: pluggable external sources

A new boundary or data source (Census TIGER, GADM, RDH) plugs in without touching
the code that consumes boundaries. An abstract base declares the contract --
`name`, `is_available`, `list_levels`, `get_boundary` -- concrete providers
implement it, and a manager resolves a request to a provider. `is_available`
reflects whether the provider's optional dependency is installed (pattern 3).

Providers return domain objects, not raw upstream payloads, and a provider that
cannot serve a request raises rather than returning empty (pattern 4). See
[[Geocoding and Boundaries]] for the providers that ship today.

## 7. Catalog plus populator: discovery separate from fetching

Discovering *what* is available (datasets, variables, vintages) is a different job
from *fetching* it. A catalog holds searchable metadata behind a cache; a
populator is the only component that talks upstream to rebuild the catalog.
Lookups hit the catalog and never fabricate a missing entry -- a miss raises or
returns a documented sentinel. The catalog and the thing it describes can drift,
so the populator plus a freshness check is how that drift is bounded. The Census
catalog is the canonical instance (see [[Census Data Guide]]).

## 8. Spatial transform backend dispatch: crosswalk and areal

Crosswalk and areal interpolation choose a backend by input shape and CRS, then
report which backend actually ran. Extensive variables (counts) and intensive
variables (rates) are area-weighted differently, and getting that wrong silently
corrupts totals -- so a CRS mismatch warns or raises rather than silently
reprojecting, and a target with no valid contributor is left undefined rather than
fabricated as `0.0`. Loss after a join is logged with the drop count. This is the
[[Census Data Guide]] and geographic-overlay machinery in practice.

## 9. Dual-source fallback with provenance

New in 4.0.0. The Census API has rate limits and outages; the bulk Summary File
FTP service is always available but slower and shaped differently. The dual-source
client serves the same result from either and tells you which one answered.

A `CensusDataSource` protocol abstracts a source; `ApiSource` wraps the API and
`BulkFileSource` reads the Summary Files; an `AlternationPolicy` says which errors
trigger fallback and how many attempts each source gets; and
`DualSourceCensusClient` tries the primary, then the secondary, and returns the
first success with a `Provenance(source, url_or_path, attempts, degraded)` record.
If both fail, the last error propagates -- never an empty frame (pattern 4).

```python
client = DualSourceCensusClient(
    ApiSource(api), BulkFileSource(cache_dir), AlternationPolicy(...)
)
frame, prov = client.fetch(variables=["B01003_001E"], year=2022,
                           dataset="acs5", geography="county", state_fips="06")
# prov.source is "api" or "bulk"; prov.degraded is True when fallback fired.
```

The two sources must return the *same* frame shape (GEOID, NAME, estimate and MOE
columns) so the fallback is invisible; the bulk source does the translation to
match the API. Provenance is not decoration -- it is how a caller detects it was
served degraded data. To add a third source, implement `CensusDataSource` and
insert it into the client's alternation order, keeping the frame shape identical.
See [[Census Data Guide]].

## 10. Validate at the ingestion boundary

Treat every externally-sourced byte as hostile until proven well-formed, so
corruption raises at ingestion instead of surfacing as a misaligned or NaN
analysis result. Parsers are lenient by default, and every leniency is an `SU-1`
hole: pandas `usecols` silently drops surplus fields, the python engine shifts
columns on width drift, `to_numeric` coerces garbage to NaN and accepts `inf`, a
stray quote absorbs a delimiter, duplicate headers get silently renamed, and a
leading byte-order mark shifts the first column.

The 4.0.0 Summary File reader is the worked example. It validates each record's
width against the file's own header before projection, rejects embedded carriage
returns and NUL bytes that the parser would treat as record boundaries, rejects
duplicate and BOM-masked header names, reads with quoting disabled so a stray
quote cannot swallow a delimiter, and parses estimates strictly -- masking only
the documented missing-value sentinels and rejecting non-finite tokens.

```python
expected = header_body.removeprefix(b"\xef\xbb\xbf").count(b"|")
if b"\x00" in body or b"\r" in body: raise ValueError("embedded control character")
if body.count(b"|") != expected:     raise ValueError("record width mismatch")
parsed = pd.to_numeric(raw.where(~is_sentinel), errors="raise")
if (~is_sentinel & ~np.isfinite(parsed)).any(): raise ValueError("non-finite value")
```

The validation has to see the same record boundaries the parser does -- a naive
line check diverges from pandas on carriage returns, NUL, quotes, and the BOM.
Every one of these was a reproduced bypass before it was closed. When you add any
file or API ingestion, write the boundary validation first and give each reject
path a test that fails if the guard is removed (`writing-tests:5`).

## 11. Configuration: Hydra plus Pydantic

Runtime configuration (clients, connections, credentials) is composed from layered
sources with typed validation. Pydantic models define the shape and enforce
invariants at construction; Hydra composes config groups; credentials resolve
through a provider (environment variable, then 1Password), never hard-coded. See
[[Credential Setup]].

## The pattern-to-rule map

If you are extending the library, these are the guardrails each pattern is held
to. They are enforced in review, not merely suggested.

| Pattern | What review will check |
|---|---|
| 2 Lazy loading | the `_LAZY_IMPORTS` registry stays in sync; CI lazy-import check passes |
| 3 Optional-dependency gating | every call site guards the availability flag (`writing-code:8`) |
| 4 Errors are not data | no empty-on-error; one failure mode per function; `except` blocks tested (`SU-1`, `writing-code:7`/`:13`, `writing-tests:5`) |
| 5 Engine-agnostic | advertised capabilities are implemented on every gated engine (`writing-code:10`) |
| 6 Provider, 7 Catalog | a miss raises or returns a documented sentinel, never a fabricated entry |
| 8 Spatial dispatch | extensive vs intensive handled correctly; CRS mismatch is loud; join loss is logged |
| 9 Dual-source | the last error propagates; provenance is honest |
| 10 Boundary validation | each reject path has a red-on-revert test |
| all | no AI attribution in code or commits; tests are mandatory for behavior changes |

For the step-by-step mechanics of adding an extra, an engine backend, a provider,
or a lazily-imported symbol, the in-repo `docs/EXPANDING_THE_LIBRARY.md` and
`docs/DESIGN_PATTERNS.md` are the companion references; this page is the map of
why those steps are shaped the way they are.
