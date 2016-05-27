[![Build Status](https://travis-ci.org/HorizonLauncher/Client.svg?branch=dev)](https://travis-ci.org/HorizonLauncher/Client)

## Watch our Linux Build Tutorial Video

[![Thumbnail](http://i.imgur.com/ZRhndv8.jpg)](https://www.youtube.com/watch?v=SejN6IDfoIY)

## Dependencies

These dependencies can vary depending on your distribution. **Use your distribution's package manager to install these.**

- CMake (`sudo apt-get install -y cmake`)
- Boost (`sudo apt-get install -y libboost-all-dev`)
- Qt5: (`sudo apt-get install -y qtbase5-dev qtdeclarative5-dev libqt5webkit5-dev libqt5gui5 qttools5-dev-tools qttools5-dev`)
 - Qt5Widgets
 - Qt5Core
 - Qt5Gui
 - Qt5Network
 - Qt5WebKit
 - Qt5WebKitWidgets
 - Qt5Sql
 - Qt5LinguistTools
- A C++ compiler with C++11 support (GCC 4.8 or higher, clang 3.1 or higher)
- Ninja (optional)
 - Ninja is faster than GNU make but normal GNU make works fine.
- Horizon Launcher
 - You can clone the repository using [Git](https://git-scm.com/) for easy updates, or if you just want a simple zip you can [download one.](https://github.com/HorizonLauncher/Client/archive/dev.zip)

## Process

1. Open a terminal
2. Use `cd` to set the current directory to the place you cloned the git repository. (eg. `cd ~/dev/HorizonLauncher`)
3. Create a new `build` directory to keep your working directory clean and cd into it:  
    `mkdir build && cd build`
4. Run CMake:  
    Using GNU Make: `cmake ..`  
    Using Ninja: `cmake .. -G Ninja`
5. Build Horizon:  
    Using GNU Make: `make -j$(expr $(nproc) + 1) -l$(nproc)`  
    Using Ninja:  `ninja`
6. Run it:  
    `./HorizonLauncher`