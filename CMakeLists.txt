cmake_minimum_required(VERSION 3.16)

project(CNC_GCode_Visualizer
    VERSION 1.0
    LANGUAGES CXX
)

# Use C++17
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Find OpenGL
find_package(OpenGL REQUIRED)

# Find GLFW
find_package(glfw3 CONFIG REQUIRED)

# Find GLEW
find_package(GLEW REQUIRED)

# Source files
add_executable(cnc_3d
    src/main.cpp
    src/GCodeInterpreter.cpp
    src/OpenGLVisualizer.cpp
)

# Include headers
target_include_directories(cnc_3d PRIVATE include)

# Link libraries
target_link_libraries(cnc_3d
    OpenGL::GL
    glfw
    GLEW::GLEW
)
