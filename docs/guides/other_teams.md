---
status: incomplete
---

# Use code from other teams

Other teams publish their code as well, and some of it is worth trying. This page collects how to build it for the NAO.

!!! warning "Written for the NAO"
    None of these steps have been tried on the Booster K1.

## HTWK motion library

We build this library on the robot, because our NAO compiler had no C++17 support when this page was written. You need a robot with
[our Ubuntu image](setup/robot_setup.md#nao-v6).

Run this on the NAO:

```sh
sudo apt install git cmake g++ unzip

git clone https://github.com/NaoHTWK/HTWKMotion
wget https://gitlab.com/libeigen/eigen/-/archive/3.4.0/eigen-3.4.0.zip
unzip eigen-3.4.0.zip
# now copy the subfolder Eigen to HTWKMotion/eigen

cd HTWKMotion
mkdir build && cd build
cmake ../
cmake --build .
```

The result is `libWalkingEngine.a`.

## B-Human code release

!!! gap "Missing content"
    How to build and run the B-Human code release

## Build a CMake project for the NAO

Libraries usually come with CMake and not with our premake build. This minimal example builds a program for the NAO with the compiler
from our toolchain.

`helloworld.cpp`:

```cpp
#include <iostream>

int main(int argc, char *argv[]) {
  std::cout << "Hello World!" << std::endl;
  return 0;
}
```

`CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 2.8.9)

set(CMAKE_SYSTEM_PROCESSOR i686)

SET(CMAKE_C_COMPILER <path to linuxtoolchain repo>/toolchain_nao/compiler/bin/i686-berlinunited-linux-gnu-gcc)
SET(CMAKE_CXX_COMPILER <path to linuxtoolchain repo>/toolchain_nao/compiler/bin/i686-berlinunited-linux-gnu-g++)

project (hello)
add_executable(hello helloworld.cpp)
```

Build it:

```sh
mkdir build && cd build
cmake ../
cmake --build .
```

!!! gap "Missing content"
    - How to set the sysroot, which larger projects need
    - The same example for the K1
