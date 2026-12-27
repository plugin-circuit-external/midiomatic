# One of the six plugins as a WCLAP, CIRCUIT_FORGE_BUNDLE says which. The originals have no editor, so they get the kit's. See
# docs/dpf.md in circuit-forge.
cmake_minimum_required(VERSION 3.25)
project(midiomatic VERSION 0.2.1 LANGUAGES C CXX ASM)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CIRCUIT_FORGE "${CMAKE_CURRENT_LIST_DIR}/../../circuit-forge" CACHE PATH "circuit-forge checkout")
set(CIRCUIT_FORGE_BUNDLE "midi-cc-map-x4" CACHE STRING "Which plugin")

set(FOLDER_midi-cc-map-x4 MIDICCMapX4)
set(DESCRIPTION_midi-cc-map-x4 "Maps one controller to up to four others")
set(FOLDER_midi-cc-recorder MIDICCRecorder)
set(DESCRIPTION_midi-cc-recorder "Stores controller values and sends them again when triggered")
set(FOLDER_midi-cc-to-pressure MIDICCToPressure)
set(DESCRIPTION_midi-cc-to-pressure "Turns a controller into channel pressure")
set(FOLDER_midi-pb-to-cc MIDIPBToCC)
set(DESCRIPTION_midi-pb-to-cc "Turns pitch bend into controllers")
set(FOLDER_midi-pressure-to-cc MIDIPressureToCC)
set(DESCRIPTION_midi-pressure-to-cc "Turns channel pressure into a controller")
set(FOLDER_midi-sys-filter MIDISysFilter)
set(DESCRIPTION_midi-sys-filter "Filters MIDI system messages")
set(FOLDER "${FOLDER_${CIRCUIT_FORGE_BUNDLE}}")
if(NOT FOLDER)
    message(FATAL_ERROR "No plugin for the bundle ${CIRCUIT_FORGE_BUNDLE}")
endif()

set(ROOT "${CMAKE_CURRENT_LIST_DIR}/..")
set(SRC "${ROOT}/plugins/${FOLDER}")
set(CIRCUIT_FORGE_DPF "${ROOT}/dpf")
include("${CIRCUIT_FORGE}/cmake/circuit-forge-dpf.cmake")

string(TOLOWER "${FOLDER}" id) # the end of its LV2 URI
set(BUNDLE "${CMAKE_BINARY_DIR}/${CIRCUIT_FORGE_BUNDLE}.wclap")
add_executable(midiomatic "${SRC}/Plugin${FOLDER}.cpp")
target_compile_definitions(midiomatic PRIVATE
    DISTRHO_PLUGIN_CLAP_ID="de.chrisarndt.${id}" # the original has no CLAP id
    "DISTRHO_PLUGIN_CLAP_FEATURES=\"note-effect\""
    WCLAP_DPF_NO_SOUND_OFF # a reset would store 32 of them in MIDI CC Recorder
    WCLAP_DPF_VERSION="${PROJECT_VERSION}" WCLAP_DPF_DESCRIPTION="${DESCRIPTION_${CIRCUIT_FORGE_BUNDLE}}")
circuit_forge_page(midiomatic BUNDLE "${BUNDLE}")
circuit_forge_dpf_module(midiomatic BUNDLE "${BUNDLE}" INFO "${SRC}")
add_custom_command(TARGET midiomatic POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy "${ROOT}/LICENSE" "${BUNDLE}/LICENSE" VERBATIM)
