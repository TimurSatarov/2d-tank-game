cmake_minimum_required(VERSION 4.0)
project(2d_tank_game)

set(CMAKE_CXX_STANDARD 20)

add_executable(2d_tank_game src/main.cpp
        src/core/Game.cpp
        src/core/Game.h)
