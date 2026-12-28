# Parity with Extra Player Renderer

Upstream: [TartaricAcid/ExtraPlayerRenderer](https://github.com/TartaricAcid/ExtraPlayerRenderer),
branch `1.20`, commit `88ddee0`, MIT.

| Upstream | Here |
|---|---|
| Your player on the HUD, 80 pixels per block, turned 5 degrees | The same |
| Position 50, 320 from the top left | 50 from the left and 40 above the bottom: the same place on a 360 pixel high screen |
| Any position, also fully off the screen | The head always stays reachable: the feet stay on the screen, at most 1.5 blocks below it |
| `Alt + P` editor: left drag turns, right drag moves, wheel sizes (8 to 360), `Alt + R` resets | The same. `Alt + R` keeps the corner |
| Editor saves on close to `config/extra_player_renderer.json` | Saves on close to the mod's config |
| Editor pauses a singleplayer game | The same |
| Head turns and looks up and down, body twists | The head turns and looks as yours does (`Ui.entity_ex`). The body stands at the set turn and does not twist |
| Sizes above 284 pixels per block show the whole player | Cut at the box edge: Marrow draws entities in a box of at most 512 pixels |
| Visible under `F3` and behind menus and chat | The same |
| Player with a changed scale attribute is drawn larger | Drawn at normal size |

## Better than the original

| What | Proof |
|---|---|
| Position is measured from a screen corner, so it does not move with the window size or GUI scale. Upstream stores `pos_x`/`pos_Y` from the top left, 320 down, below a 270 pixel high screen's edge (`ConfigPOJO.getInstance`) | test "the doll keeps its corner at every window size and GUI scale" |
| An empty or broken config falls back to the defaults. Upstream reads it with `Gson.fromJson` and uses the result without a check, which is `null` for an empty file (`ConfigFileManager`, `RenderScreen`) | test "a position far outside still leaves the head on the screen, and bad values are ignored" |
