if (EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/Catch2/CMakeLists.txt")
    add_subdirectory(Catch2)
else()
    find_package(Catch2 3 QUIET CONFIG)
    if (NOT Catch2_FOUND)
        message(FATAL_ERROR
            "Tests require Catch2 v3. Install its development package, run "
            "'git submodule update --init tests/Catch2', or disable tests "
            "with -DBUILD_TESTING=OFF.")
    endif()
endif()

add_subdirectory(src)
add_subdirectory(Cases)


