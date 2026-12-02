cmake_minimum_required(VERSION 3.10)

project(btpd VERSION "0.9.9")

include(cmake/ci.cmake)
ogenc_warning(-Wunused-const-variable "" OFF)
#set(ENV{ENABLE_STAT} ON)
set(ENABLE_STAT ON CACHE BOOL "Принудительное включение статистики" FORCE )
wci_submodule(NAME wfcroot SUPERMODULE RECURSIVE)
wci_submodule(NAME wfc_btp)

add_subdirectory(daemon)
add_subdirectory(utils)

if ( BUILD_TESTING )
  enable_testing()
  add_subdirectory(tests)
endif()

include(cmake/install.cmake)
