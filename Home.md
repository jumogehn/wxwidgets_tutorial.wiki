# Install WxWidgets in Windows

- Use cmake-gui.
- Set CMAKE_INSTALL_PREFIX other place than Program Files directory. Space in a directory name makes unix style tools foolish.
- Set wxBUILD_SAMPLES 'ALL' to see sample wxwidgets' apps.
- Set wxBUILD_VENDOR any string you want. I've set it to "happynhealthy".
- Configure with x64 unless you want WIN32.
- Launch Visual Studio with admin privilege.
- Openup wxWidgets.sln under the build directory.
- Compile ALL_BUILD and INSTALL for both Debug and Release.
- Finally set environment variable $(wxwin) to CMAKE_INSTALL_PREFIX where the wxWidgets are installed.(ex. C:\wx-3.1.5) This veriable wouldn't needed if you installed this library under Program Files directory. But you didn't and you need this variable to be set.
