#### Dependencies
[SFML 2.5.0](https://github.com/SFML/SFML) - xygine uses the updated SFML API, other releases will not work. Building the latest source is recommended.

[ENet](http://enet.bespin.org/index.html) - used for the networking components of xygine

Optional - Cmake3 or higher. Cmake is optimal for non-windows platforms.

Compiler with at least partial C++14 support, notibly for `std::make_unique`. Visual Studio 2013 and higher has been tested to work, as has gcc4.9+ and Xcode 9+

#### Building
###### Visual Studio
The easiest route on Windows is to use the included Visual Studio 2017 solution, which also includes all the necessary libraries. To switch between static and shared builds in Visual Studio use the 'Configuration Manager' to choose the build type.  

![](http://djfallen.com/images/xy/config_manager.png)

###### Cmake
A cmake configuration is included, and should be straightforward if you are familiar with CMake. For those not familiar with cmake, executing the following commands in the root folder should get you started (Make sure dependencies are installed beforehand):

    mkdir build && cd build
    cmake ..
    cmake --build . --target install

By default this will generate dynamic libraries in Debug mode. This can be modified using the standard CMake [variables](https://cmake.org/cmake/help/v3.10/manual/cmake-variables.7.html)

Other cmake variables:
- `BUILD_DEMO`: True to build the demo