# AutoLua

[中文](#autolua) | [English](README_en.md)

基于 LuaJava 的安卓轻量级开发工具，在 Lua 中直接调用 Java 和 Android API，无需编写 Java 代码、无需编译 APK，即可快速开发安卓应用。

## 相关页面

| 页面 | 说明 |
| ---- | ---- |
| [官网][homepage] | 产品介绍、功能演示、下载安装 |
| [文档][docs] | 应用使用手册，功能说明、常见问题 |
| [编辑器][editor] | 在线 Lua 编辑器，语法高亮、代码补全、实时预览 |
| [快速入门][quick] | 精简版技术分享，自动化 + Android 应用开发，5 分钟上手 |
| [演示界面][demo] | 在线演示，实时查看界面与实际运行效果 |

## 功能特性

- **Root 自动化** — 自动化操作基于 Root 模式执行，权限更高、延迟更低
- **工程管理** — 创建、导入、导出工程，本地打包，支持 `.alp` 压缩格式
- **API 直调** — 直接调用 Java 和 Android 原生 API，无需封装层
- **多模式运行** — 支持多种运行模式，灵活适配不同使用场景
- **内置编辑器** — Lua 编辑器，语法高亮、代码补全、一键运行

## 核心优势

- **🔓 Java API 直接调** — `import "android.graphics.Bitmap"` 直接用系统能力，不等封装、不等更新
- **🎨 UI 自由画** — 不是拖控件、不是选模板，代码画 UI 或直接 HTML/CSS 写界面，自由度等同原生开发
- **📜 完整 Lua** — 不是阉割版、不是类Basic语法。学的技能通用，离开 AutoLua 还能写游戏、写后端
- **📂 脚本永远是你的** — .alp 透明压缩格式，不加密、不锁设备，随时导出分享
- **📖 完善的帮助文档** — [应用手册][docs] 涵盖功能说明、常见问题，上手无忧
- **⚡ 快捷开发** — 无需编译、无需部署，写完 Lua 即运行，秒级验证效果
- **🌐 多端 Web 编辑器** — [在线编辑器][editor] 支持 PC、手机、平板，浏览器打开就能写，无需安装

## 功能演示

<img src="assets/demo.gif" width="366" alt="功能演示">

## 插件扩展

![插件扩展](assets/plugin.png)

## 支持环境

- **Android 7.0 – 16**
- **Android 模拟器**（如雷电、逍遥、MuMu 等）
- **云手机**（如红手指等）

## 常见问题

**需要 Root 吗？**
需要。自动化操作基于 Root 模式执行。

**安全吗？**
不收集账号、密码等个人身份信息，代码与工程文件仅存储在设备本地。

**支持哪些模拟器？**
雷电、逍遥、MuMu 等主流模拟器均支持，云手机也兼容。

**如何更新？**
应用内自动检测版本更新，提示下载安装。

[homepage]: https://www.autolua.top/
[docs]: https://www.autolua.top/docs/autolua_help
[editor]: https://www.autolua.top/webeditor
[quick]: quickstart.md
[demo]: https://www.autolua.top/demo
