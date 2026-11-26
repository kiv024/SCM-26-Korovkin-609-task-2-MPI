cmake_minimum_required(VERSION 3.24)

project(EqSolver VERSION 0.1)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED True)

find_package(OpenMP REQUIRED)
find_package(MPI REQUIRED)
add_definitions(-Wall -O1 -fopenmp)
set(CMAKE_EXE_LINKER_FLAGS  "${CMAKE_EXE_LINKER_FLAGS} -fopenmp")

include_directories("${PROJECT_SOURCE_DIR}/include")
include_directories(SYSTEM ${MPI_INCLUDE_PATH})
file(GLOB CPP_SOURCES "source/*.cpp")
add_executable(EqSolver ${CPP_SOURCES} main.cpp)
target_link_libraries(EqSolver ${MPI_C_LIBRARIES})