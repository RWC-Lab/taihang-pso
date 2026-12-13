cmake_minimum_required(VERSION 3.21)
project(taihang_pso VERSION 0.1.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Debug CACHE STRING "Build type")
endif()

option(TAIHANG_PSO_BUILD_TESTS "Build PSO tests" ${PROJECT_IS_TOP_LEVEL})
option(TAIHANG_PSO_BUILD_BENCHMARKS "Build PSO benchmarks" ${PROJECT_IS_TOP_LEVEL})
option(TAIHANG_PSO_BUILD_EXPERIMENTS "Build experimental PSO benchmarks" OFF)
set(TAIHANG_PRIMITIVES_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../taihang-primitives"
    CACHE PATH "Path to the Taihang Primitives source checkout")

if(NOT TARGET taihang::primitives)
    if(NOT EXISTS "${TAIHANG_PRIMITIVES_DIR}/CMakeLists.txt")
        message(FATAL_ERROR "Set TAIHANG_PRIMITIVES_DIR to a Taihang Primitives source checkout.")
    endif()
    add_subdirectory("${TAIHANG_PRIMITIVES_DIR}" "${CMAKE_CURRENT_BINARY_DIR}/taihang_primitives_build")
endif()

add_library(taihang_pso STATIC
    source/two_party/cwprf_mqrpmt.cpp
    source/two_party/cwprf_psi.cpp
    source/two_party/mqrpmt_pso.cpp
    source/two_party/mqrpmt_private_id.cpp)
add_library(taihang::pso ALIAS taihang_pso)
target_include_directories(taihang_pso PUBLIC
    "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>")
target_link_libraries(taihang_pso PUBLIC taihang::primitives)
target_compile_features(taihang_pso PUBLIC cxx_std_20)
# Public core headers use platform intrinsics in consumers as well as libraries.
function(taihang_pso_apply_arch_flags target)
    if(NOT MSVC)
        target_compile_options(${target} PRIVATE -Wall -Wno-deprecated-declarations)
        if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|amd64|AMD64")
            target_compile_options(${target} PRIVATE -maes -msse4.2 -mpclmul)
        elseif(CMAKE_SYSTEM_PROCESSOR MATCHES "arm64|aarch64|ARM64")
            target_compile_options(${target} PRIVATE -march=armv8-a+crypto+simd)
        endif()
    endif()
endfunction()
taihang_pso_apply_arch_flags(taihang_pso)

if(TAIHANG_PSO_BUILD_TESTS)
    enable_testing()
    find_package(GTest REQUIRED)
    include(GoogleTest)
    file(GLOB test_sources CONFIGURE_DEPENDS tests/two_party/test_*.cpp)
    foreach(source IN LISTS test_sources)
        get_filename_component(name "${source}" NAME_WE)
        set(target "${name}_two_party")
        add_executable(${target} "${source}")
        target_link_libraries(${target} PRIVATE taihang::pso GTest::gtest_main)
        taihang_pso_apply_arch_flags(${target})
        gtest_discover_tests(${target} NO_PRETTY_VALUES TEST_PREFIX "two_party."
            PROPERTIES TIMEOUT 120 RUN_SERIAL TRUE)
    endforeach()
endif()

if(TAIHANG_PSO_BUILD_BENCHMARKS)
    file(GLOB benchmark_sources CONFIGURE_DEPENDS benchmarks/two_party/bench_*.cpp)
    foreach(source IN LISTS benchmark_sources)
        get_filename_component(name "${source}" NAME_WE)
        set(target "${name}_two_party")
        add_executable(${target} "${source}")
        target_link_libraries(${target} PRIVATE taihang::pso)
        taihang_pso_apply_arch_flags(${target})
    endforeach()
endif()

if(TAIHANG_PSO_BUILD_EXPERIMENTS)
    add_executable(bench_cwprf_mqrpmt_optimized_two_party
        experimental/two_party/cwprf_mqrpmt_optimized.cpp
        experimental/two_party/bench_cwprf_mqrpmt_optimized.cpp)
    target_link_libraries(bench_cwprf_mqrpmt_optimized_two_party PRIVATE taihang::pso)
    taihang_pso_apply_arch_flags(bench_cwprf_mqrpmt_optimized_two_party)
endif()
