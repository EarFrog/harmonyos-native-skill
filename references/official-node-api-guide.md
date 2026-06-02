# 官方 Node-API 指南索引

来源入口：<https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/using-napi-interaction-with-cpp>  
该入口页标题为“使用Node-API实现ArkTS/JS与C/C++语言交互”，官方页面更新时间为 2026-05-25。

## 何时查官方文档

- 用户要求按官方写法实现、排查 NAPI 状态码、生命周期、线程安全、崩溃日志或内存泄漏时，优先查本索引对应页面。
- 生成示例代码时，不要照搬官方长示例；提取接口序列和约束，并按项目现有风格落地。
- 如果本 skill 的参考文档与官方页面冲突，以官方页面为准，并在最终说明中点明采用了官方约束。

## 入口页子文档

| 主题 | 官方页面 |
| --- | --- |
| Node-API 简介、架构、初始化和调用阶段 | <https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/napi-introduction> |
| `napi_status` 非 `napi_ok` 状态码与修复建议 | <https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/napi_status_introduction> |
| 数据类型、`napi_env`、`napi_value`、TSFN、handle scope、reference | <https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/napi-data-types-interfaces> |
| `napi_get_cb_info`、生命周期、上下文、异常、异步任务开发规范 | <https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/napi-guidelines> |
| 跨语言交互开发流程、模块注册、`index.d.ts`、CMake、ArkTS import | <https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-napi-process> |
| array、ArrayBuffer、string、object、function、Promise、cleanup hook 等接口使用 | <https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/napi-use> |
| async work、线程安全、object wrap、模块加载、崩溃分析等典型场景 | <https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/napi-scenarios> |
| 稳定性、内存泄漏、基础功能 FAQ | <https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/napi-questions> |

## 官方要点

- HarmonyOS Node-API 基于 Node.js 18.x LTS 的 Node-API 规范扩展，用于 ArkTS/JS 与 C/C++ 模块交互。
- ArkTS import Native 模块时，ModuleManager 加载对应 `.so` 和依赖，首次加载触发模块注册，把属性和方法挂到 `exports`。
- ArkTS 调用导出方法时，运行时根据 `exports` 上的映射调用对应 C/C++ callback。
- `napi_env` 表示 Node-API 执行上下文，并与 ArkTS/JS 线程上下文绑定；禁止缓存、跨线程传递或跨 env 访问 JS 对象。
- `napi_value` 受 handle scope 管理；离开 scope 后失效。需要跨 callback 或异步保存 JS object/function 时使用 `napi_ref` 或 `napi_threadsafe_function`。
- 多数 Node-API 返回 `napi_status`；只有 `napi_ok` 才能继续依赖输出参数。失败后用 `napi_get_last_error_info`、抛异常或 reject Promise 处理。
- `napi_threadsafe_function` 用于从非 ArkTS 线程把结果投递回 ArkTS；`napi_tsfn_abort` 会关闭 TSFN，继续投递可能返回 `napi_closing`，需要处理未入队数据的释放。
