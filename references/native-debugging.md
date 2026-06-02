# Native 调试和排障

## 构建验证

优先使用项目 wrapper：

```bash
./hvigorw assembleHap
```

如果项目有模块化命令或 CI 脚本，优先使用既有命令。没有 DevEco/HarmonyOS SDK 环境时，明确说明无法本地完成编译验证。

## 日志

CMake 链接：

```cmake
target_link_libraries(entry PUBLIC
    libhilog_ndk.z.so
)
```

C++ 侧统一封装 TAG 和 domain，避免每个函数散落硬编码。错误路径至少打印接口名、错误码、关键状态；不要打印隐私和大块数据。

## LLDB

使用 DevEco Studio Native LLDB 调试时：

- 确认使用 debug 构建。
- 确认 `.so` 已加载，断点设置在实际编译进 target 的源文件。
- 如果断点不命中，先检查 CMake source list、构建变体、设备安装包是否更新。
- 崩溃时查看 native crash 栈、寄存器、线程和最近 hilog。

## 常见错误

### ArkTS import `lib*.so` 失败

检查：

- CMake target 生成的库名是否与 import 一致。
- `types/lib*/oh-package.json5` 的包声明是否正确。
- `napi_module` 注册名是否匹配。
- 构建产物是否包含目标 `.so`。

### undefined symbol

检查：

- 新增 `.cpp` 是否加入 `add_library`。
- 函数声明和定义签名是否一致。
- C 函数是否需要 `extern "C"`。
- 三方库是否链接到当前 target。
- 链接顺序和可见性是否符合项目配置。

### 找不到头文件

检查：

- include 路径是否加入当前 target。
- 文件大小写是否与 macOS/设备文件系统差异有关。
- 相对路径是否从 `CMakeLists.txt` 所在目录计算。

### NAPI 类型转换异常

检查：

- `index.d.ts` 是否与 C++ 解析逻辑一致。
- `napi_typeof` 校验是否覆盖 object、function、undefined、null。
- number 是否被错误读取成 int32 导致精度或范围问题。
- string buffer 是否按长度分配并补 `\0`。

### 崩溃或随机异常

优先怀疑：

- 跨线程使用 `napi_env`、`napi_value`。
- 保存 JS 引用但没有 `napi_ref`。
- C++ 对象释放后仍被 JS wrapper 使用。
- `ArrayBuffer` 或 external data 所有权不清。
- 参数校验缺失导致空指针或越界。

官方 Node-API 崩溃分析中，跨 env 或 env 已销毁常见关键日志：

- `param env not equal to its owner`
- `owner env has been destroyed`
- `current tsfn was created by dead env`

看到这些日志时，回查是否缓存了 `napi_env`、跨线程传递了 `napi_value`、在 env 销毁后继续使用 `napi_ref` / `napi_async_work` / `napi_threadsafe_function`。

## 最小复现建议

排障时先缩到一个 Native 导出函数：

1. 保留一个简单 `ping(): string`。
2. 确认 `.so` 可 import。
3. 确认 `Init` 能注册导出。
4. 再逐步加参数解析、业务源文件、三方库和异步逻辑。
