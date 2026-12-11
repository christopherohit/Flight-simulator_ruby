# Flight-simulator_ruby

[![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=flat-square&logo=ruby&logoColor=white)](https://www.ruby-lang.org/)
[![Gosu](https://img.shields.io/badge/Gosu-2D%20Game%20Library-blue?style=flat-square)](https://www.libgosu.org/)

A 2D arcade flight/space-shooter prototype built in Ruby using the **Gosu** game development library.

---

## Overview

`Flight-simulator_ruby` implements a 640×480 interactive game window (`GameWindow`) with keyboard-driven directional thrust and rotation for a player-controlled starfighter (`PlayerShip`), layered background/sprite rendering via `ZOrder`, and a minimal `MyWindow` starter script.

## Architecture & Game Loop

```mermaid
flowchart LR
    A["ruby game_window.rb"] --> B["GameWindow.initialize (640x480)"]
    B --> C["Load media/space.png & PlayerShip (media/starfighter.bmp)"]
    C --> D["update(): Read KbLeft / KbRight / KbUp / KbDown"]
    D --> E["PlayerShip.turn_* / accelerate() / move()"]
    E --> F["draw(): Render ZOrder::BACKGROUND & ZOrder::PLAYER"]
    F --> D
```

## Repository Structure

```text
Flight-simulator_ruby/
├── lib/
│   ├── player_ship.rb      # PlayerShip sprite, turning, acceleration, and movement logic
│   └── z_order.rb          # Rendering layer constants (BACKGROUND = 0, PLAYER = 1)
├── media/
│   ├── space.png           # Tileable space background texture
│   └── starfighter.bmp     # Player starfighter sprite
├── game_window.rb          # Main Gosu::Window game loop and keyboard controls
├── my_window.rb            # Minimal Gosu "Hello World!" window example
└── README.md
```

## Setup & Usage

### Prerequisites
- Ruby
- Gosu gem (`gem install gosu`)

### Run

```bash
# Install Gosu
gem install gosu

# Launch the flight simulator window (arrow keys to steer/accelerate, Esc to quit)
ruby game_window.rb

# Or run the minimal window demo
ruby my_window.rb
```
