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
- **Working directory**: assets load from relative paths such as `assets/shaders/vertex.spv`. Visual Studio runs Oxygen from its project folder, `Oxygen/`, by default, which is where `assets/` lives. If you launch the `.exe` from `bin/` instead, start it with `Oxygen/` as the working directory.

## Regenerate project files

Run `scripts/Win-GenProjects.bat` again whenever you add, remove or rename source files. Premake picks up new files only when it regenerates the solution.

## Shaders

The shaders are GLSL in `Oxygen/assets/shaders/` and are compiled to SPIR-V with `compile.bat`. That script contains a hard-coded Vulkan SDK path; edit it to match your install (see [Known issues](Known-Issues)).
