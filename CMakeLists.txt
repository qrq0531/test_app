cmake_minimum_required(VERSION 3.10)

project(test_app C)

add_executable(test_app main.c)

install(TARGETS test_app
    RUNTIME DESTINATION bin
)
