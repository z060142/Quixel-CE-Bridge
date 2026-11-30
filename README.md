# QuixelCEBridge

Send Megascans assets from **Quixel Bridge** or **Fab** straight into
**CRYENGINE 5.7 Sandbox**. Click Export, get ready-to-use `.cgf` meshes
(with LODs), `.dds` textures and `.mtl` materials in your project.

## Install

1. Copy the `QuixelCEBridge` folder to `<engine root>\Editor\Python\plugins\`.
2. Start Sandbox.

The console prints `[QuixelCEBridge] listening for Quixel Bridge / Fab on ...`
when it is ready. Nothing to build.

## Connect Bridge or Fab

**Quixel Bridge** — in **Export Settings**:

| Setting | Value |
|---|---|
| Export to | Custom Socket |
| Host / Port | `127.0.0.1` / `24981` |
| Geometry format | FBX (Binary) |

**Fab** — export with **Custom (Socket Port)**. The default port `31337`
already works.

## Use

Click **Export** in Bridge or Fab. The assets appear in your project under
`Objects/Megascans/`.

- **3D assets and plants**: drag them in from the Asset Browser.
- **Surfaces**: assigned to whatever you have selected in the level.
- **No Bridge running?** Use the panel's **Import** button and pick a
  downloaded Megascans `.zip` or an export `.json`.

## Panel

**Tools > Megascans > Quixel CE Bridge** has everything: start / stop
listening, settings, manual import, diagnostics and the log. If an import
fails, the reason is in the log there.

No panel? Run `Editor\Python\windows\python.exe -m pip install PySide2`
and restart Sandbox.

Stuck? [Open an issue](https://github.com/z060142/Quixel-CE-Bridge/issues)
and attach `QuixelCEBridge\quixel_ce_bridge.log`.

## Credits

Texture conversion uses
[Cryengine-Texture-Processor](https://github.com/z060142/Cryengine-Texture-Processor).
