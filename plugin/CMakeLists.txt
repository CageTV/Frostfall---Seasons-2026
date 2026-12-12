cmake_minimum_required(VERSION 3.21)

# FrostfallSeasons.dll for Skyrim VR and 1.6.1130 and older: CharmedBaryon's CommonLibSSE-NG through vcpkg, the same sources as the SE/AE build in ng.cmake.
project(FrostfallSeasons VERSION 1.1.1 LANGUAGES CXX)

find_package(CommonLibSSE CONFIG REQUIRED)
find_path(FSEA_SIMPLEINI_INCLUDE_DIRS "SimpleIni.h")

add_commonlibsse_plugin(${PROJECT_NAME} NAME "FrostfallSeasons" AUTHOR "CageTV" SOURCES
    src/main.cpp
    src/Settings.cpp
    src/Seasons.cpp
    src/Globals.cpp
    src/Menu.cpp
)

target_compile_features(${PROJECT_NAME} PRIVATE cxx_std_23)
target_compile_definitions(${PROJECT_NAME} PRIVATE FSEA_LEGACY_COMMONLIB)
target_include_directories(${PROJECT_NAME} PRIVATE src ${FSEA_SIMPLEINI_INCLUDE_DIRS})
target_precompile_headers(${PROJECT_NAME} PRIVATE src/PCH.h)
target_compile_options(${PROJECT_NAME} PRIVATE $<$<CONFIG:Release>:/Z7>)
target_link_options(${PROJECT_NAME} PRIVATE $<$<CONFIG:Release>:/DEBUG /OPT:REF /OPT:ICF>)
