# Flocking

A boids-style flocking simulation in C++ with [SFML](https://www.sfml-dev.org/). A swarm of vehicles follows the cursor while three steering rules shape how the group moves:

- **Separation**: steer away from close neighbors to avoid crowding
- **Alignment**: steer toward the average heading of neighbors
- **Cohesion**: steer toward the average position of neighbors

[![Flocking demo on YouTube](https://img.youtube.com/vi/8UtGdqZs_dE/0.jpg)](https://www.youtube.com/watch?v=8UtGdqZs_dE)

## Controls

| Input | Action |
|---|---|
| Move mouse | The flock follows the cursor |
| Left click | Add a vehicle |
| Right click | Remove a vehicle |
| `Z` / `V` | Increase / decrease alignment |
| `X` / `B` | Increase / decrease cohesion |
| `C` / `N` | Increase / decrease separation |

## Building

A Visual Studio solution for Windows (toolset v140).

1. Download SFML 2.x for your Visual Studio version.
2. Open `Flocking.sln`. In the project properties, point the include and library directories at your SFML install (the project expects `D:\SFML`).
3. Build and run. Copy the SFML DLLs next to the executable if you link dynamically.

## See also

[flocking-in-rust](https://github.com/BuyMeAnIcecream/flocking-in-rust) is a later rewrite with a Rust server, a browser client and live parameter sliders.
