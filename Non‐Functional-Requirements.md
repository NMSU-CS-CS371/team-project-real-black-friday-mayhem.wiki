# Non-Functional Requirements

## Hardware and External Software Requirements

### Software Dependencies
- **Godot 4.6.1** or later (game engine)
- No additional runtime software required for end users
- Game is distributed as a standalone executable and through https://itch.io/

## Security

### Data Protection
- No sensitive user data is collected or stored
- No network communication or online features
- Settings stored locally in plain text config file (config.ini)

### Access Points
- **Local File System**: Game reads/writes config.ini for settings persistence
- **No Network Access**: Game operates entirely offline
- **No External Connections**: No third-party services or APIs are accessed

### Security Assessment
- Game runs in user mode with no elevated privileges required
- No user accounts, authentication, or sensitive data storage

## Performance

### Expectations
- Smooth player movement with momentum physics
- No perceptible lag in NPC wandering or collision detection
- Mini-games run at full frame rate without stuttering

## Usability

### User Interface Design
- **Main Menu**: Start, Options, Credits buttons with hover effects
- **In-Game HUD**: Minimal overlay showing wallet/inventory access
- **Options Panel**: Volume sliders (Master, Music, SFX) and Fullscreen toggle

### Accessibility
- Clear visual feedback for all player actions
- Audio cues for important events (item collection, collisions)
- Keyboard-only controls (no required mouse gameplay)

### Control Scheme
- **W/Up Arrow**: Accelerate forward
- **S/Down Arrow**: Brake/reverse
- **A/D or Left/Right Arrows**: Turn left/right
- **ESC**: Open options panel
- Controls are intuitive and require no practice to use

### User Profile Suitability
- Designed for casual gamers (ages 13+)
- No complex combo systems or skill curves
- Quick session gameplay (5-15 minutes per session)
- Language: English only for UI and audio

## Reliability

### Game Stability
- Godot engine provides crash protection
- Scene transitions handled gracefully with fade effects
- No unhandled exceptions in production code

### Availability
- 100% offline availability - no server dependencies (other than file hosting)
- No random crashes during extended gameplay sessions

### Recovery
- Settings persist across sessions automatically
- Game state is not saved mid-session (arcade-style, no save files)
- If game closes unexpectedly, only settings are preserved
