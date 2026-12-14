# RSM Metrics AI

AI-powered Resource Standard Metrics (RSM) style static code analysis for C, C++, Java, Python, Rust, Go and Scala, in a Mac app that runs entirely on your own machine.

**[⬇ Download for Mac (Apple Silicon)](https://github.com/shomec/rsm-metrics-ai/releases/latest/download/RSM-Metrics-AI-1.0.0-arm64.dmg)** · version 1.0.0 · 1.2 GB · macOS 13 or later

[![Demo: RSM Metrics AI analyzing C, Java, Python and Rust code](RSM-Metrics-AI-Demo.webp)](RSM-Metrics-AI-Demo.mp4)

*The demo plays by itself and has no sound. Waits while the AI is writing are trimmed. For full quality, open [RSM-Metrics-AI-Demo.mp4](RSM-Metrics-AI-Demo.mp4).*

## What it does

Open a folder of source code and the app measures it, flags likely problems, and can explain them with a built-in AI model.

- **Size:** physical lines, lines of code (LOC), effective lines (eLOC), logical statements (lLOC), comments and blank lines.
- **Functions:** cyclomatic complexity, interface complexity, parameters, return points and nesting depth.
- **Classes:** methods, attributes, visibility, depth of inheritance and number of children.
- **Quality notices:** 40 numbered checks, such as overly complex functions, unsafe C calls, empty `catch` blocks, bare `except:` and `unwrap()`. You can set the thresholds and turn each check on or off.
- **Comparison:** what changed between two versions of a project, by file and by function.
- **Reports:** text, HTML, CSV, XML and JSON.

### AI assistant

The AI is off until you turn it on with the switch in the toolbar. It can:

- explain and assess a function, or suggest a refactoring
- explain a quality notice and propose a fix
- review a file
- summarize a whole project, or the changes between two versions
- answer questions about your code in a chat

The model ships inside the app and runs on your Mac, so your code is never uploaded.

> [!NOTE]
> This is a small model (1.5 billion parameters). It responds quickly, but it can be wrong: for example, it may say it simplified code that it left unchanged. Review its suggestions before using them. The metrics and quality notices don't use AI.

## Install

You need a Mac with Apple Silicon (M1 or later), macOS 13 Ventura or later, and about 3 GB of free space while installing. Intel Macs aren't supported by this download.

1. [Download the installer](https://github.com/shomec/rsm-metrics-ai/releases/latest/download/RSM-Metrics-AI-1.0.0-arm64.dmg).
2. Open the downloaded `.dmg` file and drag **RSM Metrics AI** onto the **Applications** folder.
3. Eject the disk image, then open **RSM Metrics AI** from Applications.

### Allow the app the first time

The app isn't notarized by Apple, so macOS blocks it the first time you open it. Only continue if you downloaded it from this page.

- **macOS 15 Sequoia or later:** try to open the app and close the warning. Go to **System Settings → Privacy & Security**, scroll down to the message about RSM Metrics AI, and click **Open Anyway**.
- **macOS 13 or 14:** Control-click the app in Applications, choose **Open**, then click **Open** again.

If neither works, run this command in Terminal. It removes the download flag from this app only:

```bash
xattr -dr com.apple.quarantine "/Applications/RSM Metrics AI.app"
```

### Check the download (optional)

```bash
shasum -a 256 ~/Downloads/RSM-Metrics-AI-1.0.0-arm64.dmg
```

The result should be:

```
33f237bc31adc0d2a63d4a33ddb659029bfad1aab966909730b84232e081e22b
```

## Get started

1. Click **Open Folder** and choose a project. The analysis starts right away.
2. Look through the **Summary**, **Files**, **Functions**, **Classes** and **Quality Notices** tabs. Click any row to see its source code.
3. Turn on **AI** in the toolbar, select a function, and click **Explain & assess**.
4. Use the **Report** tab to export the results.

## Uninstall

Drag **RSM Metrics AI** from Applications to the Trash. To remove your settings as well, delete `~/Library/Application Support/RSM Metrics AI`.

## License

See [LICENSE](LICENSE). The bundled AI model, [Qwen2.5-Coder-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct-GGUF), is licensed under Apache 2.0.

RSM Metrics AI is an independent project and isn't affiliated with the makers of Resource Standard Metrics.
