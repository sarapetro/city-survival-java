<div align="center">

<img src="assets/portfolio-banner.svg" alt="City Survival — Java 2D survival game" width="100%">

**Explore the city. Collect resources. Fight to survive.**

![Java](https://img.shields.io/badge/Java-17%2B-5B2A86?style=for-the-badge)
![Swing](https://img.shields.io/badge/GUI-Java%20Swing-BB2879?style=for-the-badge)
![OOP](https://img.shields.io/badge/OOP-5B2A86?style=for-the-badge)
![Game](https://img.shields.io/badge/2D%20Game-BB2879?style=for-the-badge)

[Gameplay](#02--gameplay) · [Map](#03--the-city-grid) · [Architecture](#04--architecture) · [Controls](#05--controls) · [Run locally](#07--run-locally)

</div>

---

## 01 / Survive the City

City Survival is a desktop survival game built with Java and Swing. Players navigate a tile-based city, collect resources, equip weapons and encounter moving enemies. The project brings together object-oriented design, graphical rendering, keyboard input, game state management and file I/O.

| Map dimensions | Weapon levels | Food types | Java classes |
| :---: | :---: | :---: | :---: |
| **40 × 25** | **2** | **3** | **14** |

## 02 / Gameplay

| Mechanic | Implementation |
| --- | --- |
| Exploration | Tile-based movement and scrolling camera |
| Combat | Encounters compare the equipped weapon's power with enemy weapon power |
| Inventory | Collect and equip weapons; collect and consume food |
| Health | Three healing options: +1 HP, +2 HP and full recovery |
| Victory | Defeat all enemies |
| Game over | Health reaches zero; restart or exit |
| Persistence | Save and restore selected game state through a text file |

## 03 / The City Grid

<div align="center">
<img src="assets/portfolio-map.svg" alt="A visualization of the original 40 by 25 map file" width="100%">
<p><em>Documentation visualization derived from map.txt, not a gameplay screenshot.</em></p>
</div>

The map is loaded from a text file. Each character represents a terrain tile or initial entity. Buildings and trees block movement. The renderer uses the original PNG sprites in the assets directory.

## 04 / Architecture

```mermaid
flowchart TD
 M[Main] --> S[StartMenu]
 M --> F[GameFrame]
 F --> G[GamePanel]
 F --> I[InventoryPanel]
 F --> C[CombatPanel]
 G --> T[TileMap]
 G --> E[Armiq]
 G --> N[Inventory]
 G --> P[PlayerStats]
 I --> N
 I --> P
 G --> GS[GameState]
 GS --> SL[SaveLoad]
 SL --> SF[savegame.txt]
 classDef plum fill:#2A1235,stroke:#8B5CF6,color:#FBCFE8
 classDef pink fill:#5B2A86,stroke:#EC4899,color:#FBCFE8
 class M,S,F,G,I,C plum
 class T,E,N,P,GS,SL,SF pink
```

| Class | Responsibility |
| --- | --- |
| Main / StartMenu | Launch the application and select new or saved game |
| GameFrame | Compose the game and inventory panels |
| GamePanel | Handle movement, pickups, encounters, camera and rendering |
| TileMap | Read the grid and determine walkable terrain |
| Armiq | Represent moving enemies |
| Inventory / PlayerStats | Manage resources, equipped weapons and HP |
| CombatPanel / InventoryPanel | Display combat feedback and inventory |
| GameState / SaveLoad | Store and read selected game state |
| GameStats / WeaponType | Track gameplay statistics and define weapon levels |

## 05 / Controls

| Key | Action |
| --- | --- |
| Arrow keys | Move |
| 1 / 2 | Equip weapons |
| 3 / 4 / 5 | Consume food |
| F5 | Save |
| F9 | Load |

## 06 / Save and Load

The game stores player coordinates, HP, equipped weapon, weapon ownership, a food counter, map ID and enemy coordinates in `savegame.txt` using UTF-8 text. Loading reconstructs these recorded fields.

The current implementation does not separately persist the three food-type counters or the complete modified map. Saving should therefore be understood as partial state persistence, not a complete snapshot of every gameplay variable.

## 07 / Run Locally

**Requirements:** JDK 17 or newer.

```bash
git clone https://github.com/sarapetro/city-survival-java.git
cd city-survival-java
mkdir -p out
javac -encoding UTF-8 -d out src/citysurvival/*.java
java -cp out citysurvival.Main
```

<details>
<summary>Windows PowerShell</summary>

```powershell
New-Item -ItemType Directory -Force out
javac -encoding UTF-8 -d out src/citysurvival/*.java
java -cp out citysurvival.Main
```

</details>

Run from the repository root so the relative paths to the map and original sprites resolve correctly.

## 08 / Project Structure

```text
city-survival-java/
├── assets/                 # Original sprites and documentation graphics
├── src/citysurvival/        # Java classes
├── map.txt                 # Level definition
├── README.md
└── .gitignore
```

## 09 / Engineering Concepts

Java OOP · Swing/AWT · Event-driven programming · Tile-based rendering · File I/O · State management · Collections.

The documentation is based on the existing source code; this portfolio update does not claim a fresh runtime test.

---

<div align="center">

## CITY SURVIVAL

*Every move matters.*

**Portfolio by Sara Petro**

[GitHub profile](https://github.com/sarapetro)

</div>
