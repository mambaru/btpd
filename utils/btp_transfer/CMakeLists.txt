if (CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
  update_ogenc(TARGETS btp_stat btp_transfer WARNINGS -Wnull-dereference OFF)
endif()

add_executable(btp_stat btp_stat.cpp)
target_link_libraries(btp_stat PUBLIC btpclient)

add_executable(btp_transfer btp_transfer.cpp)
target_link_libraries(btp_transfer PUBLIC btpclient)

wci_utils(btp_stat btp_transfer)
