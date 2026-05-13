# Software Design

## UML Class Diagram

![class_diagram.png](https://github.com/NMSU-CS-CS371/team-project-real-black-friday-mayhem/blob/main/class_diagram.png)

## Purpose/Goal
This document describes the classes implemented in the Black Friday Mayhem game, their responsibilities, and how they interact to create the gameplay experience.

## Major Classes and Responsibilities

### Core Game Structure

**World** (`Scripts/world.gd`)
- Main game controller node
- Manages scene transitions and player reference
- Handles ESC key for options panel toggle
- Loads and applies settings from config.ini

**Entity** (`Scripts/Entity.gd`)
- Base class for all interactive objects in the game
- Supports both 3D mesh and 2D sprite visual modes
- Provides interaction system with `player_entered` signal
- Configurable interactability via `is_interactable` property

**BaseCharacter** (`Scripts/base_character.gd`)
- Extends Godot's CharacterBody3D for physics-based movement
- Handles animation playback based on velocity direction
- Manages mask sprite (secondary animated sprite for character details)
- Provides `apply_movement_and_animation()` for consistent movement across characters

### Player System

**Movement** (`Scripts/Movement.gd`)
- Player's character controller with WASD/arrow key input
- Implements acceleration, braking, and traction physics
- Manages inventory integration for item collection
- Handles shop entry/exit positioning
- Controls `playing_game` state to track when player is in mini-games
- Emits `stop_velocity` signal to halt player during events

**Inventory** (`Assets/Inventory/inventory.gd`)
- Resource that tracks player's collected items and wallet
- Supports inserting and removing items
- Tracks wallet balance ($10,000 starting) and money saved
- Tracks enemy defeat status (beatScalper, beatGrandma, beatKaren)
- Emits `update` signal when inventory changes

**InvItem** (`Assets/Inventory/inventory_item.gd`)
- Resource representing a collectible item
- Properties: name, sprite, marketVal, discount, realPrice, moneySaved, itemDesc
- `specialItem` flag indicates items from enemies (cannot be stolen)

**InvSlot** (`Assets/Inventory/inv_slot.gd`)
- Represents a slot in the inventory system
- Holds an item and quantity

### NPC System

**NPC** (`Scripts/npc.gd`)
- Extends BaseCharacter for wandering shop customers
- Movement: picks random target positions within range, waits, then moves
- Knock-down system: player collision at speed causes NPC to fall
- Recovery timer (3 seconds) before NPC gets back up
- Voice line system with proximity-based volume (Lines3, Lines4 audio nodes)
- Mute/unmute capability for during cutscenes/enemy encounters

### Enemy System

**Scalper** (`Scripts/Enemies/Scalper/scalper.gd`)
- Extends BaseCharacter, moves in circular pattern around center point
- Triggers Palcomon trading card mini-game on player collision
- `is_defeated` and `playing_game` states control behavior
- Connects to AudioManager to pause/resume music during mini-game

**Karen** (`Scripts/Enemies/Karen/karen.gd`)
- Extends BaseCharacter, moves and pauses in cycle
- Only triggers encounter if player has items in inventory
- Triggers button-mashing mini-game (button_masher.tscn)
- Defeated enemies are removed via `queue_free()`

**Granny** (`Scripts/Enemies/Granny/granny.gd`)
- Extends BaseCharacter, slow circular movement
- Takes 3 hits (collisions) before triggering punchies mini-game
- Custom animation system based on hit count and direction
- Stage audio plays (Stage1, Stage2, Stage3) before mini-game

**Palcomon** (`Scripts/Enemies/Scalper/palcomon.gd`)
- Mini-game scene for Scalper encounter
- Node2D based game with win/lose outcomes

**ButtonMasher** (`Scripts/Enemies/Karen/button_masher.gd`)
- Mini-game scene for Karen encounter
- Node2D based rapid button press gameplay

**Punchies** (`Scripts/Enemies/Granny/punchies.gd`)
- Mini-game scene for Granny encounter
- Node2D based reaction gameplay

### Shopping System

**Checkpoint** (`Scripts/checkpoint.gd`)
- Extends Entity, triggers shop entry on player collision
- Two types: SHOP (random mini-game) and RESULTS (end-of-round screen)
- Shop types: GAME_SLOP, HINDS_NOBLE, JKNICKELS_STACYS, RADIO_SHACK, DEBATE
- Manages cooldown timer to prevent re-entry
- Handles scene transitions with fade effects
- Emits `entered_shop` and `exited_shop` signals

**Shop** (`Scripts/Shopping/Shopping1/shop.gd`)
- Item collection mini-game (Shopping1)
- Timed gameplay with 6 items to collect
- Updates wallet based on collected items
- Reskins background based on checkpoint shop type

**Shopping2** (`Scripts/Shopping/Shopping2/shopping2.gd`)
- Catch falling items while avoiding hands
- ScrollCameraScript for camera movement
- Item and hand spawner systems

**Shopping3** (`Scripts/Shopping/Shopping3/shopping3.gd`)
- Advanced item collection with scrolling camera
- 3item and 3hand systems for spawner management

### Audio System

**AudioManager** (`Scripts/AudioManager.gd`)
- Singleton node for managing all game audio
- Handles main music, shop music, and sound effects
- Provides `pause_main_music()` and `resume_main_music()` methods
- Volume control methods: `set_master_volume()`, `set_music_volume()`, `set_sfx_volume()`

### UI System

**MainMenu** (`Scripts/main_menu.gd`)
- Node2D scene for title screen
- Start, Options, Credits buttons

**OptionsPanel** (`Scripts/options_panel.gd`)
- Control-based settings UI
- Volume sliders (Master, Music, SFX)
- Fullscreen toggle
- Saves settings to config.ini

**InventoryUI** (`Assets/Inventory/inventory_ui.gd`)
- Displays collected items in slots
- Shows wallet balance and money saved
- Updates in real-time via inventory signals

## Control Flow and Threading

### Scene Management
- Godot's scene tree handles all game object organization
- World.gd manages top-level scene transitions
- Checkpoints trigger scene instantiation for shops/enemy games
- Mini-games are added as children to the triggering entity

### Signal-Based Communication
- `stop_velocity` signal: Player stops during events
- `shop_finished` signal: Shop mini-game completion
- `game_finished` signal: Enemy mini-game completion (win/lose)
- `update` signal: Inventory changes
- `entered_shop`/`exited_shop` signals: Player position management

### Input Handling
- Movement uses `_input()` for action press/release tracking
- Physics processing in `_physics_process()` for smooth movement
- Options panel uses Control nodes with standard button handlers

## Design Patterns

### Singleton Pattern
- AudioManager: single instance managing all audio
- Accessed via `get_node()` or direct reference in other scripts

### Observer Pattern
- Inventory emits `update` signal
- InventoryUI subscribes to track changes
- Player movement triggers NPC knock-down callbacks

### State Machine
- Player has `playing_game` boolean
- Enemies have `is_defeated`, `playing_game` states
- NPCs have `knocked_down` state with timer

### Resource-Based Data
- Inventory, InvItem, InvSlot use Godot's Resource system
- Persistable via Godot's resource saving (not actively used for save games)
