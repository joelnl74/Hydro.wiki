# Coding conventions

These rules keep the engine consistent. The reasons behind them are on [Architecture](Architecture), [Resource creation](Resource-Creation) and [Scene, ECS and systems](Scene-and-ECS).

## Style

- **No logical-not operator.** Write `== false` for booleans and `== nullptr` for pointers, in new code and in code you edit.

  ```cpp
  if (file.is_open() == false) { ... }
  if (pixels == nullptr) { ... }
  ```

- `Ref<T>` (shared) and `Scope<T>` (unique) from `Core/Base.h`, created with `CreateRef` / `CreateScope`.
- Members `m_Name`, statics `s_Name`; types and methods in `PascalCase`.
- Wrap Vulkan calls that return a `VkResult` in `VK_CHECK_RESULT(...)`.
- Lifecycle functions are spelled `Init` and `Shutdown`. Hooks the engine calls on client code start with `On` (`OnInit`, `OnAttach`, `OnUpdate`).
- Debug checks use `HY_CORE_ASSERT(condition, message)` from `Core/Assert.h`.
- Write includes with forward slashes (`#include "Hydro/Core/Base.h"`). Every header has `#pragma once` and includes what it uses.
- Don't bind temporaries to non-const references. MSVC accepts it, but other compilers reject it.
- Keep a file's existing line endings.

## Architecture rules

| Area | Rule |
| --- | --- |
| Resources | Create from a `Specification` (what it is) and optional `Properties` (how it's used). The object owns its handles, frees them in its destructor and is non-copyable. |
| Engine specs | No Vulkan types in specs under `Renderer/`; convert engine enums to Vulkan in one place. |
| Components | Plain data with defaults. No virtual functions, no update logic, no pointers to other components or entities. |
| Behaviour | Systems: functions over `registry.view<...>()`, run in a fixed order. Use scripts (`ScriptableEntity`) only for one-off, per-entity behaviour. |
| Rendering | Record into the frame's command buffer. Anything the CPU writes each frame exists once per frame in flight. Systems submit to the renderer and never call Vulkan. |
| Subsystems | Engine services (`Log`, `Time`, `EventDispatcher`, `Window`, `Renderer`, later `AssetManager`, `AudioEngine`, `ScriptEngine`; `Renderer` stays `Renderer`, see [names we checked](Subsystems#names-we-checked)) have explicit `Init` / `Shutdown`, called only by `Application`, shut down in exactly the reverse order. Constructors and destructors do no work. Never name one `...System`. See [Subsystems](Subsystems). |
| Time | Ask `Time` for delta time, frame count, uptime and frame timings. Don't keep your own clock. |
| Settings | Live options of a subsystem are a `<Name>Settings` struct with `Get`/`Set<...>Settings` (applied from the next frame). Anything a user should keep goes in the project file (`ProjectConfig`, `.hyproj`). |
| Layering | Applications include `Hydro.h`, not `Platform/Vulkan` headers. |

## Checklist for every change

- [ ] New resources take a `Specification`/`Properties` struct, own their handles and are non-copyable
- [ ] Engine-level specs contain no Vulkan types
- [ ] New behaviour is a system over a view (or a script, if it's truly per-entity), placed deliberately in the frame order
- [ ] Components stay plain data
- [ ] New engine services are subsystems: named by the [naming table](Subsystems#naming-subsystems), `Init`/`Shutdown` called from `Application` at mirrored positions, no work in constructor/destructor
- [ ] GPU work is recorded in the frame's command buffer; per-frame resources exist per frame in flight
- [ ] No `!` operators; forward-slash includes; `#pragma once`
- [ ] `docs/` (and this wiki) updated if the change adds a spec, component, system or pass, or changes ownership or frame order

## Claude skill

A Claude skill, `hydro-engine-architecture`, enforces these rules. It loads automatically when Claude writes or reviews Hydro or Oxygen code, and it follows the `docs/` folder.
