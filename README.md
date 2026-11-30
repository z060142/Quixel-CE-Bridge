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
- **No Bridge running?** Use **Import Bridge JSON** and pick a downloaded
  Megascans `.zip` or an export `.json`.

The panel is at **Tools > Megascans > Quixel CE Bridge**. The same actions
are also in the Tools menu as `QuixelCEBridge: ...` commands:

| Command | Does |
|---|---|
| Start Listening / Stop Listening | Turn the live link on or off |
| Import Bridge JSON | Import a `.zip` or `.json` by hand |
| Status | Print the paths the plugin is using |

## Settings

Edit `QuixelCEBridge\config.json`, then restart Sandbox. The defaults work;
these are the ones worth knowing:

| Key | Default | What it does |
|---|---|---|
| `port` | `24981` | Port for Bridge. Must match Bridge's setting |
| `fab_port` | `31337` | Port for Fab. `0` turns it off |
| `auto_start` | `true` | Start listening when Sandbox starts |
| `output_subdir` | `Objects/Megascans` | Where imports go inside your assets folder |
| `assets_root` | auto | Your project's assets folder. Set it if the plugin picks the wrong one |
| `rc_exe` | auto | Path to `rc.exe`. Set it if the plugin can't find it |
| `texture.output_resolution` | `original` | Or a size such as `2048`, `4096` |
| `texture.normal_is_opengl` | `true` | Flip the normal map's green channel. Fab sets this per asset |
| `texture.bake_ao_into_diffuse` | `false` | Bake ambient occlusion into the diffuse texture |
| `geometry.import_lods` | `true` | Import LODs |
| `geometry.physicalize` | `no` | `no` = no collision, full-detail mesh. `default` = collision, but very dense meshes are cut down |
| `geometry.max_cgf_verts` | `100000` | Vertex limit for meshes with collision |
| `material.plant_shader` | `Illum` | `Vegetation` is recommended for plants |
| `material.surface_pom` | `false` | Parallax occlusion mapping on surfaces |
| `placement.place_in_level` | `false` | Drop new 3D assets in front of the camera |
| `placement.apply_surface_to_selection` | `true` | Assign imported surfaces to the selection |
| `stage_dir` | `user` | Where temporary files are built: `user`, `temp`, or a full path |

## Troubleshooting

| Problem | Fix |
|---|---|
| `cannot listen on 127.0.0.1:24981` | Another program has the port. Change `port` in `config.json` and in Bridge |
| Nothing happens after Export | Run **Start Listening**. Closing Bridge stops the listener |
| `rc.exe NOT FOUND` | Set `rc_exe` in `config.json` |
| `texproc.exe NOT FOUND` | The `bin` folder is missing. Copy the plugin folder again |
| Assets go to the wrong folder | Set `assets_root` to your project's assets folder |
| `unsupported mesh format` | Set Bridge's geometry format to FBX |
| Mesh is empty or about 1 KB | Lower `geometry.max_cgf_verts`, or export a lower-detail tier |
| Raw mesh loses detail | Set `geometry.physicalize` to `no`. The mesh will have no collision |
| `could not move ... into the asset folder` | The old file is open in the editor. Close it and import again |
| `request file is missing` | Set `stage_dir` to a short path such as `C:\qceb` |
| Mesh has no material | Check that `<name>.mtl` sits next to the `.cgf` |
| Panel is missing | Run `Editor\Python\windows\python.exe -m pip install PySide2` |
| Fab live import fails | Download the asset as files and use **Import Bridge JSON** |

Still stuck? [Open an issue](https://github.com/z060142/Quixel-CE-Bridge/issues)
and attach `QuixelCEBridge\quixel_ce_bridge.log`.

## Credits

Texture conversion uses
[Cryengine-Texture-Processor](https://github.com/z060142/Cryengine-Texture-Processor).
