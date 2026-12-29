cmake_minimum_required(VERSION 3.22)
project(PitchFold VERSION 0.2.0)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED YES)

# ── Suite foundation (enkerli-juce submodule): JUCE resolution + archetypes ──
# enkerli-juce is a git submodule — a plain `git clone` leaves it empty and
# the include below then fails with a cryptic "Unknown CMake command".
# Initialize it automatically so fresh clones just work.
if(NOT EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/enkerli-juce/cmake/EnkerliPlugin.cmake")
    find_package(Git QUIET)
    if(GIT_FOUND AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/.git")
        message(STATUS "enkerli-juce submodule is empty — running git submodule update --init")
        execute_process(COMMAND "${GIT_EXECUTABLE}" submodule update --init enkerli-juce
                        WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
                        RESULT_VARIABLE _submod_rc)
    endif()
    if(NOT EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/enkerli-juce/cmake/EnkerliPlugin.cmake")
        message(FATAL_ERROR "enkerli-juce submodule missing. Run: git submodule update --init")
    endif()
endif()
include("${CMAKE_CURRENT_SOURCE_DIR}/enkerli-juce/cmake/EnkerliPlugin.cmake")
enkerli_resolve_juce()

# ── Platform detection ────────────────────────────────────────────────────────
set(IS_IOS FALSE)
set(IS_MACOS FALSE)
if(CMAKE_SYSTEM_NAME STREQUAL "iOS")
    set(IS_IOS TRUE)
    message(STATUS "Configuring for iOS")
elseif(APPLE)
    set(IS_MACOS TRUE)
    message(STATUS "Configuring for macOS")
endif()

if(IS_IOS)
    set(CMAKE_OSX_DEPLOYMENT_TARGET "16.0" CACHE STRING "Minimum iOS version")
elseif(IS_MACOS)
    set(CMAKE_OSX_DEPLOYMENT_TARGET "12.0" CACHE STRING "Minimum macOS version")
endif()

# ── Plugin (aumi archetype — the known-good MIDI-effect settings) ────────────
# BUNDLE_ID stays "com.enkerli.PitchFold" (capital P): installed devices have
# it; the archetype's lowercase default would orphan them.
enkerli_add_midi_effect_plugin(PitchFold
    PLUGIN_CODE    Pqf1
    BUNDLE_ID      "com.enkerli.PitchFold"
    VERSION        "${PROJECT_VERSION}"
    DESCRIPTION    "PCS pitch quantizer with performance pads"
    ICON_BIG       "${CMAKE_SOURCE_DIR}/Assets/icon_1024.png"
    PLIST_TO_MERGE "${CMAKE_SOURCE_DIR}/Assets/Info-Standalone.plist"
)

add_compile_options($<$<CXX_COMPILER_ID:GNU,Clang>:-finput-charset=UTF-8>)

# ── Bundled fonts ─────────────────────────────────────────────────────────────
juce_add_binary_data(PitchFoldFonts SOURCES
    Assets/Fonts/Domine.ttf
    Assets/Fonts/InterTight.ttf
    Assets/Fonts/InterTight-Italic.ttf
    Assets/Fonts/Caveat.ttf
)
target_link_libraries(PitchFold PRIVATE PitchFoldFonts)

# ── WebUI bundle ──────────────────────────────────────────────────────────────
# The WebUI *source* lives in the mtilt-suite monorepo (apps/pitchfold) — single
# source shared with the standalone webapp; only the C++ editor (PitchFoldEditor.*)
# stays here. Default to the maintainer's sibling checkout; override per machine
# in webui.local.cmake (gitignored). esbuild/react resolve from the monorepo's
# hoisted node_modules, so the monorepo must be checked out and `npm install`ed.
set(PITCHFOLD_WEBUI_DIR "${CMAKE_SOURCE_DIR}/../mtilt-suite/apps/pitchfold"
    CACHE PATH "Path to the PitchFold WebUI source (mtilt-suite/apps/pitchfold)")
include("${CMAKE_CURRENT_SOURCE_DIR}/webui.local.cmake" OPTIONAL)
# The default above assumes mtilt-suite is a SIBLING checkout. Before failing,
# probe the other supported layouts: this repo nested INSIDE the monorepo
# (…/mtilt-suite/PitchFold), a sibling still named music-suite (the folder's
# name before the rename), and an MTILT_SUITE or MUSIC_SUITE environment variable
# pointing at the monorepo checkout. webui.local.cmake still wins when present.
if(NOT EXISTS "${PITCHFOLD_WEBUI_DIR}/main.jsx")
    foreach(_webui_cand "${CMAKE_SOURCE_DIR}/../apps/pitchfold" "${CMAKE_SOURCE_DIR}/../music-suite/apps/pitchfold"
            "$ENV{MTILT_SUITE}/apps/pitchfold" "$ENV{MUSIC_SUITE}/apps/pitchfold")
        if(EXISTS "${_webui_cand}/main.jsx")
            set(PITCHFOLD_WEBUI_DIR "${_webui_cand}" CACHE PATH
                "Path to the PitchFold WebUI source (mtilt-suite/apps/pitchfold)" FORCE)
            message(STATUS "PitchFold WebUI: found at ${_webui_cand}")
            break()
        endif()
    endforeach()
endif()
set(WEBUI_DIR  "${PITCHFOLD_WEBUI_DIR}")
set(WEBUI_DIST "${CMAKE_CURRENT_BINARY_DIR}/webui")

if(NOT EXISTS "${WEBUI_DIR}/main.jsx")
    message(FATAL_ERROR
        "PitchFold WebUI source not found at ${WEBUI_DIR}. It now lives in the "
        "mtilt-suite monorepo (apps/pitchfold). Check out mtilt-suite next to this "
        "repo, or set PITCHFOLD_WEBUI_DIR in webui.local.cmake, or export MTILT_SUITE=/path/to/the/checkout. Layouts probed automatically: sibling checkout (../mtilt-suite or ../music-suite) and this repo nested inside the monorepo (../apps/pitchfold).")
endif()

find_program(NPXCMD npx)
if(NPXCMD)
    # esbuild produces bundle.js only; index.html is embedded from source (it's
    # a static shell). A single-output custom command avoids the Visual Studio
    # generator's multi-output/one-rule confusion (MSB8065 → juceaide crash).
    # The monorepo packages this app imports are ALSO inputs: esbuild runs with
    # --conditions=source, so @enkerli/* resolves to packages/*/src rather than a
    # built dist. Listing only ${WEBUI_DIR} let Serpe ship a stale bundle on
    # 2026-07-29 — its UI rejected a string its own C++ engine parsed fine.
    # CONFIGURE_DEPENDS so a newly added package file counts too.
    get_filename_component(_suite_root "${WEBUI_DIR}/../.." ABSOLUTE)
    if(EXISTS "${_suite_root}/packages")
        file(GLOB_RECURSE WEBUI_PKG_SRC CONFIGURE_DEPENDS "${_suite_root}/packages/*/src/*.js")
    else()
        set(WEBUI_PKG_SRC "")
        message(WARNING "no packages/ at ${_suite_root} — this WebUI bundle will not rebuild when @enkerli/* sources change")
    endif()

    # Every file of the app is an input, found rather than listed: the suite's
    # redesign (mtilt-suite PR 250, 2026-12-28) replaced apps/pitchfold/design/*
    # with new files, and a list naming design/tokens.jsx broke the Mac and Linux
    # builds (PitchFold run 52310737314). @enkerli/ui keeps its sources at the
    # package root and in components/, not in src/, so add those too.
    file(GLOB_RECURSE WEBUI_APP_SRC CONFIGURE_DEPENDS
        "${WEBUI_DIR}/*.js" "${WEBUI_DIR}/*.jsx" "${WEBUI_DIR}/*.css" "${WEBUI_DIR}/*.html")
    list(FILTER WEBUI_APP_SRC EXCLUDE REGEX "/(node_modules|dist)/")
    if(EXISTS "${_suite_root}/packages/ui")
        file(GLOB_RECURSE _ui_src CONFIGURE_DEPENDS "${_suite_root}/packages/ui/*.css" "${_suite_root}/packages/ui/*.js")
        list(FILTER _ui_src EXCLUDE REGEX "/node_modules/")
        list(APPEND WEBUI_PKG_SRC ${_ui_src})
    endif()

    add_custom_command(
        OUTPUT  "${WEBUI_DIST}/bundle.js"
        # Build tag, written now so it reflects THIS bundle (see the script).
        COMMAND "${CMAKE_COMMAND}" -DOUT=${WEBUI_DIST}/build-tag.js
                    -P "${CMAKE_CURRENT_SOURCE_DIR}/cmake/write-build-tag.cmake"
        COMMAND "${NPXCMD}" esbuild "${WEBUI_DIR}/main.jsx"
                    # The same loaders as the app's own build (apps/pitchfold/package.json):
                    # the suite's CSS comes in as text that main.jsx adds to the page, so
                    # fonts.css's url()s are fetched at run time (served by the editor,
                    # /fonts/…) instead of esbuild trying to bundle the .woff2 files.
                    --bundle --conditions=source --loader:.css=text --loader:.svg=dataurl
                    "--inject:${WEBUI_DIR}/react-globals.js"
                    "--inject:${WEBUI_DIST}/build-tag.js"
                    "--banner:js=/*! Bundles WEBMIDI.js (c) Jean-Philippe Cote, Apache-2.0, https://webmidijs.org - see @enkerli/webmidi/THIRD_PARTY_LICENSES.md */"
                    "--define:process.env.NODE_ENV=\"production\""
                    --minify
                    "--outfile=${WEBUI_DIST}/bundle.js"
        DEPENDS
            "${CMAKE_CURRENT_SOURCE_DIR}/cmake/write-build-tag.cmake"
            ${WEBUI_APP_SRC}
            ${WEBUI_PKG_SRC}
        WORKING_DIRECTORY "${WEBUI_DIR}"
        COMMENT "Bundling PitchFold WebUI with esbuild"
        VERBATIM
    )
    add_custom_target(PitchFoldWebUIBundle
        DEPENDS "${WEBUI_DIST}/bundle.js")
endif()

# The generated bundle.js is marked GENERATED so the VS generator schedules it
# after the custom command; index.html is embedded straight from source.
set_source_files_properties("${WEBUI_DIST}/bundle.js" PROPERTIES GENERATED TRUE)

# The suite's fonts (packages/ui/fonts/*.woff2), which fonts.css asks for at
# ./fonts/<file>. They go into the same binary data as the page, and
# WebFonts.h (written here) maps each address to its array, so the editor can
# serve them. JUCE names an array after its file with '-' dropped and '.' as '_'.
get_filename_component(_suite_root_fonts "${WEBUI_DIR}/../../packages/ui/fonts" ABSOLUTE)
file(GLOB WEBUI_FONTS CONFIGURE_DEPENDS "${_suite_root_fonts}/*.woff2")
set(_webfonts_h "${CMAKE_CURRENT_BINARY_DIR}/webfonts/WebFonts.h")
set(_webfonts_body "// Generated by CMakeLists.txt: the suite's fonts, by the address fonts.css asks for.\n#pragma once\n#define PF_WEBFONTS \\\n")
foreach(_f ${WEBUI_FONTS})
    get_filename_component(_name "${_f}" NAME)
    string(REPLACE "-" "" _sym "${_name}")
    string(REPLACE "." "_" _sym "${_sym}")
    string(APPEND _webfonts_body "    { \"/fonts/${_name}\", { BinaryData::${_sym}, BinaryData::${_sym}Size, \"font/woff2\" } }, \\\n")
endforeach()
string(APPEND _webfonts_body "\n")
file(WRITE "${_webfonts_h}.tmp" "${_webfonts_body}")
configure_file("${_webfonts_h}.tmp" "${_webfonts_h}" COPYONLY)
if(NOT WEBUI_FONTS)
    message(WARNING "no .woff2 in ${_suite_root_fonts}: the editor shows system fonts")
endif()

juce_add_binary_data(PitchFoldWebUI
    HEADER_NAME BinaryDataWebUI.h
    NAMESPACE   BinaryData
    SOURCES
        "${WEBUI_DIR}/index.html"
        "${WEBUI_DIST}/bundle.js"
        ${WEBUI_FONTS}
)
if(NPXCMD)
    add_dependencies(PitchFoldWebUI PitchFoldWebUIBundle)
endif()
target_link_libraries(PitchFold PRIVATE PitchFoldWebUI)

# ── Sources ───────────────────────────────────────────────────────────────────
target_sources(PitchFold PRIVATE
    Source/PluginProcessor.cpp
    Source/WebUI/PitchFoldEditor.cpp
    Source/StandaloneApp.cpp
    # Header-only — shown in Xcode navigator
    Source/PluginProcessor.h
    Source/PCS/ScaleData.h
    Source/PCS/PCSEngine.h
    Source/Quantizer/DelayBuffer.h
    Source/Quantizer/TimeQuantizer.h
    Source/Quantizer/VoiceProcessor.h
    Source/Pads/ChordPadBank.h
)

target_include_directories(PitchFold PRIVATE
    Source Source/PCS Source/Quantizer Source/Pads Source/WebUI
    "${CMAKE_CURRENT_BINARY_DIR}/webfonts")

# ── Compile definitions (suite-standard ones come from the archetype) ────────
target_compile_definitions(PitchFold
    PUBLIC
        JUCE_STANDALONE_FILTER_WINDOW_USE_KIOSK_MODE=0
)

if(IS_MACOS)
    target_compile_definitions(PitchFold PUBLIC JUCE_USE_CUSTOM_PLUGIN_STANDALONE_APP=1)
endif()

target_link_libraries(PitchFold
    PRIVATE
        juce::juce_audio_utils
        juce::juce_audio_plugin_client
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags
        juce::juce_recommended_warning_flags
)
