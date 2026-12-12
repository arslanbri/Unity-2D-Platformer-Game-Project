# Unity 2D Platformer

A 2D platformer built with Unity (2022.3 LTS) and C#, originally developed by [bastianseibel](https://github.com/bastianseibel/Unity-2D-Platformer-Game-Project) as a team project at Hochschule der Medien Stuttgart. I contributed to the project, and this fork is my copy of it.

## Features

- **4 levels** with a level select menu, level transitions and a completion screen
- **Hero**: movement, jumping, ladder climbing, melee attack, health system
- **Enemies**: spawner, movement, animations and damage handling
- **Checkpoints** and death zones
- **Collectibles**: coins and hearts
- **Timer and highscores** per level
- **Save system** with JSON save files
- Parallax camera with multiple background layers

## Project structure

| Path | Content |
|---|---|
| `Assets/Scripts/Hero/` | Player movement, input, attack, health, animations |
| `Assets/Scripts/Enemy/` | Enemy movement, spawning, health, damage |
| `Assets/Scripts/Environment/` | Checkpoints, collectibles, hazards, ladders |
| `Assets/Scripts/LevelManagement/` | Level state, events and transitions |
| `Assets/Scripts/SaveAndLoad/` | JSON save and load |
| `Assets/Scripts/UI/` | HUD, menus and buttons |
| `Assets/Scenes/` | Menus and levels 1–4 |

## Controls

| Action | Key |
|---|---|
| Move | A / D or arrow keys |
| Jump | Space |

## Run

1. Install Unity **2022.3.50f1** via Unity Hub.
2. Add this folder in Unity Hub and open it.
3. Open `Assets/Scenes/Menus/Menu.unity` and press Play.

## Tech
Unity 2022.3 · C# · 2D physics · JSON persistence
