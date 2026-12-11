<div align="center">

# CITY SURVIVAL

**Explore the city. Collect resources. Fight to survive.**

![Java](https://img.shields.io/badge/Java-17%2B-E76F00?style=for-the-badge)
![Swing](https://img.shields.io/badge/GUI-Java%20Swing-6366F1?style=for-the-badge)
![Game](https://img.shields.io/badge/Game-2D%20Survival-7C3AED?style=for-the-badge)

[Gameplay](#gameplay) · [Controls](#controls) · [Getting started](#getting-started) · [Project structure](#project-structure)

</div>

## Overview

City Survival is a desktop survival game built with Java Swing. Players explore a tile-based city, collect food and weapons, manage health and inventory, and encounter moving enemies. The game combines object-oriented programming, graphical interfaces, keyboard input and file-based persistence.

## Gameplay

| Mechanic | Description |
| --- | --- |
| Exploration | Tile-based city map with a scrolling camera |
| Combat | Randomly moving enemies and two weapon levels |
| Resources | Three types of food/healing items |
| Player status | Inventory and health (HP) display |
| Persistence | Save and restore game progress |
| Game flow | Restart, victory and game-over dialogs |

## Controls

| Key | Action |
| --- | --- |
| Arrow keys | Move |
| 1 / 2 | Equip weapons |
| 3 / 4 / 5 | Use food items |
| F5 | Save game |
| F9 | Load game |

## Getting started

**Requirements:** JDK 17 or newer.

Clone the repository:

```bash
git clone https://github.com/sarapetro/city-survival-java.git
cd city-survival-java
```

Compile and run from the project root (Linux, macOS or Git Bash):

```bash
mkdir -p out
javac -d out src/citysurvival/*.java
java -cp out citysurvival.Main
```

<details>
<summary>Windows PowerShell instructions</summary>

```powershell
New-Item -ItemType Directory -Force out
javac -d out src/citysurvival/*.java
java -cp out citysurvival.Main
```

</details>

## Project structure

```text
city-survival-java/
├── assets/
├── src/
│   └── citysurvival/
├── map.txt
├── README.md
└── .gitignore
```

## Technical concepts

- Java and object-oriented programming
- Swing-based graphical user interface
- Keyboard-driven interaction
- Tile-based rendering and camera scrolling
- Inventory and combat state management
- File-based save and load functionality

---

<div align="center">

[Back to top](#city-survival) · [GitHub profile](https://github.com/sarapetro)

</div>
