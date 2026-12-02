# Expanded Build View (Continued)

A clean-room Europa Universalis V (`1.4.*`) UI mod that displays always-visible **Control %** and **Market Access %** indicators on every location row in the Build in Location view, while preserving all 1.4.9 profit, production efficiency, RGO, and auto-expand functionality.

## Credits & Permission

Continued for EU5 `1.4.*` with permission from **LazyIcarus**, creator of the original **Expanded Build View** (`3610757528`). All GUI code in this repository is rebuilt from scratch against EU5 `1.4.9` vanilla `build_location_lateralview.gui`.

If the original author returns and wishes to take over, merge, or have this page taken down, please leave a comment and I will comply immediately.

## What Was Fixed & Improved for 1.4

- **Fixes `"default"` profit bug & RGO builder issues**: Built directly on EU5 `1.4.9` `template build_location_entry`, keeping all updated 1.4 profit, income-to-owner, production efficiency, building level, RGO icon, and RGO builder bindings.
- **Always-visible Control % & Market Access %**: Displays compact Control and Market Access pie gauges + percentages (with full vanilla tooltips and `current_control` sort highlighting) across all building types.
- **Minimal-footprint override**: Overrides only `template build_location_entry` via `in_game/gui/zz_h2o_expanded_build_view.gui`.

## Publishing

1. Replace placeholders in `steam_upload.vdf.template` and save as `steam_upload.vdf` (ignored by git).
2. Upload via Paradox Launcher or `steamcmd +login <user> +workshop_build_item steam_upload.vdf +quit`.

## Steam Workshop & Links

- Steam Workshop: https://steamcommunity.com/sharedfiles/filedetails/?id=3849137947
- GitHub Repository: https://github.com/wangyufeng0615/eu5-expanded-build-view
- Original Mod by LazyIcarus: https://steamcommunity.com/sharedfiles/filedetails/?id=3610757528

## License

MIT License (see [LICENSE](LICENSE)).
