cmake_minimum_required(VERSION 3.16)
# plt2pdf-core: Qt-independent PLT parser / tiling / naming / PDF writer. Lives in its own repo; app-windows pulls it in as a submodule.
if(NOT PROJECT_NAME)
  project(plt2pdf_core VERSION 1.1.0 LANGUAGES CXX)
  set(CMAKE_CXX_STANDARD 17)
  set(CMAKE_CXX_STANDARD_REQUIRED ON)
  if(MSVC)
    add_compile_options(/utf-8)
  endif()
  set(PLT2PDF_STANDALONE ON)
endif()

add_library(pltcore core/plt.cpp core/pltedit.cpp core/layout.cpp core/pdf_min.cpp core/docops.cpp)
# `core` so that "plt.h" resolves; the same directory also makes "../core/layout.h" (used by the Qt shell) resolve
target_include_directories(pltcore PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/core)

add_executable(plt2pdf tools/plt2pdf.cpp)
target_link_libraries(plt2pdf pltcore)
if(MSVC AND EXISTS "${CMAKE_SOURCE_DIR}/packaging/utf8.manifest")
  target_sources(plt2pdf PRIVATE "${CMAKE_SOURCE_DIR}/packaging/utf8.manifest")
endif()
if(WIN32)
  target_link_libraries(plt2pdf shell32)
endif()

add_executable(test_core tests/test_core.cpp)
target_link_libraries(test_core pltcore)
enable_testing()
add_test(NAME core COMMAND test_core ${CMAKE_CURRENT_SOURCE_DIR}/tests/data)
