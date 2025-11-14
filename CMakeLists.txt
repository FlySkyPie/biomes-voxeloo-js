cmake_minimum_required (VERSION 3.15...4.0)

project(
    VoxelooJs
    VERSION 0.1.0
    LANGUAGES CXX)

set(CEREAL_BUILD_DOC OFF)
set(EIGEN_BUILD_DOC OFF)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_BUILD_TYPE debug)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++20")
set(VOXELOO_BUILD_TEST OFF)

set(SKIP_PERFORMANCE_COMPARISON ON)
set(ENABLE_TESTING OFF)
set(USE_THIRDPARTY_LIBRARIES OFF)
set(CURL_USE_OPENSSL OFF)
set(CURL_USE_LIBPSL OFF)

set(BUILD_TESTING OFF)
set(CIVETWEB_BUILD_TESTING OFF)
set(CIVETWEB_ENABLE_CXX ON)

include(cmake/CPM.cmake)

CPMAddPackage("gh:civetweb/civetweb@1.16") # Required by prometheus-cpp pull
add_library(civetweb::civetweb-cpp ALIAS civetweb-cpp)

CPMAddPackage("gh:curl/curl#curl-8_17_0") # Required by prometheus-cpp push

CPMAddPackage(
    URI "gl:libeigen/eigen#3.4.0"
    OPTIONS
        "EIGEN_BUILD_DOC OFF"
)
CPMAddPackage("gh:USCiLab/cereal@1.3.2")
CPMAddPackage("gh:martinus/robin-hood-hashing#3.11.5")

CPMAddPackage("gh:madler/zlib@1.3.1")
add_library(ZLIB::ZLIB ALIAS zlib)

CPMAddPackage("gh:FlySkyPie/biomes-voxeloo-geometry@0.1.1")
CPMAddPackage("gh:FlySkyPie/biomes-voxeloo-light-kernelry@0.1.3")
CPMAddPackage(
    NAME OpenSimplexNoise
    GITHUB_REPOSITORY "FlySkyPie/OpenSimplexNoise"
    GIT_TAG v1.0.3
    OPTIONS 
        "OSN_BUILD_STATIC ON"
        "OSN_BUILD_SHARED OFF"
)
CPMAddPackage("gh:FlySkyPie/tomasakeninemoeller@1.0.0")
CPMAddPackage("gh:jupp0r/prometheus-cpp@1.0.1")
CPMAddPackage("gh:FlySkyPie/biomes-voxeloo@0.2.0")

set(VOXELOO_SOURCES
    src/anima.cpp
    src/buffers.cpp
    src/common.cpp
    src/ext.cpp
    src/march.cpp
    src/memory.cpp
    src/shards.cpp
    src/tensors.cpp
    src/voxels.cpp
)

set(VOXELOO_LIBRARIES
    VoxelooGeometry
    VoxelooLightKernelry
    Voxeloo
    OpenSimplexNoise
    robin_hood::robin_hood
    Eigen3::Eigen
    cereal::cereal
    tomasakeninemoeller
    civetweb::civetweb-cpp
    prometheus-cpp::core
    libzstd_static
    embind
)

set(VOXELOO_LINK_OPTIONS
    # Configure memory such that we can dynamically set the heap size up to 4GB.
    # We typically allocate a fixed amount and cap further growth to that level.
    "-s IMPORTED_MEMORY=1"
    "-s ALLOW_MEMORY_GROWTH"
    "-s ABORTING_MALLOC=1"
    "-s MAXIMUM_MEMORY=4GB"

    # Enable and disable features.
    "-s STACK_SIZE=5MB"
    "-s MODULARIZE=1"
    # EXPORT_NAME isn't that important, but if unspecified, Emscripten's
    # chosen default, "Module", conflicts with a variable name it later declares
    # after nextjs applies a transformation to it.
    "-s EXPORT_NAME=Voxeloo"
    "-s NO_DISABLE_EXCEPTION_CATCHING"
    "-s USE_PTHREADS=0"
    "-s WASM_BIGINT=1"
    "-s NODEJS_CATCH_REJECTION=0"
    "-s NODEJS_CATCH_EXIT=0"
    "-s EXPORT_EXCEPTION_HANDLING_HELPERS"
)

add_executable(${PROJECT_NAME}-normal ${VOXELOO_SOURCES})

target_link_libraries(
    ${PROJECT_NAME}-normal
    PRIVATE
    ${VOXELOO_LIBRARIES}
)

target_link_options(
    ${PROJECT_NAME}-normal
    PUBLIC 
    ${VOXELOO_LINK_OPTIONS}
)

target_include_directories(
    ${PROJECT_NAME}-normal
    PUBLIC 
    ${PROJECT_SOURCE_DIR}/include
)

add_executable(${PROJECT_NAME}-simd ${VOXELOO_SOURCES})

target_compile_options(
    ${PROJECT_NAME}-simd
    PRIVATE
    -msimd128
)

target_link_libraries(
    ${PROJECT_NAME}-simd
    PRIVATE
    ${VOXELOO_LIBRARIES}
)

target_link_options(
    ${PROJECT_NAME}-simd
    PUBLIC 
    ${VOXELOO_LINK_OPTIONS}
    -msimd128
)

target_include_directories(
    ${PROJECT_NAME}-simd
    PUBLIC 
    ${PROJECT_SOURCE_DIR}/include
)

set_target_properties(${PROJECT_NAME}-normal PROPERTIES OUTPUT_NAME "voxeloo-normal")
set_target_properties(${PROJECT_NAME}-simd PROPERTIES OUTPUT_NAME "voxeloo-simd")