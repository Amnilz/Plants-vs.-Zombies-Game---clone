cmake_minimum_required(VERSION 3.26)

project(oop2_project)
set(MY_AUTHORS "Roi_Mazon-Amnon_Yaakov-Shachar_Ben_Senior")

include(cmake/CompilerSettings.cmake)

add_executable(${CMAKE_PROJECT_NAME} WIN32)

if (NOT MSVC)
    target_compile_options(${CMAKE_PROJECT_NAME} PRIVATE $<$<CONFIG:DEBUG>:-fsanitize=address>)
    target_link_options(${CMAKE_PROJECT_NAME} PRIVATE $<$<CONFIG:DEBUG>:-fsanitize=address>)
endif()

add_subdirectory(include)
add_subdirectory(src)
add_subdirectory(resources)

include(cmake/Zip.cmake)

set(SFML_LOCATION "" CACHE PATH "SFML 2.6.1 installation directory")
if(NOT SFML_LOCATION)
    message(FATAL_ERROR "Set SFML_LOCATION to the SFML installation directory.")
endif()
set(SFML_DIR "${SFML_LOCATION}/lib/cmake/SFML")

find_package(SFML 2.6 COMPONENTS graphics audio window system REQUIRED)

set_target_properties(sfml-main sfml-system sfml-window sfml-graphics sfml-audio sfml-network PROPERTIES MAP_IMPORTED_CONFIG_RELWITHDEBINFO RELEASE)

target_link_libraries(${CMAKE_PROJECT_NAME} sfml-graphics sfml-window sfml-system sfml-audio sfml-main)

include(cmake/SFML.cmake)