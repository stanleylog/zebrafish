# Zebrafish

**键盘优先的 macOS 文件管理器。**

[产品主页](https://zebrafish.stanleylog.com) · [问题与建议](https://github.com/stanleylog/zebrafish/issues) · [常用快捷键](#常用快捷键)

<img src="assets/zebrafish-app.jpg" alt="Zebrafish 三栏界面：三个页签、文件列表与 Markdown 预览" width="760">

Zebrafish 把 Finder 里来回点击的路径压缩成几次按键：三栏同屏、多页签、Vim 风格键位、即时预览、批量任务和终端面板。界面由 Swift + AppKit 原生绘制，不嵌入 WebView，不上传任何文件。

## 现在能做什么

- **三栏同屏**：左栏父目录、中栏当前目录、右栏预览，进入文件夹时不丢来路。
- **多页签**：`⌘T` 新建、`⌘W` 关闭、`⇧⌘T` 重开、`⌃H` / `⌃L` 前后切换；支持右键菜单、拖动重排与悬停显示完整路径。
- **键盘优先**：`j` / `k` 移动，`h` / `l` 进出，`Space` 搜索，`s` 标记；所有键位都能在 `config.dsl` 里重写。
- **选中即预览**：Markdown 渲染、代码高亮、图片缩放、PDF 多页、Office 文档与压缩包浏览。
- **批量任务**：复制、移动、压缩、删除进入任务队列，显示进度并支持暂停。
- **终端面板**：`i` 或 `⌘D` 收放，工作目录与文件列表双向同步。
- **三套主题**：Light / 暖白色 / Dark，选择会记住。
- **中英双语**：菜单、快捷键、面板、状态提示、预览与文件类型名跟随系统语言，不中英混排。

## 三分钟上手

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
- 当前版本 `0.5.0 (build 28)`，应用约 5.7 MB。
- 公开下载尚未开放，获取入口以[产品主页](https://zebrafish.stanleylog.com)为准。
- 本仓库只放产品主页与静态资源，不包含 macOS 应用源码，也不提供安装包。

## 配置与隐私

配置和状态都在本机：

```text
~/.config/zebrafish/config.dsl   键位、主题、配色
~/.config/zebrafish/state.json   收藏夹、页签、窗口位置、当前主题
```

删除 `config.dsl` 会回到默认键位；旧版 `favorites.json`、`doc-tabs.json`、`window.json` 会在首次启动时自动合并进 `state.json`，原文件移到 `legacy/` 备份。

Zebrafish 不联网、不上传文件，也不包含统计或广告 SDK。文件名、目录名、路径和配置只留在你的 Mac 上。

## 常见问题

**支持 Intel Mac 吗？**
当前开发版只提供 Apple Silicon 构建，要求 macOS 13 及以上。

**会上传我的文件吗？**
不会。Zebrafish 不联网、不上传文件，也不包含统计或广告 SDK。

**为什么公开下载还没开放？**
当前仍在开发版阶段，下载入口会在[产品主页](https://zebrafish.stanleylog.com)开放。

**配置改坏了怎么恢复？**
删除 `~/.config/zebrafish/config.dsl`，下次启动会回到默认键位与配色；收藏夹和页签在 `state.json`，不会被一起清掉。

## 这个仓库是什么

这是 Zebrafish 的**产品主页仓库**，对应 <https://github.com/stanleylog/zebrafish>：

| 路径 | 内容 |
| --- | --- |
| `index.html` | 产品主页，单文件 HTML / CSS / JS |
| `assets/` | 产品截图与图标 |
| `README.md` | 你正在读的用户说明 |
| `CNAME` | GitHub Pages 自定义域名 `zebrafish.stanleylog.com` |
| `.nojekyll` | 跳过 Jekyll，直接发布静态文件 |

macOS 应用源码在独立的开发仓库，不在本仓库内。

## 本地预览

仓库根目录就是站点根目录，无需构建：

```bash
python3 -m http.server 8000
```

打开 <http://localhost:8000>。

## 反馈

- 产品与页面问题：[GitHub Issues](https://github.com/stanleylog/zebrafish/issues)
- 其他联系：[stanleylog.com](https://stanleylog.com)

## 维护者：发布

本目录与公开仓库 `stanleylog/zebrafish` 的 `main` 分支一一对应。在开发仓库根目录执行：

```bash
bash scripts/publish-site.sh          # 预演，只显示差异
bash scripts/publish-site.sh --push   # 提交并推送
```

脚本会克隆公开仓库、用 `site/` 覆盖站点文件，并在确认没有应用源码混入后推送。`CNAME` 指向 `zebrafish.stanleylog.com`，GitHub Pages 会自动发布，无需额外构建。

---

© 2026 StanleyLog
