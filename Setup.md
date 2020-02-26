## Requirements
* Visual Studio Code
* Python 3.7
* Compiling tools like MSVC, g++, clang

## Dependencies
* SDL2
* LunarG Vulkan SDK
* GLEW
* Python 3.7

## Building the engine
1. Clone the repository
2. Download the dependencies:
    * [SDL2](https://www.libsdl.org/download-2.0.php)
    * [LunarG Vulkan SDK](https://vulkan.lunarg.com/sdk/home)
    * [GLEW 2.1.0](https://sourceforge.net/projects/glew/files/glew/2.1.0/)
    * [Python 3.7](https://www.python.org/downloads/release/python-376/)
3. Install the LunarG Vulkan SDK to external/Vulkan folder, the SDL2 extract to SDL2-2.0.9 folder and move SDL2.dll to bin folder
4. Open the copied repositiory using Visual Studio Code
5. Compile the source code by pressing **Ctrl+Shift+B**. If you compile first time, you need to compile it twice, because at first time the reflection modules and reflection generator need to be compiled. There will be some errors while compiling first time, ignore them.