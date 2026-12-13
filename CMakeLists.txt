
cmake_minimum_required(VERSION 3.10)

set(CMAKE_OSX_DEPLOYMENT_TARGET 10.13)

project(chessx LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

option(ENABLE_SOUNDS "Enable sounds (requires Qt5::Multimedia)" ON)
option(ENABLE_TTS "Enable text-to-speech (requires Qt5::TextToSpeech)" ON)
option(ENABLE_SCID_SUPPORT "Enable support for Scid database format (*.si4)" ON)

# Android-specific configuration
if(ANDROID)
  set(ENABLE_SOUNDS OFF CACHE BOOL "Enable sounds" FORCE)
  set(ENABLE_TTS OFF CACHE BOOL "Enable text-to-speech" FORCE)
  set(ENABLE_SCID_SUPPORT OFF CACHE BOOL "Enable Scid support" FORCE)
endif()

add_subdirectory(dep)

# Common definitions to use with Qt
add_library(qt_config INTERFACE)

target_compile_definitions(qt_config INTERFACE
  QT_DEPRECATED_WARNINGS
  QT_NO_CAST_TO_ASCII
  QT_USE_QSTRINGBUILDER
)

# Qt modules
set(REQUIRED_QT_COMPONENTS
  Core
  Xml
  Network
  OpenGL
  Svg
  PrintSupport
  Gui
  Widgets
)

if(NOT ANDROID)
  list(APPEND REQUIRED_QT_COMPONENTS DBus)
endif()

if(ENABLE_SOUNDS)
  list(APPEND REQUIRED_QT_COMPONENTS Multimedia MultimediaWidgets)
endif()

if(ENABLE_TTS)
  list(APPEND REQUIRED_QT_COMPONENTS TextToSpeech)
endif()

find_package(Qt5 REQUIRED
  LinguistTools
  ${REQUIRED_QT_COMPONENTS}
  Test
)

# Translation resources
configure_file(
  translations.qrc
  ${CMAKE_CURRENT_BINARY_DIR}/translations.qrc
  COPYONLY
)

set(TRANSLATIONS_SRC_FILES
  i18n/chessx_de.ts
)

set_source_files_properties(${TRANSLATIONS_SRC_FILES}
  PROPERTIES
  OUTPUT_LOCATION "${CMAKE_CURRENT_BINARY_DIR}/i18n"
)

qt5_add_translation(TRANSLATIONS_BIN_FILES ${TRANSLATIONS_SRC_FILES})

# Qt automatic processing
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

add_subdirectory(src)

set(OTHER_FILES)

# Application target
if(ANDROID)
  add_library(chessx SHARED
    src/gui/main.cpp
    resources.qrc
    ${CMAKE_CURRENT_BINARY_DIR}/translations.qrc
    ${OTHER_FILES}
  )
else()
  add_executable(chessx WIN32
    src/gui/main.cpp
    resources.qrc
    ${CMAKE_CURRENT_BINARY_DIR}/translations.qrc
    ${OTHER_FILES}
  )
endif()

target_link_libraries(chessx PRIVATE
  qt_config
  quazip
  bitboard
  board
  eco
  gui
)

# macOS bundle configuration
if(CMAKE_HOST_APPLE)
  set_target_properties(chessx PROPERTIES
    MACOSX_BUNDLE TRUE
    MACOSX_BUNDLE_INFO_PLIST
      "${CMAKE_CURRENT_SOURCE_DIR}/mac_osx/Info.plist"
  )

  target_sources(chessx PRIVATE
    mac_osx/Info.plist
    mac_osx/qt_menu.nib
    data/images/chessx.icns
  )

  set_property(
    TARGET chessx
    APPEND PROPERTY RESOURCE
      mac_osx/qt_menu.nib
      data/images/chessx.icns
  )
endif()

# Disable automatic Qt processing after application definition
set(CMAKE_AUTOMOC OFF)
set(CMAKE_AUTORCC OFF)
set(CMAKE_AUTOUIC OFF)

# Unit tests
option(ENABLE_TESTING "Enable testing" OFF)

if(ENABLE_TESTING)
  enable_testing()
  add_subdirectory(tests/unittests)
endif()
