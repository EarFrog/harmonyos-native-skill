---
name: harmonyos-native-skill
description: |
  HarmonyOS NEXT Native/NDK/NAPI development assistant. Use when user mentions:
  HarmonyOS Native / NDK / NAPI / Node-API / Native C++ / C/C++ module,
  napi_init.cpp / CMakeLists.txt / libentry.so / index.d.ts,
  ArkTS-C++ interop / third-party C/C++ library porting / native compile errors /
  CMake errors / LLDB debugging / libace_napi.z.so / libhilog_ndk.z.so.
  Covers: creating or refactoring Native C++ modules, NAPI interface registration,
  ArkTS-C++ type mapping, CMake/hvigor build config, NDK library linking,
  native logging & debugging, thread/memory/lifecycle safety,
  third-party C/C++ library integration and compilation troubleshooting.
  
  HarmonyOS NEXT Native/NDK/NAPI 开发助手。
  触发词：HarmonyOS Native、鸿蒙 Native、NDK、NAPI、Node-API、Native C++、C/C++、
  napi_init.cpp、CMakeLists.txt、libentry.so、index.d.ts、ArkTS 调 C++、C++ 调 ArkTS、
  Native C++ 工程、三方 C/C++ 库移植、native 编译错误、CMake 报错、LLDB 调试。
---

# HarmonyOS Native Skill

## 目标平台

HarmonyOS NEXT Native 开发，面向应用工程中的 NDK、C/C++、Node-API/NAPI、ArkTS 与 Native 互调、CMake 构建和调试。

## 核心工作流

1. 先识别工程形态：查找 `src/main/cpp`、`CMakeLists.txt`、`napi_init.cpp`、`types/lib*/index.d.ts`、模块级 `build-profile.json5`、`oh-package.json5`。
2. 确认 Native 模块名链路是否一致：CMake target、生成的 `.so`、`types/lib*/` 目录、ArkTS import 路径、`napi_module.nm_modname` 或模块注册宏。
3. 先确认目标 API 版本、模块是否使用 HarmonyOS Node-API，以及接口是同步、Promise、callback 还是线程安全函数回调。
4. **已有模块审计**：Native 模块已存在时，在改代码前先做合规检查——用 `read` 加载对应 reference 文件，逐项对照已有代码：
   - `napi_init.cpp`：每个 NAPI callback 是否检查了 `napi_status`、`argc` 是否初始化、参数是否校验类型和数量、错误路径是否抛异常而非继续执行（对照 [napi-process.md](references/napi-process.md)、[native-safety.md](references/native-safety.md)）。
   - `CMakeLists.txt`：源文件是否全部加入 `add_library`、NDK 库是否通过 `target_link_libraries` 链接、头文件路径是否覆盖（对照 [cmake-build.md](references/cmake-build.md)）。
   - `types/lib*/index.d.ts`：导出函数名、参数数量、参数类型、返回类型是否与 C++ 注册表完全一致（对照 [napi-process.md](references/napi-process.md)）。
   - 线程安全：是否存在跨线程使用 `napi_env`/`napi_value`、缓存 `napi_value` 未用 `napi_ref`、callback 未校验类型等违规（对照 [native-safety.md](references/native-safety.md)）。
   - `index.d.ts` 是否使用了 `any`、是否存在与 C++ 侧不一致的声明（对照 [arkts-interop.md](references/arkts-interop.md)）。
   - 审计结果以清单形式列出问题项和建议，再进入修改阶段。
5. 按任务类型查下方「参考文档索引」，用 `read` 加载对应 reference 文件；涉及官方 API 行为、状态码、生命周期或典型场景时，用 `web_fetch` 直接抓取华为官方文档（URL 见 `references/official-node-api-guide.md` 或文末「常用官方入口」），不要试图从本地 reference 文件中查找官方 API 细节。
6. 改代码时同步维护 C++ 实现、NAPI 注册、ArkTS 声明文件、CMake 源文件/链接库、`types/lib*/oh-package.json5` 和 ArkTS 调用方。
7. 修改后优先运行 `hvigorw assembleHap` 或项目既有构建命令；CMake/编译失败时继续定位到配置、头文件、链接库、ABI 或类型转换问题。

## 参考文档索引

按任务类型加载对应文件，代码生成规范详见各 reference 文件：

| 任务/场景 | 方式 | 来源 |
| --- | --- | --- |
| 创建/改造 Native 模块、NAPI 接口注册、参数解析、模块注册、声明同步 | `read` | [napi-process.md](references/napi-process.md) |
| ArkTS ↔ C++ 互调、类型映射、Promise/回调/异步接口 | `read` | [arkts-interop.md](references/arkts-interop.md) |
| CMake 构建配置、NDK 库链接、三方 C/C++ 库接入 | `read` | [cmake-build.md](references/cmake-build.md) |
| 参数校验、napi_env 线程安全、引用/内存、异常处理、TSFN | `read` | [native-safety.md](references/native-safety.md) |
| 编译排障、hilog 日志规范、LLDB 调试、常见错误排查 | `read` | [native-debugging.md](references/native-debugging.md) |
| 官方 API 行为、状态码、生命周期、典型场景 | `web_fetch` | `references/official-node-api-guide.md`（URL 索引 → fetch 对应页面） |

**核心底线：** 所有 NAPI 调用必须检查 `napi_status`；`napi_env` / `napi_value` 禁止跨线程；接口变更必须同步更新 C++ 实现、NAPI 注册、`index.d.ts`、CMake 和 ArkTS 调用方。

## 常用官方入口

- Node-API 与 C/C++ 交互总入口：https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/using-napi-interaction-with-cpp
- NAPI 开发流程：https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-napi-process
- NDK 开发概述：https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ndk-development-overview
- Node-API 参考：https://developer.huawei.com/consumer/en/doc/harmonyos-references-V14/napi-V14
- Native LLDB 调试：https://developer.huawei.com/consumer/en/doc/harmonyos-guides/ide-debug-native-lldb
