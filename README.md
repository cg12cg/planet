![Planet · ComfyUI Creative Studio](screenshots/orbit.svg)

# 行星 · Planet

把一段剧本拆成镜头，为角色挑选参考图，再用本机 ComfyUI 生成画面。行星把这些步骤放进同一个 Windows 工作台。

**[↓ 下载 v1.4.0 · Windows x64](https://github.com/cg12cg/planet/releases/download/v1.4.0/Planet-1.4.0-Windows-x64.zip)**　·　[版本记录与校验信息](https://github.com/cg12cg/planet/releases)　·　[作者主页](https://github.com/cg12cg)

![创作工作台，左侧可拖动参数区，右侧预览与作品条](screenshots/studio.png)

## 在一张画布上构思镜头

把作品、参考图和文字便签摆到一起。拖动画布平移，滚轮缩放，一键查看全局。每个项目都有自己的画布，布局自动保留。

![画布与镜头便签](screenshots/canvas.png)

## 让助手的回答成为项目资产

将 AI 助手的回复存成角色、场景、道具或提示词。需要下一段描写时，从资产库引用文字，编辑草稿后再发送。

![助手与资产库](screenshots/chat.png)

在提示词库中搜索、置顶、添加标签。将变化的部分写成 {{主体}}，使用时再填写。

![提示词资产库](screenshots/prompts.png)

## 从剧本到画面

在分镜导演台导入小说或剧本，选择对话模型与本地技能，拆分镜头。把角色、场景和道具放进同一镜头，拖动卡片调整顺序，再批量提交生成。

![分镜导演台与镜头详情](screenshots/director.png)

## 找回喜欢的那一帧

按项目浏览图片与视频，收藏候选作品，连续播放视频。作品网格会根据窗口尺寸调整每页数量。

![作品库](screenshots/library.png)

右键点击图片或视频，可以在资源管理器中选中文件、复制路径、加入画布、隐藏或确认删除。使用「生成参数回溯」查看新任务的提交记录，旧作品可尝试读取内嵌工作流。

![作品右键操作](screenshots/context.png)

## 为不同任务分配模型

在模型与 API 管理中心设置对话、润色和分镜模型，测试兼容接口并获取模型列表。支持配置对话参数和按服务商返回的用量估算费用。

![模型与 API 管理中心，展示示例配置](screenshots/models.png)

## 布置自己的工作台

每个菜单都能选择弹窗或独立页，顶部标签方便切换。选择预设主题，或自由搭配背景、强调色与自己的标志。

![外观设置与主题预览](screenshots/look.png)

以上为行星 v1.4.0 在示例项目「星海来信」中的运行截图，插画仅用于演示。

## 首次启动

1. 在 Windows x64 上完整解压 **Planet-1.4.0-Windows-x64.zip**，打开 Planet 文件夹中的 **行星.exe**。需要 .NET Framework 4.8 和 Edge WebView2 Runtime。发行包未签名。
2. 在设置中连接本机 ComfyUI，默认地址为 http://127.0.0.1:8188 。模型、工作流与插件请按需安装。视频抽帧需要 FFmpeg。
3. 在「模型 API」添加自己的服务。DeepSeek V4 Pro 预设用于文本对话。图片和视频理解需要相应的多模态模型。云服务可能收费，HTTP 会明文传输密钥和内容，建议优先使用 HTTPS。

从 v1.4.0 开始，行星默认每天首次启动时检查稳定版更新。你可以在设置中关闭检查，或确认后下载、校验并重启更新。

此仓库提供下载说明和截图。请下载带 Windows-x64 的发行包，GitHub 自动生成的 Source code 压缩包仅包含本页和配图。
