# Wrapper for 3rd/wren, which ships no upstream CMake support: static
# library from src/vm plus the optional standard library modules.
set(wrenSourceDir "${PROJECT_SOURCE_DIR}/3rd/wren")

file(GLOB WREN_VM_SOURCES       "${wrenSourceDir}/src/vm/*.c")
file(GLOB WREN_OPTIONAL_SOURCES "${wrenSourceDir}/src/optional/wren_opt_*.c")

add_library(wren STATIC ${WREN_VM_SOURCES} ${WREN_OPTIONAL_SOURCES})

target_include_directories(wren
    PUBLIC  "${wrenSourceDir}/src/include"
    PRIVATE "${wrenSourceDir}/src/vm"
            "${wrenSourceDir}/src/optional"
)
