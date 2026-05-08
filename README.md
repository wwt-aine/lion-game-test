# Cowardly Lion Builder

A fun interactive game where a cowardly lion builds their courage through gameplay. Built with [Phaser 3](https://phaser.io/), this game combines physics-based mechanics with atmospheric visuals and sound effects.

## Overview

In this game, players help a cowardly lion gain courage by collecting and placing parts. Each part successfully placed increases the lion's courage meter. When the lion reaches maximum courage (5 parts), they let out a mighty roar and the sun shines bright!

## Game Mechanics

- **Drop Parts**: Click anywhere on the screen to drop lion parts (head, armor, claws)
- **Place Parts**: Drag parts to position them strategically
- **Build Courage**: Successfully place parts above a certain height to increase courage
- **Win Condition**: Collect 5 parts to reach maximum courage and win the game

## Features

- **Physics-Based Gameplay**: Parts fall with gravity and bounce realistically
- **Atmospheric Effects**: 
  - Thunder and lightning effects at random intervals
  - Witch laugh sound effects
  - Fog particles that clear as courage increases
  - CRT-style overlay for retro aesthetic
- **Visual Feedback**: 
  - Courage meter that grows with each successful placement
  - Sky color brightens as courage increases
  - Camera shake effects for impact
  - Roar sound effects
- **Pixel Art Style**: Retro pixel font for authentic 8-bit feel

## Project Structure

```
.
├── index.html      # Main HTML entry point
├── main.js         # Game logic and Phaser scenes
├── Jokes*.txt      # Additional content files
└── README.md       # This file
```

## How to Play

1. Open `index.html` in a web browser
2. Click on the game area to drop lion parts
3. Drag parts to position them on the base
4. Place parts above the base to increase courage
5. Collect 5 parts to win and see the lion's triumph!

## Technical Details

### Dependencies
- **Phaser 3.70.0**: Game framework (loaded via CDN)
- **HTML5 Canvas**: Rendering engine

### Game Scenes
- **GameScene**: Main gameplay with physics, input handling, and UI
- **WinScene**: Victory screen displayed when courage reaches maximum

### Assets
All game assets are loaded from Phaser's CDN:
- Sprites: Colored balls representing different lion parts
- Audio: Thunder, witch laugh, and roar sound effects
- Fonts: Bitmap pixel font for retro text rendering
- Particles: Smoke effects for atmospheric fog

## Game Configuration

- **Resolution**: 800x600 pixels
- **Physics Engine**: Arcade physics with gravity
- **Gravity**: 300 pixels/second²
- **Bounce**: 0.2 (parts bounce slightly when dropped)

## Browser Compatibility

Works on any modern browser that supports:
- HTML5 Canvas
- Web Audio API
- ES6 JavaScript

## Future Enhancements

Potential improvements for future versions:
- Multiple difficulty levels
- Leaderboard system
- Mobile touch controls optimization
- Custom lion customization
- Additional game modes
- Local storage for high scores

## License

This project is open source and available for educational and entertainment purposes.

## Credits

Built with [Phaser 3](https://phaser.io/) - A fast, free, and fun open source HTML5 game framework.

---

**A Poem on Software Coding**

Lines of code flow like a river,
Each function a bridge that makes us quiver,
Debugging deep in the night so long,
Finding the bug that went so wrong.

Variables dance in memory's space,
Algorithms run at lightning pace,
From zero to one, the logic flows,
Where the code goes, nobody knows.

Commits and pushes, version control,
Testing and building toward our goal,
In the realm of bits and bytes we dwell,
Writing the stories that code will tell.
