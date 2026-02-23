cmake_minimum_required(VERSION 3.10)
project(CompanionANC)
set(CMAKE_CXX_STANDARD 17)

add_executable(CompanionANC
    core_engine/main.cpp
    core_engine/anc_engine.cpp
    ai_module/ai_predictor.cpp
    bluetooth_layer/bluetooth_interface.cpp
    platform_audio/audio_io.cpp
    security/encryption.cpp
    firmware_stub/firmware_interface.cpp
)

target_include_directories(CompanionANC PRIVATE
    core_engine
    ai_module
    bluetooth_layer
    platform_audio
    security
    firmware_stub
)
