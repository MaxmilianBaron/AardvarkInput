cmake_minimum_required(VERSION 3.15)
project(AardvarkInput VERSION 1.0.0 LANGUAGES CXX)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

add_library(AardvarkInput INTERFACE)
add_library(AardvarkInput::Input ALIAS AardvarkInput)
set_target_properties(AardvarkInput PROPERTIES EXPORT_NAME Input)
target_compile_features(AardvarkInput INTERFACE cxx_std_17)
target_include_directories(AardvarkInput INTERFACE
    "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>"
    "$<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>")
if(WIN32)
    target_link_libraries(AardvarkInput INTERFACE dinput8 dxguid user32)
endif()

set(AardvarkInput_CMAKE_DIR "${CMAKE_INSTALL_LIBDIR}/cmake/AardvarkInput")
configure_package_config_file(cmake/AardvarkInputConfig.cmake.in
    "${CMAKE_CURRENT_BINARY_DIR}/AardvarkInputConfig.cmake"
    INSTALL_DESTINATION "${AardvarkInput_CMAKE_DIR}")
write_basic_package_version_file("${CMAKE_CURRENT_BINARY_DIR}/AardvarkInputConfigVersion.cmake"
    COMPATIBILITY SameMajorVersion ARCH_INDEPENDENT)
install(TARGETS AardvarkInput EXPORT AardvarkInputTargets)
install(DIRECTORY include/ DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}")
install(EXPORT AardvarkInputTargets NAMESPACE AardvarkInput:: DESTINATION "${AardvarkInput_CMAKE_DIR}")
install(FILES "${CMAKE_CURRENT_BINARY_DIR}/AardvarkInputConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/AardvarkInputConfigVersion.cmake"
    DESTINATION "${AardvarkInput_CMAKE_DIR}")
install(FILES LICENSE DESTINATION "${CMAKE_INSTALL_DATADIR}/licenses/AardvarkInput")

option(AARDVARK_INPUT_TESTS "Build the input contract tests" OFF)
if(AARDVARK_INPUT_TESTS AND WIN32)
    enable_testing()
    add_executable(AardvarkInputTests tests.cpp)
    target_compile_definitions(AardvarkInputTests PRIVATE NOMINMAX)
    target_link_libraries(AardvarkInputTests PRIVATE AardvarkInput::Input)
    add_test(NAME AardvarkInputContract COMMAND AardvarkInputTests)
endif()
