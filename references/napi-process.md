# NAPI 开发流程

## 典型目录

Native C++ 模板通常会生成以下关键文件：

```text
entry/
├── build-profile.json5
└── src/main/
    ├── cpp/
    │   ├── CMakeLists.txt
    │   ├── napi_init.cpp
    │   └── types/
    │       └── libentry/
    │           ├── index.d.ts
    │           └── oh-package.json5
    └── ets/
```

不同模块名下 `libentry` 可能是 `lib<target>`。先确认现有工程实际名称，不要按示例硬编码。

## 添加一个 Native 接口

1. 在 C++ 中实现 `static napi_value Xxx(napi_env env, napi_callback_info info)`。
2. 在 callback 中解析参数、校验类型、调用业务 C/C++ 函数、构造返回值。
3. 在 `Init(napi_env env, napi_value exports)` 的 `napi_property_descriptor` 中注册导出名。
4. 在 `types/lib*/index.d.ts` 中声明同名 ArkTS 接口。
5. 在 `types/lib*/oh-package.json5` 中确认 `"name": "lib<target>.so"` 和 `"types": "./index.d.ts"` 正确。
6. 如果新增源文件或依赖库，更新 `CMakeLists.txt` 并至少链接 `libace_napi.z.so`。
7. 在 ArkTS 中从 `lib*.so` 导入并调用。
8. 运行 `hvigorw assembleHap` 或项目既有构建命令验证。

官方交互流程分为两段：ArkTS import 阶段加载 `.so` 并触发模块注册，把方法挂到 `exports`；ArkTS 调用阶段根据 `exports` 映射进入 C/C++ callback。

## 模块注册

常见注册结构：

```cpp
static napi_value Init(napi_env env, napi_value exports)
{
    napi_property_descriptor desc[] = {
        {"add", nullptr, Add, nullptr, nullptr, nullptr, napi_default, nullptr},
    };
    napi_define_properties(env, exports, sizeof(desc) / sizeof(desc[0]), desc);
    return exports;
}

static napi_module demoModule = {
    .nm_version = 1,
    .nm_flags = 0,
    .nm_filename = nullptr,
    .nm_register_func = Init,
    .nm_modname = "entry",
    .nm_priv = nullptr,
    .reserved = {0},
};

extern "C" __attribute__((constructor)) void RegisterDemoModule()
{
    napi_module_register(&demoModule);
}
```

注意：

- `nm_modname` 应与工程现有 Native 模块命名保持一致。
- `Init` 中只做导出绑定和轻量初始化，不做耗时任务、线程启动或复杂业务。
- 注册表中的导出名要与 `index.d.ts` 和 ArkTS 调用一致。
- 如果工程模板已经生成注册代码，优先在原有 `Init` 和 `napi_property_descriptor` 中补导出，不重复注册第二套模块。

## 参数解析模板

```cpp
static bool ThrowIfNapiFailed(napi_env env, napi_status status, const char *message)
{
    if (status == napi_ok) {
        return false;
    }
    napi_throw_error(env, nullptr, message);
    return true;
}

static napi_value Add(napi_env env, napi_callback_info info)
{
    size_t argc = 2;
    napi_value argv[2] = {nullptr};
    if (ThrowIfNapiFailed(env, napi_get_cb_info(env, info, &argc, argv, nullptr, nullptr),
        "failed to read arguments")) {
        return nullptr;
    }

    if (argc < 2) {
        napi_throw_type_error(env, nullptr, "add requires two numbers");
        return nullptr;
    }

    double left = 0;
    double right = 0;
    if (ThrowIfNapiFailed(env, napi_get_value_double(env, argv[0], &left), "left must be a number") ||
        ThrowIfNapiFailed(env, napi_get_value_double(env, argv[1], &right), "right must be a number")) {
        return nullptr;
    }

    napi_value result = nullptr;
    if (ThrowIfNapiFailed(env, napi_create_double(env, left + right, &result), "failed to create result")) {
        return nullptr;
    }
    return result;
}
```

规则：

- `argc` 必须初始化；`argv` 的实际长度必须大于等于传给 `napi_get_cb_info` 的 `argc`。
- 参数个数可变时，先用 `argv=nullptr` 调一次 `napi_get_cb_info` 获取真实数量，再分配数组。
- 只有 Node-API 返回 `napi_ok` 时才能继续使用输出参数；失败后应抛异常、返回 `nullptr` 或走项目统一错误处理。

## 声明和导入形态

官方模板常见 `index.d.ts` 写法：

```typescript
export const add: (left: number, right: number) => number;
```

ArkTS 侧：

```typescript
import { add } from 'libentry.so';
```

也有项目使用默认导出 namespace。修改既有工程时保持原风格，核心要求是导出名、参数和返回值与 C++ 注册表一致。

## 常见同步点

- 新增导出函数：`napi_init.cpp`、`index.d.ts`、ArkTS import 调用方。
- 新增业务 C++ 文件：`CMakeLists.txt` 的 `add_library` 源文件列表和 `include_directories`。
- 新增 NDK 能力：`target_link_libraries` 添加对应 `lib*.z.so`，并包含对应头文件。
- 改模块名：CMake target、`types/lib*/`、`oh-package.json5`、ArkTS import、模块注册名一起检查。
