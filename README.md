# CWMHook

[![Release](https://img.shields.io/github/v/release/Xposed-Modules-Repo/com.xiyunmn.cwmhook?style=flat-square&labelColor=334155&color=79c0ff&label=Release&logo=github&logoColor=white)](https://github.com/Xposed-Modules-Repo/com.xiyunmn.cwmhook/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Xposed-Modules-Repo/com.xiyunmn.cwmhook/total?style=flat-square&labelColor=334155&color=6ee7b7&label=Downloads)](https://github.com/Xposed-Modules-Repo/com.xiyunmn.cwmhook/releases/latest)
[![Stars](https://img.shields.io/github/stars/xiyunmn/CWMHook?style=flat-square&labelColor=334155&color=fcd34d&label=Stars)](https://github.com/xiyunmn/CWMHook/stargazers)
[![License](https://img.shields.io/badge/License-GPL--3.0-cbd5e1?style=flat-square&labelColor=334155&color=cbd5e1)](https://github.com/xiyunmn/CWMHook/blob/main/LICENSE)
[![Android 9.0+](https://img.shields.io/badge/Android-9.0%2B-86efac?style=flat-square&labelColor=334155&color=86efac&logo=android&logoColor=white)](#安装与入口)
[![libxposed API 102](https://img.shields.io/badge/libxposed-API%20102-7dd3fc?style=flat-square&labelColor=334155&color=7dd3fc)](https://github.com/libxposed/api)
[![Kotlin](https://img.shields.io/badge/Kotlin-c4b5fd?style=flat-square&labelColor=334155&color=c4b5fd&logo=kotlin&logoColor=white)](https://kotlinlang.org/)

CWMHook 是刺猬猫阅读的 Xposed 增强模块，支持高级搜索、书籍屏蔽、书内全文搜索、文本复制、第三方听书和界面定制。

模块版本 `2.1.0` · 适配刺猬猫阅读 `2.9.371`

[下载模块](https://github.com/Xposed-Modules-Repo/com.xiyunmn.cwmhook/releases/latest) · [查看源码](https://github.com/xiyunmn/CWMHook) · [反馈问题](https://github.com/xiyunmn/CWMHook/issues)

> [!CAUTION]
> 免责声明
>
> CWMHook 是独立开发的非官方模块，与刺猬猫阅读及其运营方无关，仅供学习、技术研究和个人设备功能增强使用。
>
> 使用模块可能导致应用异常、数据损坏或账号风险。请先备份重要数据，并遵守适用法律及平台规则。因违规或不当使用产生的责任由使用者自行承担。

[安装与入口](#安装与入口) · [功能概览](#功能概览) · [排查与反馈](#排查与反馈) · [致谢](#致谢)

## 安装与入口

需要 Android 9 或更高版本，以及支持 libxposed API 102 的框架。以下以 LSPosed 2.x 为例。

1. 安装 CWMHook，在 LSPosed 中启用模块，并在作用域中勾选刺猬猫阅读（`com.kuangxiangciweimao.novel`）。
2. 强制停止并重新打开刺猬猫阅读。
3. 在书架页或阅读页长按右上角的「更多」（···）进入模块设置，也可从「我的 → 模块设置」进入。
4. 修改后点「保存并应用」。如涉及启动选项或标有「重启后生效」的功能，点「保存并重启」。

点设置首页右上角的「⋮」可导入 JSON 配置或导出已保存的设置。

> [!TIP]
> 在「关于」中连续点按「版本信息」5 次，即可解锁隐藏功能。

## 功能概览

### 界面与导航

- 状态栏自动取色　让状态栏跟随当前页面配色。
- 悬浮底栏　分别预览和调整主界面、书籍详情及目录页的液态玻璃效果。
- 底栏布局与启动页　可隐藏标签或长按拖动排序，至少保留一个可见标签。点预览中的标签可设为启动页。
- 点击Tab回顶　再次点按底栏当前选中的标签，回到页面顶部。

### 搜索与内容

- 高级搜索　点站内搜索框右侧的「高级」，按分类、标签、字数或更新时间筛选，关键词可留空。
- 全文搜索　在阅读页点「更多 → 全文搜索」，也可长按正文选词搜索。点搜索结果可跳转并高亮原文。
- 标签内搜索　在当前标签下按关键词查找作品。
- 书架搜索　点「搜书架」，按书名或作者跨分组查找，可按标签筛选。
- 书籍屏蔽　按书名、作者、书号、分类、标签或字数隐藏作品，尽量补齐搜索和推荐列表。开启「长按快捷屏蔽」后，长按详情页书名即可增删规则。

> [!NOTE]
> 全文搜索仅检索本机缓存的正文。自动下载和整本下载只补齐可读章节，不会自动购买。

### 书籍详情

- 顶栏模糊　以封面作为模糊背景，向上滑动时顶栏逐渐呈现毛玻璃效果。
- 查看封面原图　点按封面即可放大或保存，支持 GIF 和动态 WebP。
- 旧版作品标签　在目录下方显示作品标签，点按标签可查找相关作品。

### 阅读与听书

- 第三方听书　点阅读页顶部的耳机图标，选择「CWMHook」。支持后台续听、正文跟读、调速、章内回听和定时停止。
  - 音色库　点播放页的麦克风图标，可搜索、试听和收藏音色。切换时可选「仅本书」或「默认音色」。
  - 朗读源　在「音色库 → 管理来源」中选择本机语音引擎或添加在线服务。支持 IndexTTS、OpenAI 兼容接口、Azure Speech、小米 MiMo、Fish Audio、MiniMax、百炼和豆包语音。

> [!NOTE]
> 在线朗读会将正文发送给你确认的服务商，部分服务会提前合成后续段落。使用小米 MiMo 的参考音频时，音频也会随正文发送。试听和朗读可能产生费用。

- 文本交互增强　长按正文后拖动选柄调整复制范围。长按间帖、书评、评论或回复，可选取文字或复制全部。书籍和书单的简介在折叠时也能长按复制全文。
- 阅读背景　日间和夜间可分别设置纯色或图片背景，支持裁剪、旋转和镜像。
- 阅读字体　导入、排序和切换本地字体。
- 保存正文插图　点开正文插图后，可将图片保存到相册。
- 阅读时长　统计本机阅读和听书时长。登录后可手动上报或设置每日自动补足。
- 章节导出　在书籍目录中按卷或章节导出 EPUB 或 TXT，EPUB 可嵌入正文插图。

> [!WARNING]
> 章节导出仅供个人备份，限本人已合法取得阅读权限或已合法缓存的章节。购买、订阅和章节权限由刺猬猫阅读校验。
>
> 禁止传播、共享、售卖或制作盗版资源。请在导出后 **24 小时内删除相关文件**。

### 应用行为

- 性能优化　可跳过开屏广告，优先加载当前书架分组和书籍详情。正文加载失败时可在原页重试。
- 弹窗与引导　按需隐藏推广、阅读提醒和新手引导。
- 主题色切换解耦　手动换色或切换日夜模式时，保留「夜间模式跟随系统」的开关状态。
- 自动签到　开启后每天自动签到，也可点开关旁的按钮立即签到。
- 每周宝箱免广告　跳过任务页每周宝箱的广告，重启后生效。

## 排查与反馈

反馈时请写明发生时间、所在页面、复现步骤、预期效果和实际现象。界面或手势问题请附截图或录屏。分享前请遮盖个人信息、账号和密钥。

- 单项功能异常　复现后进入「诊断与日志 → 功能诊断」，刷新后点右上角的导出图标，附上 TXT 报告。
- 需要追踪运行过程　在「诊断与日志」中开启「详细日志」并保存，复现后点「导出日志」。ZIP 已包含诊断报告，收集后可关闭详细日志。
- 模块未加载或热重载失败　核对版本、模块启用状态和作用域，强制停止刺猬猫阅读后重新打开。仍有问题时，请附框架日志，并注明系统、框架、刺猬猫阅读和 CWMHook 的版本。
- 闪退或卡死　请尽量附上系统崩溃堆栈或应用无响应（ANR）记录。

[提交问题 →](https://github.com/xiyunmn/CWMHook/issues)

## 致谢

- 界面　[Jetpack Compose](https://developer.android.com/compose) · [COUI](https://github.com/suqi8/coui)
- 宿主适配　[DexKit](https://github.com/LuckyPray/DexKit)（[许可](https://github.com/xiyunmn/CWMHook/blob/main/app/src/main/resources/licenses/apache-2.0.txt)）
- 图标　[Lucide](https://lucide.dev/)（[许可](https://github.com/xiyunmn/CWMHook/blob/main/app/src/main/resources/licenses/lucide-ISC.txt)）· [Compose Icons](https://github.com/composablehorizons/composeicons)（[许可](https://github.com/xiyunmn/CWMHook/blob/main/app/src/main/resources/licenses/compose-icons-MIT.txt)）· [Lobe Icons](https://github.com/lobehub/lobe-icons)（[许可](https://github.com/xiyunmn/CWMHook/blob/main/app/src/main/resources/licenses/lobe-icons-MIT.txt)）
- 液态玻璃与动效　[ForbidAd4TieBa](https://github.com/aikavvak12una/ForbidAd4TieBa) · [miuix](https://github.com/compose-miuix-ui/miuix) · [AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass) · [KernelSU](https://github.com/tiann/KernelSU) · [WeChat-LiquidGlass](https://github.com/liuran001/WeChat-LiquidGlass)（[第三方代码声明](https://github.com/xiyunmn/CWMHook/blob/main/app/src/main/resources/licenses/glass-notices.txt)）

Copyright © 2026 xiyunmn

项目自有代码和素材采用 [GPL-3.0-only](https://github.com/xiyunmn/CWMHook/blob/main/LICENSE) 许可。分发或修改时请遵守许可条款，向接收者提供对应源代码及相同的许可权利。刺猬猫阅读、导出内容和其他第三方作品的权利归各自权利人所有。
