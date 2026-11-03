# Coding conventions

These rules keep the engine consistent. The reasons behind them are on [Architecture](Architecture), [Resource creation](Resource-Creation) and [Scene, ECS and systems](Scene-and-ECS).

Since Nov 1, 2026 `scripts/lint_conventions.py` checks four of them in `Hydro/src` and `Game/src` (CI fails on a break; `scripts/check.sh` runs it too): no `!`, braces on every body, only `namespace Hydro` (`std` / `YAML` allowed for their specialisations), `m_` / `s_` names in PascalCase, and no include across `Game/src/Scripts/<Area>/` folders. Oxygen isn't linted yet.

## Style

- **No logical-not operator.** Write `== false` for booleans and `== nullptr` for pointers, in new code and in code you edit.

  ```cpp
  if (file.is_open() == false) { ... }
  if (pixels == nullptr) { ... }
  ```

- **Always braces.** Every `if`, `else`, `for`, `while` and `do` body is in `{ }`, even when it is one line (`else if` chains too). Braces go on their own lines (Allman). Only `case X: return Y;` lines in a `switch` may stay on one line. `.clang-format` adds missing braces (`InsertBraces`). Fix older code without braces when you edit it.

  ```cpp
  if (selected == false)
  {
      return;
  }
  else if (count > 0)
  {
      count--;
  }

  while (queue.empty() == false)
  {
      queue.pop();
  }
  ```

- `Ref<T>` (shared) and `Scope<T>` (unique) from `Core/Base.h`, created with `CreateRef` / `CreateScope`.
- Members `m_Name`, statics `s_Name`; types and methods in `PascalCase`. See [Naming](#naming).
- **Everything in `namespace Hydro`.** No other namespaces, no nested namespaces, and no anonymous `namespace { }`. File-local helpers are `static` functions inside `Hydro`; related helpers go in a class with static functions. Only library specializations live elsewhere (`namespace std` for `std::hash<>`, `namespace YAML` for `YAML::convert<>`).

  ```cpp
  namespace Hydro
  {
      static float Smooth(float t) { return t * t * (3.0f - 2.0f * t); } // file-local helper

      class EditorPaths   // a group of helpers: a class with static functions
      {
      public:
          static std::filesystem::path GetScenesDirectory();
      };
  }
  ```
- Wrap Vulkan calls that return a `VkResult` in `VK_CHECK_RESULT(...)`.
- Lifecycle functions are spelled `Init` and `Shutdown`. Hooks the engine calls on client code start with `On` (`OnInit`, `OnAttach`, `OnUpdate`).
- Debug checks use `HY_CORE_ASSERT(condition, message)` from `Core/Assert.h`.
- Write includes with forward slashes. Engine headers come from `src` (`#include "Hydro/Core/Base.h"`), never with `../`; a header next to the file may use its bare name. Vendored libraries come through their include directory (`<entt.hpp>`, `<stb_image.h>`), never a path into `vendor/`. Every header has `#pragma once` and includes what it uses.
- Mark parameters a function must accept but doesn't use `[[maybe_unused]]` instead of deleting their names.
- Don't bind temporaries to non-const references. MSVC accepts it, but other compilers reject it.
- Keep a file's existing line endings.

## Naming

| What | Rule | Not |
| --- | --- | --- |
| Members | `m_PascalCase` | `m_renderPass`, `m_format` |
| Statics | `s_PascalCase` | `s_instance` |
| Spec and plain-struct fields | `PascalCase` | `ShaderInformation::path` |
| Enums | `enum class KeyCode : uint16_t` | `typedef enum class KeyCode : uint16_t { } Key;` |
| Lifecycle | `Init` / `Shutdown`; engine-called hooks start with `On` | `Create`, `ShutDown`, `Destroy` |
| Spelling | Check names before you commit | `HierachyWindow`, `heigth`, `GetPipeLine` (being renamed, Roadmap A10) |

## Signatures and ownership

- **Owned GPU objects are `Scope<T>`.** The object that creates a resource and is its only owner holds it in a `Scope<T>` and hands it out as `T&` / `const T&`. `Ref<T>` is only for objects several owners really share.
- Take a `Ref<T>` you don't keep as `const Ref<T>&` (never by non-const reference); better, take `T&`.
- One-argument constructors are `explicit`.
- Getters have `const` overloads (`Entity::GetComponent`, `HasComponent`).
- Systems take `(Scene&, const SystemContext&)` once `SystemContext` lands (Roadmap A5); until then `(entt::registry&, float deltaTime)`.

## Tooling

| File | What it does |
| --- | --- |
| `.clang-format` | Tabs (4), Allman braces, indented `namespace Hydro`, `public:` at class level, `Type* name`, sorted includes, no column limit. Visual Studio uses it for Ctrl+K, Ctrl+D (enable ClangFormat support; clang-format 17+, i.e. VS 2022 17.8+). Format the file you're editing; whole-repo formatting goes in its own commit. Vendored folders have formatting off |
| `.editorconfig` | UTF-8, CRLF, tabs, final newline, no trailing whitespace; 2 spaces for YAML, `.hyscene`, `.hyprefab`, `.hyproj` |
| `.gitattributes` | LF in git, CRLF in the working copy, binaries marked |
| Warnings | `/W4` for `Hydro` and `Oxygen`; vendored headers are listed with `ExternalIncludeDirs` (`Dependencies.lua`) so they are external (`/external:W0`) and vendored sources have warnings off. `FatalWarnings = true` in the root `premake5.lua` makes warnings errors: on once the build is clean |

Planned: a doctest project and a GitHub Actions build that must pass (Roadmap A2).

## Architecture rules

| Area | Rule |
| --- | --- |
| Resources | Create from a `Specification` (what it is) and optional `Properties` (how it's used). The object owns its handles, frees them in its destructor and is non-copyable. Its owner holds it in a `Scope<T>`. The destructor hands its handles to the deletion queue (`Renderer::SubmitResourceFree`), so a resource can be released at any point in a frame; never call `Renderer::WaitIdle()` to release something. See [Resource creation](Resource-Creation#ownership). |
| Engine specs | No Vulkan types in specs under `Renderer/`; convert engine enums to Vulkan in one place. |
| Components | Plain data with defaults. No virtual functions, no update logic, no pointers to other components or entities. Runtime state follows the [component state rule](Scene-and-ECS#where-runtime-state-lives-component-state-rule): a small fixed-size `State` member reset when the game starts, or (variable-size or library-owned) a per-scene `...Scene` object; scripts and tools go through the facade. |
| Behaviour | Systems: functions over `registry.view<...>()`, run in a fixed order. Use scripts (`ScriptableEntity`) only for one-off, per-entity behaviour. |
| Rendering | Record into the frame's command buffer. Anything the CPU writes each frame exists once per frame in flight. Systems submit to the renderer and never call Vulkan. |
| Subsystems | Engine services (`Log`, `Time`, `EventDispatcher`, `Window`, `Renderer`, later `AssetManager`, `AudioEngine`, `ScriptEngine`; `Renderer` stays `Renderer`, see [names we checked](Subsystems#names-we-checked)) have explicit `Init` / `Shutdown`, called only by `Application`, shut down in exactly the reverse order. Constructors and destructors do no work. Never name one `...System`. See [Subsystems](Subsystems). |
| Time | Ask `Time` for delta time, frame count, uptime and frame timings. Don't keep your own clock. |
| Settings | Live options of a subsystem are a `<Name>Settings` struct with `Get`/`Set<...>Settings` (applied from the next frame). Anything a user should keep goes in the project file (`ProjectConfig`, `.hyproj`). |
| Layering | Applications include `Hydro.h`, not `Platform/Vulkan` headers. Headers under `Renderer/` don't include `vulkan.h` (Roadmap A7). |
| Engine files | The engine loads no files from the application's `assets/` folder; engine shaders and default textures come from the engine (Roadmap A8). |

## Checklist for every change

- [ ] New resources take a `Specification`/`Properties` struct, own their handles and are non-copyable
- [ ] Engine-level specs contain no Vulkan types
- [ ] New behaviour is a system over a view (or a script, if it's truly per-entity), placed deliberately in the frame order
- [ ] Components stay plain data; runtime state placed by the component state rule
- [ ] New engine services are subsystems: named by the [naming table](Subsystems#naming-subsystems), `Init`/`Shutdown` called from `Application` at mirrored positions, no work in constructor/destructor
- [ ] GPU work is recorded in the frame's command buffer; per-frame resources exist per frame in flight
- [ ] No `!` operators; every `if` / `else` / loop body in `{ }`; forward-slash includes from `src` (no `../`); `#pragma once`
- [ ] Builds without new warnings at `/W4`; the changed files are formatted with `.clang-format`
- [ ] Names follow [Naming](#naming); owned GPU objects are `Scope<T>`; one-argument constructors are `explicit`
- [ ] Everything in `namespace Hydro`: no new namespaces, no nested or anonymous ones (helpers are `static`)
- [ ] `docs/` (and this wiki) updated if the change adds a spec, component, system or pass, or changes ownership or frame order

## Claude skill

A Claude skill, `hydro-engine-architecture`, enforces these rules. It loads automatically when Claude writes or reviews Hydro or Oxygen code, and it follows the `docs/` folder.
