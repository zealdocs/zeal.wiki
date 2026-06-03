The Xcode feed format (`.dvtdownloadableindex`) is a property list that
older versions of Xcode used to discover downloadable documentation
packages, including [[Xcode Docset Format|Xcode docsets]]. An example is
Apple's
[docset index](https://developer.apple.com/library/downloads/docset-index.dvtdownloadableindex)
referenced in
[#680](https://github.com/zealdocs/zeal/issues/680).

Zeal does not support this feed format, and support is not planned:
Apple has retired docset distribution, and the format has no use outside
Apple's own documentation. Use the [[Dash Feed Format]] instead.
