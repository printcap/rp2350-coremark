# Generated Cmake Pico project file

cmake_minimum_required(VERSION 3.13)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Initialise pico_sdk from installed location
# (note this can come from environment, CMake cache etc)

# == DO NOT EDIT THE FOLLOWING LINES for the Raspberry Pi Pico VS Code Extension to work ==
if(WIN32)
    set(USERHOME $ENV{USERPROFILE})
else()
    set(USERHOME $ENV{HOME})
endif()
set(sdkVersion 2.2.0)
set(picotoolVersion 2.2.0-a4)

# Uncomment to build for ARM
# ARM Cortex-M33 cores (for Raspberry Pi Pico)
# or
# ARM Cortex-M0+ cores (for Raspberry Pi Pico2)
set(toolchainVersion 14_2_Rel1)

# RISC-V Hazard3 cores (only for Raspberry Pico2)
# set(toolchainVersion RISCV_ZCB_RPI_2_2_0_3)

set(picoVscode ${USERHOME}/.pico-sdk/cmake/pico-vscode.cmake)
if (EXISTS ${picoVscode})
    include(${picoVscode})
endif()
# ====================================================================================
# uncomment to build for Raspberry Pi Pico (RP2040)
# set(PICO_BOARD pico CACHE STRING "Board type")

# uncomment to build for Raspberry Pi Pico 2 (RP2350)
set(PICO_BOARD pico2 CACHE STRING "Board type")

# Pull in Raspberry Pi Pico SDK (must be before project)
include(pico_sdk_import.cmake)

project(coremark C CXX ASM)

# Initialise the Raspberry Pi Pico SDK
pico_sdk_init()

# Add executable. Default name is the project name, version 0.1

add_executable(coremark
    core_main.c
    core_matrix.c
    core_list_join.c
    core_state.c
    core_util.c
    core_portme.c)
target_compile_definitions(coremark PRIVATE
    ITERATIONS=5000
    REBUILD=1
    PERFORMANCE_RUN=1
)
# PERFORMANCE_RUN=1
# VALIDATION_RUN=1


pico_set_program_name(coremark "coremark")
pico_set_program_version(coremark "0.1")

# Modify the below lines to enable/disable output over UART/USB
pico_enable_stdio_uart(coremark 0)
pico_enable_stdio_usb(coremark 1)

# Add the standard library to the build
target_link_libraries(coremark
        pico_stdlib
        pico_malloc
        pico_multicore)

# Add the standard include files to the build
target_include_directories(coremark PRIVATE
        ${CMAKE_CURRENT_LIST_DIR}
)

# Add any user requested libraries
target_link_libraries(coremark
        #hardware_clocks
        )

pico_add_extra_outputs(coremark)
