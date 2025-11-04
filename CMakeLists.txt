cmake_minimum_required(VERSION 3.10)
project(CritiqalBot)

set(CMAKE_CXX_STANDARD 17)

find_package(Boost REQUIRED COMPONENTS system)
find_package(OpenSSL REQUIRED)
find_package(CURL REQUIRED)

include_directories(/usr/local/include)
link_directories(/usr/local/lib)

add_executable(critiqal-bot main.cpp)

target_link_libraries(critiqal-bot
    TgBot
    ${Boost_LIBRARIES}
    ${OPENSSL_LIBRARIES}
    ${CURL_LIBRARIES}
)

