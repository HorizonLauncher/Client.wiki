[![Build Status](https://travis-ci.org/HorizonLauncher/Client.svg?branch=dev)](https://travis-ci.org/HorizonLauncher/Client)

There are snapshot builds available for Windows- [check out this page for more information](https://github.com/HorizonLauncher/Client/releases).

### Dependencies
- CMake

  - Just download [the installer](http://www.cmake.org/files/v3.2/cmake-3.2.3-win32-x86.exe) and install it wherever you want, make sure one of the "Add to path" radio buttons is checked.

- Boost

    You can either opt to [build](http://www.boost.org/doc/libs/1_58_0/more/getting_started/windows.html#or-build-binaries-from-source) the libraries yourself, but you can just as easily download [prebuilt](http://netcologne.dl.sourceforge.net/project/boost/boost/1.58.0/boost_1_58_0.zip) binaries. 

    - Copy the 2nd `boost_1_58_0` folder to `C:\Boost`.

- Qt >= 5.0 <= 5.5
    - Install the qt version from [this](http://www.qt.io/download-open-source/#section-2) list. (If installing the mingw version, make sure it's checked under Tools->mingw-(version))
    - Make **SURE you install a version of Qt lower or equal to 5.5** otherwise Horizon won't build.

- Horizon Launcher (duh)
    
    - You can clone the repository using [Git](https://git-scm.com/) for easy updates, or if you just want a simple zip you can [download one.](https://github.com/HorizonLauncher/Client/archive/dev.zip).

## Process

### Qt Creator

1. Open Qt Creator

2. Open project, navigate to where you unzipped the project & open CMakeLists.txt

3. Run CMake without arguments.

4. Click the play button on the bottom left panel, or press `Ctrl-R`

### CLion

0. Install [msysgit](https://git-for-windows.github.io/) and make sure that you tick either the 2nd option or the 3rd option.

1. Open CLion

2. "Check out from version control" -> "Git"

3. Input the Git URL

4. Choose a directory to clone the repo to

5. Open the directory

6. Click play