# CrossAxis

A classic 2D side-scrolling platformer embedded inside a 3D lattice of intersecting orthogonal worlds, built for Roblox in strict vanilla Luau (`--!strict`). Press up at any Intersection Flag to orbit the camera 90° through 3D space and step directly into the perpendicular level crossing your path.

![CrossAxis Screenshot](./screenshot.png)

- **Player Guide:** [`COGNOTIK.md`](./COGNOTIK.md)
- **Repo & Toolchain Guide:** [`TOOLCHAIN.md`](./TOOLCHAIN.md) *(setup, `rojo serve`, Lune tests, `.rbxl` builds, and releasing)*
- **Latest `.rbxl` Release:** [GitHub Releases](https://github.com/SimiaCryptus/crossaxis/releases)

## Highlights

- **90° Dimensional Flag Pivots:** Every flag at `(gx, gz)` exists simultaneously in horizontal slice `H(gz)` and vertical slice `V(gx)`. Rotate 90° to route around obsidian monoliths and explore perpendicular worlds.
- **Origin Hub Promenades:** Safe marble boulevards along `H(0)` and `V(0)` with Level Gate flags launching into procedurally generated slices.
- **Interdimensional Enemy Ecology:** Slice-bound enemies pass harmlessly through perpendicular planes, while Rift-Turtles, Wanderers, Guardians, and Crimson Hunters can cross flags to pursue you.
- **5 Classic-Inspired Powerups:** Big Size, Bouncing Fireballs, Unlimited Multi-Jump, Super Speed, and Star Invincibility.
- **Smooth 2D Minimap & Origin Compass:** Track your topological route and warp back to Origin Plaza `(0, 0)`.

## Design & Store Docs

- [`IMPLEMENTATION_PLAN.md`](./IMPLEMENTATION_PLAN.md) — Architecture, coordinate lattice invariants, and phased implementation plan
- [`STORE_LISTING.md`](./STORE_LISTING.md) — Roblox Creator Hub metadata and tagline
- [`idea.md`](./idea.md) & [`notes.md`](./notes.md) — Original concept and balance notes

## Quick Start

```bash
rokit install
./validate.sh
rojo serve
```

See [`TOOLCHAIN.md`](./TOOLCHAIN.md) for full Windows/Linux/macOS instructions, CI details, and Open Cloud publishing.
