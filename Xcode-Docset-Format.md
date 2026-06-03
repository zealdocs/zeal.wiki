The Xcode docset format is the legacy Apple documentation format that
predates (and inspired) the [[Dash Docset Format]]. Such docsets were
produced by Apple's `docsetutil` tool, and by Doxygen with the
`GENERATE_DOCSET` option. Apple retired the format years ago, but Zeal
still supports it.

## Directory Layout

The bundle layout is the same as for Dash docsets: `Contents/Info.plist`,
a `docSet.dsidx` index, and pages under `Contents/Resources/Documents`.
The difference lies in the index database schema.

## Search Index

Instead of the simple `searchIndex` table, an Xcode docset index is a
Core Data store with normalized tables:

| Table | Contents |
| --- | --- |
| `ZTOKEN` | Symbol names (`ZTOKENNAME`) |
| `ZTOKENTYPE` | Symbol type codes (`ZTYPENAME`) |
| `ZFILEPATH` | Page paths (`ZPATH`) |
| `ZTOKENMETAINFORMATION` | Joins tokens to files and anchors (`ZANCHOR`) |

Zeal detects the format by the absence of a `searchIndex` table and
creates a compatibility SQL view over these tables, so that search works
identically for both formats.

## Symbol Types

Xcode docsets use short token type codes rather than the descriptive Dash
type names. Zeal maps them to the Dash types; common codes include:

| Code | Type |
| --- | --- |
| `cl` | Class |
| `intf` | Protocol |
| `instm` / `clm` / `intfm` | Method |
| `func` | Function |
| `macro` | Macro |
| `econst` / `clconst` | Constant |
| `tdef` / `tag` | Type |
| `struct` | Structure |
| `enum` | Enumeration |
| `instp` / `intfp` | Property |

The full mapping lives in
[`docset.cpp`](https://github.com/zealdocs/zeal/blob/main/src/libs/registry/docset.cpp)
(`Docset::parseSymbolType`).
