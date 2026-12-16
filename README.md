# py-colored-pipe-planner

Factorio 2.1 pY compatibility fork of Color Coded Pipe Planner by asher_sky.

[Factorio Mod Portal](https://mods.factorio.com/mod/py-colored-pipe-planner) · [Original mod](https://mods.factorio.com/mod/color-coded-pipe-planner)

## Development

The game package lives in `mod/`. Python 3 and Lua 5.2 are used for validation.

```sh
python3 scripts/check.py
python3 scripts/build.py
```

The ZIP is written to `dist/`. Install it in a separate Factorio 2.1 test mod directory for in-game testing. The CI checks metadata, ZIP layout and Lua syntax. Factorio itself is not distributed with this repository.

## Releases

Update `mod/info.json` and `mod/changelog.txt`, commit the changes, and push a matching `v<version>` tag. The release workflow validates and builds the ZIP, then attaches it to a GitHub release. Portal upload runs only when the repository variable `FACTORIO_AUTO_PUBLISH` is set to `true` and the `FACTORIO_UPLOAD_API_KEY` secret is configured in the `factorio-portal` environment. Configure environment protection as desired. Never commit the key. An already published version is rejected.

## Save migration

Back up the save and blueprint library first. Disable the original mod and enable this fork before loading. Keep the same dependencies and startup settings. The planner requires pY Colored Pipes. Keep player settings when switching from Color Coded Pipe Planner. Test the planner on a copy of the save before continuing. Save the migrated game under a new name before replacing any old save.

See [NOTICE.md](NOTICE.md) and [LICENSE](LICENSE) for attribution and license terms.
