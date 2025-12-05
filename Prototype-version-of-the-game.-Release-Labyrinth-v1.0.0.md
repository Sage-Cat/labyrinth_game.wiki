# Minimal Playable Prototype – Implementation Order

Goal: get a **minimal working console game** where the player can:
- see a generated map,
- move around using keyboard,
- encounter enemies,
- take damage and lose.

---

## 1. Map & Tiles

1. **[feature] Map::is_passable**  
   - Implement passability rules for tiles (walls vs floor).

2. **[feature] Map::is_transparent**  
   - Implement transparency rules (used by LOS / FOV).

3. **[feature] MapGen: rooms & corridors (connected)**  
   - Generate at least one connected dungeon: rooms + corridors.
   - Guarantee that the player and at least one enemy are reachable.

---

## 2. Combat & Win/Lose Conditions

4. **[feature] Damage calculator (baseline)**  
   - Define how damage is calculated when an attack happens.

5. **[feature] Win/Lose policy: lose if hp <= 0**  
   - Define policy that the game is lost when player HP drops to 0 or below.

6. **[feature] WinLoseSystem integration**  
   - Integrate policy into the game state / systems.
   - Expose a clear “game over (lose)” condition.

---

## 3. Player Input & Actions

7. **[feature] KeyboardInput mapping (pure mapping)**  
   - Map keyboard keys (e.g. arrows / WASD / Q) to input commands:
     - Move in 4 directions
     - Wait (optional)
     - Quit game

8. **[feature] PlayerSystem: movement + attack trigger**  
   - On movement command:
     - If target tile is passable and empty → move player.
     - If target tile has enemy → trigger attack (call damage calculator).

---

## 4. Enemies & Basic AI

9. **[feature] Pathfinding single-step**  
   - Provide API: given enemy position and player position,
     compute **one step** towards the player (or stay put if blocked).

10. **Enemy AI (new small task)**  
    - Use the single-step pathfinding each turn to move enemies:
      - If adjacent to player → attack.
      - Otherwise → attempt one step towards player.

---

## 5. Game Startup & Use Cases

11. **[feature] NewGameUseCase wiring**  
    - Construct initial `GameState`:
      - Load config (or use defaults).
      - Create map via MapGen.
      - Place player and at least one enemy.
      - Initialize systems (PlayerSystem, Enemy/AI, WinLoseSystem, etc.).

---

## 6. Rendering & Game Loop

12. **[feature] ConsoleRenderer: minimal ASCII**  
    - Render:
      - Map tiles (`#` for wall, `.` or space for floor).
      - Player (e.g. `@`).
      - Enemies (e.g. `E`).
    - Render HUD:
      - Player HP.
      - Status / messages (e.g. “You died.”).

13. **[feature] GameLoop: wire input → systems → render → exit (new task)**  
    - Main loop:
      1. Render current state via `ConsoleRenderer`.
      2. Read input via `KeyboardInput`.
      3. Apply `PlayerSystem` (movement / attack).
      4. Apply Enemy AI (move / attack using pathfinding single-step).
      5. Apply `WinLoseSystem`:
         - If lose → show message and exit loop.
         - (Win condition can be added later.)
      6. Exit if player chooses Quit.

---

## 7. Deferred / Not Required for First Prototype

These existing tasks can be done **after** the first playable prototype:

- **[feature] SaveGameUseCase / LoadGameUseCase (facade)**
- **[feature] FileSaveGameRepo: text snapshot + atomic write**
- **[feature] End-to-end: seeded scenario**
- **[feature] ConsoleRenderer golden frame**
- **[feature] Logger smoke test**
- **[feature] Actors action() → intent pattern**

They are valuable for long-term quality and architecture, but not strictly
required to show students a working, playable game.
