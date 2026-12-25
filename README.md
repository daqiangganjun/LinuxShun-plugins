# LinuxShun 插件库

[English](README.en.md)

LinuxShun 是 [WinShun](https://github.com/LingCore/WinShun) 的非官方 Linux 移植，fork 自 WinShun（作者 LingCore，MIT 许可证），感谢原作者。
本仓库与原作者无关，问题请提到这里。安装包只内置 6 个插件，其余的在这里按需下载。

## 安装

在 LinuxShun 的“设置 → 插件 → 插件库”里点“安装”。列表带签名（`index.json.sig`），签名不对时不安装。
离线时把需要的 `.wsplugin` 和 `index.json`、`index.json.sig` 放在同一文件夹，运行 `ws plugin install <文件>`。

## 插件

| 名称 | 编号 | 版本 | 说明 |
|---|---|---|---|
| 压缩包搜索 | `linuxshun.archive` | 1.0.5 | 按文件名找压缩包里的文件：zip、7z、rar、tar.gz 等。直接在搜索框里输入名字就能搜到，或输入 zip 加空格只看压缩包里的。后台只读文件列表，不解压 |
| 浏览器书签 | `linuxshun.bookmarks` | 2.3.0 | bm 词：搜 Chrome、Chromium、Brave、Edge、Firefox 的书签（含账户书签），支持拼音，Enter 打开；在设置里打开后，bh 词 搜浏览历史 |
| 休息提醒 | `linuxshun.break` | 1.1.7 | 定时提醒休息：小休看看远处，大休起来走走，可以设成必须休完 |
| 云备份 | `linuxshun.cloudbackup` | 1.3.2 | 把 LinuxShun 的设置备份自动传到 WebDAV（坚果云、NAS 等）或 GitHub 私有仓库，几台电脑的收藏和设置也能通过它保持同步；输入 cloud 查看云端的备份，选内容恢复、存到本机或删除 |
| 开发工具 | `linuxshun.devtools` | 1.0.31 | 给开发的小工具，先有 JSON：格式化、压缩、转义，树形查看，搜索键名和值。日志里夹着的、转义过的、一行一段的 JSON 都能认出来。搜索框输入 json 加空格看剪贴板里的 JSON，也可以直接把 JSON 粘贴进搜索框；.json 文件右键「用 JSON 工具查看」。 |
| 缩写展开 | `linuxshun.expander` | 1.1.1 | Wayland 下不监听全局输入。输入“缩写”选择短语，按 Enter 粘贴或复制，按 Ctrl+C 复制 |
| Dolphin 标签页 | `linuxshun.explorer-tabs` | 1.3.2 | 让外部打开的文件夹进入现有 Dolphin 窗口，停用时还原接管的选项 |
| 本地模型 | `linuxshun.localmodel` | 1.2.7 | 离线的 AI 模型，内容不出本机。下好模型后：翻译、截图翻译、AI 词典选“本地模型”就离线用（翻译没填密钥时自动用它）；按意思找也能用；选 Qwen 就能在浏览器里聊天；别的软件可以连它的接口（OpenAI 兼容）。也能用自己的 .gguf 模型；有显卡就用显卡，不用时自动释放内存 |
| 局域网传输 | `linuxshun.localsend` | 1.0.15 | 兼容 LocalSend，手机电脑互传文件 |
| 麦克风反馈 | `linuxshun.mic-feedback` | 1.0.0 | 说话时在屏幕底部实时显示紧凑的本机麦克风波形条，并在左侧显示当前使用该麦克风的程序图标。仅反映本机麦克风信号，不录制、不上传，不代表任何应用已收到或理解语音 |
| 模型预览 | `linuxshun.models` | 1.1.5 | 打开 FBX、OBJ 模型看看：左键旋转、右键平移、滚轮缩放，多个模型各开一个标签页。右键模型文件选「预览模型」；想双击直接打开，在窗口右上角打开开关就行。 |
| 图片文字搜索 | `linuxshun.ocr-search` | 1.0.56 | 离线搜索图片、扫描与混排 PDF、Word / PPT / Excel 内嵌图片中的文字。选择目录，后台增量识别，预览高亮命中位置。建好索引后直接在搜索框输入图片里的文字即可搜到。 |
| 按意思找 | `linuxshun.semantic` | 1.3.7 | ? 一句话：按文档讲的是什么来找，不用记得原词。用你选的模型（“本地模型”插件或 Ollama，都在本机、不上传；或云服务的密钥） |
| 系统开关 | `linuxshun.switches` | 1.4.0 | 在搜索结果里调整主题、音量、蓝牙和 WLAN、Dolphin 隐藏文件显示，保持电脑唤醒，或关机、重启、睡眠 |
| 剪贴板同步 | `linuxshun.sync` | 1.0.6 | 在自己的几台 Linux、系统电脑和 Mac（Mac顺）之间同步剪贴板：文字、图片、文件，端到端加密，不用账号 |
| 窗口置顶 | `linuxshun.topmost` | 1.2.2 | 按一下快捷键，当前窗口就一直显示在其他窗口上面，再按一下取消；也可以在搜索框里输入“置顶”挑一个窗口。需要 KDE Plasma Wayland 会话 |
| 网页搜索 | `linuxshun.web` | 2.0.2 | 用关键词打开网站或搜索网页，可自定义网站、图标和搜索建议；不运行额外进程 |
| 窗内定位 | `linuxshun.window-find` | 1.0.0 | 按 Meta+Alt+F 或输入“窗内”，用拼音或名称定位当前窗口向 AT-SPI 提供的控件 |

程序包在各自的 Release，列表在名为 `index` 的 Release。仅适用于 Ubuntu / Kubuntu 26.04 amd64 的 LinuxShun。

## 许可证

MIT，见 [LICENSE](LICENSE)。第三方组件见 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)。
