[![Build Status](https://travis-ci.org/HorizonLauncher/Client.svg?branch=dev)](https://travis-ci.org/HorizonLauncher/Client)

There are snapshot builds available for OS X- [check out this page for more information](https://github.com/HorizonLauncher/Client/releases).


## Dependencies

- XCode

    Install this from [the app store](https://itunes.apple.com/gb/app/xcode/id497799835?mt=12). XCode itself isn't needed, but the tools it installs are required. [Yosemite](https://itunes.apple.com/gb/app/os-x-yosemite/id915041082?mt=12) is required to install the latest version of XCode, previous versions _may_ work but aren't supported.

- CMake

    The easiest way to install CMake on OS X is via [homebrew](http://www.brew.sh), invoking via `brew install cmake`.

- Qt

    Download the [installer](http://download.qt.io/official_releases/qt/5.5/5.5.0/qt-opensource-mac-x64-clang-5.5.0.dmg) from the official website and install as normal.

- Boost

    Also available through [homebrew](http://www.brew.sh), `brew install boost`.

## Process

1. Clone the directory somewhere on the filesystem `git clone https://www.github.com:/HorizonLauncher/Client -b dev`
2. Create a directory to keep build files separate from the rest of the source code `mkdir build; cd build`
3. Either export `CMAKE_PREFIX_PATH=/path/to/qt/lib/cmake` in your `$HOME/.xprofile` or build with `cmake .. -DCMAKE_PREFIX_PATH=/path/to/qt/lib/cmake` (Default: /Users/\<username\>/Qt\<version\>/\<minor version\>/clang_64/lib/cmake)
4. Compile with `make`