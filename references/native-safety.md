# Native 安全和生命周期

## NAPI 状态检查

不要忽略 `napi_status`。简单项目可用 helper：

```cpp
static bool CheckNapiStatus(napi_env env, napi_status status, const char *message)
{
    if (status == napi_ok) {
        return true;
    }
    napi_throw_error(env, nullptr, message);
    return false;
}
```

使用时：

```cpp
double value = 0;
if (!CheckNapiStatus(env, napi_get_value_double(env, argv[0], &value), "invalid number")) {
    return nullptr;
}
```

常见非成功状态包括 `napi_invalid_arg`、`napi_*_expected`、`napi_pending_exception`、`napi_queue_full`、`napi_closing`、`napi_no_external_buffers_allowed`、`napi_cannot_run_js`。失败时可以用 `napi_get_last_error_info` 获取最近一次错误信息辅助日志，但不要把它当作继续执行的依据。

## 参数校验

每个导出接口至少校验：

- 参数数量是否足够。
- 参数类型是否符合 `index.d.ts`。
- number 是否在业务范围内。
- string 长度是否合理。
- object 字段是否存在、类型是否正确。
- 指针和外部资源句柄是否为空或已释放。

## `napi_env` 和线程

- `napi_env` 与 ArkTS/JS 线程运行时上下文绑定，禁止缓存，禁止跨线程传递，禁止跨引擎实例访问 JS 对象。
- 后台线程要回调 JS 时，使用线程安全函数或官方允许的异步机制。
- 不要在 `Init` 中启动长期后台线程或执行耗时初始化。
- 不要在 Native callback 中长时间阻塞 UI 线程。
- 排查跨 env 问题时关注日志 `param env not equal to its owner`、`owner env has been destroyed`、`current tsfn was created by dead env`。

## 引用和内存

- 需要保存 JS object/function 时，使用 `napi_create_reference`。
- 引用不再需要时调用 `napi_delete_reference`。
- 临时大量创建 `napi_value` 时，使用 `napi_open_handle_scope` / `napi_close_handle_scope` 缩短生命周期；scope 必须按打开顺序反向关闭，并在 native 方法返回前关闭。
- 需要把 scope 内对象返回到外层时，使用 escapable handle scope，不要在普通 handle scope 关闭后继续访问其对象。
- 使用 `napi_wrap` 绑定 Native 对象时，提供 finalize 回调释放 C++ 对象。
- `ArrayBuffer`、external buffer、native pointer 的所有权必须明确，避免双重释放或悬空指针。
- C 字符串读取要先获取长度，分配时预留结尾 `\0`。

## 异常处理

- 类型错误用 `napi_throw_type_error`。
- 业务状态错误用 `napi_throw_error` 或返回结构化错误。
- Promise 接口失败时 reject，不要同步 throw 后继续 resolve。
- 抛异常后通常返回 `nullptr`，不要继续访问无效参数。

## 线程安全函数

- `napi_threadsafe_function` 用于从非 ArkTS 线程调用 ArkTS 函数；回调只会在创建该 TSFN 的 ArkTS 线程执行。
- `napi_tsfn_nonblocking` 队列满时可能返回 `napi_queue_full`，调用方必须释放或重试未入队数据。
- `napi_tsfn_blocking` 会等待队列空间，不要在可能导致死锁的线程上滥用。
- `napi_tsfn_abort` 会关闭 TSFN；之后调用可能返回 `napi_closing`，未入队的数据不会自动处理，需避免 UAF 和泄漏。

## 环境清理

- 进程或 ArkTS 环境退出前需要释放 Native 资源时，使用 `napi_add_env_cleanup_hook` 或 `napi_add_async_cleanup_hook`。
- 同一 `arg` 不要重复绑定多个 env cleanup 回调。
- 不再需要的 hook 要调用对应 remove 接口，避免环境退出时重复清理或访问已释放资源。

## 日志和隐私

- 使用 `libhilog_ndk.z.so` 和对应 NDK hilog API。
- 不打印 token、手机号、身份证、完整文件内容、密钥、Cookie、精确定位等敏感数据。
- 高频循环中避免大量日志，必要时做采样或只打错误路径。

## Native 对象包装

`napi_wrap`/`napi_unwrap` 场景要注意：

- 构造时分配 C++ 对象，wrap 到 JS object。
- 每个实例方法先 unwrap 并判空。
- finalize 中释放 C++ 对象。
- 不要让 C++ 裸指针生命周期长于 JS wrapper，除非有明确的引用计数或所有权模型。
