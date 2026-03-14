![domain_model.png](https://github.com/NMSU-CS-CS371/team-project-real-black-friday-mayhem/blob/main/domain_model.png)

### Purpose/Goal: 
- Problem: How will the game be organized for efficiency and simplicity?
- to map out the game's features 
- The game: Cart driving in a mall on Black Friday to buy discounted goods and interacting with other customers for engaging gameplay.
### Conceptual Classes (Nouns):
- Map
- Player
- Enemy
- Inventory
- Item
- NPC
- Obstacle
### Core Relationships (Verbs):
- Map contains Player, NPC, Enemy
- Player has Inventory
- Enemy triggers Minigame
- Inventory contains items
- Item tracks Discount
### Key Rules/Constraints: 
-The game has a map that includes the player and entities that interact with each other. 
-Enemies can trigger minigames that give items to the player, or the map may also give items to the player.
### Scope Limitations: 
- This model does not include the game manager