> [!NOTE]
> Most issues listed here are caused by upstream components (Qt, QtWebEngine, GPU drivers) and cannot be fixed in Zeal directly. Workarounds are provided where possible.

## Crash on startup on Windows (outdated Visual C++ runtime)

Zeal crashes on startup with no error message. This is often caused by an outdated or missing Microsoft Visual C++ Redistributable.

**Fix:** Install or reinstall the latest Visual C++ Redistributable:

```powershell
winget install --force Microsoft.VCRedist.2015+.x64
```

Or download it manually from [Microsoft](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).

See: [#1658](https://github.com/zealdocs/zeal/issues/1658)

## Crash on startup on Linux (`malloc(): invalid size`)

Zeal crashes immediately on launch with `malloc(): invalid size (unsorted)` or similar heap corruption errors. This is caused by GPU driver initialization (NVIDIA or Mesa/Intel) inside QtWebEngine/Chromium corrupting the heap before Zeal runs.

**Workaround:** Run Zeal with software rendering:

- `QT_OPENGL=software zeal`
- `QTWEBENGINE_CHROMIUM_FLAGS="--disable-gpu" zeal`

See: [#1769](https://github.com/zealdocs/zeal/issues/1769)

## Font rendering issues on Linux (Wayland / fractional scaling)

Fonts may appear blurry or garbled on Linux with Wayland and fractional display scaling.

**Workaround:** Run Zeal with:

```shell
QT_SCALE_FACTOR_ROUNDING_POLICY="RoundPreferFloor" zeal
```

To make it permanent, add the variable to the `Exec` line in your `.desktop` file or set it in your environment.

See: [#1656](https://github.com/zealdocs/zeal/issues/1656)

## HTTPS downloads fail behind an authenticated proxy

Docset index loads fine, but downloading docsets fails with "server replied: Forbidden". This is a known Qt bug when using HTTPS through a proxy that requires authentication.

**Status:** No workaround. Upstream Qt bug [QTBUG-55960](https://bugreports.qt.io/browse/QTBUG-55960).

See: [#666](https://github.com/zealdocs/zeal/issues/666)
