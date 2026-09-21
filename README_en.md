# AutoLua

[English](#autolua) | [中文](README.md)

A lightweight Android development tool based on LuaJava. Call Java and Android APIs directly from Lua — no Java code, no APK compilation required.

## Related Pages

| Page | Description |
| ---- | ----------- |
| [Homepage][homepage] | Product intro, feature demo, APK download |
| [Documentation][docs] | User manual, feature guide, FAQ |
| [Editor][editor] | Online Lua editor with syntax highlighting, code completion, and live preview |
| [Demo][demo] | Live online demo of the interface and runtime |

## Features

- **Root Automation** — Automation runs via Root mode with higher privileges and lower latency
- **Project Management** — Create, import, export, and package projects locally in `.alp` compressed format
- **Direct API Access** — Call Java and Android native APIs directly, no wrapper layer needed
- **Multi-Mode Runtime** — Supports multiple runtime modes for different usage scenarios
- **Built-in Editor** — Lua editor with syntax highlighting, code completion, one-tap run

## Key Advantages

- **🔓 Direct Java API Access** — `import "android.graphics.Bitmap"` to call system APIs directly. No waiting for wrappers or updates
- **🎨 Code or HTML UI** — No drag-and-drop, no templates. Draw UI with code, or write it directly in HTML/CSS. Native-level freedom
- **📜 Full Lua** — Not a sandboxed subset. Not a toy language. Transferable skills beyond Android development
- **📂 Your Code, Always Yours** — Transparent .alp format, no encryption, no device lock-in. Export and share anytime
- **📖 Comprehensive Documentation** — [User manual][docs] covering feature guides and FAQ for a smooth start
- **⚡ Rapid Development** — No compilation, no deployment. Edit Lua and run instantly with real-time feedback
- **🌐 Cross-Platform Web Editor** — [Online editor][editor] works on PC, mobile, and tablet. Code right in the browser, no installation needed

## Demo

<img src="assets/demo.gif" width="366" alt="Demo">

## Plugin Extensions

![Plugin Extensions](assets/plugin.png)

## Supported Environments

- **Android 7.0 – 16**
- **Android emulators** (LDPlayer, Xiaoyao, MuMu, etc.)
- **Cloud phones** (Redfinger, etc.)

## FAQ

**Is root required?**
Yes. Automation runs via Root mode.

**Is it safe?**
No personally identifiable information is collected. Your code and project files are stored locally on your device.

**Which emulators are supported?**
LDPlayer, Xiaoyao, MuMu, and other mainstream emulators. Cloud phones are also compatible.

**How do I update?**
The app automatically checks for version updates on startup and prompts you to download.

[homepage]: https://www.autolua.top/?lang=en
[docs]: https://www.autolua.top/docs/autolua_help_en
[editor]: https://www.autolua.top/webeditor?lang=en
[demo]: https://www.autolua.top/en/demo?lang=en
