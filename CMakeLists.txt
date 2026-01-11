cmake_minimum_required(VERSION 3.0)

#Configure project
project(rplidar VERSION 2.0)
set(PROJECT_DESCRIPTION "SDK for slamtech RPLidar")

# Set build-type specific flags
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release)
endif()

if (CMAKE_BUILD_TYPE STREQUAL "Debug")
	message("Build mode: debug.")
	set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -ggdb -DDEBUG")
else ()
	message("Build mode: release build - optimization enabled.")
	set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -O3")
endif ()

# Specify library content
file(GLOB RPLIDAR_SOURCES "sdk/src/*.cpp"
                          "sdk/src/dataunpacker/*.cpp"
						  "sdk/src/dataunpacker/unpacker/*.cpp")
file(GLOB RPLIDAR_ARCH_SOURCES "sdk/src/arch/linux/*.cpp")
file(GLOB RPLIDAR_HAL_SOURCES "sdk/src/hal/*.cpp")

# Setup static library
add_library(rplidar STATIC ${RPLIDAR_SOURCES} ${RPLIDAR_ARCH_SOURCES} ${RPLIDAR_HAL_SOURCES})
target_include_directories(rplidar PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/sdk/include
                                          ${CMAKE_CURRENT_SOURCE_DIR}/sdk/src)

target_compile_options(rplidar PRIVATE -Wall -fdiagnostics-color -lpthread -lm)

# Create package config file from template.
configure_file("${CMAKE_CURRENT_SOURCE_DIR}/rplidarTemplate.pc" "${CMAKE_CURRENT_BINARY_DIR}/rplidar.pc")

# Set install rules: copy library and headers.
install(TARGETS rplidar DESTINATION "lib")
install(DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/sdk/include/" DESTINATION "include")
install(DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/sdk/src/hal/" DESTINATION "include/hal")
install(FILES "${CMAKE_CURRENT_BINARY_DIR}/rplidar.pc" DESTINATION "lib/pkgconfig/")
