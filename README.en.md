<p align="center"><a href="README.md">Español</a> · <b>English</b></p>

<a href="https://virtuanista.github.io/retro-fantasy-shooter/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/hero-oscuro.webp">
    <img src="docs/hero-claro.webp" width="100%" alt="Screenshot of Retro Fantasy Shooter running in the browser">
  </picture>
</a>

<div align="center">

# Retro Fantasy Shooter

**An 8-bit style horizontal shoot'em up you play in the browser.**

[![Play](https://img.shields.io/badge/Play-in_the_browser-2ea44f?style=flat-square)](https://virtuanista.github.io/retro-fantasy-shooter/)
[![MIT License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
![Canvas 2D](https://img.shields.io/badge/Canvas_2D-e34c26?style=flat-square&logo=html5&logoColor=white)
![Web Audio](https://img.shields.io/badge/Web_Audio-ff6f00?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black)

</div>

Art rasterized from code and chiptune music generated from seeds, with no dependencies at all: one `index.html` and you're playing. This is an **original** game: its name, ship, enemies, bosses, stages, art and music are all its own, and it uses no external assets. The menus are in Spanish.

> **Inspired by** *Fantasy Zone* (Sega, 1986) and its Game Gear version: it shares the style of play
> (reversible horizontal scrolling, bases to destroy, coins and an upgrade shop).
> It is a non-profit fan project and is not affiliated with Sega. All the code, art and music
> in this repository are original. *Fantasy Zone* is a trademark of SEGA Corporation.

## Play

- **In the browser:** go to **[virtuanista.github.io/retro-fantasy-shooter](https://virtuanista.github.io/retro-fantasy-shooter/)**.
- **Offline:** download the repository and double-click `index.html`. No server, connection or installation needed.

Destroy the 6 bases in each zone to make the boss appear, collect the coins enemies drop and spend them at the shop balloons on engines, weapons, bombs and extras. Careful: each purchase makes the next one more expensive.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/capturas/titulo.png" width="100%" alt="Title screen"><br><sub>Title screen</sub></td>
    <td width="50%" align="center"><img src="docs/capturas/bosque.png" width="100%" alt="Bosque Orgánico"><br><sub>Zone 1: Bosque Orgánico (Organic Forest)</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs/capturas/ignea.png" width="100%" alt="Mundo Ígneo"><br><sub>Zone 2: Mundo Ígneo (Fire World)</sub></td>
    <td width="50%" align="center"><img src="docs/capturas/glacial.png" width="100%" alt="Mundo Glacial"><br><sub>Zone 3: Mundo Glacial (Ice World)</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs/capturas/nubes.png" width="100%" alt="Mundo de Nubes"><br><sub>Zone 5: Mundo de Nubes (Cloud World)</sub></td>
    <td width="50%" align="center"><img src="docs/capturas/jefe.png" width="100%" alt="Cinder Wheel"><br><sub>Boss: Cinder Wheel</sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="docs/capturas/mosaico.png" width="100%" alt="The game's zones"><br><sub>The game's zones</sub></td>
  </tr>
</table>

## Controls

| Action | Keyboard | Gamepad |
| --- | --- | --- |
| Move (8 directions) | WASD (or arrow keys) | D-pad / stick |
| Main shot | Space (or Z) | A / RB |
| Bomb | Left click (or X) | B / X / LB |
| Flash Burst | Right click (or C) | Y |
| Quick equipment | E / Tab | Select |
| Pause | Enter / P | Start |

Keys can be remapped in **Opciones → Controles** (Options → Controls). Opciones is also where you set the volume, scale and full screen. High scores are saved in `localStorage`.

## Features

| Zone | Name | Boss |
| --- | --- | --- |
| 1 | Bosque Orgánico (Organic Forest) | Maw Engine: a mouth that opens as a window of vulnerability |
| 2 | Mundo Ígneo (Fire World) | Cinder Wheel: rings of bullets and three orbiting cores |
| 3 | Mundo Glacial (Ice World) | Frost Hydra: three heads and charges |
| 4 | Mundo Acuático (Water World) | Abyss Leviathan: frontal weak spot, charges and parabolic bullets |
| 5 | Mundo de Nubes (Cloud World) | Storm Flock: two waves and then the Eye, with an increasing rate of fire |
| 6 | Mundo Desértico (Desert World) | Dune Behemoth: armored, with a head that is vulnerable when it peeks out, and mortars |
| 7 | Zona Final (Final Zone) | Core Colossus: bursts, a spiral and a charge followed by an opening |
| Final stage | Núcleo Abisal (Abyssal Core) | All 7 bosses again (faster) and then **Abyssal Crown**: 3 phases and a final destruction sequence |

Each zone has its own hazards: lava or sand geysers, icicles, rising mines and lightning bolts.

The shop has 16 items in 4 categories, each with its own inflation:

| Category | Items |
| --- | --- |
| Motores (Engines) | Feather Fins · Ion Jet · Turbo Core · Comet Drive |
| Armas (Weapons) | Rear Shot · Fan Shot · Beam Laser · Seeker Shot |
| Bombas (Bombs) | Twin Drop · Nova Bomb · Twin Rockets · Mega Bomb |
| Especial (Special) | Shield · Flash Burst · Auto Shot · Extra Ship |

## How it works

- **Not a single image or audio file**: sprites are rasterized from code at startup, and the music is a chiptune sequencer that generates each song from a seed.
- **Circular world**: each zone is a horizontal loop (*wrap-around*), so you can fly in both directions without ever reaching the end.
- **Simulation separate from drawing**: the logic runs at 60 Hz with a fixed step and does not depend on rendering, so the tests play entire games in Node, without a browser.
- **A bot beats the game**: in the tests, an invincible bot completes all 7 zones, the final stage and the ultimate boss in about 24 minutes of simulated play.
- **Balance in a single file**: levels, enemies, bosses, prices and inflation are in `js/config.js`.

| File | Modules |
| --- | --- |
| `js/config.js` | **All the balance**: levels, enemies, bosses, prices and inflation, coins, hazards, music |
| `js/core.js` | Circular world (wrap-around) utilities and input (keyboard, gamepad, virtual) |
| `js/player.js` | PlayerController, PlayerCombat, PlayerHealth, WeaponSystem |
| `js/projectiles.js` | ProjectileSystem |
| `js/enemies.js` | EnemyController (8 families), EnemySpawner, EnemyBase |
| `js/bosses.js` | BossController and the 8 bosses |
| `js/economy.js` | CurrencySystem, EconomyManager, ShopInventory, EquipmentInventory |
| `js/stage.js` | StageManager, ShopController, HazardSystem |
| `js/game.js` | GameManager (states, menus, high scores, debugging) |
| `js/sprites.js`, `js/render.js` | Procedural art, HUDController and rendering |
| `js/audio.js` | Music and effects with Web Audio |
| `js/main.js` | Fixed-step loop at 60 Hz |

## Run locally

There is nothing to install or build: clone the repository and open `index.html`.

```bash
git clone https://github.com/virtuanista/retro-fantasy-shooter.git
```

**Debug mode** (`index.html?debug=1`, or `?debug=1&level=5` when served over HTTP). The state is in `window.__game`.

| Key | Effect |
| --- | --- |
| 1 | Destroy the bases |
| 2 | +10000 $ |
| 3 | Invincible |
| 4 | Kill the boss |
| 5 | Next zone |
| 6 | Final stage |
| 7 | Shop balloon |

### Tests

You need [Node.js](https://nodejs.org) (no dependencies to install).

```bash
node test/sim-test.js
```

Runs the real logic without a browser and makes 42 checks:

- An invincible bot completes all 7 zones, the final stage and the ultimate boss, winning in about 24 min of simulated play.
- A passive game ends in game over.
- The economy, the shop, the inventory and the bomb damage caps against bosses are tested.
- Movement, shots, bombs and the transition to the boss are tested.
- Balance: a mortal bot with very simple dodging beats zone 1 on 4 out of 5 seeds and buys upgrades.

```bash
node test/browser-test.js <output_folder> "file:///path/to/index.html" test/sim-test.js
```

Opens headless Chrome (at its default Windows path, `C:/Program Files/Google/Chrome/Application/chrome.exe`) and, using real key presses, starts the audio, goes through pause, equipment and the menus, buys and uses every weapon and every bomb, plays a full game while drawing the screen and checks that the high scores are still there after reloading. The result is zero exceptions in the console.

<details>
<summary><b>Acceptance requirements</b></summary>

| Requirement | Evidence |
| --- | --- |
| Move in 8 directions | Test [4] "8/8 directions" |
| Shoot in both directions | Test [4] |
| Use bombs | Test [4]: bombs fall. Test [3]: they consume uses |
| 6 bases per level | Test [1] |
| Destroying the bases triggers the boss | Tests [1] and [4] |
| Enemies give rewards | Test [4] |
| Coins can be collected | Test [1]: over $80,000 collected (varies from run to run) |
| The shop appears in the level | Tests [1] and [4] |
| All 4 types can be bought | Test [3] |
| Prices go up | Test [3]: 16/16 |
| Equipment selection ("EQ" item and E key) | Test [3] |
| Limited ammo or duration | Test [3]: Rear Shot and Fan Shot revert to the basic shot |
| Engines give speed | Test [3]: 1.35 → 3.0 |
| Bosses with distinct patterns | 8 bosses with their own logic. Test [1] |
| 7 levels | Test [1] |
| Final boss-rush stage | Test [1]: 15 bosses defeated |
| Game ends when all lives are lost | Test [2] |
| Progression from start to finish | Test [1]: money and difficulty grow by zone |

</details>

## Credits and license

Original code, art and music, released under the [MIT](LICENSE) license. *Fantasy Zone* is a trademark of SEGA Corporation; this project is not affiliated with Sega.

---

<div align="center">

Made by [Pepe Alvar](https://github.com/virtuanista)

</div>
