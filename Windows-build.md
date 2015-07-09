# Building Project Ascension

The project is very much in alpha for now, but if you want to get involved, we'd love you to contribute! It's easier than you think to get everything up and running.

## Windows
### Dependencies
- CMake

    Just download [the installer](http://www.cmake.org/files/v3.2/cmake-3.2.3-win32-x86.exe) and install it wherever you want, make sure one of the "Add to path" radio buttons is checked.

- Boost

    You can either opt to [build](http://www.boost.org/doc/libs/1_58_0/more/getting_started/windows.html#or-build-binaries-from-source) the libraries yourself, but you can just as easily download [prebuilt](http://netcologne.dl.sourceforge.net/project/boost/boost/1.58.0/boost_1_58_0.zip) binaries. 

    Copy the 2nd `boost_1_58_0` folder to `C:\Boost`.

- Qt

    Depending on which compiler you want to use ([mingw](https://en.wikipedia.org/wiki/MSYS) or [msvc](https://en.wikipedia.org/wiki/Visual_C%2B%2B)), you'll need to install a version of Qt that is compatible with your setup. Currently, we're primarily targeting msvc, and there's an [issue](https://github.com/Proj-Ascension/Client/issues/52) with tray icons on mingw. Nevertheless, instructions are exactly the same for both.
    - Install the qt version from [this](http://www.qt.io/download-open-source/#section-2) list. (If installing the mingw version, make sure it's checked under Tools->mingw-(version))

- MSVC (if applicable)

    Sadly, Microsoft doesn't distribute the tools necessary to build applications in the SDK, so you need full Visual Studio in order to compile. Thankfully, the [community](http://go.microsoft.com/fwlink/?LinkId=517284) edition compiles just fine, free of charge. You don't need any of the extra features, so feel free to untick everything.

- Project Ascension (duh)
    
    The client team uses git, but if you just want to test the project, you can download a [stable](https://github.com/Proj-Ascension/Client/archive/master.zip) or [unstable](https://github.com/Proj-Ascension/Client/archive/dev.zip) archive of the repo.
### Process
- Open Qt Creator

<img src="http://i.imgur.com/f3dxjDt.png" height="400" width="600"/>

- Open project, navigate to where you unzipped the project & open CMakeLists.txt

<img src="http://i.imgur.com/1HKCMhx.png" height="400" width="600"/>

- Run CMake without arguments (msvc on the left, mingw on the right)

<img src="http://i.imgur.com/JRvfqIZ.png" height="400" width="600"/> <img src="http://i.imgur.com/sFmzigS.png" height="400" width="600" />

- Click the play button on the bottom left panel

<img src="http://i.imgur.com/5OdzWuq.png"/>