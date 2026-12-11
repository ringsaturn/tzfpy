# Changelog

Release notes for `1.3.3` and earlier live in
[GitHub Releases](https://github.com/ringsaturn/tzfpy/releases).

## 2.2.0

Rust core upgraded from tzf-rs 2.1.4 to 2.3.1, and the data to tzf-dist
`0.0.2026-f-fix1`: the same upstream release (`2026f`) built with a corrected
pipeline.

### Data

- `data_version()` still returns `"2026f"`.
- tzf-dist `0.0.2026-f` left 63 regions of the lite data inside no polygon
  (308,604 m² in total; the largest is 149,547 m² at 7.5°W 69.35°S), and 49
  regions of the full data (276,281 m²). There `get_tz` returned `""` and
  `get_tzs` an empty list. The new build has no such region.
- Borders that three or more polygons follow, such as the border of
  `Asia/Urumqi`, are simplified and stored once. `lite.tzb` goes from
  4,103,666 to 3,539,705 bytes, and the lite wheel from 3.0 MB to about
  2.6 MB (macOS arm64).
- On 2,000,000 points drawn uniformly on the sphere, lookups return the same
  zone with both builds, for the lite and the full data (measured with the Go
  library on the same files).

### GeoJSON export

- `get_tz_polygon_geojson` returns the coordinates the lookups test against:
  the stored 1e-5° grid values, no longer narrowed through `f32` (tzf-rs
  2.3.1). Almost every exported vertex changes, by up to ~0.56 m on the lite
  data, and the output is shorter: for `Asia/Tokyo` it goes from 111,751 to
  59,684 bytes. `get_tz_index_geojson` is unchanged.

### New API

- `get_tz_batch(lngs, lats) -> list[str]`: `get_tz` for every
  `(lngs[i], lats[i])` pair, with the GIL released during the lookups.
  Accepts C-contiguous float64 buffers (numpy `float64` arrays,
  `array.array("d")`) without copying through Python floats, or any
  sequences of floats. Raises `ValueError` when the lengths differ. Each
  zone name is one shared `str` object, so results cost a reference per
  point. numpy is not a dependency.

### Performance

- The fuzzy-index step of `DefaultFinder` (the `lite` build) is a flat tile
  grid built at import instead of a hash probe per zoom level. Locally, a
  Python loop of `get_tz` over 100k world cities went from ~313 to ~190 ns
  per point; `get_tz_batch` costs ~120 ns per point with lists and ~105 ns
  with numpy arrays.
- The `full` variant runs on `EmbeddedFinder` and is unchanged; its
  `get_tz_batch` maps names back to positions with a small hash map.

### Packaging

- Python 3.10 reached end of life on 2026-10-01 and is no longer
  supported. The wheels now target `abi3-py311` (`cp311-abi3`) and
  `requires-python` is `>=3.11`; Python 3.10 users stay on 2.1.x.

## 2.1.2

Rust core upgraded from tzf-rs 2.1.3 to 2.1.4, and the dataset from `2026e` to
`2026f` (tzf-dist `0.0.2026-f`). No Python API change.

### Data

- `data_version()` now returns `"2026f"`. The upstream
  [timezone-boundary-builder 2026f](https://github.com/evansiroky/timezone-boundary-builder/releases/tag/2026f)
  release refreshes the OSM boundary data and recalculates the since-1970 /
  since-now zone sets against the current tz database.

## 2.1.1

Rust core upgraded from tzf-rs 2.1.2 to 2.1.3, and the dataset from `2026d` to
`2026e` (tzf-dist `0.0.2026-e`). No Python API change.

### Data

- `data_version()` now returns `"2026e"`. The upstream
  [timezone-boundary-builder 2026e](https://github.com/evansiroky/timezone-boundary-builder/releases/tag/2026e)
  release refreshes the OSM boundary data, limits `Pacific/Easter` to Chilean
  territorial waters, and recalculates the since-1970 / since-now zone sets
  against the current tz database.

## 2.1.0

Rust core upgraded from tzf-rs 2.0.0 to 2.1.2, and the dataset from `2026c` to
`2026d` (tzf-dist `0.0.2026-d`). No Python API change.

### Data

- `data_version()` now returns `"2026d"`. The upstream
  [timezone-boundary-builder 2026d](https://github.com/evansiroky/timezone-boundary-builder/releases/tag/2026d)
  release refreshes the OSM boundary data, assigns Golden, BC to
  `America/Edmonton`, and recalculates the since-1970 / since-now zone sets
  against the current tz database.
- The `.tzb` files are now encoded at 64-point chunks. Lite wheels grow from
  2.77 MB to about 3.0 MB (macOS arm64); query results are identical.

### Added

- Experimental full-precision wheels, built from tzf-dist's unsimplified
  `full.tzb` (~14 MB) instead of the ~4 MB `lite.tzb`, via the new mutually
  exclusive `lite` (default) / `full` Cargo features. They carry a `+full` PEP
  440 local version and, being experimental, are published only to GitHub
  Releases and tzfpy's own index at
  `https://ringsaturn.github.io/tzfpy/full/simple/` — never to PyPI, which
  rejects local versions by design. The PyPI and conda-forge builds are
  unchanged. The full variant runs on tzf-rs's `EmbeddedFinder`, which queries
  the data in place: about 16 MB resident against lite's 39 MB, at a higher
  per-call cost. See README "Full-precision wheels" for the measurements and
  install instructions.
- `make build-full` and `scripts/set_local_version.py` for building the
  `+full` wheel locally.

### Performance

The lite wheel is unchanged in speed. The full variant picks up the tzf-rs 2.1
`EmbeddedFinder` query-path work (open-time group validation, chunk block
skipping, integer segment pre-filter, endpoint-parity skip, targeted FUZZY
probes). tz-benchmark Python harness, Apple M3 Max, CPython 3.14, medians per
call:

| Candidate             | random cities | edge cities | RSS delta |
| --------------------- | ------------: | ----------: | --------: |
| tzfpy 2.1.0 (lite)    |        625 ns |      875 ns |  39.0 MiB |
| tzfpy 2.1.0+full      |        750 ns |     1.21 µs |  16.0 MiB |
| timezonefinder 9.0.0  |       1.17 µs |     2.71 µs |  52.5 MiB |

### Pre-releases

2.1.0b1 and 2.1.0b2 shipped the same changes on tzf-rs 2.0.0 / 2.1.1 and the
`2026c` data; their lite wheels went to TestPyPI and GitHub Releases, not
PyPI. 2.1.0 is the first 2.1 build on PyPI.

## 2.0.0

Rust core upgraded from [`tzf-rs`](https://github.com/ringsaturn/tzf-rs) 1.3.7
to 2.0.0, which is protobuf-free: boundary data now ships as the TZF embedded
binary format (`.tzb`) from `tzf-dist` instead of protobuf artifacts. The
dataset itself is unchanged (`data_version() == "2026c"`).

The Python API is unchanged: the same six functions with the same names,
signatures and return types. Apart from the changes below, code written against
1.x runs unmodified.

### Breaking changes

- `get_tzs()` returns names sorted alphabetically; 1.x returned them in
  internal polygon order. `get_tz()` returns the first positive match.
- `_TZFPY_DISABLE_Y_STRIPES` was removed: tzf-rs 2 removed `FinderOptions` and
  the YStripes index is always enabled. Setting the variable has no effect and
  raises no error.
- `get_tz_polygon_geojson()` / `get_tz_index_geojson()` raise `ValueError` for
  an unknown timezone name instead of panicking with
  `pyo3_runtime.PanicException`.
- Exported GeoJSON no longer repeats the duplicated junction vertices the
  protobuf expansion carried. Query results are unaffected; byte-comparisons
  against 1.x exports are not.

### Improvements

Measured on a MacBook Pro (Apple M3 Max, macOS 26.6.2, CPython 3.10.18), same
machine and script for both versions:

| Metric | 1.3.3 | 2.0.0 |
| --- | ---: | ---: |
| RSS after import + one query | 71.6–73.6 MB | 39.8–42.3 MB |
| Wheel size (macOS arm64) | 4.31 MB | 2.77 MB |
| Query median (`make bench`) | 0.636 µs | 0.683 µs |

Query latency is within run-to-run variation of 1.3.3. The measured reductions
are in memory and download size.

### Internal

- `get_tz` is answered by the pre-index fast path first and falls back to exact
  point-in-polygon; `get_tzs` is always polygon-exact. This matches tzf-rs 2 and
  Go `tzf/v2` semantics, and matches the behavior of 1.3.3.
- `make bench` / `scripts/benchmark_index_modes.py` collapsed to the single
  remaining index mode.
- Added `py-cpuinfo` to the dev dependency group: `pytest-benchmark` 5.3 made it
  optional, but `--benchmark-json` (used by `make bench`) still requires it.
