cmake_minimum_required(VERSION 3.10)
project(PowerPlaySolver LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Force the compiler to look in the absolute path of your include directory
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/include)

# Define the absolute path to your source files explicitly
add_executable(solver_exe ${CMAKE_CURRENT_SOURCE_DIR}/src/main.cpp)

# Native hardware-level performance configurations
target_compile_options(solver_exe PRIVATE -O3 -march=native -ffast-math)
