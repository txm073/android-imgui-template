set(IMGUI_SOURCES
        imgui.cpp
        imgui_demo.cpp
        imgui_draw.cpp
        imgui_tables.cpp
        imgui_widgets.cpp
        rlImGui.cpp
)

add_library(imguilib STATIC ${IMGUI_SOURCES})

# Include raylib header files
target_include_directories(imguilib PRIVATE "${CMAKE_SOURCE_DIR}/deps/raylib")

target_link_libraries(imguilib raylib)
