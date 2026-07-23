# HarmonyOS Native Skill

面向 HarmonyOS NEXT Native/NDK 工程的 Codex skill，覆盖 Node-API/N-API、ArkTS 与 C/C++ 互操作、CMake/Hvigor、XComponent/NativeWindow、Native Drawing、OpenGL ES、手写画布性能、草稿持久化、图片导出以及 Native 生命周期与并发安全。

本 skill 不只是 API 速查表。它强调先还原项目真实调用链，再检查契约、所有权、线程与性能证据，最后实施和验证修改。

核心目标是把真实工程中反复出现的问题沉淀为跨项目检查项，降低下一次开发、优化和排障时重复踩坑的概率。经验用于发现风险，不用于强迫目标项目复刻某套目录或架构。

## 核心能力

- 建立 `ArkTS import → 类型声明 → Native 注册 → CMake target → 动态库` 完整链路。
- 审查 Node-API 参数、返回值、异常、Promise、async work 和对象生命周期。
- 设计高频 ArkTS/Native 二进制数据协议，检查 stride、端序、上限和 buffer 所有权。
- 排查 Native 编译、链接、加载、注册、黑屏、花屏、崩溃和资源泄漏。
- 优化 XComponent、NativeWindow、Native Drawing 和 GLES 画布。
- 分析输入延迟、跨语言调用、增量绘制、瓦片、缓存和导出阻塞。
- 设计可迁移、可校验、可原子替换的 Native 草稿格式。
- 检查 Surface、EGL context、renderer、session、页面复用和异步任务的关闭顺序。

## 使用范围

适合以下任务：

- 新增或修改 HarmonyOS Native 模块。
- 修复 `.so` 无法加载、导出不存在或 ArkTS 声明不一致。
- 审查 `napi_init.cpp`、`NAPI_MODULE`、`napi_module_register`。
- 优化手写、绘图、橡皮、撤销、草稿恢复或图片导出。
- 排查 XComponent Surface 重建、前后台切换或组件复用问题。
- 评估 ArrayBuffer、GPU、缓存、瓦片等“优化”是否真正降低延迟。
- 移植或审查 Native 第三方依赖及 ABI 配置。

该 skill 面向任意 HarmonyOS Native 模块。仓库分析只用于提炼和验证通用模式，不构成目标项目的目录、类名、状态模型或性能参数约束。

## 快速使用

在 Codex 中可以这样触发：

```text
使用 $harmonyos-native-skill 审查这个 HarmonyOS Native 模块的注册和类型契约
```

```text
使用 $harmonyos-native-skill 分析 XComponent + GLES 手写画布的输入延迟
```

```text
使用 $harmonyos-native-skill 检查草稿保存、GPU cache 和页面淘汰是否安全
```

```text
使用 $harmonyos-native-skill 排查 Surface 重建后黑屏和 EGL context 生命周期
```

## 推荐工作流

1. 读取目标仓库约束、SDK/API 版本和已有构建命令。
2. 建立 CMake、注册表、ArkTS import、类型声明和调用 facade 清单。
3. 写出参数、单位、内存所有权、线程和图形资源契约。
4. 区分事实模型、派生缓存、兼容回退、实验路径和调试代码。
5. 根据场景读取对应 reference。
6. 实施最小、完整的跨层修改。
7. 执行静态审计、构建、真机生命周期和性能验证。

不要先从示例复制代码。项目中的阈值、批大小、瓦片尺寸、缓存条数和页面半径都需要在目标设备重新测量。

## 静态审计脚本

仓库提供只读审计脚本：

```bash
python3 scripts/audit_harmony_native.py /path/to/project
```

只扫描指定模块：

```bash
python3 scripts/audit_harmony_native.py /path/to/project --module your-module
```

严格模式：

```bash
python3 scripts/audit_harmony_native.py /path/to/project --module your-module --strict
```

JSON 输出：

```bash
python3 scripts/audit_harmony_native.py /path/to/project --module your-module --json
```

脚本检查：

- CMake SHARED target 与源文件。
- 模块注册名。
- ArkTS 的 `lib*.so` import。
- Native 导出表。
- `.d.ts` 或 Native facade 声明。
- Node-API、async work、ArrayBuffer、XComponent、NativeWindow、Native Drawing、EGL 和 GLES 特征。
- `EGL_BUFFER_PRESERVED`、`glReadPixels` 和 ArrayBuffer 批处理等高风险检查点。

输出等级：

| 等级 | 含义 |
| --- | --- |
| `ERROR` | 高置信度构建或契约错误 |
| `WARNING` | 很可能需要修改或人工确认 |
| `REVIEW` | 发现高风险设计，需要沿调用链评审 |
| `NOTE` | 静态扫描无法确认的信息 |

脚本只提供静态证据，不能替代动态注册、生成代码、构建和真机验证。

## 高频工程经验

完整清单见 [engineering-lessons.md](references/engineering-lessons.md)。每条经验都需要先在目标仓库中找到触发信号，再决定是否采用。

- 先证明代码位于活跃调用链，再从中提炼经验。
- Node-API helper 不能吞掉参数、status 和异常。
- ArrayBuffer 只减少对象解析时，不能宣称已经完成批处理。
- async worker 不能携带 JS 值，也不自动拥有线程亲和资源。
- mutex 只能互斥，不能替代 EGL/UI/设备 API 的固定线程。
- 全局锁只保护短状态，不能包围 I/O、编码、渲染或 callback。
- cache key 必须包含所有影响结果的字段、资源版本和算法版本。
- 长期主数据保存业务源语义，GPU/index/thumbnail 等派生 cache 必须可重建。
- 异步结果提交前比较 handle generation、数据 version 和 task sequence。
- GPU、缓存、批处理和多线程都需要指标证明收益，不能根据技术名称判断。
- 批大小、瓦片尺寸、并发数和阈值属于经验参数，必须在目标项目重新测量。

## 通用风险边界

以下做法在任何项目中都需要证据和补强，不能仅凭“已有实现”判断正确：

- ArrayBuffer 写入后每个 Move 立即 flush，减少了解析但通常没有减少调用次数。
- 全局 mutex 只能防并发访问，不能证明 EGL context 可以跨线程使用。
- 默认 framebuffer 在 swap 后不保证保留内容。
- GPU cache 签名漏掉任何影响像素的字段，都可能错误复用旧结果。
- 草稿 reader 在分配前必须限制文件、stroke、point、string 和 blob 大小。
- 持锁执行 readback、编码或文件 I/O 会阻塞其他页面和输入。
- 关闭的实验路径不能描述成已经验证的线上优化。
- Node-API helper 不能在必填参数解析失败后静默使用默认值。

## 目录结构

```text
harmonyos-native-skill/
├── SKILL.md
├── agents/
│   ├── openai.yaml
│   └── qclaw.yaml
├── references/
│   ├── napi-process.md
│   ├── arkts-interop.md
│   ├── engineering-lessons.md
│   ├── native-safety.md
│   ├── cmake-build.md
│   ├── canvas-performance.md
│   ├── native-debugging.md
│   ├── official-node-api-guide.md
│   ├── native-architecture-patterns.md
│   ├── rendering-architecture.md
│   └── persistence-export-scheduling.md
└── scripts/
    └── audit_harmony_native.py
```

## Reference 导航

| 场景 | 文档 |
| --- | --- |
| Node-API 注册、参数、返回值和声明同步 | [napi-process.md](references/napi-process.md) |
| ArkTS 互操作、二进制协议和 async work | [arkts-interop.md](references/arkts-interop.md) |
| 跨项目工程经验与高频踩坑 | [engineering-lessons.md](references/engineering-lessons.md) |
| 生命周期、线程、内存和错误处理 | [native-safety.md](references/native-safety.md) |
| CMake、ABI、系统库和预编译依赖 | [cmake-build.md](references/cmake-build.md) |
| 手写画布、分层、瓦片、GLES 和性能指标 | [canvas-performance.md](references/canvas-performance.md) |
| 编译、运行、黑屏、崩溃和性能排障 | [native-debugging.md](references/native-debugging.md) |
| 官方 Node-API 核对路径 | [official-node-api-guide.md](references/official-node-api-guide.md) |
| 状态型模块、handle、事实源、事务和生命周期 | [native-architecture-patterns.md](references/native-architecture-patterns.md) |
| Native Drawing、瓦片、GLES 和渲染架构 | [rendering-architecture.md](references/rendering-architecture.md) |
| 持久化、派生缓存、图片导出和调度 | [persistence-export-scheduling.md](references/persistence-export-scheduling.md) |

## 维护原则

- `SKILL.md` 只保留核心流程和 reference 路由。
- 详细经验放入 `references/`，避免触发 skill 后一次加载无关内容。
- 可重复、确定性的检查放入 `scripts/`。
- 引入新模式前先证明它位于活跃调用链，并把项目名、类名和经验参数去除。
- 正面模式、项目参数、实验代码和已知风险必须分级描述。
- 经验写成“触发信号—风险—检查—验证”，不要写成固定项目结构。
- 修改后运行 skill 结构校验、Markdown 引用检查、脚本测试和目标模块静态审计。
