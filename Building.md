#### Dependencies
[SFML 2.4.0](https://github.com/SFML/SFML) - xygine uses the updated SFML API, other releases will not work. Building the latest source is recommended.

[ENet](http://enet.bespin.org/index.html) - used for the networking components of xygine

Optional - Cmake3 or higher. Cmake is optimal for non-windows platforms.

Compiler with at least partial C++14 support, notibly for `std::make_unique`. Visual Studio 2013 and higher has been tested to work, as has gcc4.9+

#### Building
###### Windows
The easiest route on Windows is to use the included Visual Studio 2017 solution, which also includes all the necessary libraries. Alternatively you can use cmake to generate make files for gcc. To switch between static and shared builds in Visual Studio use the 'Configuration Manager' to chose the build type.  

![](http://djfallen.com/images/xy/config_manager.png)

###### Linux
The included cmake file is designed primarily for use on linux systems. Once you have the dependencies installed run the included cmake file in the xygine directory

    cd xygine && mkdir build && cd build
    cmake ..
    make
    sudo make install

which will build xygine as a static library in Release mode by default. xygine can also be built in debug mode to generate debug symbols, and as both a static or shared library.

###### macOS
xygine can be built similarly to linux, using the CMake file provided.