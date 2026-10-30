# Hydro

Hydro is a Vulkan game engine for Windows, built as a static library. **Oxygen** is the editor built on it.

## Start here

| Page | What's in it |
| --- | --- |
| [Getting started](Getting-Started) | Clone, set up dependencies, generate the Visual Studio solution |
| [Architecture](Architecture) | Projects, source layout, startup and shutdown, the frame, Vulkan ownership |
| [Resource creation](Resource-Creation) | How resources are described and created (Parameter Object pattern) |
| [Scene, ECS and systems](Scene-and-ECS) | Entities, data-only components, systems, scripts |
| [Components](Components) | Every component, the systems that use it, native scripts, current ECS limitations |
| [Scriptable entity](Scriptable-Entity) | The script lifecycle, every function a script can override, what it may call, switching scenes |
| [Subsystems](Subsystems) | Startup and shutdown order, lifecycle rules, the engine vocabulary and how to name subsystems |
| [Coding conventions](Coding-Conventions) | Style rules and the checklist for every change |
| [Test bed](Test-Bed) | The village scene, the Slime Field and the battle scene, with their controls |
| [Physics plan](Physics-Plan) | The Box2D plan, what was built and where it differs |
| [World collision plan](World-Collision-Plan) | Next for the walkable 3D scenes: Jolt, a capsule character controller with stairs and slopes, 3D queries and triggers, and an occlusion fade; steps WC0–WC7 |
| [3D renderer MVP plan](Renderer-3D-MVP-Plan) | The first 3D renderer: steps, rules, picking, tests and the GitHub issues for each step (done, merged in #129) |
| [Post-processing plan](Post-Processing-Plan) | Next for the 3D look: HDR and a neutral tonemap, bloom, emissive sprites, per-scene looks and render profiles; steps and issues |
| [Definitions and data tables plan](Definitions-Plan) | Next for game content: dialogue, items, enemies and abilities as data files (`.hydef` definitions and `.hytable` tables of reflected `HY_DATA` types) edited in the inspector instead of C++; steps D1–D5 and their issues |
| [Known issues](Known-Issues) | Open bugs, by priority |
| [Missing features](Missing-Features) | What the StatueVillage lighting demo needed that the engine does not have yet |
| [Roadmap](Roadmap) | Recommended next steps, what was added recently, and every item with its status: scene, ECS, editor, rendering, core systems, runtime, assets, physics (Box2D), audio and runtime UI |
| [Code review, October 2026](Code-Review-2026-10) | What the engine review found and what was fixed |

## Keeping this up to date

The architecture pages mirror the `docs/` folder in the repository, which is the source of truth: change `docs/` in the same pull request as the code, then copy the change here. The Test bed page is mirrored from `docs/TestBed.md` too. Known issues, the roadmap, the Components, Scriptable entity, Physics plan, World collision plan, 3D renderer MVP plan, Post-processing plan and Definitions and data tables plan pages live only in the wiki.

The pages describe `main` once [PR #27](https://github.com/joelnl74/Hydro/pull/27) is merged.
