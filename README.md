# Sparkle MiEx fixes

World Importer reads the main branch of this public repository first and uses [Bram’s files](https://github.com/BramStoutProductions/MiEx/tree/main/builtin_files) for remaining paths. Restart Blender with online access enabled and open World Importer to pick up changes.

## Publish a temporary fix

1. Copy just the affected file into the same path under `builtin_files/`. Sparkle accepts JSON under `base_resource_pack/builtins/` and `base_resource_pack/translation/`, plus `base_resource_pack/miex_block_tints.json` and `base_resource_pack/miex_patches.json`.
2. For a temporary override, find the file in [Bram’s tree](https://api.github.com/repos/BramStoutProductions/MiEx/git/trees/main?recursive=1). Copy its blob `sha` and add an entry to `upstream.json` in this repo’s root. Use the path without `builtin_files/`. Commit both files together.
3. When the upstream file changes, Sparkle skips the pinned fix and logs the change. Review Bram’s version before removing the fix and its entry or updating the pin. Any change to that file triggers the switch, even an unrelated edit. An unpinned override wins until removed.

Example entry for `upstream.json`

```json
{
  "base_resource_pack/builtins/minecraft/blockstates/sign.json": "d154f454601fa2dce5bfff3ba9bba657900fef3b"
}
```

## Add a resource pack

Use `builtin_files/sparkle_packname/pack.mcmeta` and the usual `assets/` tree in that folder. Use a unique lowercase pack name. Sparkle supports JSON, PNG and mcmeta files up to 32 MiB each. Packs load in alphabetical order below user packs. Publish only content you have permission to distribute.

Only Sparkle understands the pin file. Standalone MiEx uses first-repository priority for all matching paths.
