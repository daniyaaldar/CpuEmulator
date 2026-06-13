cmake_minimum_required(VERSION 3.20)

project(CpuEmulator)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(CpuEmulator
    src/main.cpp
    src/CPU.cpp
)

target_include_directories(CpuEmulator PRIVATE include)