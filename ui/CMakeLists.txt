add_executable(reader_ui
    src/main.cpp
)

target_link_libraries(reader_ui
    PRIVATE
        reader::core
        reader::parsers
)
