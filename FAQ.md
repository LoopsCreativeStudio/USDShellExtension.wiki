# FAQ

Short answers. Symptoms and detailed fixes are in [Debug & FAQ](https://github.com/LoopsCreativeStudio/USDShellExtension/blob/main/docs/debug.md).

### Windows says "Unknown publisher" when I run the setup

The setup `.exe` is not code-signed yet (see [#21](https://github.com/LoopsCreativeStudio/USDShellExtension/issues/21)). Check the download against the `.exe.sha256` file published with the release:

```powershell
(Get-FileHash .\UsdShellExtension-vX.Y.Z-u25.08-p3.12-setup.exe -Algorithm SHA256).Hash
Get-Content .\UsdShellExtension-vX.Y.Z-u25.08-p3.12-setup.exe.sha256
```

### Do I need USD, Python or the NVIDIA SDK installed?

No. The setup bundles the OpenUSD and Python runtime. The SDK is only needed to build from source.

### Can I deploy it silently on many machines?

Yes: `setup.exe /S`, as Administrator or SYSTEM. See [Deployment Recipes](Deployment-Recipes) and the [Runbook](https://github.com/LoopsCreativeStudio/USDShellExtension/blob/main/docs/runbook.md#deploying-to-multiple-machines).

### The setup returned 3010

Installed successfully; a file still in use is replaced at the next reboot. Treat it as a success with a pending reboot.

### The taskbar disappeared for a moment during the install

The installer restarts Windows Explorer to release the extension DLLs, then brings it back. When it runs as SYSTEM, it only restarts Explorer in its own session and leaves logged-in users alone.

### The preview pane is black or white

See [3D Preview pane is black](https://github.com/LoopsCreativeStudio/USDShellExtension/blob/main/docs/debug.md#3d-preview-pane-is-black). A preview pane turning white after a click inside the viewport was fixed in 1.10.x: update to the latest release.

### My .usd files open with another application

A personal file association takes priority. Reset it in **Settings, Apps, Default apps, Choose defaults by file type**, see the [Runbook](https://github.com/LoopsCreativeStudio/USDShellExtension/blob/main/docs/runbook.md#file-associations).

### Where are the logs?

- Setup: `%TEMP%\UsdShellExtension_setup.log` (`C:\Windows\Temp\` when run as SYSTEM).
- Uninstall: `%TEMP%\UsdShellExtension_uninstall.log`.
- Runtime errors: **Event Viewer, Windows Logs, Application**, source `USD Shell Extension`.

### Which licenses apply?

The extension source code is MIT. Bundled third-party components keep their own licenses; their texts are installed in the `licenses` folder of the install directory and listed in [NOTICE.txt](https://github.com/LoopsCreativeStudio/USDShellExtension/blob/main/NOTICE.txt).
