cmake_minimum_required(VERSION 3.22)
if(NOT COMMAND idf_component_register)
    message(FATAL_ERROR "This driver is an ESP-IDF component. Run tools/test_library.py for host contract tests.")
endif()
idf_component_register(SRCS "Bme680Driver.cpp"
    INCLUDE_DIRS "." "include" REQUIRES espos_driver_i2c esp_rom freertos
    PRIV_REQUIRES esp_timer freertos)
target_compile_features(${COMPONENT_LIB} PUBLIC cxx_std_20)

include(FetchContent)
if(POLICY CMP0135)
    cmake_policy(SET CMP0135 NEW)
endif()
FetchContent_Declare(bosch_bme68x
    URL https://codeload.github.com/boschsensortec/BME68x_SensorAPI/zip/refs/tags/v4.4.8
    URL_HASH SHA256=2a95115e61407422e85a59bf574c65d7339138620bf2cf8594a2ecdf2b352fae)
FetchContent_MakeAvailable(bosch_bme68x)
target_sources(${COMPONENT_LIB} PRIVATE "${bosch_bme68x_SOURCE_DIR}/bme68x.c")
target_include_directories(${COMPONENT_LIB} PRIVATE "${bosch_bme68x_SOURCE_DIR}")
target_compile_definitions(${COMPONENT_LIB} PRIVATE BME68X_INTF_RET_TYPE=int)
