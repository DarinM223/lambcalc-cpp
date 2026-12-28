cmake_minimum_required(VERSION 3.28)
project(lambcalc-cpp)

find_package(LLVM 19.1 CONFIG REQUIRED)

include_directories(SYSTEM ${LLVM_INCLUDE_DIRS})

include(FetchContent)

# Downloads googletest from external git repository.
FetchContent_Declare(
    googletest
    URL https://github.com/google/googletest/archive/03597a01ee50ed33e9dfd640b249b4be3799d395.zip
)
set(BENCHMARK_ENABLE_TESTING off)
FetchContent_Declare(
  googlebenchmark
    GIT_REPOSITORY https://github.com/google/benchmark.git
    GIT_TAG v1.9.5)
set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googletest googlebenchmark)

add_compile_options("-Wall" "-Wextra" "-Wpedantic" "-Werror=invalid-pch" "$<$<CONFIG:Release>:-O2>" "$<$<CONFIG:Debug>:-g;-fsanitize=address,leak,undefined>")
add_link_options("$<$<CONFIG:Debug>:-g;-fsanitize=address,leak,undefined>")
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_EXTENSIONS ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CMAKE_CXX_MODULE_STD OFF)
set(CMAKE_CXX_SCAN_FOR_MODULES OFF)

include_directories(include/)

file(
    GLOB_RECURSE SOURCES
    src/ast.cpp
    src/anf.cpp
    src/anf_computed_goto.cpp
    src/visitor.cpp
    src/convert.cpp
    src/hoist.cpp
    src/lower.cpp
    src/lexer.cpp
    src/parser.cpp
    src/rename.cpp
)
file(
    GLOB_RECURSE TEST_SOURCES
    test/anf.cpp
    test/convert.cpp
    test/hoist.cpp
    test/lower.cpp
    test/lexer.cpp
    test/parser.cpp
    test/rename.cpp
    test/arena.cpp
)

set(LAMBCALC_PRECOMPILE_HEADERS
    <algorithm>
    <cassert>
    <concepts>
    <cstddef>
    <cstdint>
    <deque>
    <functional>
    <iostream>
    <memory>
    <new>
    <optional>
    <queue>
    <set>
    <sstream>
    <stack>
    <string>
    <unordered_map>
    <utility>
    <variant>
    <vector>
)

add_library(lambcalc-lib ${SOURCES})
target_compile_features(lambcalc-lib PUBLIC cxx_std_23)
target_precompile_headers(lambcalc-lib PRIVATE ${LAMBCALC_PRECOMPILE_HEADERS})

add_executable(lambcalc src/main.cpp)
target_link_libraries(lambcalc PRIVATE LLVM lambcalc-lib)
target_compile_features(lambcalc PUBLIC cxx_std_23)

add_executable(lambcalc-bench bench/anf.cpp)
target_link_libraries(lambcalc-bench PRIVATE LLVM lambcalc-lib benchmark::benchmark_main)
target_compile_features(lambcalc-bench PUBLIC cxx_std_23)

enable_testing()

add_executable(lambcalc-test ${TEST_SOURCES})
target_link_libraries(lambcalc-test PRIVATE LLVM lambcalc-lib gtest_main gmock_main)
target_compile_features(lambcalc-test PUBLIC cxx_std_23)
target_precompile_headers(lambcalc-test REUSE_FROM lambcalc-lib)

include(GoogleTest)
gtest_discover_tests(lambcalc-test)