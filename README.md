# Extra Player Renderer (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Extra Player Renderer in the game](./docs/cover.webp)

![look](./docs/look.webp)

![up](./docs/up.webp)
<!-- /pictures -->

Draws your own character on the HUD, like a paper doll. It walks, sneaks, swims and wears what
you wear. For Minecraft `26.4.1` with [Marrow](https://marrowmc.com), written in Blood. Client
only: it works on any server.

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [TartaricAcid/ExtraPlayerRenderer](https://github.com/TartaricAcid/ExtraPlayerRenderer)
> (branch `1.20`, commit `88ddee0`, MIT). It is not made by, endorsed by, or affiliated with the
> upstream author or Mojang Studios. It was written new in Blood after the behaviour of the
> upstream mod.

## Use

Press `Alt + P` to open the editor:

| Input | What |
|---|---|
| Left drag | Turn the doll |
| Right drag | Move it |
| Mouse wheel | Change its size |
| `Alt + R` | Back to the first position, size and turn |
| `Esc` | Close and save |

The mod's config button has the same values, and the screen corner they are measured from.

The doll's head turns and looks up and down as yours does. `F1` hides it. Chat, `F3` and menus are
drawn over it. [`PARITY.md`](./PARITY.md) has the full comparison.

## Better than the original

- **The doll stays in its corner.** The original stores pixels from the top left. With its first
  values the legs are below the screen at 1920x1080 with GUI scale 4.

## Install

In the Marrow launcher, or `marrow add extraplayerrender`.

## Status

Its in-game test, [`tests/e2e/extraplayerrender.json`](./tests/e2e/extraplayerrender.json), passes in the real Minecraft 26.4.1.

Tested with the Marrow test host and a short fuzz run. The game test covers the doll, its head, armour, `F3`, chat and
its size and place from the config. It leaves out the `Alt + P` editor, other GUI scales and swimming.

## License

Port code: MIT ([`LICENSE`](./LICENSE)). Upstream texts: MIT
([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
