The Dash docset format is the primary documentation format supported by
Zeal. It was created for [Dash](https://kapeli.com/dash); the authoritative
format documentation is at
[kapeli.com/docsets](https://kapeli.com/docsets).

## Directory Layout

A docset is a directory bundle with the `.docset` extension:

```text
Example.docset/
├── icon.png                  (optional)
├── icon@2x.png               (optional)
├── meta.json                 (optional, Zeal-specific)
└── Contents/
    ├── Info.plist
    └── Resources/
        ├── docSet.dsidx
        └── Documents/
            ├── index.html
            └── ...
```

* `Documents` holds the documentation pages (HTML, CSS, images).
* `docSet.dsidx` is the search index, an SQLite database.
* `Info.plist` holds the docset properties.
* `icon.png` is the docset icon shown in the UI, conventionally 16×16
  pixels with a 32×32 `icon@2x.png` HiDPI variant. Any image format
  supported by Qt works; the first readable `icon.*` file is used.

## Search Index

`docSet.dsidx` must contain a `searchIndex` table:

```sql
CREATE TABLE searchIndex (
    id INTEGER PRIMARY KEY,
    name TEXT,
    type TEXT,
    path TEXT
);
CREATE UNIQUE INDEX anchor ON searchIndex (name, type, path);
```

* `name` is the symbol name shown in search results.
* `type` is the symbol type (see below).
* `path` is relative to `Contents/Resources/Documents` and may carry an
  anchor, e.g. `library/functions.html#print`. Dash table-of-contents
  decorations (`<dash_entry_...>`) are stripped by Zeal.

## Symbol Types

The `type` column normally uses one of the entry types listed in the
[Dash documentation](https://kapeli.com/docsets#supportedentrytypes),
such as `Class`, `Function`, `Method`, or `Guide`. Zeal additionally maps
many aliases to their canonical type, including Doxygen section names
(`Public Member Functions`) and legacy Xcode token codes (`instm`,
`func`); the full mapping lives in
[`docset.cpp`](https://github.com/zealdocs/zeal/blob/main/src/libs/registry/docset.cpp)
(`Docset::parseSymbolType`). Types Zeal does not recognize are displayed
as-is with a generic icon.

## Info.plist

Zeal reads the following properties:

| Key | Purpose |
| --- | --- |
| `CFBundleName` | Docset name, used if `meta.json` is absent |
| `DocSetPlatformFamily` | Search keyword (e.g. `cpp:` filters the query to this docset) |
| `DashDocSetKeyword` | Additional search keyword |
| `DashDocSetPluginKeyword` | Additional search keyword |
| `DashDocSetFamily` | Additional search keyword (see note on `dashtoc` below) |
| `dashIndexFilePath` | Page to open when the docset is selected |
| `isJavaScriptEnabled` | Allow JavaScript execution on the docset pages |

The `dashtoc` value of `DashDocSetFamily` marks docsets carrying in-page
table-of-contents anchors (`<a class="dashAnchor" name="//apple_ref/...">`),
a Dash feature that Zeal does not currently use; the value is therefore
not treated as a keyword. Dash defines further keys (full-text search
options, fallback URLs, playgrounds) which Zeal ignores; see the
[Dash documentation](https://kapeli.com/docsets) for the complete list.

## meta.json

`meta.json` is a Zeal-specific file written when a docset is installed
from the built-in registry or from a feed. It can also be created
manually:

```json
{
    "name": "cpp",
    "title": "C++",
    "version": "2026.01.05",
    "revision": "1",
    "feed_url": "https://example.com/feeds/cpp.xml",
    "extra": {
        "indexFilePath": "en.cppreference.com/w/index.html",
        "keywords": ["cpp", "c++"],
        "isJavaScriptEnabled": false
    }
}
```

All fields are optional. `name`, `title`, and the `extra` entries override
their `Info.plist` counterparts; `version`, `revision`, and `feed_url` are
used to check for updates (see [[Dash Feed Format]]).

## Index Page

The page opened when a docset is selected is resolved in this order:

1. `dashIndexFilePath` from `Info.plist`;
2. `extra.indexFilePath` from `meta.json`;
3. `index.html` in `Contents/Resources/Documents`.
