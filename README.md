# CWMHook

[![Release](https://img.shields.io/github/v/release/Xposed-Modules-Repo/com.xiyunmn.cwmhook?style=flat-square&labelColor=334155&color=79c0ff&label=Release&logo=github&logoColor=white)](https://github.com/Xposed-Modules-Repo/com.xiyunmn.cwmhook/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Xposed-Modules-Repo/com.xiyunmn.cwmhook/total?style=flat-square&labelColor=334155&color=6ee7b7&label=Downloads)](https://github.com/Xposed-Modules-Repo/com.xiyunmn.cwmhook/releases/latest)
[![Stars](https://img.shields.io/github/stars/xiyunmn/CWMHook?style=flat-square&labelColor=334155&color=fcd34d&label=Stars)](https://github.com/xiyunmn/CWMHook/stargazers)
[![License](https://img.shields.io/badge/License-GPL--3.0-cbd5e1?style=flat-square&labelColor=334155&color=cbd5e1)](https://github.com/xiyunmn/CWMHook/blob/main/LICENSE)
[![Android 9.0+](https://img.shields.io/badge/Android-9.0%2B-86efac?style=flat-square&labelColor=334155&color=86efac&logo=android&logoColor=white)](#安装与入口)
[![libxposed API 102](https://img.shields.io/badge/libxposed-API%20102-7dd3fc?style=flat-square&labelColor=334155&color=7dd3fc)](https://github.com/libxposed/api)
[![Kotlin](https://img.shields.io/badge/Kotlin-c4b5fd?style=flat-square&labelColor=334155&color=c4b5fd&logo=kotlin&logoColor=white)](https://kotlinlang.org/)

CWMHook 是一款为**刺猬猫阅读**设计的 LSPosed 模块，支持书架搜索、高级搜索、第三方听书、阅读界面定制和自动签到。

当前版本 `2.0.0` · 适配刺猬猫阅读 `2.9.371`

[下载模块](https://github.com/Xposed-Modules-Repo/com.xiyunmn.cwmhook/releases/latest) · [查看源码](https://github.com/xiyunmn/CWMHook) · [反馈问题](https://github.com/xiyunmn/CWMHook/issues)

> [!CAUTION]
> **免责声明**
>
> CWMHook 是独立开发的**非官方模块**，与刺猬猫阅读及其运营方无关，仅供学习、技术研究和个人设备功能增强使用。
>
> 使用模块可能导致**应用异常、数据损坏或账号风险**。请先备份重要数据，并遵守适用法律及平台规则。因违规或不当使用产生的责任由使用者自行承担。

[安装与入口](#安装与入口) · [功能概览](#功能概览) · [章节导出](#章节导出) · [排查与反馈](#排查与反馈) · [致谢](#致谢)

## 安装与入口

请使用 **Android 9 或更高版本**，并安装支持 **libxposed API 102** 的 LSPosed 2.x。

1. 安装 CWMHook，在 LSPosed 中启用模块，作用域勾选 **刺猬猫阅读**（`com.kuangxiangciweimao.novel`）。
2. 强制停止刺猬猫阅读后重新打开。
3. 在书架页或阅读页，**长按右上角的「更多」（···）** 进入模块设置。
4. 修改后点「保存并应用」。调整启动选项或标有「重启后生效」的功能时，点「保存并重启」。

在模块设置首页点右上角的「⋮」，选择「导出配置」将已保存的设置备份为 JSON。恢复时点「导入配置」，选中文件并核对变更后再应用。纯色阅读背景会合并到本机，图片、字体文件、朗读源与密钥、账号记录及目录授权留在原设备。

> [!TIP]
> 在「关于」中连续点按 **「版本信息」5 次** 可解锁隐藏功能。

## 功能概览

### 搜索与书架

- **书架搜索**　点「搜书架」，按书名或作者跨分组查找，再按分组或标签筛选。
- **高级搜索**　点站内搜索框右侧的「高级」，按分类、标签、字数和更新时间等条件找书。关键词可留空，标签可设为「包含」「可包含」或「排除」。
- **标签内搜索**　在当前标签下继续搜索作品。

### 阅读与听书

- **阅读背景**　日间和夜间可分别设置纯色或图片背景，支持裁剪、旋转和镜像。
- **字体与插图**　导入、排序和切换本地字体，保存正文插图到相册。
- **第三方听书**　开启后，点阅读页顶部的耳机图标，选择「CWMHook」。支持后台续听、跟读、调速和定时停止。
- **音色库**　在播放页点「音色」试听或切换，选择「仅本书」或「默认音色」。进入音色库可搜索、收藏音色。
- **朗读源**　在「音色库 → 管理来源」中选择本机语音引擎或添加在线服务。支持 IndexTTS、OpenAI 兼容接口、Azure Speech、小米 MiMo、Fish Audio、MiniMax、百炼和豆包语音。

> [!NOTE]
> 在线朗读会将正文发送给你确认的服务商。使用小米 MiMo 参考音频时，音频也会随正文发送。合成试听和朗读可能产生费用。

### 界面与导航

- **底栏布局与启动页**　长按拖动标签调整顺序，也可隐藏不常用的标签。点按预览中的标签即可设为启动页。
- **悬浮底栏**　分别预览和调整主界面、书籍详情及目录页的液态玻璃效果。
- **状态栏与书籍详情**　让状态栏跟随页面配色，开启详情页顶栏模糊，或在目录下方显示旧版作品标签。
- **查看封面原图**　点按书籍详情页的封面即可放大或保存，支持 GIF 和动态 WebP。

### 应用行为

- **性能优化**　按启动、网络、书架和阅读分别设置。可跳过开屏广告、优先显示书籍详情、合并重复请求，或在正文加载失败后原地重试。启动加速的六项设置下次启动生效。
- **自动签到**　可开启每日自动签到，或点按开关旁的按钮立即签到。
- **弹窗与引导**　可分别关闭活动推广、加书提醒、目录更新成功提示、新手教学和开启推送的提示。
- **续读卡片**　在「弹窗与引导 → 首页」中选择「跟随宿主」「仅隐藏推广」或「全部隐藏」。
- **全站广播**　在「弹窗与引导 → 提醒」中可选「阅读时隐藏」。开启「全局隐藏」会同步关闭刺猬猫的「宝箱广播」。

## 章节导出

解锁后，在「阅读与听书 → 章节导出」中开启功能并选择保存目录。打开书籍目录，点「章节导出」，按卷或章节选择内容，保存为 **EPUB** 或 **TXT**。

> [!WARNING]
> **仅限个人备份。** 导出范围限于本人已合法取得阅读权限或已合法缓存的章节，供临时备份、离线阅读或数据迁移使用。购买、订阅和章节权限由刺猬猫阅读校验。
>
> 禁止传播、共享、售卖或制作盗版资源。请在导出后 **24 小时内删除相关文件**。长期阅读请通过官方渠道使用正版内容。

## 排查与反馈

- **找不到设置入口**　核对应用版本、模块启用状态及作用域，强制停止刺猬猫阅读后重新打开。
- **单项功能失效**　查看「诊断与日志 → 功能诊断」。需要日志时，开启「详细日志」并保存，复现问题后点「导出日志」，将当前日志和轮转备份保存为 ZIP。

反馈时请注明刺猬猫阅读、CWMHook、Android 和 LSPosed 的版本，附上复现步骤与实际现象。截图和日志请先遮盖个人信息及密钥。**[提交问题 →](https://github.com/xiyunmn/CWMHook/issues)**

## 致谢

- **界面**　[Jetpack Compose](https://developer.android.com/compose) · [COUI](https://github.com/suqi8/coui)
- **图标**　[Lucide](https://lucide.dev/)（[许可](https://github.com/xiyunmn/CWMHook/blob/main/app/src/main/resources/licenses/lucide-ISC.txt)）· [Compose Icons](https://github.com/composablehorizons/composeicons)（[许可](https://github.com/xiyunmn/CWMHook/blob/main/app/src/main/resources/licenses/compose-icons-MIT.txt)）· [Lobe Icons](https://github.com/lobehub/lobe-icons)（[许可](https://github.com/xiyunmn/CWMHook/blob/main/app/src/main/resources/licenses/lobe-icons-MIT.txt)）
- **液态玻璃与动效**　[ForbidAd4TieBa](https://github.com/aikavvak12una/ForbidAd4TieBa) · [miuix](https://github.com/compose-miuix-ui/miuix) · [AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass) · [KernelSU](https://github.com/tiann/KernelSU) · [WeChat-LiquidGlass](https://github.com/liuran001/WeChat-LiquidGlass)（[第三方代码声明](https://github.com/xiyunmn/CWMHook/blob/main/app/src/main/resources/licenses/glass-notices.txt)）

Copyright © 2026 xiyunmn

项目自有代码和素材采用 [GPL-3.0-only](https://github.com/xiyunmn/CWMHook/blob/main/LICENSE) 许可。分发或修改时请遵守许可条款，向接收者提供对应源代码及相同的许可权利。刺猬猫阅读、导出内容和其他第三方作品的权利归各自权利人所有。
