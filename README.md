# Hold the Orbit

**A 2D arcade space shooter written in pure Java (Swing + Graphics2D), with no external libraries.**

Alien invaders are heading for Earth and your ship is the last line of defense. Survive wave after wave, take down bosses, collect power-ups, and before each match **write your own WHEN → THEN rules** that change how the game reacts while you play.

![Java](https://img.shields.io/badge/Java-17%2B-orange)
![UI](https://img.shields.io/badge/UI-Swing%20%2F%20Graphics2D-blue)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)

> A team project, developed as the final project for the Object-Oriented Programming course, University of Rijeka.

---

## Screenshots

| Main menu | Rule configuration | Gameplay |
|---|---|---|
| ![Menu](docs/menu.png) | ![Rules](docs/rules.png) | ![Gameplay](docs/gameplay.png) |

---

## Features

- **Arcade gameplay:** your ship moves up and down on the left side and fires automatically.
- **Four enemy types**
  - **Standard:** a basic invader.
  - **Armored:** takes several hits, shoots back, and its sprite shows the damage.
  - **Mini:** small, fast shooters released by the boss.
  - **Boss:** appears every 5th wave, patrols, fires and spawns minis. It drops a power-up when destroyed.
- **Adaptive waves:** a difficulty controller adjusts each new wave based on how well you are doing.
- **Power-ups:** Shield, Alien Freeze and Enhanced (spread) Weapon, each active for a limited time.
- **Custom rule engine:** combine up to three *WHEN → THEN* rules before the match.

  | WHEN (trigger) | THEN (effect) |
  |---|---|
  | Kill streak of *N* | Gain a shield (*N* hits) |
  | Health drops to *N* | Heal *N* health |
  | An alien crosses halfway | Freeze all aliens |
  | A boss is on screen | Wipe all aliens |
  | | Spawn a boss |

- **High scores:** the top 5 scores are saved to a text file between sessions.
- **Pause menu, animated sprites, music.**

---

## Controls

| Key | Action |
|---|---|
| `↑` / `W` | Move up |
| `↓` / `S` | Move down |
| *(automatic)* | Fire |
| `P` / `Esc` | Pause / resume |
| Mouse | Menus and rule configuration |

The game ends when your health reaches zero or an alien reaches Earth.

---

## Requirements

- **Java JDK 17 or newer** (developed and tested with JDK 21)
- Any operating system with a desktop environment (Linux, Windows, macOS)

Check your version:

```bash
java -version
javac -version
```

---

## Build and run

```bash
git clone https://github.com/nanbont/hold-the-orbit.git
cd hold-the-orbit
javac -d out $(find src -name "*.java")
java -cp out holdtheorbit.Main
```

> **Important:** run the game from the project root folder. Images, sounds and the high-score file are loaded with paths relative to it (`resources/...`).

On Windows (PowerShell):

```powershell
javac -d out (Get-ChildItem -Recurse src -Filter *.java).FullName
java -cp out holdtheorbit.Main
```

---

## Project structure

```
hold-the-orbit/
├── resources/            sprites, sounds, background, highscores.txt
└── src/holdtheorbit/
    ├── Main.java         entry point
    ├── core/             window, game loop, drawing panel, keyboard input
    ├── gui/              screens (menu, rules, game), buttons, screen manager
    ├── entities/         ship, aliens, projectiles, power-ups
    ├── components/       weapons and shield
    ├── upgrades/         timed power-up effects
    ├── waves/            waves, enemy factory, difficulty controller
    ├── combat/           collision handling
    ├── rules/            rule engine: triggers, effects, options, catalog
    ├── score/            high-score storage
    ├── audio/            music playback
    ├── exceptions/       custom checked exceptions
    ├── interfaces/       Movable, Damaging, Destructible, Shooter, ...
    └── util/             vectors, animation, entity manager, resource loading
```

---

## Object-oriented design

| Concept | Where it is used |
|---|---|
| **Encapsulation** | Private state with controlled access (`Vector2D`, `Shield`, `Alien` health) |
| **Immutability** | `WaveParameters`, `GameState`, `ScoreEntry` |
| **Abstraction** | Abstract `Entity`, `Alien`, `Projectile`, `Weapon`, `Upgrade`, `Wave`, `Screen` |
| **Inheritance** | Alien, projectile, weapon, upgrade, wave and screen hierarchies |
| **Polymorphism** | One `update()` / `render()` loop for every entity; the rule engine calls `isMet()` / `apply()` on any trigger or effect |
| **Interfaces** | `Movable`, `Damaging`, `Destructible`, `Shooter`, `Trigger`, `Effect`, `InputSource` |
| **Generics** | `EntityManager<T extends Entity>` |
| **Composition** | The ship *has a* weapon and shield; a power-up *has an* upgrade; a rule *has a* trigger and an effect |
| **Custom exceptions** | Checked hierarchy: `GameException` → `AssetLoadException`, `InvalidRuleException` |

**Design patterns**

- **Template Method:** `Alien` and `Upgrade` define the steps; subclasses fill in the details.
- **Strategy:** weapons can be swapped at runtime (standard ↔ spread).
- **Factory / Factory Method:** `EnemyFactory`, `ScreenFactory`, and each rule option's `build()`.
- **State:** `ScreenManager` switches between menu, rules and game screens.

**SOLID principles**

- **Single Responsibility:** collisions, waves, input, scores and sound each live in their own class.
- **Open/Closed:** a new trigger or effect is a new class plus one line in `RuleCatalog`.
- **Interface Segregation:** small, focused interfaces; the ship implements only what it needs.
- **Dependency Inversion:** the ship depends on the `InputSource` interface, not on the keyboard class.

---

## Future work

- Unmodifiable views for internal lists (`EntityManager`, `HighScoreStore`)
- A lambda in place of the mini-alien producer class
- On-screen error messages when assets fail to load
- Unit tests for the rule engine and collision logic

---

## Authors

Hold the Orbit is a team project by:

- **Nanbon Tadele Alemu** ([@nanbont](https://github.com/nanbont))
- **Adonay Samson Gebrewold** ([@donnie2444](https://github.com/donnie2444))

---

## Contributing

Anyone is welcome to clone, reproduce, run and build on this project.

1. Fork the repository and clone your fork.
2. Create a branch for your change: `git switch -c my-feature`
3. Compile and run the game to check that everything works (see **Build and run**).
4. Commit, push your branch, and open a pull request.

Ideas, bug reports and improvements are welcome through GitHub issues.

---

## License

Released under the [MIT License](LICENSE): free to use, copy, modify and share, with credit to the authors.