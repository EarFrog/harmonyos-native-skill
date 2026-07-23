# 练字项目 brushkit：架构、输入与生命周期

## 适用范围

本案例只分析 `lianzi_oh/brushkit` 的 Native 主链路，不把同仓库其他 Native 模块纳入经验来源。证据基线为 commit `67294131`（2026-07-23，“草稿、画布性能优化”）及当时的工作区调用链。

主要入口：

- ArkTS facade：`BrushV3NativeBridge.ets`
- 页面控制：`PaginatedBrushControllerV3.ets`
- 输入与 Surface：`NativeBrushBoardV3.ets`
- Node-API：`napi/brush_napi.cpp`、`napi_init.cpp`
- CPU 模型：`brush_model.h`、`core/brush_engine.cpp`
- Native Drawing：`render/drawing_renderer.cpp`
- GLES：`render/ink_gles_renderer.cpp`

先运行限定模块的静态清单：

```bash
python3 scripts/audit_harmony_native.py /path/to/lianzi_oh --module brushkit
```

案例中的数值阈值、缓存数量和页面半径均为特定设备与业务阶段的选择，不是通用默认值。

## 演进脉络

不要只看最终快照。brushkit 的提交历史显示它按问题逐层演进：

| 时间/提交 | 主题 | 可提炼的演进判断 |
| --- | --- | --- |
| 2026-06-11 `c897a30d` | Drawing 笔刷 V3 | 先建立 Native 2D 模型和绘制闭环 |
| 2026-06-17/18 `d20e9fdb`、`3b792a73` | Drawing + OpenGL、橡皮修复 | 引入 GPU 后继续保留 CPU 事实与兼容路径 |
| 2026-06-26 `3e4cad1b`、`241cfc1e` | GPU 图片保存调度 | 把交互渲染与大图导出作为独立调度问题 |
| 2026-06-29 `2ebf049e` | 图片保存预热 | 优化首次使用而不只看稳态 |
| 2026-07-03 `eab06087` | 笔刷 V3 优化 | 继续收敛 active 增量与 renderer 资源 |
| 2026-07-13 `0cc54c81` | 草稿加载优化 | 主草稿、GPU 派生 cache 和延迟 replay 分层 |
| 2026-07-14/15 `abd4ed58`、`f9d5e5db` | 书写与笔锋修复 | 性能不能破坏采样、尾点和 alpha 语义 |
| 2026-07-23 `67294131` | 草稿、画布性能优化 | 共享像素语义并删除重复/高噪声路径 |

迁移这些经验时也采用同样次序：先正确闭环，再定位首次/稳态瓶颈，最后收敛重复路径和诊断噪声。不要在事实模型尚不稳定时先堆缓存。

## 先给实现分级

| 分级 | 可以提炼的内容 |
| --- | --- |
| 可直接采用的架构原则 | session/page 隔离、CPU 事实源、GPU 可重建、单一采样权威、prepare/render/commit、幂等释放 |
| 需要重新测量的策略 | 输入批量、瓦片尺寸、前景层 flush、页面缓存半径、保存并发、慢调用阈值 |
| 只当风险案例 | 每个 Move 立即 flush、全局锁包围 GL、只请求默认 framebuffer 保留、静默参数默认值 |
| 非活跃实验 | `UseWetPixelLayer` 当前返回 false；不要把 wet layer 描述成线上有效优化 |

评审时先确认调用链和功能开关，再决定某段代码属于成熟路径、兼容路径还是实验残留。

## 总体模型

### ArkTS 只持业务身份

ArkTS 使用 `sessionId + pageIndex` 调用 Native，不持有 C++ 裸指针。Native 内部 registry 再查找：

- session：多页模型、NodeContent board、共享笔刷纹理。
- page：尺寸、stroke 事实数据、undo/redo、active 状态、dirty/version 和派生像素层。
- GPU renderer：按 session/page 隔离的 Surface、context、GL 资源和草稿签名。

迁移时：

1. 把 handle 当不透明身份。
2. 对非法、已销毁或过期 handle 返回明确失败。
3. destroy 做成幂等。
4. 不用可碰撞的位移技巧拼接 registry key；优先结构化 key/hash。
5. 为 session 增加 generation/epoch，避免异步任务把旧结果提交给复用后的身份。

### CPU 是事实源，renderer 是派生视图

`PageModel.strokes`、命令历史、版本和 dirty 是可持久化事实。Native Drawing 瓦片、GLES strokes/texture/FBO、导出 buffer 都应可释放和重建。

这个边界带来四个能力：

- context loss 或 Surface 重建后从 CPU replay。
- 远离当前页时只释放像素/GPU 缓存，不丢笔迹。
- GPU 图片导出失败时走 CPU fallback。
- 草稿格式升级只迁移事实模型，不把驱动相关资源当长期格式。

任何新增缓存都要回答：事实源是什么、版本来自哪里、哪些字段使缓存失效、缓存丢失后如何恢复。

## 单一门面与契约

`BrushV3NativeBridge.ets` 集中导入 `libbrushkit.so`，组件和 controller 不直接散落 `.so` 调用。门面负责把业务名词收敛成 session/page、px、颜色、透明度、二进制点协议和错误结果。

保留这种结构，但补强契约治理：

- 选 `.d.ts` 或 ArkTS Native interface 之一作为主契约源。
- 用静态审计检查 Native 导出表、类型声明和 facade 调用名。
- 固定参数接口校验实收数量、类型、有限数值和范围；必填参数解析失败不能静默变成 0/空串。
- session 若可能超过 JS 安全整数，使用 BigInt、字符串或拆分字段，不直接依赖 `number`。
- 统一记录单位：vp 只留在 UI 边界，Native page/stroke 使用 px。

## 输入状态机

### 在 UI 边界拒绝无效事件

输入组件在进入 Native 前检查：

- drawing 是否启用。
- session 和 Surface 是否 ready。
- 是否多指。
- 业务是否阻止本次 Down。
- 是否必须使用手写笔。
- 手写笔活跃时是否拒绝手指。

状态只在 Down 被接受后进入 drawing。Move 只处理已接受的 stroke；Up、Cancel、组件复用、回收和消失都必须结束或取消活动笔迹。

推荐状态：

```text
Idle
  -> DownAccepted
  -> Active
  -> EndPrepared
  -> Committed

Active
  -> Cancelled

Active
  -> LifecycleInterrupted
  -> flush + commit/cancel
```

不要把 Up 和 Cancel 不加区分地硬编码成同一业务语义。产品应明确：Cancel 是提交已产生内容，还是恢复到 Down 前状态。

### 复用二进制 buffer，但用指标证明批处理

案例复用一个 `ArrayBuffer + DataView`，每点写入 `x/y/pressure/timestamp` 四个 little-endian `float64`。Native 用固定 stride 读取，并以 `min(requested count, byteLength / stride, max batch)` 限制访问。

可复用的是：

- 固定 stride 和端序。
- buffer 复用。
- Native 同步复制后 ArkTS 才再次覆盖。
- count、字节长度、坐标、压力和批量上限的双重校验。

当前 Move 写入一点后马上 flush，通常仍是一事件一次跨语言调用。不要称其为完整批处理。真正优化时收集 coalesced points 或按帧 flush，并同时设置最大点数和最大等待时间；用 `calls / point` 与 input-to-pixel p95 验证。

## 单一采样权威

笔锋、速度宽度、压力宽度、Bézier 插值和尾点补齐只在 CPU engine 生成一次。GLES renderer 不重新从原始 Move 计算另一套曲线，而是：

1. CPU append 原始点并更新 active stroke。
2. GPU 查询自己已经消费的 active point count。
3. Native 从 CPU active stroke 导出 `[startIndex, end)` 的采样结果。
4. GPU 只追加这段带 width/alpha 的权威点。

这避免 CPU 草稿、Native Drawing 和 GLES 屏幕效果因算法细节不同而漂移。若新增 Metal/Vulkan/离屏 renderer，也继续消费同一规范化 stroke。

橡皮路径可以有独立的几何消费方式，但删除语义、半径和影响范围仍必须由事实模型定义。

## prepare → render → commit

结束一笔不能先把 active stroke 移入历史并清空，再要求 GPU 补尾。案例把操作拆成：

1. `PrepareEndStroke`：CPU 补尾、结束采样状态，active 数据仍可读。
2. GPU 拉取尚未消费的尾部采样并结束当前 GPU stroke。
3. `CommitEndStroke`：创建 `ADD_STROKE` 命令、更新事实模型和派生层、清理 active。

这是一个可复用的跨 renderer 小事务。实现时还要明确失败策略：

- prepare 失败：不提交。
- GPU 失败：保留 active 重试，或提交 CPU 后标记 GPU 全量 replay。
- commit 失败：renderer 不能假装已与事实模型一致。

把三个阶段分别计时和记录错误，不用一个模糊的 `endStroke=false` 掩盖阶段。

## Surface 与组件复用

`BrushSurfaceController` 记录“期望绑定”和“已绑定”的 session/page/surface：

- 相同三元组不重复绑定。
- page 或 surface 变化时先 release 旧绑定，再 bind 新绑定。
- Surface destroy、组件 recycle/disappear 都释放。
- `configurePage` 以 session/page/width/height 去重。
- vp→px 在组件边界集中完成。

迁移检查：

1. Surface 回调可能重复、乱序或在页面身份变化后到达，必须核对当前 generation。
2. release 即使被多次调用也安全。
3. 活动笔迹在 recycle/disappear 前 flush 并按产品语义 end/cancel。
4. resize 使 viewport、FBO、瓦片、导出尺寸和缓存签名同时失效。
5. 不要只清 ArkTS 的 `surfaceReady`；NativeWindow、EGLSurface 和 renderer registry 也要释放。

## 不要原样复制

- Node-API number/string helper 解析失败后静默回退默认值。
- 创建 JS 值、property、Promise 或 async work 时忽略关键 status。
- 名义上使用批量 buffer，但每个 Move 都立即 flush。
- 用一把全局 mutex 代替 renderer 队列和 EGL 线程所有权。
- 把案例中的批大小、页面半径、缓存条数或阈值当通用常量。
- CPU/GPU 各写一套采样、颜色或 alpha 公式。
- 把关闭的 wet layer 当作已验证线上方案。
- 只处理正常销毁，不覆盖组件复用、Surface 重建、Cancel 和环境退出。
