add_library(reader_core STATIC
    src/placeholder.cpp
)

add_library(reader::core ALIAS reader_core)

target_include_directories(reader_core
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_compile_features(reader_core
    PUBLIC
        cxx_std_20
)
