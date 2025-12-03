# 3D Renderer — Minimal software rasterizer (and testers)

[![CMake MacOS](https://github.com/keith2018/SoftGLRender/actions/workflows/cmake_macos.yml/badge.svg)](https://github.com/keith2018/SoftGLRender/actions/workflows/cmake_macos.yml)
[![CMake Windows](https://github.com/keith2018/SoftGLRender/actions/workflows/cmake_windows.yml/badge.svg)](https://github.com/keith2018/SoftGLRender/actions/workflows/cmake_windows.yml)
[![CMake Linux](https://github.com/keith2018/SoftGLRender/actions/workflows/cmake_linux.yml/badge.svg)](https://github.com/keith2018/SoftGLRender/actions/workflows/cmake_linux.yml)

A compact C++ implementation of a GPU-style rendering pipeline. It demonstrates the essential steps of rasterization and shading entirely in software, while also providing OpenGL and Vulkan backends for comparison. Use it to learn how vertex processing, rasterization, texturing, depth tests and blending interact in a renderer.

Screenshots are available in the screenshot/ folder.

Quick highlights
- Software rasterizer with vertex shading, perspective-correct interpolation and triangle/line/point rasterization
- Texture mapping with mipmaps, wrapping/filtering modes and multiple storage layouts (linear/tiled/Morton)
- Optimizations: multithreaded tile rasterization and SIMD acceleration
- Viewer with ImGui, orbit camera, PBR/IBL, shadow maps, FXAA and in-app RenderDoc capture
- Optional OpenGL and Vulkan renderers to compare behavior and performance

Core concepts implemented
- Vertex and fragment shading (C++ shaders for software path)
- Frustum culling and back-face culling
- Early-Z, reversed-Z, depth testing and alpha blending
- MSAA 4x, shader derivatives (dFdx/dFdy)
- Texture sampling with LOD/Bias/Offset and mipmap generation

Renderer interface (abstract)
```cpp
class Renderer {
 public:
  std::shared_ptr<FrameBuffer> createFrameBuffer(bool offscreen);
  std::shared_ptr<Texture> createTexture(const TextureDesc &desc);
  std::shared_ptr<VertexArrayObject> createVertexArrayObject(const VertexArray &vertexArray);
  std::shared_ptr<ShaderProgram> createShaderProgram();
  std::shared_ptr<PipelineStates> createPipelineStates(const RenderStates &renderStates);
  std::shared_ptr<UniformBlock> createUniformBlock(const std::string &name, int size);
  std::shared_ptr<UniformSampler> createUniformSampler(const std::string &name, const TextureDesc &desc);

  void beginRenderPass(std::shared_ptr<FrameBuffer> &frameBuffer, const ClearStates &states);
  void setViewPort(int x, int y, int width, int height);
  void setVertexArrayObject(std::shared_ptr<VertexArrayObject> &vao);
  void setShaderProgram(std::shared_ptr<ShaderProgram> &program);
  void setShaderResources(std::shared_ptr<ShaderResources> &uniforms);
  void setPipelineStates(std::shared_ptr<PipelineStates> &states);
  void draw();
  void endRenderPass();
};
```

Getting started (build instructions)
Prerequisites
- CMake 3.10+
- C++ compiler with C++11 support
- Optional: Vulkan SDK (if you want Vulkan backend)

Clone
```bash
git clone https://github.com/keith2018/SoftGLRender.git
cd SoftGLRender
```

Build (cross-platform)
```bash
mkdir build
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

Run (Windows example)
- After a Release build the executable and assets are copied to the bin folder. From repository root:
```powershell
# PowerShell
cd .\bin\Release
.\SoftGLRender.exe
```

If you prefer running the software renderer directly from the build folder:
```powershell
cmake --build build --config Release
Start-Process .\build\Release\SoftGLRender.exe
```

Project layout
- assets — GLTF models, skyboxes and assets.json index
- src — main source
  - Base — utilities (file, timer, hash, ...)
  - Render — abstract renderer layer and implementations
    - Software — software rasterizer
    - OpenGL — OpenGL backend
    - Vulkan — Vulkan backend
  - Viewer — scene loading (Assimp), camera, UI, render pass orchestration
    - Shader/GLSL, Shader/Software — shader sources for each backend
- third_party — bundled external libs

Third-party libraries used
- assimp — model importing
- glfw — window + input
- glm — math
- glslang — GLSL compilation (for Vulkan/OpenGL)
- imgui — UI
- json11 — simple JSON
- stb_image — image loading
- VMA — Vulkan memory allocator

Notes and tips
- Running inside OneDrive may cause file syncing; exclude build artifacts or use a non-synced folder for large builds.
- If you enable the Vulkan renderer, install the LunarG SDK and set VULKAN_SDK accordingly.
- Use the OpenGL/Vulkan backends to compare visual and performance differences with the software path.
