# CWMHook

[![Release](https://img.shields.io/github/v/release/Xposed-Modules-Repo/com.xiyunmn.cwmhook?style=flat-square&labelColor=334155&color=79c0ff&label=Release&logo=github&logoColor=white)](https://github.com/Xposed-Modules-Repo/com.xiyunmn.cwmhook/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Xposed-Modules-Repo/com.xiyunmn.cwmhook/total?style=flat-square&labelColor=334155&color=6ee7b7&label=Downloads)](https://github.com/Xposed-Modules-Repo/com.xiyunmn.cwmhook/releases/latest)
[![Stars](https://img.shields.io/github/stars/xiyunmn/CWMHook?style=flat-square&labelColor=334155&color=fcd34d&label=Stars)](https://github.com/xiyunmn/CWMHook/stargazers)
[![License](https://img.shields.io/badge/License-GPL--3.0-cbd5e1?style=flat-square&labelColor=334155&color=cbd5e1)](https://github.com/xiyunmn/CWMHook/blob/main/LICENSE)
[![Android 9.0+](https://img.shields.io/badge/Android-9.0%2B-86efac?style=flat-square&labelColor=334155&color=86efac&logo=android&logoColor=white)](#安装与入口)
[![libxposed API 102](https://img.shields.io/badge/libxposed-API%20102-7dd3fc?style=flat-square&labelColor=334155&color=7dd3fc)](https://github.com/libxposed/api)
[![Kotlin](https://img.shields.io/badge/Kotlin-c4b5fd?style=flat-square&labelColor=334155&color=c4b5fd&logo=kotlin&logoColor=white)](https://kotlinlang.org/)

CWMHook 是为刺猬猫阅读开发的 Xposed 模块，支持高级搜索、书内全文搜索、书籍屏蔽、第三方听书、阅读界面定制、章节导出和自动签到。

本文适用于 CWMHook `2.1.0` · 适配刺猬猫阅读 `2.9.371`

[下载模块](https://github.com/Xposed-Modules-Repo/com.xiyunmn.cwmhook/releases/latest) · [查看源码](https://github.com/xiyunmn/CWMHook) · [反馈问题](https://github.com/xiyunmn/CWMHook/issues)

> [!CAUTION]
> 免责声明
>
> CWMHook 是独立开发的非官方模块，与刺猬猫阅读及其运营方无关，仅供学习、技术研究和个人设备功能增强使用。
>
> 使用模块可能导致应用异常、数据损坏或账号风险。请先备份重要数据，并遵守适用法律及平台规则。因违规或不当使用产生的责任由使用者自行承担。

[安装与入口](#安装与入口) · [功能概览](#功能概览) · [章节导出](#章节导出) · [排查与反馈](#排查与反馈) · [致谢](#致谢)

## 安装与入口

需要 Android 9 或更高版本，以及支持 libxposed API 102 的框架。以下以 LSPosed 2.x 为例。

1. 安装 CWMHook，在 LSPosed 中启用模块，并在作用域中勾选刺猬猫阅读（`com.kuangxiangciweimao.novel`）。
2. 强制停止并重新打开刺猬猫阅读。
3. 在书架页或阅读页长按右上角的「更多」（···）进入模块设置，也可以从「我的 → 模块设置」进入。
4. 修改后点「保存并应用」。启动选项和标有「重启后生效」的功能需点「保存并重启」。

在模块设置首页点右上角的「⋮」，可导出或导入 JSON 配置。

## 功能概览

### 搜索与内容

- 书架搜索　点「搜书架」，按书名或作者跨分组查找，也可按标签筛选。
- 高级搜索　点站内搜索框右侧的「高级」，按分类、标签、字数或更新时间筛选，关键词可留空。
- 全文搜索　从阅读页「更多 → 全文搜索」进入，或长按正文选词搜索本书已缓存的内容。点结果可跳转并高亮原文。搜索历史按账号和书籍保存在本机，可随时清空。自动下载和整本下载仅限可读章节，不会自动购买。
- 标签内搜索　在当前标签下按关键词查找作品。
- 书籍屏蔽　按书名、作者、书号、分类、标签或字数隐藏作品，搜索和推荐列表会尽量补足。开启「长按快捷屏蔽」后，长按详情页书名即可增删规则。

### 阅读与听书

- 文本交互增强　长按正文后拖动选柄调整复制范围，也可长按间帖、书评、回复或折叠的书籍简介，在弹窗中选取文字或复制全部。
- 阅读背景　日间和夜间可分别设置纯色或图片背景，支持裁剪、旋转和镜像。
- 字体与插图　导入、排序和切换本地字体，保存正文插图到相册。
- 第三方听书　点阅读页顶部的耳机图标，选择「CWMHook」。支持后台续听、正文跟读、调速、章内回听和定时停止。
- 音色库　点播放页的麦克风图标试听或切换音色，可选「仅本书」或「默认音色」。音色库支持搜索和收藏。
- 朗读源　在「音色库 → 管理来源」中选择本机语音引擎或添加在线服务。支持 IndexTTS、OpenAI 兼容接口、Azure Speech、小米 MiMo、Fish Audio、MiniMax、百炼和豆包语音。

> [!NOTE]
> 在线朗读会将正文发送给你确认的服务商，部分服务会提前合成后续段落。使用小米 MiMo 参考音频时，音频也会随正文发送。试听和朗读可能产生费用。

### 界面与导航

- 底栏布局与启动页　可隐藏标签或长按拖动排序。点预览中的标签设为启动页。
- 悬浮底栏　分别预览和调整主界面、书籍详情及目录页的液态玻璃效果。
- 状态栏与书籍详情　让状态栏跟随页面配色，开启详情页顶栏模糊，或在目录下方显示旧版作品标签。
- 查看封面原图　点按书籍详情页的封面即可放大或保存，支持 GIF 和动态 WebP。

### 应用行为

- 性能优化　可跳过开屏广告、优先加载当前书架分组和书籍详情，正文加载失败时可在原页重试。
- 弹窗与引导　按需隐藏推广、阅读提醒和新手引导。
- 主题色切换解耦　手动换色或切换日夜模式时，保留「夜间模式跟随系统」的开关状态。
- 自动签到　开启后每天自动签到，也可点开关旁的按钮立即签到。
- 每周宝箱免广告　跳过任务页每周宝箱的广告，重启后生效。

## 章节导出

1. 首次使用时，在模块设置底部的「关于」中连续点按「版本信息」5 次，解锁隐藏功能「章节导出」。
2. 在「阅读与听书」中开启「章节导出」，点左侧标题选择保存目录，再点「保存并应用」。
3. 在书籍目录中点「章节导出」，按卷或章节勾选内容，选择 EPUB 或 TXT 后点「导出」。

EPUB 默认嵌入正文插图，可在「章节导出」设置中关闭。TXT 只导出文字。

> [!WARNING]
> 仅限个人备份。导出范围限于本人已合法取得阅读权限或已合法缓存的章节，供临时备份、离线阅读或数据迁移使用。购买、订阅和章节权限由刺猬猫阅读校验。
>
> 禁止传播、共享、售卖或制作盗版资源。请在导出后 **24 小时内删除相关文件**。长期阅读请通过官方渠道使用正版内容。

## 排查与反馈

反馈时请写明发生时间、复现步骤、预期效果和实际现象。分享前请遮盖个人信息和密钥。

- 单项功能异常　复现后进入「诊断与日志 → 功能诊断」，刷新后点右上角的导出图标，反馈时附上生成的 TXT 文件。界面或手势问题请附截图或录屏。
- 需要详细日志　在「诊断与日志」开启「详细日志」并保存，复现后点「导出日志」。ZIP 已含诊断报告，收集后可关闭详细日志。
- 模块整体失效　核对应用版本、模块启用状态和作用域，强制停止刺猬猫阅读后重新打开。仍有问题时请附框架版本和日志。
- 闪退或卡死　请尽量附上系统崩溃堆栈或应用无响应（ANR）记录。

[提交问题 →](https://github.com/xiyunmn/CWMHook/issues)

## 致谢

- 界面　[Jetpack Compose](https://developer.android.com/compose) · [COUI](https://github.com/suqi8/coui)
- 宿主适配　[DexKit](https://github.com/LuckyPray/DexKit)（[许可](https://github.com/xiyunmn/CWMHook/blob/main/app/src/main/resources/licenses/apache-2.0.txt)）
- 图标　[Lucide](https://lucide.dev/)（[许可](https://github.com/xiyunmn/CWMHook/blob/main/app/src/main/resources/licenses/lucide-ISC.txt)）· [Compose Icons](https://github.com/composablehorizons/composeicons)（[许可](https://github.com/xiyunmn/CWMHook/blob/main/app/src/main/resources/licenses/compose-icons-MIT.txt)）· [Lobe Icons](https://github.com/lobehub/lobe-icons)（[许可](https://github.com/xiyunmn/CWMHook/blob/main/app/src/main/resources/licenses/lobe-icons-MIT.txt)）
- 液态玻璃与动效　[ForbidAd4TieBa](https://github.com/aikavvak12una/ForbidAd4TieBa) · [miuix](https://github.com/compose-miuix-ui/miuix) · [AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass) · [KernelSU](https://github.com/tiann/KernelSU) · [WeChat-LiquidGlass](https://github.com/liuran001/WeChat-LiquidGlass)（[第三方代码声明](https://github.com/xiyunmn/CWMHook/blob/main/app/src/main/resources/licenses/glass-notices.txt)）

Copyright © 2026 xiyunmn

项目自有代码和素材采用 [GPL-3.0-only](https://github.com/xiyunmn/CWMHook/blob/main/LICENSE) 许可。分发或修改时请遵守许可条款，向接收者提供对应源代码及相同的许可权利。刺猬猫阅读、导出内容和其他第三方作品的权利归各自权利人所有。
