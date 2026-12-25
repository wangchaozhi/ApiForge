<div align="center">

<img src="src-tauri/icons/icon.svg" width="96" height="96" alt="ApiForge Logo" />

# ApiForge

**基于 Tauri 2、React 与 Rust 构建的本地优先桌面及网页端 API 调试工具。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/ApiForge?color=007aff&label=Release)](https://github.com/wangchaozhi/ApiForge/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/ApiForge?style=flat&color=f59e0b)](https://github.com/wangchaozhi/ApiForge/stargazers)

**简体中文** | [English](README.en.md) | [日本語](README.ja.md)

[下载最新版](https://github.com/wangchaozhi/ApiForge/releases/latest)

</div>

---

ApiForge 是一款受 Postman 和 Insomnia 启发的本地优先桌面 API 调试客户端。项目使用 Tauri 2 作为桌面端壳层，React + TypeScript 构建界面，Rust + reqwest 提供原生 HTTP 引擎，并通过 SQLite 持久化请求历史记录。

同一套界面也可以作为 **Web 应用** 运行。来自浏览器的请求会通过 `apiforge-agent`（复用桌面端的 Rust 引擎）发出，因此网页版不受浏览器 CORS 或受限请求头的约束。你可以在本机运行它来访问 `localhost` 和内网接口，或以中继（relay）模式部署在托管前端旁。详情请参阅 [ApiForge 网页版指南](docs/WEB.md)。

## 界面截图

截图来自[知乎项目介绍](https://zhuanlan.zhihu.com/p/2095584895900856782)。

**HTTP 请求工作区**

![HTTP 请求工作区](docs/images/zhihu/2095584895900856782-01.jpg)

**多协议工作区**

![多协议工作区](docs/images/zhihu/2095584895900856782-02.jpg)

**集合批量运行器（Collection Runner）**

![集合批量运行器](docs/images/zhihu/2095584895900856782-03.jpg)

## 当前主干（1.0.0）

所有开发工作均直接在 `main` 分支推进。v0.7/v0.8 的多协议、运行器、鉴权与环境管理、v1.0 的更新与持久化机制以及模块化架构重构均已集成于此。详见[模块架构说明](docs/ARCHITECTURE.md)与[发布签名要求](RELEASE_SECURITY.md)。

## v0.5.0 基础能力

该版本重点扩展了工作区管理、文档导入、响应检视与桌面端持久化能力。

### 工作区

- 集合树管理：支持新建、重命名、删除与拖拽排序
- 集合内支持多级文件夹
- 可在集合根目录或文件夹内直接新建请求
- 支持在集合/文件夹（或未归类 Unfiled）间复制和移动请求
- 删除文件夹时，其下的请求会自动移至集合根目录
- 删除集合时，其下的请求会保留在 **Unfiled（未归类）** 中
- 多标签页请求工作区，每个标签页独立维护响应、错误、加载与取消状态
- 兼容 v0.3/v0.4 本地工作区数据，继续沿用 `apiforge-workspace-v2` 存储键

### OpenAPI / Swagger 导入

- 支持从 JSON 或 YAML 导入 OpenAPI / Swagger 文档
- 自动将 OpenAPI 3 的 `servers` 与 Swagger 2 的 `host`/`basePath` 映射为请求 URL
- 将 OpenAPI 的 `tags` 转换为 ApiForge 文件夹
- 自动导入 Query、Path 与 Header 参数
- 支持导入 JSON、`application/x-www-form-urlencoded` 和 `multipart/form-data` 请求体
- 支持 Swagger 2 的 `body`/`formData` 请求
- 将 Bearer、Basic 与 API Key 安全方案映射为 ApiForge 鉴权配置

### 请求与响应

- 支持 HTTP 方法：GET、POST、PUT、PATCH、DELETE、HEAD、OPTIONS
- 支持查询参数（Query Params）与请求头（Headers）
- 鉴权方式：Bearer、Basic、API Key（Header / Query）
- 请求体模式：JSON、Raw、`application/x-www-form-urlencoded`、`multipart/form-data`
- 桌面端支持原生文件选择器上传 multipart 文件
- 请求体与响应体均使用 Monaco Editor
- 支持格式化 JSON、Raw、Headers 及沙箱隔离的 HTML 响应预览
- 二进制响应支持图片与 PDF 预览
- 文本响应搜索，支持匹配计数与 Monaco 高亮选中
- 二进制响应通过 Base64 传输，避免有损 UTF-8 解码
- Rust 引擎与浏览器回退模式均支持真实的请求取消
- 支持 `{{variable}}` 环境变量语法
- 支持 cURL 导入与导出（含 urlencoded 与 multipart 字段）

### 桌面端引擎

- 基于 SQLite 的请求/响应历史记录，支持一键恢复
- 遵循 RFC6265 的 Cookie Store，在桌面端请求间共享
- 启动时从应用数据目录恢复 Cookie Store，并在每次请求及 Cookie 变更后自动保存
- Cookie 管理器：支持查看、删除单条 Cookie、刷新或清空 Cookie Jar
- 网络设置：超时时间、重定向控制、TLS 证书校验开关、系统/自定义代理
- 浏览器纯前端预览回退模式，便于快速开发 UI

## 稳定依赖策略

本项目仅锁定正式稳定版依赖——不引入 alpha、beta、RC、canary 或 nightly 版本的应用依赖。

v0.5.0 核心前端依赖版本：

- React / React DOM 19.3.0
- TypeScript 7.0.2
- Vite 8.3.0
- Tauri JS API 2.11.1 / CLI 2.11.5
- Tauri Dialog plugin 2.7.3
- Monaco Editor 0.56.0
- Zustand 5.0.15
- Lucide React 1.47.0
- YAML 2.9.1

核心 Rust 依赖版本：

- Tauri 2.11.6
- base64 0.23.1
- reqwest 0.13.5
- reqwest_cookie_store 0.10.0
- cookie_store 0.22.1
- rusqlite 0.40.2（`bundled` 内置 SQLite）
- Tokio 1.53.1
- tokio-util 0.7.19
- serde 1.0.229
- thiserror 2.0.20
- tauri-plugin-dialog 2.7.3

`reqwest_cookie_store 0.10.0` 依赖 `cookie_store 0.22.x`，最低要求 Rust 1.88。仓库通过 `rust-toolchain.toml` 锁定使用 Rust 1.98.1。

## 运行与开发

前置条件：

- Node.js 22+
- Rust 1.98.1（由 rustup 自动安装）
- 对应操作系统的 Tauri 平台构建依赖

安装依赖并启动桌面端应用：

```bash
npm install
npm run tauri dev
```

以网页版配合本地请求代理运行（详见 [docs/WEB.md](docs/WEB.md)）：

```bash
npm install
npm run agent   # 启动后输出代理地址与 Token
npm run dev     # 打开 Settings → Request agent 进行连接
```

`npm run agent:web` 会构建前端并由 agent 在单进程内直接托管 UI。

校验前端与 Rust 代码：

```bash
npm run check
npm run build

cd src-tauri
cargo check
cd ..

cargo test --manifest-path crates/apiforge-engine/Cargo.toml
cargo test --manifest-path agent/Cargo.toml --locked
```

## 系统架构

模块归属、依赖边界、持久化兼容性及校验命令请参见[模块架构说明](docs/ARCHITECTURE.md)。

```text
React + TypeScript
  ├─ 集合 / 文件夹树
  ├─ OpenAPI / Swagger 导入器
  ├─ 请求标签页 + 独立运行时状态
  ├─ Monaco 请求 / 响应编辑器
  ├─ HTML / 图片 / PDF 响应预览
  ├─ 环境变量 / 历史记录 / Cookie 管理器
  └─ 网络设置
                 │
                 │ Tauri IPC
                 ▼
Rust
  ├─ reqwest HTTP 引擎
  ├─ 可取消请求任务
  ├─ 持久化 RFC6265 Cookie Store
  ├─ 代理 / TLS / 重定向 / 超时控制
  ├─ multipart 文件流式上传
  └─ SQLite 历史记录
```

请求数据模型独立于 UI 层，便于后续 CLI、集合运行器、自动化测试或插件系统复用同一套请求引擎契约。

## 安全与运行时说明

- HTML 响应预览运行在沙箱 iframe 中，不具备 ApiForge 自身的脚本权限。
- Multipart 文件字段会在请求定义中记录本地文件路径，分享工作区数据前请先检查。
- 关闭 TLS 证书校验仅适用于受信任的开发或测试接口。
- Cookie 值可能包含凭据或会话令牌。桌面端 Cookie Store 持久化保存在应用数据目录中，请妥善保护该配置数据。
- 纯浏览器模式（未连接 agent）受限于浏览器 CORS 与安全策略。连接本地 `apiforge-agent` 后，HTTP 请求可获得桌面端引擎的代理、TLS、Digest 鉴权与请求头处理能力；SSE/WebSocket/gRPC、脚本、Cookie 管理器、SQLite 历史记录与本地文件选择仍需 Tauri 桌面运行时。
- `apiforge-agent` 要求每个请求都携带 Bearer Token。中继（Relay）模式会拒绝访问私网/回环地址、本地文件和代理；对外暴露前请先阅读 [docs/WEB.md](docs/WEB.md)。

## 多语言支持

ApiForge 在工作区、设置、弹窗、请求编辑器与响应视图中均支持 **English** 与 **简体中文**。打开 **Settings → Language** 可手动切换语言或跟随系统语言（默认）。中文系统区域自动使用简体中文，其他区域回退至英文。语言选择会在重启后保留，且切换语言不会重命名已保存的集合/请求或修改请求数据。

翻译文本位于 `src/i18n/messages.ts`。英文源消息为强类型键；`{name}` 占位符用于插值显示值，而 `{{variable}}` API 变量保持原样。`npm test` 会校验语言解析与占位符一致性。

## CI 与发版

工具链在 `rust-toolchain.toml` 中锁定为 Rust **1.98.1**。请提交 `package-lock.json`、`src-tauri/Cargo.lock` 与 `agent/Cargo.lock`；CI 使用 `npm ci` 和锁定模式的 Cargo 构建。推送到 `main` 以及 Pull Request 均会运行前端校验及与正式发版一致的安装包构建矩阵：

| 平台 | 架构 | 安装包格式 |
| --- | --- | --- |
| Windows | x86_64 | NSIS `.exe`、MSI `.msi` |
| macOS | Apple Silicon (arm64) | `.dmg` |
| macOS | Intel (x86_64) | `.dmg` |
| Linux | x86_64 | `.AppImage`、`.deb`、`.rpm` |

**AppImage** 为 Linux 便携版下载包，基于 Ubuntu 22.04（glibc 2.35 基线）构建，并非适用于所有 Linux 发行版的静态二进制（例如不支持 Alpine/musl）。请在兼容的桌面发行版与架构下运行：

```bash
chmod +x ApiForge_*.AppImage
./ApiForge_*.AppImage
# 若系统未安装 FUSE：
./ApiForge_*.AppImage --appimage-extract-and-run
```

发布新版本时，请同步更新 `package.json`、`package-lock.json`、`src-tauri/Cargo.toml`、`src-tauri/Cargo.lock` 和 `src-tauri/tauri.conf.json` 中的版本号，运行 `node scripts/check-release-version.mjs` 校验，提交并推送后再打标签：

```bash
# 以 0.5.0 为例，请替换为实际发布的版本号
git tag -a v0.5.0 -m "ApiForge v0.5.0"
git push origin v0.5.0
```

`Release` 工作流会拒绝与清单版本号不一致的标签。只有在所有平台安装包构建成功后，才会上传平台产物并发布 GitHub Release。带有后缀的标签（如 `v0.6.0-beta.1`）会生成预发布版本（prerelease）。每个平台均附带 `SHA256SUMS-<platform>.txt` 校验文件。失败的工作流可直接重跑，上传会自动替换同名资产。在分支上手动触发只会构建可下载的 Artifact，不会发布 Release 或创建标签。

默认流水线生成未签名安装包，不依赖签名密钥。如需分发已签名版本，需另行配置 macOS 公证（Notarization）与 Windows 代码签名证书。
