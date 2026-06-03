A Dash feed is a small XML file that tells Zeal where to download a
docset and which version is current. Feeds power the *Add feed* button in
*Tools* → *Docsets*, as well as automatic update checks for docsets
installed from feeds.

## Format

```xml
<entry>
    <name>Example</name>
    <version>1.0.0</version>
    <url>https://example.com/docsets/Example.tgz</url>
    <url>https://mirror.example.org/docsets/Example.tgz</url>
</entry>
```

* `name`: docset name. If absent, the feed file name (without the `.xml`
  extension) is used.
* `version`: current docset version, used to detect updates.
* `url`: download location of the docset archive, a gzipped tarball
  containing the `.docset` bundle. Multiple mirrors may be listed; Zeal
  picks one at random.

## Usage

Feeds are added in *Tools* → *Docsets* → *Installed* → *Add feed*, which
accepts either a plain URL or the `dash-feed://` scheme used by Dash
plugins (a percent-encoded feed URL after the scheme prefix):

```text
https://example.com/feeds/Example.xml
dash-feed://https%3A%2F%2Fexample.com%2Ffeeds%2FExample.xml
```

The feed URL is stored in the docset's `meta.json` (see
[[Dash Docset Format]]). On the next *Refresh*, Zeal downloads the feed
again and offers an update when the advertised version differs from the
installed one.

A large collection of user-contributed feeds is maintained at
[Dash-User-Contributions](https://github.com/Kapeli/Dash-User-Contributions).
