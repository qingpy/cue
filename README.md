# cue

Select text anywhere and press `Alt+Q`. A small flat window streams the answer.

![demo](demo.png)

One hotkey. Custom actions, each with its own prompt, model, and reasoning effort, on any OpenAI-compatible API. Tray icon with GUI settings. Config lives in `settings.toml`; keys stay in `%APPDATA%\cue\secrets.toml`. Follow-up chat, WebDAV config backup, start at login. A 2 MB exe with `WebView2Loader.dll` beside it, using the WebView2 runtime in Windows.

For an app that copies with another key, such as a terminal, add its exe name to `settings.toml`, e.g. `[copy_keys]` then `myterminal = "ctrl+shift+c"`. Use `""` to send nothing.

Use: download the zip from Releases, extract it, run `cue.exe`, set your API key in the tray settings.

Build: `./build.ps1`, with the Rust windows-gnu toolchain and [w64devkit](https://github.com/skeeto/w64devkit) on PATH.

## 中文

在任意位置选中文本，按 `Alt+Q`，极简小窗流式输出回答。

一个热键。自定义动作，每个动作有独立的提示词、模型和推理力度，兼容任意 OpenAI 格式的 API。托盘图标与图形设置。配置存于 `settings.toml`，密钥存于 `%APPDATA%\cue\secrets.toml`。支持追问、WebDAV 配置备份、开机自启。程序约 2 MB，附带 `WebView2Loader.dll`，使用 Windows 的 WebView2 运行时。

若某个应用（如终端）使用其他复制键，在 `settings.toml` 的 `[copy_keys]` 下按程序名添加，例如 `myterminal = "ctrl+shift+c"`；`""` 表示不发送按键。

使用：从 Releases 下载 zip 并解压，运行 `cue.exe` 后在托盘设置中填入 API 密钥。

构建：运行 `./build.ps1`，需要 Rust windows-gnu 工具链，并将 [w64devkit](https://github.com/skeeto/w64devkit) 加入 PATH。
