# GoogleTest or Catch2 will be integrated here once selected.

add_executable(reader_smoke_test
    smoke_test.cpp
)

target_link_libraries(reader_smoke_test
    PRIVATE
        reader::core
        reader::parsers
)

add_test(NAME reader_smoke_test COMMAND reader_smoke_test)
