[![Build Status](https://travis-ci.org/HorizonLauncher/Client.svg?branch=dev)](https://travis-ci.org/HorizonLauncher/Client)
## Dependencies

These dependencies can vary depending on your distribution. Use your distribution's package manager to install these.

- CMake
- Boost
- Qt5
- GCC 4.8 or higher, clang 3.1 or higher (just get C++11 support)
- Ninja (optional) 

    We use Ninja internally and on our travis builds, due to the speed advantanges, but normal GNU make works fine
- Horizon Launcher (duh)
    
    The client team uses git, but if you just want to test the project, you can download a [stable](https://github.com/HorizonLauncher/Client/archive/master.zip) or [unstable](https://github.com/HorizonLauncher/Client/archive/dev.zip) archive of the repo.

## Process

1. Open a terminal
2. Use `cd` to set the current directory to the place you cloned the git repository. (eg. `cd ~/dev/HorizonLauncher`)
3. Create a build folder, so you can keep your git repository clean. (eg. `mkdir build`)
4. `cd` into the build folder.
5. Run `cmake HL_REPO`, replacing HL_REPO with the location of the git repository. (or `cmake HL_REPO -G "Ninja")
6. `make -j$(expr $(nproc) + 1) -l$(nproc)` (or `ninja`)