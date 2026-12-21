# Real-Time Rendering — OpenGL & GLSL

A C++ rendering project exploring real-time lighting and surface-detail techniques with **OpenGL 3.3** and **GLSL shaders**.

The project focuses on how material textures, tangent-space calculations, geometric displacement, and environment mapping contribute to the appearance of a rendered 3D object.

> **Project status:** Academic graphics project developed at CPE Lyon. The repository contains the source code, shaders, build configuration, and rendering assets. Some techniques are experimental; see the implementation notes below.

## Rendering techniques

| Technique | Implementation in this project |
|---|---|
| Phong illumination | Ambient, diffuse, and specular terms, with two light sources |
| Normal mapping | Tangent-space normal lookup using a TBN basis |
| Ambient occlusion | AO texture contributes to the ambient term |
| Displacement mapping | Vertex positions are offset using a displacement texture |
| Parallax mapping | Experimental texture-coordinate offset in the fragment shader |
| Cubemap skybox | Environment background rendered from six cubemap faces |
| Normal/TBN visualization | Geometry shader used to display the basis |
| Interactive controls | Camera interaction, model rotation, wireframe toggle, and parallax toggle |

## Rendering pipeline

The main rendering program creates a sphere mesh, loads the material maps, configures the lighting and shader programs, and renders the object inside a cubemap environment.

The main textured-material path uses:

1. **Vertex shader** — transforms positions and constructs tangent-space data.
2. **Fragment shader** — samples the material maps and evaluates the lighting model.
3. **Geometry shader** — supports the separate normal/basis visualization pass.

### Material maps

The rock material directory contains the following maps:

- Color / albedo
- Ambient occlusion
- Displacement
- Normal
- Roughness

The current fragment shader uses the color, ambient-occlusion, displacement and normal maps in its active rendering path. The roughness map is loaded by the application, but its effect is not currently used in the active lighting calculation.

## Controls

The controls below are based on the callbacks implemented in `src/programme_1/main.cpp`.

| Input | Action |
|---|---|
| Mouse | Camera interaction |
| `O` | Toggle automatic model rotation |
| `F` | Toggle normal/TBN visualization |
| `W` | Toggle wireframe rendering |
| `P` | Save a screenshot |
| `0`–`4` | Set the texture-selection uniform (selection logic is currently inactive in the fragment shader) |
| Left click on the on-screen button | Toggle the parallax uniform |
| `Q`, `q`, or `Esc` | Exit |

## Tech stack

- **C++11**
- **OpenGL**
- **GLSL 3.30**
- **CMake**
- **GLEW**
- **FreeGLUT / GLUT**
- **stb_image** for image loading
- **tinyobjloader** for OBJ loading utilities

The CMake configuration looks for system OpenGL, GLEW, and GLUT installations. It contains fallback subdirectory references for GLEW and FreeGLUT; those fallback directories are not present in the current repository tree. A system installation of the required libraries is therefore the expected setup unless those dependencies are added separately.

## Build

From the repository root:

```bash
cmake -S . -B build
cmake --build build --config Release
```

The executable target is `programme_1`.

Run it from the repository root so that the relative paths used by the application (for example `./shaders/...` and `./data/...`) resolve correctly.

> Build and runtime instructions have been derived from the checked-in CMake configuration and source paths. They have not been independently validated on a clean machine.

## Repository structure

```text
.
├── CMakeLists.txt
├── LICENSE
├── GPU_illumination.pdf
├── enonce.pdf
├── data/
│   ├── Rocks002_2K/
│   ├── earth/
│   ├── skybox/
│   └── wall/
├── extern/
│   ├── stb_image.h
│   ├── stb_image_write.h
│   └── tiny_obj_loader.h
├── shaders/
│   ├── basic.vert / basic.frag
│   ├── color.vert / color.frag
│   ├── cube_map.vert / cube_map.frag
│   ├── normal.geom
│   └── texture.vert / texture.frag
└── src/
    ├── programme_1/
    │   └── main.cpp
    └── tools/
        ├── camera.*
        ├── glhelper.*
        └── mesh.*
```

## Implementation notes and limitations

- Parallax mapping is experimental and currently uses a simple height-based texture-coordinate offset. A more advanced layered implementation is also present in the shader but is not selected by the active path.
- The roughness map is loaded but is not currently part of the active Phong calculation.
- The texture-selection uniform is updated by keyboard input, but the corresponding selection code in the fragment shader is commented out.
- The on-screen button and its interaction are prototype-level UI code.
- The project has not been presented as a physically based renderer; its active lighting model is Phong illumination.

## Assets and licensing

The source code is distributed under the repository's **GNU GPL v3** license.

Third-party assets have their own notices:

- The rock material maps identify **ambientCG** and **CC0 1.0 Universal** in `data/Rocks002_2K/License`.
- The wall texture directory includes a source notice pointing to the LearnOpenGL parallax-mapping material.
- The Earth imagery directory includes NASA Visible Earth source links.
- The skybox and other image assets should be checked against their original source terms before redistribution.

Please consult the notices alongside each asset before reusing or redistributing those files.

## Author

**Aurore Rakotoarivony**  
CPE Lyon — Image, Modelling and Computer Science  
Academic project, December 2023
