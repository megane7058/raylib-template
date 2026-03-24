cmake_minimum_required(VERSION 4.2.0)

project(RaylibTemplate VERSION 0.1.0 LANGUAGES C CXX)

find_package(raylib CONFIG REQUIRED)

add_executable(${PROJECT_NAME} src/main.cpp)

target_link_libraries(${PROJECT_NAME} PRIVATE raylib)
