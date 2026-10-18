# Getting started

Hydro builds on Windows with Visual Studio 2022 (2019 also works). Other environments are untested.

## 1. Clone

```
git clone --recursive https://github.com/joelnl74/Hydro
```

If you already cloned without `--recursive`, fetch the submodules (GLFW, ImGui, spdlog, glm):

```
git submodule update --init
```

## 2. Set up dependencies

1. Run `scripts/Setup.bat`. It downloads anything missing.
2. If the Vulkan SDK isn't installed, the script runs the SDK installer. Install it, then run `Setup.bat` again; it then downloads the Vulkan SDK debug libraries, which takes a while.
3. When it finishes, it runs `scripts/Win-GenProjects.bat`, which generates `Hydro.sln`.

## 3. Build and run

Open `Hydro.sln`, select the **Oxygen** project and a configuration (`Debug`, `Release` or `Dist`), and run it.

- **Debug** turns on the Vulkan validation layer when the SDK has it installed. Validation messages go to the console and `logs/Hydro.log`.
- **Working directory**: assets load from relative paths such as `assets/shaders/vertex.vert`. Visual Studio runs Oxygen from its project folder, `Oxygen/`, by default, which is where `assets/` lives. If you launch the `.exe` from `bin/` instead, start it with `Oxygen/` as the working directory.

## A first look at the editor

Oxygen opens `Oxygen/project/Sandbox.hyproj` and its start scene.

- **Editor** window: the scene through the editor camera. Alt + left drag orbits (in 3D), middle drag pans, the wheel zooms; the **Camera** menu switches between 2D and 3D.
- **Game** window: what the game's primary camera sees.
- **Play** (top bar) runs a copy of the scene; **Stop** throws it away. Add the **Spin** or **Bob** script to a sprite (**Inspector > Add Component > Script**) and press Play.
- **Console** (next to Project): the engine and application log.
- **View > Editor Settings**: theme and accent colour, play-mode tint, editor camera speeds, console columns, reopening the last scene and autosave. **Save** keeps them in `Oxygen/EditorSettings.yaml`.

More in [Architecture](Architecture#the-editor-oxygen) and [Components](Components).

## Regenerate project files

Building the `Hydro` project first runs the `Premake` utility project, so added, removed or renamed source files are picked up on the next build. Running `scripts/Win-GenProjects.bat` by hand does the same.

## Formatting and warnings

- **Formatting.** `.clang-format` and `.editorconfig` at the root are picked up by Visual Studio. Turn on **Tools > Options > Text Editor > C/C++ > Code Style > Formatting > Enable ClangFormat support** and format the file you're editing with Ctrl+K, Ctrl+D. See [Coding conventions](Coding-Conventions#tooling).
- **Warnings.** `Hydro` and `Oxygen` build at warning level 4; vendored code is excluded. Once a Debug build has no warnings, set `FatalWarnings = true` in the root `premake5.lua` so new warnings fail the build.
- **Line endings.** `.gitattributes` stores text as LF and checks it out as CRLF. The first time after it was added, run `git add --renormalize .` and commit that on its own.

## Shaders

The shaders are GLSL in `Oxygen/assets/shaders/`. The engine compiles them at runtime with shaderc (`shaderc_shared.dll` is copied next to `Oxygen.exe` after each build) and hot-reloads them when you save (**Render Settings > Shader hot reload**). Visual Studio also runs `glslc` on them during the build, so errors show up in the Error List. The old `compile.bat` isn't needed; it has a hard-coded SDK path (see [Known issues](Known-Issues)).
