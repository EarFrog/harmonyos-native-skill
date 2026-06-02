# CMake 和构建配置

## CMakeLists.txt 基础形态

```cmake
cmake_minimum_required(VERSION 3.5.0)
project(NativeModule)

set(NATIVERENDER_ROOT_PATH ${CMAKE_CURRENT_SOURCE_DIR})

if(DEFINED PACKAGE_FIND_FILE)
    include(${PACKAGE_FIND_FILE})
endif()

include_directories(
    ${NATIVERENDER_ROOT_PATH}
    ${NATIVERENDER_ROOT_PATH}/include
)

add_library(entry SHARED
    napi_init.cpp
)

target_link_libraries(entry PUBLIC
    libace_napi.z.so
    libhilog_ndk.z.so
)
```

`entry` 是示例 target 名，必须以项目现有 target 为准。ArkTS import、`types/lib*/`、模块注册名通常都与此链路相关。

## build-profile.json5

模块级 `build-profile.json5` 通常需要包含 Native 构建入口：

```json5
{
  "buildOption": {
    "externalNativeOptions": {
      "path": "./src/main/cpp/CMakeLists.txt",
      "arguments": "",
      "cppFlags": ""
    }
  }
}
```

如果工程已经有配置，保持原结构，只补充缺失项。

## 新增 C/C++ 文件

新增业务文件时同步更新：

```cmake
add_library(entry SHARED
    napi_init.cpp
    math/MyMath.cpp
)

include_directories(
    ${NATIVERENDER_ROOT_PATH}
    ${NATIVERENDER_ROOT_PATH}/include
    ${NATIVERENDER_ROOT_PATH}/math
)
```

优先使用目标级配置：

```cmake
target_include_directories(entry PRIVATE
    ${NATIVERENDER_ROOT_PATH}/include
)
```

如果现有项目使用全局 `include_directories`，局部修改时保持风格一致。

## 链接 NDK 库

常见库：

| 能力 | 链接库 |
| --- | --- |
| Node-API/NAPI | `libace_napi.z.so` |
| hilog | `libhilog_ndk.z.so` |
| native window | `libnative_window.so` 或文档指定库 |
| bundle native API | `libbundle_ndk.z.so` |

添加系统能力时同时检查：

- 头文件 include 路径。
- `target_link_libraries` 是否添加对应库。
- `module.json5` 是否需要权限或配置。
- API level 是否支持目标接口。

## 三方 C/C++ 库接入

接入源码库：

- 把源码加入 `add_library` 或独立 target。
- 头文件放入 `target_include_directories`。
- 明确 C/C++ 标准和编译宏。
- 关闭不适配平台的系统调用、线程、文件路径或网络实现。

接入预编译库：

- 确认 ABI、架构、API level、编译器和 libc++ 兼容。
- 使用 `add_library(xxx SHARED IMPORTED)` 或项目既有方式引入。
- 为每个 ABI 配置正确路径。
- 将依赖 `.so` 放到工程要求的 native libs 位置。

## 排查顺序

1. 找不到头文件：检查 include 路径和文件大小写。
2. 找不到符号：检查源文件是否加入 target、函数签名是否一致、库是否链接。
3. 找不到库：检查库名、路径、ABI、是否被打包。
4. ArkTS import 失败：检查 `.so` 名称、模块注册名、`types/lib*/oh-package.json5`。
5. 构建脚本未生效：检查 `build-profile.json5` 的 `externalNativeOptions.path`。
