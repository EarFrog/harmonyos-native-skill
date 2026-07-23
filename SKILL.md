---
name: harmonyos-native-skill
description: Implement, review, optimize, and debug HarmonyOS NEXT Native/NDK C/C++ modules, Node-API/N-API bridges, CMake and Hvigor integration, XComponent/NativeWindow/OpenGL ES/Native Drawing canvases, binary data paths, async work, lifecycle and thread safety, native image export, and third-party C/C++ ports. Use for lib*.so imports, napi_init.cpp or NAPI_MODULE registration, types/lib*/index.d.ts contracts, externalNativeOptions, native compile/link/load failures, rendering latency or memory problems, canvas and handwriting performance, draft persistence, or Native crashes.
---

# HarmonyOS Native

## 工作原则

1. 先读仓库约束、目标 API/SDK 版本、模块配置和既有验证命令；不要从模板猜工程结构。
2. 以当前仓库、匹配版本的本地 SDK 头文件和华为官方文档为事实来源。示例工程只提供案例，不能覆盖官方契约。
3. 先画清契约和所有权，再改代码：ArkTS 导入、Native 注册、导出名、参数/返回类型、线程、资源所有者、销毁时机。
4. 先确认活跃调用链。区分正在使用的实现、兼容回退、派生缓存、调试代码和已失活路径。
5. 性能改动必须有基线、瓶颈证据和设备侧复测；不要直接搬用示例项目的批大小、瓦片尺寸、缓存半径或慢调用阈值。
6. 把工程经验当作风险假设和检查项，不把任何案例结构当成目标项目必须采用的模板。

## 核心流程

### 1. 建立工程清单

查找并关联：

- 模块级 `build-profile.json5`、`oh-package.json5`、`module.json5`。
- `src/main/cpp/CMakeLists.txt`、全部加入 target 的源文件和链接库。
- `NAPI_MODULE(...)`，或 `napi_module`/`napi_module_register(...)` 注册代码。
- `napi_property_descriptor` 导出表。
- ArkTS 的 `import ... from 'lib*.so'`。
- `types/lib*/index.d.ts`，或封装 `.so` 的 ArkTS 接口/门面。
- XComponent、NodeContent、NativeWindow、Native Drawing、EGL/GLES 的创建和销毁路径。

若本 skill 的脚本可用，先运行：

```bash
python3 scripts/audit_harmony_native.py <project-root>
```

脚本只做静态清单和高置信度差异提示；仍需沿调用链确认动态注册、生成代码和跨模块消费。

### 2. 写出契约矩阵

至少记录：

| 层 | 核对项 |
| --- | --- |
| 构建 | CMake target、输出 `lib<target>.so`、ABI、系统库/三方库 |
| 注册 | `NAPI_MODULE` 名或 `nm_modname`、唯一注册入口、导出描述符 |
| ArkTS | `.so` import、声明来源、参数/返回/异常语义 |
| 数据 | 单位、范围、编码、二进制 stride/端序/版本、内存所有权 |
| 并发 | JS 线程、async worker、渲染线程、锁、取消与关闭顺序 |
| 图形 | Surface/context 所有者、保留内容策略、缓存与失效条件 |

不要假定必须存在 `types/lib*/index.d.ts`。独立 ArkTS 门面也可以承载类型契约，但必须能与 Native 导出表一起审计。

### 3. 按场景读取参考

- 审查、改造或排障现有 Native 工程：先读 [engineering-lessons.md](references/engineering-lessons.md)，逐项确认高频踩坑是否命中。
- Node-API 注册、参数和声明同步：读 [napi-process.md](references/napi-process.md)。
- ArkTS 互操作、二进制协议、异步选择：读 [arkts-interop.md](references/arkts-interop.md)。
- 生命周期、线程、内存和错误处理：读 [native-safety.md](references/native-safety.md)。
- CMake、ABI、系统库和预编译库：读 [cmake-build.md](references/cmake-build.md)。
- 画布、手写、Native Drawing、XComponent/GLES 性能：必须读 [canvas-performance.md](references/canvas-performance.md)。
- 编译、运行、黑屏、花屏、崩溃和性能排障：读 [native-debugging.md](references/native-debugging.md)。
- 状态型 Native 模块、handle、事实源、输入事务和多后端协作：读 [native-architecture-patterns.md](references/native-architecture-patterns.md)。
- Native Drawing、瓦片、GLES、增量渲染和资源复用架构：读 [rendering-architecture.md](references/rendering-architecture.md)。
- 二进制持久化、派生缓存、图片导出、任务调度和可观测性：读 [persistence-export-scheduling.md](references/persistence-export-scheduling.md)。
- API 行为或版本有疑问：读 [official-node-api-guide.md](references/official-node-api-guide.md)，再核对匹配版本的官方页面或本地 SDK 头文件。

只读取与目标模块有关的文档。无状态、无图形或无持久化模块不要为了套用经验而引入额外层次。

### 4. 实施修改

- 同步维护 C++ 实现、注册表、ArkTS 类型契约、调用门面、CMake、ABI 和模块配置。
- 固定参数接口同时校验 `napi_get_cb_info` 状态、实收数量、类型、有限数值、范围和业务不变量。必填参数解析失败时不要静默替换默认值。
- 只有在返回 `napi_ok` 后才依赖 Node-API 输出参数。允许对纯清理/抛错等“无可恢复结果”的调用做集中式 best-effort，但不能继续使用失败调用的输出。
- `napi_env`/`napi_value` 只在所属 JS 线程和有效作用域使用。异步 `execute` 只处理 Native 数据；在 `complete` 中创建 JS 值和 resolve/reject。
- 涉及 EGL/GL 时，为 context 定义明确线程所有权。互斥锁只能防并发访问，不能把 context 迁移到任意线程。
- 涉及高频数据时，使用复用缓冲区和明确的二进制协议；只有 Native 在 callback 返回前同步消费/复制时，ArkTS 才能安全复用同一 ArrayBuffer。
- 同一业务对象存在多个后端时只保留一个语义权威，其他后端消费规范化结果，不各自推导冲突状态。
- 多个消费者需要读取活动状态时，再按需要拆成 `prepare -> 消费剩余增量 -> commit`；简单单后端调用不要机械套用。
- Surface、session、renderer、async work、reference、文件和图形资源的释放必须幂等，并覆盖正常销毁、组件复用、取消、异常和环境退出。

### 5. 验证

按风险逐级验证：

1. 重新运行静态清单，确认构建—注册—声明—调用链一致。
2. 运行仓库已有 lint/test 和模块级 Native 构建。
3. 运行仓库或 DevEco/Hvigor 当前版本实际提供的应用构建任务；不要默认存在 `./hvigorw assembleHap`。
4. 在目标 ABI 真机验证 `.so` 加载、Surface 重建、前后台、组件复用、旋转/尺寸变化、取消和异常路径。
5. 图形或性能修改对比改动前后的输入延迟、帧耗时分位数、主线程阻塞、锁等待、内存峰值、缓存命中/淘汰、导出耗时和结果正确性。

## 不可妥协项

- 不复制示例工程中未验证的 N-API helper、线程模型或性能常量。
- 不跨线程保存或使用裸 `napi_value`，不在 async `execute` 中操作 JS。
- 不把“用了 ArrayBuffer”“上了 GPU”“加了缓存”直接等同于性能提升。
- 不在热路径逐点打印日志，不在持有全局锁时做长 I/O、整页重绘或图片编码。
- 不依赖默认 framebuffer 内容在 swap 后必然保留；需要增量持久画布时使用已验证的保留策略或自持有 FBO/纹理。
- 不让必需的三方 Native 能力因依赖缺失而静默编译成不可用版本。
