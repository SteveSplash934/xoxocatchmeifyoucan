# CMakeLists.txt

cmake_minimum_required(VERSION 3.10)
project(APT_Malware)

set(CMAKE_CXX_STANDARD 17)

# Add executable
add_executable(apt_malware
    src/core/main.cpp
    src/core/ServiceManager.cpp
    src/core/PayloadManager.cpp
    src/interfaces/OSInterface.cpp
    src/interfaces/OSFileSystem.cpp
    src/interfaces/OSNetwork.cpp
    src/interfaces/OSProcess.cpp
    src/interfaces/OSDeviceDriver.cpp
    src/interfaces/OSUserInterface.cpp
    src/interfaces/OSMemory.cpp
    src/interfaces/OSSecurity.cpp
    src/interfaces/OSPower.cpp
    src/interfaces/OSIPC.cpp
    src/interfaces/OSSystemCall.cpp
    src/interfaces/OSGraphics.cpp
    src/interfaces/OSHardware.cpp
    src/modules/keylogger/Keylogger.cpp
    src/modules/spyware/Spyware.cpp
    src/modules/browser/BrowserDataCollector.cpp
    src/modules/wallets/WalletScanner.cpp
    src/modules/wallets/WalletDataDumper.cpp
    src/modules/remote/RemoteControl.cpp
    src/modules/system/SystemInfo.cpp
    src/utils/Logger.cpp
    src/utils/Config.cpp
    src/utils/Crypto.cpp
    src/utils/Utils.cpp
)

# Include directories
include_directories(src include)

# Compiler flags
if(MSVC)
    target_compile_options(apt_malware PRIVATE /W4)
else()
    target_compile_options(apt_malware PRIVATE -Wall -Wextra)
endif()
