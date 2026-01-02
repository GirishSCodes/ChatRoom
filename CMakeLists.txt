cmake_minimum_required(VERSION 3.16)

project(ChatRoom LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Boost headers only
set(BOOST_ROOT "C:/Users/hp/Downloads/boost_1_90_0/boost_1_90_0")

# Server
add_executable(server chatRoom.cpp)
target_include_directories(server PRIVATE ${BOOST_ROOT})

if (WIN32)
    target_link_libraries(server PRIVATE ws2_32 mswsock)
endif()

# Client
add_executable(client client.cpp)
target_include_directories(client PRIVATE ${BOOST_ROOT})

if (WIN32)
    target_link_libraries(client PRIVATE ws2_32 mswsock)
endif()
