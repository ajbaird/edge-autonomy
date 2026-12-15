cmake_minimum_required(VERSION 3.20)
project(embedded_autonomy LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif()

option(EMB_BUILD_TESTS "Build unit tests" ON)
option(EMB_BUILD_BENCH "Build benchmarks" ON)
if(EMB_BUILD_TESTS)
  enable_testing()
endif()

# Every module folder (common/, partN_*/chNN_*/) that has a CMakeLists.txt is
# added automatically, so a chapter becomes part of the build once we create
# its CMakeLists.txt.
file(GLOB_RECURSE EMB_MODULE_LISTS
  RELATIVE ${CMAKE_CURRENT_SOURCE_DIR}
  ${CMAKE_CURRENT_SOURCE_DIR}/common/CMakeLists.txt
  ${CMAKE_CURRENT_SOURCE_DIR}/part*/ch*/CMakeLists.txt)
list(SORT EMB_MODULE_LISTS)  # common/ sorts before part*/
foreach(lists ${EMB_MODULE_LISTS})
  get_filename_component(dir ${lists} DIRECTORY)
  message(STATUS "emb: adding module ${dir}")
  add_subdirectory(${dir})
endforeach()
