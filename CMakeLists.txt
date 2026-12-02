cmake_minimum_required(VERSION 3.15)
project(HexEditor C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

set(COMMON_SOURCES
    src/main.c)

add_executable(HexEditor ${COMMON_SOURCES})
