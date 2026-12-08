<div align="center">

# ⚡ Gotta Match 'Em All!
### Poké-Memory Match

**A retro, Pokémon-inspired memory card game. Flip cards, find pairs, and catch them all!**

[![Play Now](https://img.shields.io/badge/▶%20PLAY%20NOW-E3350D?style=for-the-badge&labelColor=222224)](https://play.unity.com/en/games/06096f94-10bc-49f5-9556-454914e07c55/poke-memory-match)
![Made with Unity Spark](https://img.shields.io/badge/Made%20with-Unity%20Spark-2A75BB?style=for-the-badge&labelColor=222224)
![Platform](https://img.shields.io/badge/Platform-Web%20Browser-FFCB05?style=for-the-badge&labelColor=222224)

<img src="screenshots/title.png" alt="Title screen" width="49%"> <img src="screenshots/gameplay.png" alt="Gameplay" width="49%">

</div>

---

## 🎮 About

**Gotta Match 'Em All!** is a memory game in the style of a classic Pokémon adventure.
Every card hides a Pokémon behind a Poké Ball. Flip two at a time, remember where each
one is, and match every pair to win. Each match plays that Pokémon's own cry.

Play on your own against the clock, take on a computer opponent, or challenge a friend
on the same screen.

▶️ **[Play it in your browser](https://play.unity.com/en/games/06096f94-10bc-49f5-9556-454914e07c55/poke-memory-match)**. No download or install needed.

---

## ✨ Features

- 🃏 **18 Pokémon**, each with its own portrait and cry
- 🔄 **Smooth 3D card flips** with sparkles on every match
- 📐 **Three board sizes**
  | Board | Grid | Pairs |
  |:-----:|:----:|:-----:|
  | Easy   | 4 × 4 | 8  |
  | Medium | 6 × 4 | 12 |
  | Hard   | 4 × 9 | 18 |
- 🏆 **Saved personal bests** for time and fewest moves on every board
- 🎨 **Pokémon-style UI** with game-like dialogue boxes and an animated title screen
- 🎵 **Music and sound**: an opening theme, looping match music, a victory jingle and sound effects
- ⚙️ **Settings**: music and SFX switches, volume sliders, round count and best-score reset
- ⌨️ **Full keyboard support**, so you can play without a mouse

---

## 🕹️ Game Modes

| Mode | Description |
|------|-------------|
| **SOLO RUN** | Find every pair on your own, against the clock. Beat your best time and move count. |
| **CPU MODE** | Take turns with the computer. Choose **Easy**, **Medium** or **Hard**. The harder the CPU, the more cards it remembers! |
| **2P LOCAL** | Two players take turns on the same screen. Enter your names and battle it out. |

### 🔁 Rounds (CPU MODE and 2P LOCAL)
Pick **1, 3 or 5 rounds** in Settings. Each round is a full board, and whoever finds more
pairs wins the round. The player who wins the most rounds takes the match. A match ends
early once one side can no longer be caught.

**Turn rules:** find a pair and you keep your turn. Miss, and the turn passes to your opponent.

---

## 🎯 How to Play

1. Press **PLAY** on the title screen.
2. Choose a mode: **SOLO RUN**, **CPU MODE** or **2P LOCAL**.
3. Choose a board size.
4. Flip two cards. If they match, they stay face up. If not, they flip back.
5. Match every pair to win!

---

## ⌨️ Controls

| Action | Mouse / Touch | Keyboard |
|--------|---------------|----------|
| Flip a card | Click / tap a card | Move with **Arrow keys** or **WASD**, flip with **Enter** / **Space** |
| Navigate menus | Click / tap | **Arrow keys** / **WASD**, then **Enter** / **Space** |
| Adjust a volume slider | Drag | Highlight it, then **← / →** |
| Pause / resume | ⏸ button | **Esc** or **P** |
| Go back a menu | Back button | **Esc** |

> 💡 The card highlight wraps around: moving past one edge of the board jumps to the opposite edge.

---

## 🛠️ Built With

- **[Unity Spark](https://unity.com)**: game creation, scripting (Lua) and web publishing
- Game logic split into focused scripts: `GameManager`, `OpponentAI`, `Hud`, `Fx`,
  `MenuKeys`, `SoundSettings`, `RoundsSetting`, `TitleIntro` and `PokemonData`

---

## 🙏 Credits

**Created by Aiman Fazal**

Sound effects from the Unity Asset Store:
- *True 8-bit Sound Effect Collection (Lite)* by **AudioJackGames** (button clicks)
- *Free Pop Sound Effects Pack* by **SwishSwoosh** (card flip)
- *UI Casual Soundpack* by **LUTUMPLAY** (wrong pair)
- *8Bit Sfx One Shot* by **Vincent T** (game start)

---

## ⚠️ Disclaimer

This is a **non-commercial fan project** made for learning and fun.
Pokémon, Pokémon character names, artwork and sounds are trademarks and © of
**Nintendo, Game Freak, Creatures Inc. and The Pokémon Company**.
This project is not affiliated with, endorsed by, or sponsored by any of them.
If you are a rights holder and want any content removed, please open an issue.

---

<div align="center">

© MMXXVI | Aiman Fazal

⭐ If you enjoyed the game, consider giving this repo a star!

</div>
