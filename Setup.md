### Requirements
* Visual Studio Code
* Python 3.7
* Compiling tools like MSVC, g++, clang
* CMake

### Dependencies
* SDL2
* LunarG Vulkan SDK
* GLEW
* Python 3.7

### Building the engine
1. Clone the repository with submodules
2. Download and install/extract the dependencies that you do not have(if you have already installed some of them, just replace them in _bin/config.json_. **If you change Vulkan, SDL or GLEW path, remember about imgui config inside _external_**):
    * [SDL2](https://www.libsdl.org/download-2.0.php) - extract to _external/SDL2-2.0.9_ and copy _SDL2.dll_ to _bin_
    * [LunarG Vulkan SDK](https://vulkan.lunarg.com/sdk/home) - install to _external/Vulkan_
    * [GLEW 2.1.0](https://sourceforge.net/projects/glew/files/glew/2.1.0/) - extract to _external/glew-2.1.0_ and copy _glew32.dll_ to _bin_
    * [Python 3.7](https://www.python.org/downloads/release/python-376/) - copy _include_, _libs_, _python3.dll_, _python37.dll_, _python37.pdb_ to _external/Python_
3. Use CMake to build assimp then copy .lib and .dll to _bin_ and check if in _bin/config.json_ is specified right version
4. Open the copied repositiory using Visual Studio Code
5. Compile the source code by pressing **Ctrl+Shift+B**. If you compile first time, you need to compile it twice, because at first time the reflection modules and reflection generator need to be compiled. There will be some errors while compiling first time, ignore them.