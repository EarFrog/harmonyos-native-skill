# 练字项目 brushkit：草稿、导出与调度

## 主数据与派生数据分仓

brushkit 把两类文件分开：

- 主草稿：页面尺寸、版本、style、points/strokes，可跨启动恢复事实模型。
- GPU replay cache：为快速恢复 renderer 服务，失配或损坏可删除。

不要让 GPU cache 成为唯一数据，也不要把 driver handle、FBO 或设备相关二进制写入长期草稿。

## 草稿保存：锁内快照，锁外写盘

保存页时：

1. 在 engine 锁内找到 session/page。
2. 复制 pageIndex、尺寸、version 和 strokes 到 snapshot。
3. 释放锁。
4. 序列化到临时文件。
5. 写入成功后原子替换目标。
6. 只有版本仍匹配时才能标记 clean。

案例已经采用“快照后写盘”的核心方向，但迁移时必须把第 6 步做成显式 compare-and-mark-clean，避免保存期间新笔迹被误标为已保存。

文件协议至少包含：

- magic 和 schema version。
- 页面尺寸、page/version。
- stroke/point/string/blob 数量与长度。
- 每个数值的编码、端序和有限值要求。
- 总文件大小、总 stroke 数、每 stroke 点数和累计点数上限。

读取器在分配 vector/string 前检查剩余字节和上限。仅有 magic/version 不足以抵御截断文件、损坏计数或内存放大。

## 版本迁移保存源语义

案例为旧版本 point 补 width/alpha/degree，并同时保存 `sourceColor/sourceOpacity` 与派生 render 值。可复用原则：

- 长期格式保存业务源语义。
- 派生颜色、alpha、采样缓存和 GPU 顶点可在加载时重建。
- 每个旧版本有独立、可测试的迁移函数。
- 迁移后做有限值、范围、计数和 bounds 归一化。
- 页面尺寸变化时明确坐标与笔宽缩放规则，并测试非等比缩放。

## GPU cache 签名

加载主草稿后，先用轻量 header 判断当前 renderer cache 是否匹配；匹配则直接呈现，不匹配则从 CPU strokes replay 并重建 cache。

签名应包含：

- cache schema。
- page width/height。
- page model version。
- stroke/point count。
- 所有会改变像素的 style 字段。
- 所有会改变像素的 point 字段。
- 纹理/笔刷资源版本和 renderer 算法版本。

案例当前 hash 没有覆盖所有 width/alpha/pressure 等像素属性，因此只能学习“签名校验 + 失配重建”的结构，不能照抄字段集合。

签名只是复用判断，不是主数据完整性证明。重要草稿仍应使用明确校验、文件长度约束，必要时加 checksum。

## 延迟 replay 的过期取消

ArkTS controller 为每页维护递增 sequence，并在排队时记录 expected page version。回调执行前同时检查：

- sequence 仍是当前值。
- page version 未变化。
- session generation 仍有效。

前两项已体现“丢弃陈旧派生工作”的好模式；迁移时补 session generation 和关闭标志，防止 controller/session 被复用后旧任务提交。

不可变 strokes snapshot 应由任务独占或共享只读。不要让延迟任务引用可变 ArkTS array 或已经释放的 Native page。

## dirty 保存与有界并发

controller 只枚举 dirty pages，分批启动有限数量的保存 Promise，批次之间让出执行机会。可复用的是调度形态，不是案例中的具体并发数。

选择并发度时测：

- 存储吞吐和 fsync/rename 延迟。
- snapshot 内存峰值。
- JS complete callback 堆积。
- Native worker 数。
- 保存期间输入和渲染 p95/p99。

只 `yieldToMainThread()` 不会让同步重 CPU/GL 工作自动变轻。先确认真正的重任务发生在 worker/renderer queue，complete 只提交小结果。

## 页面缓存淘汰

页面滚动时，Native 按当前页距离释放非活动页面的 completed/foreground/wet 像素缓存，并保留 strokes 和命令事实。活动笔迹页面不参与淘汰。

迁移时从“半径策略”升级为组合预算：

- 当前/邻近页优先级。
- CPU pixel bytes。
- GPU texture/FBO bytes。
- undo snapshot bytes。
- 最近访问时间。
- 系统低内存事件。

淘汰后标记 board dirty，下一次可见时从事实数据重建。先确认 rebuild 不在首帧同步阻塞；可预热即将进入视口的页面。

## 图片导出

### 减少跨语言大对象

案例的演进方向是让 Native 直接生成图片文件，再由 ArkTS 完成相册/分享等平台操作，替代大块 RGBA 经 ArrayBuffer、ImageData、PixelMap 多次转换。

适用条件：

- Native 已拥有页面事实和 renderer。
- 目标编码器可在 Native 侧稳定使用。
- ArkTS 只需要 path、尺寸、错误和业务回调。

把旧 API 的 callback/stage 语义保留在 facade，内部可替换为更低复制的实现。

### GPU 离屏导出

GPU 路径应：

1. 在 renderer 所属线程执行。
2. 创建/复用离屏 texture + FBO。
3. 检查 framebuffer completeness。
4. 保存并恢复 viewport、scroll、绑定状态。
5. 完成 render。
6. readback 到复用 buffer。
7. 统一做行翻转、通道转换、透明背景合成。
8. 编码并原子写文件。

`glReadPixels` 是同步点。不要持有全局 renderer registry 锁跨越 readback、图片编码和文件 I/O；否则一次大图导出会阻塞所有页面输入。

GPU 失败可回退 CPU，但必须记录失败阶段、错误码、尺寸和 fallback 次数。长期高 fallback 率是故障，不是正常成功。

### 共享导出像素语义

CPU/GPU 导出都调用同一组纯函数处理：

- RGBA/BGRA。
- top-left/bottom-left 行方向。
- premultiplied/unpremultiplied alpha。
- 擦除后透明像素与目标背景色。

建立小尺寸像素 golden tests，再做整页视觉 diff。不要分别在两个 renderer 内写相似循环。

## async work 的线程边界

Node-API async work：

- `execute` 只处理 Native 数据，不访问 `napi_env`/`napi_value`。
- `complete` 创建 JS 结果并 resolve/reject。
- context 持有复制后的 path、session generation、page/version 和纯 Native result。
- shutdown/cancel 时定义任务、renderer、session 的释放顺序。

若 execute 触发 GPU cache save/load 或图片导出，仍要经过 renderer 固定线程；“已经在 worker”不等于“允许在该线程使用 EGL context”。

## 可观测性要从探针收敛

案例保留了 begin/append/end/draw 的 count、max cost、point count、内存摘要以及慢调用阈值，同时在最新优化提交中删除大量逐点、坐标和导出 trace。该提交在 brushkit 约 `+492/-1033`，说明性能收敛也包括删除重复路径和诊断噪声。

推荐保留：

- 低成本计数器和直方图。
- 慢路径阈值日志，并做时间限流。
- draft/export 的阶段耗时和错误码。
- cache hit/miss/eviction/bytes。
- lock wait/max hold。
- GPU fallback/context loss/surface recreate 次数。

默认关闭：

- 每个 Move/point/draw 的日志。
- 大数组、坐标或像素 dump。
- 会触发 readback 的诊断探针。
- release 构建中的全量 GL 状态扫描。

诊断代码必须有 build/runtime gate 和可清理期限，避免“临时探针”永久留在热路径。

## 验收清单

- 保存期间继续绘制，不会误清新 dirty 状态。
- 截断、损坏、超大计数和旧版本草稿安全失败或迁移。
- GPU cache 漏任一像素字段时测试能发现 stale hit。
- 延迟 replay 在 page/session 更新后不会提交。
- 多页保存的并发与内存有上限。
- 页面淘汰后能从 CPU facts 恢复，首帧耗时可接受。
- 导出不持全局 registry 锁，不在 UI 线程 readback/编码。
- CPU/GPU 导出颜色、alpha、背景和方向一致。
- fallback、context loss 和慢阶段可观测但不刷热路径日志。
