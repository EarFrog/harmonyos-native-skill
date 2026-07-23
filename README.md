# HarmonyOS Native Skill

面向 HarmonyOS NEXT Native/NDK 工程的 Codex skill，覆盖 Node-API/N-API、ArkTS 与 C/C++ 互操作、CMake/Hvigor、XComponent/NativeWindow、Native Drawing、OpenGL ES、手写画布性能、草稿持久化、图片导出以及 Native 生命周期与并发安全。

本 skill 不只是 API 速查表。它强调先还原项目真实调用链，再检查契约、所有权、线程与性能证据，最后实施和验证修改。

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

来源项目案例只学习 `lianzi_oh/brushkit` 主链路。其他同仓库 Native 模块不作为经验来源。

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
python3 scripts/audit_harmony_native.py <project-root>
```

只扫描指定模块：

```bash
python3 scripts/audit_harmony_native.py <project-root> --module brushkit
```

严格模式：

```bash
python3 scripts/audit_harmony_native.py <project-root> --module brushkit --strict
```

JSON 输出：

```bash
python3 scripts/audit_harmony_native.py <project-root> --module brushkit --json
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

## brushkit 提炼出的关键模式

### CPU 事实源，GPU 派生视图

stroke、命令、版本和 dirty 状态属于事实模型。GLES、像素瓦片、FBO、纹理和导出 buffer 都应该能够释放并从事实模型重建。

### 单一采样权威

平滑、笔锋、压力宽度、速度宽度、alpha 和尾点只由一个采样器生成。Native Drawing 和 GLES 消费同一组规范化采样点，避免 CPU/GPU 视觉漂移。

### `prepare → render → commit`

结束笔迹时先补齐 CPU active stroke，再让 GPU 消费剩余增量，最后提交命令并清理 active 状态。这样不会因过早 commit 丢失 GPU 尾点。

### 多时间尺度画布分层

- completed：稳定历史。
- foreground：近期已提交笔迹。
- presentation：模型已提交但稳定层尚未可见的覆盖。
- active：当前笔或橡皮预览。

配合 bounds、瓦片和 copy-on-write，只更新受影响区域，避免每次 Move 重放全部历史。

### 主草稿与派生 cache 分离

主草稿保存可迁移的 stroke 语义；GPU cache 只负责快速恢复。cache 签名失配、损坏或版本变化时删除并从 CPU replay。

## 已识别的风险边界

这些内容不能从案例原样复制：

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
│   ├── native-safety.md
│   ├── cmake-build.md
│   ├── canvas-performance.md
│   ├── native-debugging.md
│   ├── official-node-api-guide.md
│   ├── lianzi-native-patterns.md
│   ├── lianzi-rendering-patterns.md
│   └── lianzi-draft-export-patterns.md
└── scripts/
    └── audit_harmony_native.py
```

## Reference 导航

| 场景 | 文档 |
| --- | --- |
| Node-API 注册、参数、返回值和声明同步 | [napi-process.md](references/napi-process.md) |
| ArkTS 互操作、二进制协议和 async work | [arkts-interop.md](references/arkts-interop.md) |
| 生命周期、线程、内存和错误处理 | [native-safety.md](references/native-safety.md) |
| CMake、ABI、系统库和预编译依赖 | [cmake-build.md](references/cmake-build.md) |
| 手写画布、分层、瓦片、GLES 和性能指标 | [canvas-performance.md](references/canvas-performance.md) |
| 编译、运行、黑屏、崩溃和性能排障 | [native-debugging.md](references/native-debugging.md) |
| 官方 Node-API 核对路径 | [official-node-api-guide.md](references/official-node-api-guide.md) |
| brushkit 架构、输入和生命周期 | [lianzi-native-patterns.md](references/lianzi-native-patterns.md) |
| brushkit Native Drawing、瓦片和 GLES | [lianzi-rendering-patterns.md](references/lianzi-rendering-patterns.md) |
| brushkit 草稿、图片导出和调度 | [lianzi-draft-export-patterns.md](references/lianzi-draft-export-patterns.md) |

## 维护原则

- `SKILL.md` 只保留核心流程和 reference 路由。
- 详细经验放入 `references/`，避免触发 skill 后一次加载无关内容。
- 可重复、确定性的检查放入 `scripts/`。
- 新增案例前先证明它位于活跃调用链。
- 正面模式、项目参数、实验代码和已知风险必须分级描述。
- 修改后运行 skill 结构校验、Markdown 引用检查、脚本测试和目标模块静态审计。
