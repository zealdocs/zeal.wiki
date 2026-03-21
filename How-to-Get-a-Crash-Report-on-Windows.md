> [!NOTE]
> A crash report helps developers understand what Zeal was doing at the moment it crashed. Start with the simplest method and only go further if asked.

---

## Method 1: Event Viewer

Event Viewer is built into Windows and requires no setup. It may not always contain enough detail, but it is a good first step.

1. Press `Win+R`, type `eventvwr`, and press Enter.
2. In the left panel, expand **Windows Logs** → click **Application**.
3. Look for a recent **Error** entry with `zeal.exe` or `Application Error` as the source.
4. Click the entry and copy all the text from the **General** tab.
5. Paste it into your bug report.

If the output is too vague (e.g. just a memory address with no context), proceed to Method 2.

---

## Method 2: Crash Dump

Windows can automatically save a crash dump file when Zeal crashes. You can then attach it to the bug report for developers to analyze.

### Step 1: Enable Crash Dump Collection

Create a file named `enable-zeal-crash-dumps.reg` with the following contents and double-click it. Click **Yes** when prompted by UAC.

```reg
Windows Registry Editor Version 5.00

; Enables automatic crash dump collection for Zeal on Windows.
; Dumps are saved to %LOCALAPPDATA%\CrashDumps
; (e.g. C:\Users\<you>\AppData\Local\CrashDumps).
;
; To disable, delete the registry key:
;   HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps\zeal.exe

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps\zeal.exe]
"DumpType"=dword:00000002
"DumpCount"=dword:00000003
```

> **Note:** This requires administrator rights, which is why Windows asks for confirmation.

### Step 2: Reproduce the Crash

Launch Zeal and do whatever causes it to crash. If it crashes on startup, simply launching it is enough.

### Step 3: Find and Attach the Dump File

Open File Explorer and navigate to:

```
%LOCALAPPDATA%\CrashDumps
```

You should see a file named something like `zeal.exe.1234.dmp`. Compress it into a `.zip` archive before attaching, as dump files can be very large. If the zip is still too large for GitHub (25 MB limit), upload it to a file sharing service such as Google Drive or OneDrive and share the link in your bug report.

### Troubleshooting

- **The `CrashDumps` folder is empty.**

  Crash dumps are only saved for crashes that happen after the process starts. If Zeal fails to start entirely, first try installing the [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) — a missing runtime is a common cause of startup failures. If that does not help, no dump will be created for this kind of crash — the Event Viewer output from Method 1 is the best available information. Also make sure you ran the `.reg` file with administrator rights (UAC prompt should have appeared).

- **I don't see any Error entry in Event Viewer.**

  Filter by **Error** level and set the time range to the last hour. Also check **Windows Logs** → **System**.

---

## Advanced: Analyzing the Dump Yourself

If you are comfortable with developer tools and want to inspect the dump before filing a report, you can do so with either WinDbg or Visual Studio.

### WinDbg

Install **WinDbg** from the [Microsoft Store](https://apps.microsoft.com/detail/9pgjgd53tn86) (free) or as part of the [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/).

1. Open WinDbg.
2. Go to **File** → **Open dump file** and select the `.dmp` file.
3. Wait for symbols to load (WinDbg downloads them automatically from Microsoft's servers).
4. In the command box at the bottom, type `!analyze -v` and press Enter.
5. Once complete, type `.ecxr` and press Enter, then `kv` and press Enter.
6. Copy the full output and paste it into your bug report.

### Visual Studio

If you have Visual Studio installed, you can open the `.dmp` file directly:

1. Go to **File** → **Open** → **File** and select the `.dmp` file.
2. On the summary page that opens, click **Debug with Native Only** under the Actions section.
3. Visual Studio will load the crash context. Open the **Call Stack** window (**Debug** → **Windows** → **Call Stack**) and copy its contents.
