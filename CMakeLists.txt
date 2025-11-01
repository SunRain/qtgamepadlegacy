# ============================================================================
# QtGamepadLegacy - Simplified Standalone Build
# ============================================================================
#
# This is a simplified CMakeLists.txt for building QtGamepadLegacy as a
# standalone library without Qt internal build system dependencies.
#
# Original file backed up as: CMakeLists.txt.bak
# Author: qml-bridge project
# Date: 2025-11-01
# ============================================================================

cmake_minimum_required(VERSION 3.16)

# 不需要 project()，因为这是作为子目录添加的

# 查找 Qt6 依赖
find_package(Qt6 REQUIRED COMPONENTS Core Gui)

# ============================================================================
# 核心库源文件
# ============================================================================

set(GAMEPAD_CORE_SOURCES
    src/gamepad/qgamepad.cpp
    src/gamepad/qgamepad.h
    src/gamepad/qgamepadbackend.cpp
    src/gamepad/qgamepadbackend_p.h
    src/gamepad/qgamepadbackendfactory.cpp
    src/gamepad/qgamepadbackendfactory_p.h
    src/gamepad/qgamepadbackendplugin.cpp
    src/gamepad/qgamepadbackendplugin_p.h
    src/gamepad/qgamepadkeynavigation.cpp
    src/gamepad/qgamepadkeynavigation.h
    src/gamepad/qgamepadmanager.cpp
    src/gamepad/qgamepadmanager.h
    src/gamepad/qtgamepadglobal.h
)

# ============================================================================
# Linux evdev 后端源文件
# ============================================================================

set(GAMEPAD_EVDEV_SOURCES
    src/plugins/gamepads/evdev/qevdevgamepadbackend.cpp
    src/plugins/gamepads/evdev/qevdevgamepadbackend_p.h
)

# ============================================================================
# 创建库目标
# ============================================================================

qt_add_library(GamepadLegacy STATIC
    ${GAMEPAD_CORE_SOURCES}
    ${GAMEPAD_EVDEV_SOURCES}
)

# 添加库别名（兼容 Qt::GamepadLegacy 引用方式）
add_library(Qt6::GamepadLegacy ALIAS GamepadLegacy)
add_library(Qt::GamepadLegacy ALIAS GamepadLegacy)

# ============================================================================
# 编译定义
# ============================================================================

target_compile_definitions(GamepadLegacy
    PRIVATE
        QT_BUILD_GAMEPAD_LIB
        QT_DEPRECATED_WARNINGS
    PUBLIC
        QT_GAMEPAD_LIB
)

# ============================================================================
# 包含目录
# ============================================================================

target_include_directories(GamepadLegacy
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src/gamepad>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src/plugins/gamepads/evdev>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src/gamepad
        ${CMAKE_CURRENT_SOURCE_DIR}/src/plugins/gamepads/evdev
        ${CMAKE_CURRENT_SOURCE_DIR}/src
        # Qt 私有头文件目录（用于访问 private/*.h 和 QtCore/private/*.h）
        /usr/include/qt6/QtCore/6.10.0
        /usr/include/qt6/QtCore/6.10.0/QtCore
        /usr/include/qt6/QtGui/6.10.0
        /usr/include/qt6/QtGui/6.10.0/QtGui
        /usr/include/qt6/QtDeviceDiscoverySupport/6.10.0
        /usr/include/qt6/QtDeviceDiscoverySupport/6.10.0/QtDeviceDiscoverySupport
)

# ============================================================================
# 链接库
# ============================================================================

target_link_libraries(GamepadLegacy
    PUBLIC
        Qt6::Core
        Qt6::Gui
    PRIVATE
        /usr/lib/libQt6DeviceDiscoverySupport.a
)

# ============================================================================
# 平台特定设置
# ============================================================================

if(UNIX AND NOT APPLE AND NOT ANDROID)
    # Linux 系统：需要 udev 库支持 evdev
    find_package(PkgConfig QUIET)
    if(PkgConfig_FOUND)
        pkg_check_modules(LIBUDEV libudev)
        if(LIBUDEV_FOUND)
            target_include_directories(GamepadLegacy PRIVATE ${LIBUDEV_INCLUDE_DIRS})
            target_link_libraries(GamepadLegacy PRIVATE ${LIBUDEV_LIBRARIES})
            message(STATUS "QtGamepadLegacy: Found libudev - evdev backend enabled")
        else()
            message(STATUS "QtGamepadLegacy: libudev not found - evdev may not work properly")
        endif()
    endif()
endif()

# ============================================================================
# 编译器选项
# ============================================================================

target_compile_features(GamepadLegacy PUBLIC cxx_std_17)

# ============================================================================
# 安装规则（可选）
# ============================================================================

# install(TARGETS GamepadLegacy
#     LIBRARY DESTINATION lib
#     ARCHIVE DESTINATION lib
#     RUNTIME DESTINATION bin
# )

# ============================================================================
# 构建信息
# ============================================================================

message(STATUS "QtGamepadLegacy: Standalone build configured")
message(STATUS "  - Core library: Qt6::GamepadLegacy")
message(STATUS "  - Backend: Linux evdev (static)")
message(STATUS "  - Build type: STATIC library")
