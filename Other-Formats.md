Zeal reads exactly two documentation formats: the [[Dash Docset Format]]
and the legacy [[Xcode Docset Format]]. Documentation in any other format
has to be converted into a Dash docset first.

## Conversion Paths

| Source format | Suggested tool |
| --- | --- |
| Sphinx / pydoctor | [doc2dash](https://github.com/hynek/doc2dash) |
| Doxygen | `GENERATE_DOCSET` output, or [doxytag2zealdb](https://gitlab.com/vedvyas/doxytag2zealdb) |
| Javadoc | [javadocset](https://github.com/Kapeli/javadocset) |
| Plain HTML | [dashing](https://github.com/technosophos/dashing) |

A longer list of generators is maintained on the
[[Third Party Resources]] page, and Dash's
[docset generation guide](https://kapeli.com/docsets) documents the
target format in detail.

Before converting anything, check whether a ready-made docset already
exists: the built-in registry covers the most popular documentation, and
[Dash-User-Contributions](https://github.com/Kapeli/Dash-User-Contributions)
hosts hundreds more, installable via [[Dash Feed Format|feeds]].
