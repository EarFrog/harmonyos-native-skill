# ArkTS 与 Native 互操作

## ArkTS 调用 Native

Native 导出后，ArkTS 侧通常通过 `.so` 模块导入：

```typescript
import nativeModule from 'libentry.so'

const result: number = nativeModule.add(1, 2)
```

对应 `index.d.ts`：

```typescript
declare namespace nativeModule {
    function add(left: number, right: number): number
}

export default nativeModule
```

如果现有工程使用具名导出或不同声明形式，保持项目既有风格，不强行改成默认导出。

## 类型映射

常用映射：

| ArkTS | NAPI/C++ |
| --- | --- |
| `number` | `double`、`int32_t`、`uint32_t`，按业务范围选择 |
| `boolean` | `bool` |
| `string` | UTF-8 字符串，读取前先取长度 |
| `Array<T>` | JS array，逐项读取并校验 |
| object/interface | JS object，按字段读取并校验 |
| callback/function | `napi_ref` 或线程安全函数，注意生命周期 |
| `Promise<T>` | `napi_create_promise` + deferred，或 async work |
| `ArrayBuffer` | 原始字节数据，注意内存所有权 |

补充规则：

- string 读取优先使用 `napi_get_value_string_utf8(env, value, nullptr, 0, &length)` 先取长度，再按 `length + 1` 分配缓冲区。
- `Uint8Array` 不是 `ArrayBuffer`；需要 C++ 侧按 ArrayBuffer 处理时，ArkTS 侧通常传 `.buffer`，或 C++ 侧使用 typedarray 相关接口。
- `ArrayBuffer` 底层数据的所有权必须明确；detach、external buffer、native 指针场景要写清释放方。
- object/interface 要逐字段读取并校验类型，不要把 ArkTS `any` 直接当作可信结构。

## 声明文件要求

- `index.d.ts` 是 ArkTS 侧契约，导出函数名、参数数量、参数类型、返回类型必须与 Native 实现一致。
- 避免使用 `any`；不确定结构时先定义 interface。
- Native 可能抛出异常的接口，应在调用方用 `try-catch` 或 Promise `.catch()` 处理。
- 大对象或二进制数据优先使用 `ArrayBuffer`，避免频繁字符串化和拷贝。

## C++ 调 ArkTS 回调

如果 Native 需要回调 ArkTS：

1. callback 入参先校验是否为 function。
2. 需要异步保存时，用 `napi_create_reference` 创建引用。
3. 在合适生命周期用 `napi_delete_reference` 释放。
4. 跨线程回调不要直接使用普通 `napi_value`；使用线程安全函数或切回允许的 JS 线程。

简化同步回调示例：

```cpp
static napi_value CallWithCallback(napi_env env, napi_callback_info info)
{
    size_t argc = 1;
    napi_value argv[1] = {nullptr};
    napi_get_cb_info(env, info, &argc, argv, nullptr, nullptr);

    napi_valuetype type = napi_undefined;
    napi_typeof(env, argv[0], &type);
    if (type != napi_function) {
        napi_throw_type_error(env, nullptr, "callback must be a function");
        return nullptr;
    }

    napi_value cbArg = nullptr;
    napi_create_string_utf8(env, "done", NAPI_AUTO_LENGTH, &cbArg);

    napi_value global = nullptr;
    napi_get_global(env, &global);
    napi_call_function(env, global, argv[0], 1, &cbArg, nullptr);
    return nullptr;
}
```

## Promise/异步接口

耗时 Native 任务不要阻塞 UI 线程。常用做法：

- ArkTS 侧使用 taskpool/Worker 包装同步 Native 计算。
- Native 侧使用 `napi_create_async_work`，完成后 resolve/reject Promise。
- Native 后台线程需要回调 JS 时使用线程安全函数，避免跨线程直接操作 `napi_env`。

选择方式：

- 同步接口：只用于快速、确定不会阻塞的计算或参数转换。
- Promise：适合 ArkTS 侧自然使用 `await` 的耗时 Native 工作；创建 Promise 后必须检查 `napi_create_promise` 返回值，失败时不要使用空的 `deferred` 或 `promise`。
- callback：需要保存回调时使用 `napi_create_reference`，完成后 `napi_delete_reference`。
- `napi_threadsafe_function`：适合业务线程、设备回调、C/C++ 子线程向 ArkTS 投递结果；创建、acquire、call、release、finalize 的生命周期要成对设计。

`napi_create_async_work` 的 `execute` 回调在工作线程执行，不能在其中操作 JS 对象；`complete` 回调回到可与 ArkTS 交互的线程，负责构造返回值、resolve/reject 或调用 callback，并释放 async work 与引用。
