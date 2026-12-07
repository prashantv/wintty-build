# wintty-build

GitHub Actions builds of [wintty](https://github.com/deblasis/wintty) for
Windows x64 and ARM64. The binaries are unsigned.

[Build new version](../../actions/workflows/build.yaml): run the workflow
with a wintty tag (e.g. `w1.0.0-rc.9`). The workflow:

1. checks out the tag and uses the Zig and .NET versions that tag pins
   (`build.zig.zon`, `global.json`)
2. builds libghostty (`zig build -Dapp-runtime=none -Doptimize=ReleaseFast -Dcpu=baseline`)
3. publishes the NativeAOT app (`dotnet publish -c Release -r win-<arch>`)
   on `windows-2022` (ARM64 is cross-compiled; the VS 2026 images reject
   the clang bundled with older Zig releases)
4. creates a release with the same name as the tag, with these assets:
   - `wintty-<tag>-windows-<arch>.zip`: the app; unzip and run `Wintty.exe`
   - `wintty-<tag>-windows-<arch>-symbols.zip`: the PDBs
   - `SHA256SUMS`

If you run it again for the same tag, it replaces the existing release's
assets.

## Patches

These builds are not byte-for-byte upstream. The workflow applies these
patches to the checked-out source, and fails if a patch no longer applies:

- **`accent-color` sets the pane border.** Upstream draws the active-pane
  border and the selected-tab stroke in `cursor-color` and ignores
  `accent-color` there, though the setting's own description says it
  covers the focus border. With the patch, `accent-color` wins when set,
  so the border can differ from the cursor, and is used exactly as written:
  upstream's 3:1 contrast floor still applies to the cursor-color
  fallback but not to an explicit `accent-color`, so dim borders such as
  WezTerm's `#444444` work. When it is unset, behaviour is unchanged.
- **ARM64 only: function sections for libghostty.** Without them MSVC's
  ARM64 linker fails with `LNK1322` (Cortex-A53 erratum 843419 fixup).

## Notes

- NuGet restore is unlocked: wintty's committed `packages.lock.json` files
  cover only `win-x64` and pin SDK-implicit packages to the SDK patch they
  were generated with.
- Wintty needs a GPU with DirectX 12 feature level 12.0.
