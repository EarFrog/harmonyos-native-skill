# 练字项目 brushkit：画布与渲染模式

## 分析边界

本文件只提炼 `brushkit` 中仍能从调用链证明的 Native Drawing、CPU 像素层和 GLES 经验。任何阈值均先视为实验参数；`UseWetPixelLayer` 当前关闭，因此 wet layer 只说明曾存在实验，不作为有效方案。

## CPU 模型不是一张整页位图

页面同时保留：

- `strokes`：事实笔迹。
- `PageCommand`：按意图表示的 add、erase、clear。
- `completedTiles`：稳定历史的像素瓦片。
- `foregroundStrokes/foregroundTiles`：近期已提交内容。
- `presentationStrokes`：稳定层尚未完全接管时的可见覆盖。
- `activeStroke`：当前笔。
- `activeEraserPreviewTiles`：可取消橡皮预览的受影响瓦片快照。

这种结构把“业务事实”“撤销语义”“显示时序”和“像素缓存”分开。不要把整页 RGBA 作为唯一真相，否则版本迁移、缩放、重放、跨 renderer 一致性和细粒度撤销都会变难。

## 命令按意图保存

`PageCommand` 不在每次操作复制完整页面：

- add 保存新增 stroke。
- erase 保存被移除 stroke 的索引/内容快照。
- clear 保存恢复所需的 stroke 快照。
- 瓦片层只保存受影响区域的 before/after 快照。

迁移时保持两个预算：

1. 命令条数/历史时长预算。
2. 快照字节预算。

只有条数上限不够；不同页面和笔刷会产生数量级不同的瓦片内存。内存压力时可保留矢量命令，丢弃可重建的像素 after 快照。

## 瓦片与 copy-on-write

stroke 在生成时维护 bounds。捕获 undo 快照时，用 bounds 加笔刷核 padding 得到受影响瓦片范围，只 clone 相交瓦片。瓦片由 `shared_ptr` 持有，准备修改共享瓦片前执行 copy-on-write。

检查清单：

- bounds 覆盖笔宽、纹理尺寸、旋转和滤镜核。
- tile key 不能在负坐标、超大页面或位宽拼接时碰撞。
- snapshot 恢复后同步更新 render version/dirty。
- resize、纹理语义变化和 schema 变化使相关瓦片失效。
- tile 尺寸同时考虑局部更新成本、位图开销和 cache locality。

橡皮预览采用同一思路：第一次触及瓦片时保存原状态，Move 只应用新增段；Cancel 恢复快照，End 再进入正式命令。这比每次 Move 从所有历史 strokes 重放稳定得多。

## completed → foreground → presentation → active

四层承担不同时间尺度：

| 层 | 内容 | 更新频率 | 失效方式 |
| --- | --- | --- | --- |
| completed | 已烘焙稳定历史 | 低 | 结构变化、尺寸/纹理变化 |
| foreground | 近期已提交笔迹 | 每笔或小批 | 达阈值后合并 |
| presentation | 刚提交但稳定层尚未可见的覆盖 | 短暂 | 对应 prefix 确认可见后移除 |
| active | 当前笔/橡皮预览 | 每批输入 | end/cancel |

presentation 解决的是一致性窗口：模型已经 commit，但 completed/foreground 的绘制回调还没把结果呈现。正确做法不是立即删 overlay，而是维护 committed prefix，确认下层可见后再移除。

阈值应来自以下测量：

- foreground stroke/point 数。
- overlay 存活帧数。
- bake p95。
- active draw p95。
- 瓦片与命令快照字节数。

## active delta

对高频 Move，不重建整条 active stroke。renderer 保存 `activeDrawnPointCount`：

1. 获取新增采样区间。
2. 为保证连接连续，可从前一个点开始多取一点。
3. 只生成新增三角形/笔刷 stamp。
4. 同一帧尽量合并 draw 和 swap。

active path 为显示做降采样时，不要修改事实 stroke；必须对高速转角、短笔、压力突变和尾点做视觉差异测试。

## Native Drawing 资源复用

案例中的可复用方向：

- `TintedImage`、像素 image/bitmap 用 RAII 释放 Native Drawing handle。
- canvas 采样参数、src/dst rect 由上下文对象集中准备。
- 纹理着色结果和像素 tile 转 image 的结果有容量上限。
- brush alpha 保持精确值；对不敏感模式才允许 bucket，避免笔锋分层。

缓存 key 必须表示内容身份。只放 `rgba.data()`、宽高和长度不够可靠：容器释放并复用同一地址时可能命中旧图。至少加入不可回退的 texture/content version；更稳妥时使用拥有对象 ID 或内容 hash。

全局缓存还要有：

- 字节预算，不只条目数。
- texture 更新时的定向失效。
- session 销毁和内存压力处理。
- hit/miss/eviction/peak bytes 指标。

## CPU/GPU 共享像素语义

最新一次画布优化把笔刷 stamp alpha 计算抽成 CPU/GPU 共用 helper，并把导出的通道转换、背景合成集中到 `export_pixel_utils.h`。

这是重要的工程模式：

- 颜色、alpha、透明背景和擦除后的像素语义只能有一个定义。
- CPU 预览、GLES、草稿重放和图片导出调用共享纯函数。
- `sourceColor/sourceOpacity` 与派生的 render color/opacity 分开保存；格式升级时从源语义重新计算派生值。
- 为纯函数建立像素级 golden tests，覆盖全透明、半透明、背景合成、RGBA/BGRA 和边缘 alpha。

不要只去重代码文本。共享 helper 必须位于不会引入 renderer 反向依赖的底层模块。

## GLES renderer 资源模型

renderer 持有 Surface/context、program、VBO、brush texture、stroke 列表、active 状态、草稿签名和导出 buffer。可取之处：

- program/VBO/texture 延迟创建并复用。
- 纹理只在 dirty 时上传。
- Surface 尺寸变化触发受控重建。
- context loss 清理 GL handle，并让 CPU 纹理数据重新标 dirty。
- 结构变化走 full render，普通 Move 走 active delta。
- 离屏导出使用独立 FBO 并检查 completeness。

必须补强：

- EGL context 要固定到一个 renderer 线程或串行队列；mutex 不赋予任意 worker 使用 context 的合法性。
- renderer registry 锁只保护映射和短状态，不包围 makeCurrent、draw、readback、编码或 I/O。
- 默认 framebuffer swap 后内容不保证保留。请求 `EGL_BUFFER_PRESERVED` 时检查支持和返回值；长期方案优先自持有 texture/FBO，再合成到 Surface。
- 每次 Move 的 makeCurrent/draw/swap 次数要按帧测量和合并。
- `glBufferData`、`glBufferSubData`、orphan/PBO 等选择以目标设备 profile 为准。

## 持久画布的推荐结构

```text
CPU stroke model (事实)
        |
        v
authoritative sampled delta
        |
        v
persistent page texture/FBO
        |
        +--> active/overlay composite
        |
        v
window surface + swap
```

Surface 丢失只影响最后一步；page texture 可在同一 context 生命周期内保留。context 丢失时再从 CPU facts 或可信派生 cache 重建。

## 画布性能验证

至少对比：

- input-to-pixel p50/p95/p99。
- N-API calls/point 和 points/call。
- CPU sampling、vertex build、draw、swap 分段时间。
- full render 与 active delta 次数。
- completed/foreground/presentation/active 各层耗时。
- tile COW 数、重建数、内存峰值。
- texture upload 次数和字节。
- context/surface 重建恢复时间。
- 长笔、高速转角、连续橡皮、undo/redo、多页滚动的视觉 diff。

如果平均值变好但 p99、掉笔、尾点或内存峰值变差，不能判定优化完成。
