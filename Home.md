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


# Install WxWidgets in Ubuntu 20.04 focal

 sudo apt-key adv --fetch-keys https://repos.codelite.org/CodeLite.asc
 sudo apt-add-repository 'deb [arch=amd64] https://repos.codelite.org/wx3.1.5/ubuntu/ focal universe'
 sudo apt update
 sudo apt install libwxbase3.1-0-unofficial libwxbase3.1unofficial-dev libwxgtk3.1-0-unofficial libwxgtk3.1unofficial-dev wx3.1-headers wx-common libwxgtk-media3.1-0-unofficial
 sudo apt install libwxgtk-media3.1unofficial-dev libwxgtk-webview3.1-0-unofficial libwxgtk-webview3.1unofficial-dev libwxgtk-webview3.1-0-unofficial-dbg libwxbase3.1-0-unofficial-dbg
 sudo apt install libwxgtk3.1-0-unofficial-dbg libwxgtk-media3.1-0-unofficial-dbg wx3.1-i18n wx3.1-examples


Reference : wxWidgets 3.1 Packages and Repositories
