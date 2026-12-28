# Zebrafish

**键盘优先的 macOS 文件管理器。**

[产品主页](https://zebrafish.stanleylog.com) · [5 分钟上手课](https://zebrafish.stanleylog.com/learn/) · [问题与建议](https://github.com/stanleylog/zebrafish/issues) · [常用快捷键](#常用快捷键)

<img src="assets/zebrafish-app.jpg" alt="Zebrafish 三栏界面：三个页签、文件列表与 Markdown 预览" width="760">

Zebrafish 把 Finder 里来回点击的路径压缩成几次按键：三栏同屏、多页签、Vim 风格键位、即时预览、批量任务和终端面板。界面由 Swift + AppKit 原生绘制，不嵌入 WebView，除了检查自动更新，不访问网络、不上传任何文件。

## 现在能做什么

- **三栏同屏**：左栏父目录、中栏当前目录、右栏预览，进入文件夹时不丢来路。
- **多页签**：`⌘T` 新建、`⌘W` 关闭、`⇧⌘T` 重开、`⌃H` / `⌃L` 前后切换；支持右键菜单、拖动重排与悬停显示完整路径。
- **键盘优先**：`j` / `k` 移动，`h` / `l` 进出，`Space` 搜索，`s` 标记；所有键位都能在 `config.dsl` 里重写。
- **选中即预览**：Markdown 渲染、代码高亮、图片缩放、PDF 多页、Office 文档与压缩包浏览。
- **批量任务**：复制、移动、压缩、删除进入任务队列，显示进度并支持暂停。
- **终端面板**：`i` 或 `⌘D` 收放，工作目录与文件列表双向同步。
- **三套主题**：Light / 暖白色 / Dark，选择会记住。
- **中英双语**：菜单、快捷键、面板、状态提示、预览与文件类型名跟随系统语言，不中英混排。
- **自动更新**：启动后静默检查 GitHub 最新 Release，App 菜单可随时手动检查；发现新版本在应用内下载 DMG、校验 SHA-256 与签名，通过后在访达打开安装卷，由你拖进「应用程序」。

## 三分钟上手

想在浏览器里边按边学？[五分钟上手课](https://zebrafish.stanleylog.com/learn/) 有六关，每关都要真的按键才算过，不用安装。

1. 用 `j` / `k` 选中文件，`h` / `l` 返回上级或进入文件夹。
2. 按 `Space` 输入关键词，内联搜索会即时过滤；`Esc` 关闭搜索回到普通模式。
3. 按 `s` 标记多个文件，`y` 复制、`x` 剪切、`p` 粘贴；批量操作会进入任务队列。
4. 按 `~` 查看完整快捷键，按 `⌘⇧P` 打开动作面板；记不住键位也能用鼠标走完同样的流程。

## 常用快捷键

| 键 | 动作 | 键 | 动作 |
| --- | --- | --- | --- |
| `j` / `k` | 下移 / 上移 | `h` / `l` | 返回上级 / 进入 |
| `Space` | 内联搜索 | `Esc` | 关闭搜索 |
| `s` | 标记 / 取消 | `y` / `x` / `p` | 复制 / 剪切 / 粘贴 |
| `⌘T` / `⌘W` | 新建 / 关闭页签 | `⇧⌘T` | 重开关闭的页签 |
| `⌃H` / `⌃L` | 上一个 / 下一个页签 | `1`–`9` | 跳转收藏夹 |
| `i` / `⌘D` | 终端面板 | `~` | 快捷键一览 |
| `⌘⇧P` | 动作面板 | `⌘,` | 配置面板 |

## 系统要求与获取

- macOS 13 及以上，Apple Silicon。
- 当前版本 `0.6.1 (build 30)`，应用约 5.7 MB，DMG 3.9 MB。
- 在[产品主页](https://zebrafish.stanleylog.com) 或 [GitHub Releases](https://github.com/stanleylog/zebrafish/releases/latest) 下载 DMG，首次打开需右键「打开」。
- 本仓库只放产品主页、使用说明与静态资源，不包含 macOS 应用源码；安装包通过 Releases 发布。

## 配置与隐私

配置和状态都在本机：

```text
~/.config/zebrafish/config.dsl   键位、主题、配色
~/.config/zebrafish/state.json   收藏夹、页签、窗口位置、当前主题
```

删除 `config.dsl` 会回到默认键位；旧版 `favorites.json`、`doc-tabs.json`、`window.json` 会在首次启动时自动合并进 `state.json`，原文件移到 `legacy/` 备份。

Zebrafish 只在检查自动更新时访问 GitHub Releases，不上传文件，也不包含统计或广告 SDK。文件名、目录名、路径和配置只留在你的 Mac 上。

## 常见问题

**支持 Intel Mac 吗？**
当前版本只提供 Apple Silicon 构建，要求 macOS 13 及以上。

**会上传我的文件吗？**
不会。Zebrafish 只在检查自动更新时访问 GitHub Releases，不上传任何文件，也不包含统计或广告 SDK。

**从哪里下载、怎么更新？**
打开[产品主页](https://zebrafish.stanleylog.com) 或 [GitHub Releases](https://github.com/stanleylog/zebrafish/releases/latest) 即可下载 DMG；应用启动后会自动检查新版本，下载并校验通过后在访达打开安装卷，由你拖进「应用程序」。

**配置改坏了怎么恢复？**
删除 `~/.config/zebrafish/config.dsl`，下次启动会回到默认键位与配色；收藏夹和页签在 `state.json`，不会被一起清掉。

---

© 2026 StanleyLog
