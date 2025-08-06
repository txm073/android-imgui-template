# For more information about using CMake with Android Studio, read the
# documentation: https://d.android.com/studio/projects/add-native-code.html

# Set the minimum required version of CMake
cmake_minimum_required(VERSION 3.22.1)

# Set standards for C and C++
set(CMAKE_C_STANDARD 99)
set(CMAKE_CXX_STANDARD 17)
set(SOURCE_DIR "${CMAKE_SOURCE_DIR}/src")
message("SOURCEDIR: ${SOURCE_DIR}")

# Fetch all source files for your project (recursively), excluding 'deps' source files
#file(GLOB_RECURSE SOURCES "${SOURCE_DIR}/*.c" "${SOURCE_DIR}/*.cpp")
set(SOURCES ${SOURCE_DIR}/main.cpp)
set_source_files_properties(${SOURCES} PROPERTIES LANGUAGE CXX)

# Set the project name based on the name given on the gradle.properties
project("${APP_LIB_NAME}")
if (NOT BUILD_ANDROID)
    message("-- Configuring for desktop...")
    add_executable(${APP_LIB_NAME} ${SOURCES})
else()
    # Add headers directory for android_native_app_glue.c
    include_directories(${ANDROID_NDK}/sources/android/native_app_glue/)
    # Add android_native_app_glue.c to the source files
    list(APPEND SOURCES ${ANDROID_NDK}/sources/android/native_app_glue/android_native_app_glue.c)
    # Define compiler macros for the library
    add_library(${APP_LIB_NAME} SHARED ${SOURCES})
    target_compile_definitions(${APP_LIB_NAME} PRIVATE PLATFORM_ANDROID __ANDROID__)
    message("-- Configuring for android...")
endif()

# Include raylib and raymob as a subdirectories
if (BUILD_ANDROID)
    set_directory_properties(PROPERTIES COMPILE_DEFINITIONS BUILD_ANDROID=ON)
else()
    set_directory_properties(PROPERTIES COMPILE_DEFINITIONS NO_BUILD_ANDROID=ON)
endif()
add_subdirectory(${CMAKE_SOURCE_DIR}/deps/raylib)
if (BUILD_ANDROID)
    message("-- Adding raymob subdirectory...")
    add_subdirectory(${CMAKE_SOURCE_DIR}/deps/raymob)
endif()
add_subdirectory(${CMAKE_SOURCE_DIR}/deps/imgui)

# Apply flags depending on the build type
if(CMAKE_BUILD_TYPE MATCHES "Debug")
    target_compile_definitions(${APP_LIB_NAME} PRIVATE _DEBUG DEBUG)
endif()

# Include raylib and raymob header files
target_include_directories(${APP_LIB_NAME} PRIVATE "${CMAKE_SOURCE_DIR}/deps/raylib")
if (BUILD_ANDROID)
    message("-- Targeting raymob include directory...")
    target_include_directories(${APP_LIB_NAME} PRIVATE "${CMAKE_SOURCE_DIR}/deps/raymob")
endif()
target_include_directories(${APP_LIB_NAME} PRIVATE "${CMAKE_SOURCE_DIR}/deps/imgui")

# Link required libraries to the native application
if (BUILD_ANDROID STREQUAL "OFF")
    target_link_libraries(${APP_LIB_NAME} PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/libs/raylib-${CMAKE_HOST_SYSTEM_NAME}.a" imguilib)
else()
    target_link_libraries(${APP_LIB_NAME} PUBLIC raylib raymoblib imguilib)
endif()
