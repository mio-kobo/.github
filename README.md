<div align="center">
  <img src="./profile/icon.png" alt="Mio Logo" width="88" height="88" />
  <h1>Mio Kōbō · 澪工房</h1>
  <p>
    <a href="https://github.com/mio-kobo/mio">Mio 编程语言</a>官方组织 · Native AOT · Mochi VM · Bunko 标准库
  </p>
  <p>
    <a href="https://mio.kaelexvp.cc">官方文档</a> ·
    <a href="https://mio.kaelexvp.cc/docs/v2.1/learn">交互式教程</a> ·
    <a href="https://mio.kaelexvp.cc/download">发行版下载</a> ·
    <a href="https://github.com/mio-kobo/mio/releases">GitHub Releases</a>
  </p>
</div>

Mio 是一门采用日语罗马音关键字的静态强类型编程语言，围绕 Native AOT 原生编译、Mochi 字节码虚拟机与按需导入的 Bunko（`kiso/*`）标准库构建。

## 公开仓库

| 仓库 | 说明 |
| :--- | :--- |
| [mio](https://github.com/mio-kobo/mio) | 编译器、CLI、MioCore LSP、Mochi VM、Native AOT 后端、Bunko 标准库与自举 |
| [mio-docs](https://github.com/mio-kobo/mio-docs) | Mio Hikari / 澪光官方文档站源码（含浏览器 WASM Playground） |
| [mio-vscode](https://github.com/mio-kobo/mio-vscode) | VS Code 扩展（`exmikupro.mio-language-support`） |
| [mio-jetbrains](https://github.com/mio-kobo/mio-jetbrains) | IntelliJ IDEA / GoLand 插件（`com.exmikupro.mio`） |
| [homebrew-mio](https://github.com/mio-kobo/homebrew-mio) | 官方 Homebrew Tap（macOS / Linux） |
| [mio-apt](https://github.com/mio-kobo/mio-apt) | 官方 APT 软件源（Debian / Ubuntu） |
| [bunko-index](https://github.com/mio-kobo/bunko-index) | Bunko 包索引 |

## 状态与版本

- **当前稳定版（`v2.1.2`）**：支持 macOS ARM64、Linux AMD64 与 Windows AMD64 的 Native AOT 编译、单文件内嵌 Bunko 标准库、Mochi 字节码执行及本地化 CLI。
- **开发预览版（`v2.2.0` / `Mio-2.2.0`）**：扩展六平台 Native AOT 支持、`yuzuru` 并发与异步网络、动态库输出，以及文档站内的 WASI 预编译示例。

## 参与贡献

欢迎在对应仓库提交 Issue 或 Pull Request：

- 语言特性、编译器、运行时、LSP 与标准库相关问题请提交至 [mio-kobo/mio](https://github.com/mio-kobo/mio)。
- 文档内容、示例或站点问题请提交至 [mio-kobo/mio-docs](https://github.com/mio-kobo/mio-docs)（PR 目标分支为 `dev`）。

语言规范、安装方式与版本进度以核心仓库和文档站中的实际内容为准。
