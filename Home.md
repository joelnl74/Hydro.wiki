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
| [Subsystems](Subsystems) | Startup and shutdown order, lifecycle rules, the engine vocabulary and how to name subsystems |
| [Coding conventions](Coding-Conventions) | Style rules and the checklist for every change |
| [Known issues](Known-Issues) | Open bugs, by priority |
| [Roadmap](Roadmap) | Recommended next steps, what was added recently, and every item with its status: scene, ECS, editor, rendering, core systems, runtime, assets, physics (Box2D), audio and runtime UI |
| [Code review, October 2026](Code-Review-2026-10) | What the engine review found and what was fixed |

## Keeping this up to date

The architecture pages mirror the `docs/` folder in the repository, which is the source of truth: change `docs/` in the same pull request as the code, then copy the change here. Known issues, the roadmap and the Components page live only in the wiki.

The pages describe `main` once [PR #27](https://github.com/joelnl74/Hydro/pull/27) is merged.
