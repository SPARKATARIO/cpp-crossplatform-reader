add_library(reader_parsers STATIC
    src/placeholder.cpp
)

add_library(reader::parsers ALIAS reader_parsers)

target_include_directories(reader_parsers
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_link_libraries(reader_parsers
    PUBLIC
        reader::core
)
