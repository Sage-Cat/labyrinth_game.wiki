# Dungeon Map Generation Theory

This document describes the theory behind the dungeon map generation system used in the `labyrinth_game` project.
It explains the conceptual model, the algorithms employed, and the reasoning behind each helper function.
The goal is to provide a clear foundation for contributors and students working on map generation, pathfinding, LOS, and gameplay systems.

---

## 1. Tile Model

The dungeon is represented as a 2D grid of tiles.
Every tile has two essential properties:

- **Movement** (`blocks_movement`): whether an actor can move through the tile.
- **Vision** (`blocks_sight`): whether the tile obstructs line of sight.

Two primary tile types are used:

- **Wall**
  - Blocks movement.
  - Blocks sight.

- **Floor**
  - Allows movement.
  - Transparent for LOS and visibility.

These rules form the basis for movement, collision handling, enemy AI, and visibility systems.

---

## 2. Map as a Carvable Grid

Map generation treats the world as a large block of solid stone.
The goal of the generator is to carve out rooms and corridors, transforming selected areas from walls into floors.

This approach guarantees:

- Predictability
- Simplicity of implementation
- Full control of carved geometry
- Clean separation between "raw rock" and "playable areas"

Starting from a uniform wall grid also avoids accidental holes or disconnected floor regions.

---

## 3. Rooms

### 3.1 Definition

A room is a rectangular region of floor tiles. Each room is defined by:

- Top-left corner: `(x, y)`
- Width: `w`
- Height: `h`

All tiles inside the rectangle are converted into floors.

### 3.2 Room Centers

Each room has a computed **center position**.
Centers serve as anchor points for corridor creation and can later be used for spawning players or enemies.

### 3.3 Room Intersection Rules

Rooms must not overlap.
A simple rectangle intersection test with a one-tile padding is used:

- Prevents merged or malformed rooms.
- Ensures clean visual separation between rooms.
- Provides space for walls around rooms.

Rooms that intersect are rejected and not carved.

---

## 4. Corridors

Corridors connect rooms into a unified, traversable dungeon.

### 4.1 L-Shaped Corridors

Each pair of rooms is connected using an L-shaped corridor:

1. Horizontal segment.
2. Vertical segment.

The generator randomly chooses between:

- Horizontal → Vertical
- Vertical → Horizontal

This produces more natural variation.

### 4.2 Connectivity Guarantee

Rooms are connected **linearly**:

`Room1 → Room2 → Room3 → ... → RoomN`

This ensures that:

- The map is always connected.
- All rooms can be reached from any other room.
- No complex graph algorithms are needed.

This structure is ideal for minimal working prototypes.

---

## 5. Border Walls

After carving rooms and corridors, the map edges are enforced as walls.

This prevents:

- Out-of-bounds movement
- Unintended openings at map borders
- Rendering or visibility artifacts

A one-tile thick border of walls ensures structural integrity of the map.

---

## 6. Helper Functions: Purpose and Theory

The generator is composed of independent helper functions, each responsible for a single conceptual step.

### `fill_with_walls(Map&)`

Initializes the map to a solid block of walls.
Represents the “raw stone” before carving.

### `carve_room(Map&, Room)`

Converts a rectangular area of tiles into floors.
Defines playable spaces.

### `carve_h_tunnel(Map&, x1, x2, y)`

Carves a horizontal corridor between two x-coordinates.
Used to connect room centers.

### `carve_v_tunnel(Map&, y1, y2, x)`

Carves a vertical corridor between two y-coordinates.
Complements horizontal tunnels to form L-shaped connections.

### `enforce_border_walls(Map&)`

Guarantees outer boundaries consist of walls.
Protects against accidental openings and provides clean map framing.

### `Room::intersects(const Room&)`

Determines whether two rooms occupy overlapping tile areas.
Used to prevent invalid placement.

### `Room::center()`

Computes the room’s geometric center.
Used as an anchor for corridor creation.

---

## 7. Overall Generation Pipeline

The complete algorithm can be expressed as the following steps:

1. Create an empty map of the requested size.
2. Fill the map with walls.
3. Attempt to place rooms:
   - Random size within specified bounds.
   - Random position that fits inside the map.
   - Reject overlapping rooms.
   - Carve accepted rooms into the grid.
4. Connect rooms sequentially:
   - For each new room, carve an L-shaped corridor linking it to the previous room.
5. Enforce border walls around the entire map.

This workflow ensures:

- A fully connected dungeon.
- No isolated rooms.
- Simple implementation.
- Deterministic behavior when using a seeded RNG.

---

## 8. Characteristics of the Generated Dungeons

The maps created by this method have several desirable gameplay properties:

- **Guaranteed connectivity**  
  Every room is reachable.

- **Predictable structure**  
  Easy to debug and extend.

- **Readable layouts**  
  Suited for ASCII rendering and console games.

- **Expandable**  
  Supports adding:
  - Special rooms
  - Doors
  - Secret passages
  - Traps
  - Multi-level dungeons
  - Cave algorithms (cellular automata)
  - Maze subregions

This makes the approach an ideal foundation for a student-friendly roguelike project.

---

## 9. Summary

The generator uses a classical roguelike method:

1. Fully wall-filled grid
2. Random non-overlapping rooms
3. L-shaped corridors between room centers
4. Enforced border walls

This design is simple, robust, and produces clear dungeon-like structures while maintaining full control over the layout and ensuring gameplay viability.

The helper functions encapsulate separate conceptual operations, resulting in maintainable, testable, and understandable procedural content generation code.
