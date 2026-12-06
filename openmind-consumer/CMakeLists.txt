cmake_minimum_required(VERSION 3.21)
project(example LANGUAGES CXX)

find_package(openmind CONFIG REQUIRED)
add_executable(example main.cpp)
target_link_libraries(example PRIVATE OpenMind::math)

enable_testing()
add_test(NAME openmind-consumer COMMAND example)
