cmake_minimum_required(VERSION 3.22)

project(cpp-crossplatform-reader VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

option(READER_BUILD_UI "Build reader_ui target" ON)
option(READER_BUILD_TESTS "Build test targets" ON)

add_subdirectory(core)
add_subdirectory(parsers)

if(READER_BUILD_UI)
    add_subdirectory(ui)
endif()

if(READER_BUILD_TESTS)
    include(CTest)
    enable_testing()
    add_subdirectory(tests)
endif()
