# 素刀 ClipKnife — Windows 本地素材管理与 AI 检索软件

**简体中文** · [English](./README.md)

**素刀（ClipKnife）是一款 Windows 视频素材管理软件。** 把本地图片、视频和音频所在的文件夹加入素材库，就能用一句画面描述或一张参考图找到照片和视频分镜，也能在本地转写完成后按台词定位原片。分镜结果带起止时间码，可预览、导出，或送到剪映和 Premiere Pro（PR）继续剪辑。

这里提供桌面软件的公开文档。素刀桌面程序以闭源商业软件发行，安装包按地区由官网分发。[国内官网](https://clipknife.cn/) · [Windows 下载](https://clipknife.cn/download/) · [国际官网](https://clipknife.net/) · [更新日志](https://clipknife.cn/changelog/)

## 手里的线索能找到什么？

| 你记得什么 | 怎么搜 | 可以拿到什么 |
| --- | --- | --- |
| 咖啡师往杯子里倒奶，忘了是哪天拍的 | 输入“咖啡师拉花特写” | 相关照片和视频分镜，可按起止时间码回看原片 |
| 留了一张构图合适的截图 | 把截图作为参考图，以图搜图 | 素材库里画面相似的照片和镜头 |
| 采访对象说过“我们三月开店” | 在语音搜索中输入“三月开店” | 转写文本命中的时间段，可试听核对原话 |
| 素材散在电脑、移动硬盘和 NAS | 从 Windows 添加可访问的素材目录 | 保留原文件夹结构，在同一素材库里检索 |

## 从素材库到剪辑时间线

1. **添加素材源。** 先选一次拍摄的文件夹。外接盘或 NAS 目录应当能在这台 Windows 电脑上打开。
2. **准备索引。** 等任务中心完成分镜和画面索引。需要回找说话内容时，单独开启音频或视频转写，已有素材可补建缺失转写。
3. **找到并核对镜头。** 描述画面、提供参考图或搜索台词。点开候选结果，播放前后几秒，确定要用的范围。
4. **交给剪辑软件。** 分镜可以归组、导出，也可以把一条分镜连同原视频和选定范围添加到已打开的剪映草稿或 PR 活动序列。[剪映与 PR 对接说明](https://clipknife.cn/scenes/send-shots-to-editors/)

这些用法适合从多个项目找空镜的剪辑师、回找采访原声的内容创作者，以及需要复用产品图的摄影和电商团队。创作工具另提供视频理解与高光、文本转语音、视频增强和批量拆分镜，各工具的组件和硬件要求见手册。[使用手册](https://clipknife.cn/manual/)

## 常见问题

### 素刀怎样按画面搜索素材？短暂出现的细节也能找到吗？

画面索引完成后，可以用文字描述或参考图搜索本地图片和视频分镜。视频匹配用的是分镜采样画面，短暂入镜的物体可能漏检，构图相近的结果也可能误检。点开时间码核对原片再选用。[按画面搜索视频](https://clipknife.cn/scenes/search-video-content/)

### 怎么搜索视频里的台词？

在设置中开启视频语音转写，等待转写与索引完成，再输入记得的几个词。音频与视频开关各自独立，默认关闭。返回的时间段可以直接回听，噪声或多人同时说话会影响识别。[按台词定位视频](https://clipknife.cn/scenes/search-video-dialogue/)

### “素材不搬家”具体指什么？

建库引用现有文件路径，原片留在硬盘或可访问的 NAS 目录。索引和缓存另占磁盘空间，导出的片段另存为新文件。大素材库首次建索引耗时较长，可以先处理一个文件夹。预览原片时，磁盘仍需在线。[多硬盘素材管理](https://clipknife.cn/scenes/manage-multiple-drives/)

### 哪些操作会联网？

本机建库、搜索、分镜和转写不向素刀公网服务上传原始素材。在线激活、在线许可验证、更新和组件下载需要联网。主动启用外部视觉模型会向供应商发送选定图片或采样帧，局域网共享则可在配对设备间传输查询、预览和按需取用的原文件。[隐私与联网说明](https://clipknife.cn/privacy/)

### 可以送到哪些剪辑软件？

剪映需配套草稿服务，已适配 5.9.0.11632 和 11.6.0.14552。PR 需 Windows Premiere Pro 26.0 及以上和“素刀连接”0.2.0 及以上插件，已验证的 PR 版本为 26.0.0。每次送入一项，先打开目标草稿或序列。[版本与操作步骤](https://clipknife.cn/scenes/send-shots-to-editors/)

### 素刀多少钱？支持哪些电脑？

截至 2026 年 12 月 4 日，国内版限时 **49 元买断**，原价 99 元。国际版单独定价 **20 美元买断**，两区授权各自使用。每台设备在每个地区可领一次 **7 天免费在线试用**。仅支持 Windows 10 22H2 或 Windows 11（x64），运行内存至少 **16 GB**。[国内授权](https://clipknife.cn/purchase/) · [国际授权](https://clipknife.net/purchase/) · [系统要求](https://clipknife.cn/requirements/)

## 与常见工具怎么选？

下表按 2026 年 12 月 4 日可查的产品资料整理。“未列明”表示所引资料没有写明该项操作，价格和功能以各家当期说明为准。

| 工具与平台 | 视频里的画面 | 台词定位 | 文件如何入库 | 收费方式 | 官方资料 |
| --- | --- | --- | --- | --- | --- |
| 素刀 ClipKnife · Windows | 描述或参考图命中分镜，返回起止时间码 | 按本地转写文本定位 | 引用原路径 | 国内限时 ¥49 买断 | [分镜](https://clipknife.cn/scenes/search-video-content/) · [授权](https://clipknife.cn/purchase/) |
| Eagle · Windows / macOS | 可预览视频，AI Search 支持以图找图，镜头级检索未列明 | 未列明 | 默认复制到 Eagle 资源库 | 买断 | [产品](https://cn.eagle.cool/) · [文件导入](https://cn.eagle.cool/support/article/how-to-import-files-into-eagle-without-copying-the-original-files) |
| Billfish · Windows / macOS | 支持图像内容检索、以图搜图，镜头级检索未列明 | 未列明 | 可复制、剪切或索引导入 | 提供免费个人版 | [产品](https://www.billfish.cn/) · [导入方式对照](https://clipknife.cn/compare/billfish/) |
| 影库管家 VideoButler · Windows | 按描述检索媒体库，镜头起止范围未列明 | 匹配已挂载字幕并跳转时间点 | 扫描已有媒体目录 | ¥99 买断 | [使用手册](http://www.fire-tu.com/help.html) |
| 飞牛素材库 Seek · fnOS / NAS | 本地 AI 可定位视频画面与时间点 | 未列明 | 管理 NAS 上的项目文件夹 | 个人版免费，含 AI 画面搜索的团队版优惠价 ¥299/年 | [功能](https://fnnas.cn/seek) · [套餐](https://fnnas.cn/seek-price) |
| ShotAI · Windows / macOS | AI 分析后按描述找镜头 | 可找相关口述，逐字原话需回看 | 引用本地原片，云端分析派生数据 | 索引按分钟、搜索按次数，助手月费方案当前限免 | [定价](https://www.shotai.io/zh-cn#pricing) · [检索说明](https://www.shotai.io/zh-cn/docs/ai-assistant) |

安装或检索遇到问题，可以从官网按症状查找说明，或使用官网所列的支持渠道。[常见问题](https://clipknife.cn/faq/) · [关于与联系](https://clipknife.cn/about/)
