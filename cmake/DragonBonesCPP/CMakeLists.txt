# Wrapper for 3rd/DragonBonesCPP: static library, built directly from
# the DragonBones sources (bundled rapidjson headers included as-is).
set(dragonBonesSourceDir "${PROJECT_SOURCE_DIR}/3rd/DragonBonesCPP")

file(GLOB_RECURSE DRAGONBONES_SOURCES
    "${dragonBonesSourceDir}/DragonBones/src/dragonBones/*.cpp")

add_library(dragonbones STATIC ${DRAGONBONES_SOURCES})

target_include_directories(dragonbones
    PUBLIC
        "${dragonBonesSourceDir}/DragonBones/src"
        "${dragonBonesSourceDir}/3rdParty" # rapidjson (header-only)
)

# the core uses C++11/14 features; C++17 removes std::iterator which
# the bundled rapidjson still relies on
set_target_properties(dragonbones PROPERTIES CXX_STANDARD 14)

if(MSVC)
    # rapidjson/dragonbones trigger C4819 on non-UTF8 code pages
    target_compile_options(dragonbones PRIVATE /wd4819)
endif()
