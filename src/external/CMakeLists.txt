cmake_minimum_required(VERSION 3.22.1)
set(BUILD_SHARED_LIBS OFF)

    option(DOBBY_GENERATE_SHARED "Build Dobby as a shared library" OFF)
    option(BUILD_EXAMPLE "Build Dobby example" OFF)
    option(BUILD_TEST "Build Dobby test" OFF)
    set(NearBranch OFF CACHE BOOL "Disable near branch trampoline" FORCE)
    add_subdirectory(dobby)
    target_compile_options(dobby PRIVATE -w)


if (TARGET cxx::cxx)
    target_link_libraries(dobby cxx::cxx)
endif ()
