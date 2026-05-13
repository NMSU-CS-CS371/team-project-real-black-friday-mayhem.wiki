# Verification and Validation

## Verification

### Unit Testing Approach
- Manual testing was performed for all major features
- Each script was tested individually during development

### Functional Verification

**Player Movement**
- Forward acceleration with W/Up key
- Backward braking with S/Down key
- Left/right turning with A/D or Left/Right arrows
- Physics-based momentum and traction working correctly
- Velocity stops when control is disabled

**Collision System**
- Player collides with NPCs triggering knock-down
- Player collides with Enemies triggering mini-games
- Checkpoints trigger shop entry on player collision
- Item collection via collision detection

**NPC Behavior**
- NPCs wander to random positions within range
- NPCs wait between movements
- NPCs play voice lines on player proximity
- NPCs recover after knock-down timer expires

**Enemy Encounters**
- **Scalper**: Circular movement, Palcomon mini-game triggers on contact
- **Karen**: Cycle movement, button-masher triggers if player has items
- **Granny**: Slow movement, 3 hits triggers punchies mini-game

**Shop Mini-Games**
- Shopping1: Items collect on collision, timer counts down
- Shopping2: Falling items and grabbing hands work correctly
- Shopping3: Scrolling camera with item/hand spawners

### Integration Verification
- Scene transitions work with fade effects
- Audio pauses during mini-games, resumes after
- Inventory updates correctly on item collection
- Settings persist across game restarts

## Validation

### End User Validation

**Target User**: Casual gamers (ages 13+) familiar with Mario Kart-style games

**Validation Activities**:
1. Gameplay sessions during sprint reviews
2. Playtesting with team members and peers
3. Iterative improvements based on feedback

### Feature Validation

| Feature | Validation Method | Result |
|---------|-----------------|--------|
| Movement | Test all directions and speeds | Working |
| Item Collection | Collect items, verify inventory updates | Working |
| NPC Knock-down | Collide with NPCs at speed | Working |
| Shop Entry | Drive through checkpoint | Working |
| Karen Encounter | Approach with items | Working |
| Granny Encounter | Hit 3 times, play mini-game | Working |
| Scalper Encounter | Collide in area | Working |
| Audio Control | Adjust volume, toggle mute | Working |
| Settings Persistence | Change settings, restart game | Working |

### Usability Validation

**Control Scheme**
- Controls are intuitive and require no practice
- WASD/Arrow keys provide accessible movement
- ESC opens options for quick adjustment

**User Interface**
- Main menu clearly shows all options
- In-game HUD minimal and non-intrusive
- Results screens show clear win/lose states

**Session Length**
- Quick 5-15 minute gameplay loops confirmed
- No save required - arcade-style play

---

## Testing Summary

### Sprint 1 Verification
- Basic player movement functional
- Simple map with placeholder objects
- One mini-game prototype working

### Sprint 2 Verification
- Collision physics implemented
- Scene switching between map and shops
- Inventory system with wallet tracking

### Sprint 3 Verification
- Player sprite animations complete
- Shop graphics implemented
- Scalper enemy and Palcomon mini-game functional

### Sprint 4 Verification
- Granny and Karen added to map
- All enemy mini-games implemented
- NPC collision (knock-down) working
- Options menu with volume and fullscreen controls

### Sprint 5 Verification (Final)
- Voice lines for NPCs added
- Sound effects for all major actions
- All mini-games fully functional
- NPC knock-down finalized
- Shop cooldown system working
- Game ready for release
