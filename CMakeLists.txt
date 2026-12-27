cmake_minimum_required(VERSION 3.21)

project(
    c_programming
    VERSION 0.1.0
    DESCRIPTION "HETFS Cross-Platform C Programming Course"
    LANGUAGES C
)

# ---------------------------------------------------------------------------
# Language standard
# ---------------------------------------------------------------------------

set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

# ---------------------------------------------------------------------------
# Compiler check
# ---------------------------------------------------------------------------

if(NOT CMAKE_C_COMPILER_ID MATCHES "^(Clang|AppleClang|GNU)$"
   OR CMAKE_C_COMPILER_FRONTEND_VARIANT STREQUAL "MSVC")
    message(FATAL_ERROR
        "Unsupported compiler: ${CMAKE_C_COMPILER_ID}. "
        "Use Clang, Apple Clang or GCC (not cl or clang-cl)."
    )
endif()

# ---------------------------------------------------------------------------
# Build options
# ---------------------------------------------------------------------------

# Off by default on Windows until verified in CI.
if(WIN32)
    set(HETFS_SANITIZERS_DEFAULT OFF)
else()
    set(HETFS_SANITIZERS_DEFAULT ON)
endif()

option(
    ENABLE_SANITIZERS
    "Enable AddressSanitizer and UndefinedBehaviorSanitizer"
    ${HETFS_SANITIZERS_DEFAULT}
)

# ---------------------------------------------------------------------------
# Testing
# ---------------------------------------------------------------------------

include(CTest)

# ---------------------------------------------------------------------------
# Target configuration
# ---------------------------------------------------------------------------

function(hetfs_configure_target target)
    target_compile_options(${target} PRIVATE
        -Wall
        -Wextra
        -Wpedantic
        -Werror
    )

    if(ENABLE_SANITIZERS)
        target_compile_options(${target} PRIVATE
            -fsanitize=address,undefined
            -fno-sanitize-recover=all
        )
        target_link_options(${target} PRIVATE
            -fsanitize=address,undefined
        )
    endif()

    if(UNIX)
        target_link_libraries(${target} PRIVATE m)
    endif()
endfunction()

# ---------------------------------------------------------------------------
# Module discovery
# ---------------------------------------------------------------------------

file(GLOB modules CONFIGURE_DEPENDS
    "${PROJECT_SOURCE_DIR}/modules/*"
)
list(SORT modules)

foreach(dir IN LISTS modules)
    if(NOT IS_DIRECTORY "${dir}")
        continue()
    endif()

    get_filename_component(name "${dir}" NAME)

    # Logic: every .c file except main.c and tests.
    file(GLOB logic CONFIGURE_DEPENDS "${dir}/*.c")
    list(FILTER logic EXCLUDE REGEX "/(main|test_[^/]*)\\.c$")

    file(GLOB tests CONFIGURE_DEPENDS "${dir}/test_*.c")

    # Application target
    if(EXISTS "${dir}/main.c")
        add_executable(${name}
            "${dir}/main.c"
            ${logic}
        )
        hetfs_configure_target(${name})
    endif()

    # Test targets: one executable per test file, each with its own main().
    if(BUILD_TESTING)
        foreach(test_source IN LISTS tests)
            get_filename_component(test_name "${test_source}" NAME_WE)
            set(target ${name}-${test_name})

            add_executable(${target}
                "${test_source}"
                ${logic}
            )
            hetfs_configure_target(${target})

            # Keep assert() active in Release builds.
            target_compile_options(${target} PRIVATE -UNDEBUG)

            add_test(NAME ${target} COMMAND ${target})
        endforeach()
    endif()
endforeach()
