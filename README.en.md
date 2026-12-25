# LinuxShun plugin library

[中文](README.md)

LinuxShun is an unofficial Linux port of [WinShun](https://github.com/LingCore/WinShun). It is forked from WinShun
by LingCore (MIT License). Thanks to the original author. This repository is not affiliated with them, so please report
problems here. The package ships 6 plugins, the others are downloaded from here when wanted.

## Install

In LinuxShun open Settings, Plugins, Library and press Install. The list is signed (`index.json.sig`) and nothing is
installed when the signature does not check. Offline, put the `.wsplugin` next to `index.json` and `index.json.sig`
and run `ws plugin install <file>`.

## Plugins

| Name | ID | Version | Description |
|---|---|---|---|
| Archive search | `linuxshun.archive` | 1.0.5 | Finds files by name inside archives: zip, 7z, rar, tar.gz and more. Type the name in the search box, or zip and a space for archives only. Only the lists of files are read, in the background; nothing is unpacked |
| Browser bookmarks | `linuxshun.bookmarks` | 2.3.0 | bm words: searches Chrome, Chromium, Brave, Edge and Firefox bookmarks, account ones too, by pinyin as well; Enter opens. Once turned on in the settings, bh words searches the browsing history |
| Break reminder | `linuxshun.break` | 1.1.7 | Reminds you to take breaks: look away for a short one, get up for a long one; can be made strict |
| Cloud Backup | `linuxshun.cloudbackup` | 1.3.2 | Keeps LinuxShun's settings backup on a WebDAV server or in a private GitHub repository, and carries settings sync between your computers; type cloud to see the backups there, restore what you choose of one, save one to this PC or remove it |
| Developer tools | `linuxshun.devtools` | 1.0.31 | Small tools for development, starting with JSON: format, minify, escape, a tree to browse and search names and values. Finds JSON inside log lines, escaped JSON and one-per-line JSON. Type json and a space for the JSON on the clipboard, or paste JSON straight into the search box; right-click a .json file for View in JSON tool. |
| Text expander | `linuxshun.expander` | 1.1.1 | Wayland does not monitor global typing. Search for expander, select a phrase and press Enter to paste or copy. Ctrl+C copies |
| Dolphin tabs | `linuxshun.explorer-tabs` | 1.3.2 | Open external folders in existing Dolphin windows. Restore managed settings on shutdown |
| Local models | `linuxshun.localmodel` | 1.2.7 | An AI model that works offline, nothing leaving this PC. Once a model is downloaded: Translate, screenshot translation and the AI dictionary use it as their Local model service (Translate does on its own until it has a key); Search by meaning can too; choose Qwen to chat in your browser; other programs can use its OpenAI-compatible API. A .gguf model of your own works too; the GPU when there is one, the memory freed when idle |
| LAN transfer | `linuxshun.localsend` | 1.0.15 | Works with LocalSend: send files between phones and computers |
| Microphone feedback | `linuxshun.mic-feedback` | 1.0.0 | Shows a compact live waveform at the bottom of the screen when local microphone input is detected, with the active app icon when identifiable. Local input only; never records or uploads audio, and does not prove any app received or understood speech |
| Model preview | `linuxshun.models` | 1.1.5 | Look at an FBX or OBJ model: drag to turn it, right-drag to move it, the wheel to zoom; each model in its own tab. Right-click a model file for Preview model, or turn on the switch in the window to have a double-click open it. |
| Image text search | `linuxshun.ocr-search` | 1.0.56 | Offline search in images, scanned and mixed PDFs, and images embedded in Word, PowerPoint and Excel. Incremental indexing with highlighted previews. Once indexed, type the picture's words straight into the search box. |
| Search by meaning | `linuxshun.semantic` | 1.3.7 | ? a sentence: finds documents by what they are about, not by their words. Uses the model you pick (the Local models plugin or Ollama, on this PC with nothing uploaded; or a cloud service's key) |
| System switches | `linuxshun.switches` | 1.4.0 | Change theme, volume, Bluetooth/WLAN, hidden files in Dolphin and keep-awake from search results, or shut down, restart and sleep |
| Clipboard sync | `linuxshun.sync` | 1.0.6 | Share the clipboard between your Linux and the system PCs and Macs (Mac顺): text, pictures, files; end to end encrypted, no account |
| Always on top | `linuxshun.topmost` | 1.2.2 | One shortcut keeps the window in front above the others, and takes it off again; or type “top” in the search box and pick a window. Requires KDE Plasma on Wayland |
| Web search | `linuxshun.web` | 2.0.2 | Open or search sites by keyword, with custom sites, icons and suggestions; no extra process |
| Find in window | `linuxshun.window-find` | 1.0.0 | Press Meta+Alt+F or type wf to find accessible controls by name or pinyin |

Packages are attached to their own releases, the list to the release named `index`. For LinuxShun on
Ubuntu / Kubuntu 26.04 amd64 only.

## License

MIT, see [LICENSE](LICENSE). Third-party components are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
