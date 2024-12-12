Libraries used:
* SDL2
* dearimgui
* assimp
* libktx
* glew
* volk
* stb (stb_image)
* pybind11
* sol2
* physfs
* glm
* fmt
* protobuf
* vma
* spriv-cross 
* nlohman-json
* argh
* imnodes
* imfile-browser
* tracy
* NekoLib
* concurrent_queue

Next steps:
### SDL3
Update to SDL3. 
Problem: 
- dearimgui examples are not yet uploaded to vcpkg (use source?). 
Advantages:
- Dialog API to remove imfilebrowser
- Create process for the editor
- Async I/O, even faster file loading?
- CLipboard API to copy paste element
- Move editor to Renderer and use GPU API (for compute for example)?