cmake_minimum_required(VERSION 3.15)
project(Atmosphere)

include("${CMAKE_CURRENT_SOURCE_DIR}/../FenixEngine/cmake/FenixGame.cmake")

fenix_find_engine()
fenix_collect_imgui_sources(IMGUI_SOURCE_FILES VULKAN)

fenix_add_game_target(Atmosphere
  WIN32_EXE
  SOURCES main.cpp
  IMGUI_SOURCES ${IMGUI_SOURCE_FILES}
)

fenix_configure_game_target(Atmosphere
  PCH
  PIPEWIRE_X11
)

fenix_copy_resources_post_build(Atmosphere)
# fenix_compile_shaders(Atmosphere DEFINES -DFE_VULKAN TARGET_NAME SPIRV_Shaders)
