<div align="center">

<img src="src-tauri/icons/icon.svg" width="96" height="96" alt="ApiForge Logo" />

# ApiForge

**Tauri 2・React・Rust で構築されたローカルファーストのデスクトップ＆Web API クライアント。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/ApiForge?color=007aff&label=Release)](https://github.com/wangchaozhi/ApiForge/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/ApiForge?style=flat&color=f59e0b)](https://github.com/wangchaozhi/ApiForge/stargazers)

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/ApiForge/releases/latest)

</div>

---

ApiForge は Postman や Insomnia に着想を得た、ローカルファーストのデスクトップ API クライアントです。デスクトップシェルに Tauri 2、UI に React + TypeScript、ネイティブ HTTP エンジンに Rust + reqwest、リクエスト履歴の保存に SQLite を採用しています。

同じ UI は **Web アプリ** としても動作します。ブラウザからのリクエストはデスクトップ版と同じ Rust エンジンを使う `apiforge-agent` を経由するため、CORS や禁止ヘッダーの制限を受けません。ローカルマシンで起動して localhost や社内 API にアクセスしたり、ホストされた UI の隣にリレーモードでデプロイしたりできます。詳細は [ApiForge on the web](docs/WEB.md) を参照してください。

## スクリーンショット

[Zhihu のプロジェクト紹介記事](https://zhuanlan.zhihu.com/p/2095584895900856782)より引用。

**HTTP リクエストワークスペース**

![HTTP リクエストワークスペース](docs/images/zhihu/2095584895900856782-01.jpg)

**プロトコルワークスペース**

![プロトコルワークスペース](docs/images/zhihu/2095584895900856782-02.jpg)

**コレクションランナー**

![コレクションランナー](docs/images/zhihu/2095584895900856782-03.jpg)

## 現在の main（1.0.0）

すべての開発は `main` ブランチ上で直接進められています。v0.7/v0.8 のマルチプロトコル、ランナー、認証・環境機能、v1.0 のアップデート／永続化機能、およびモジュラーアーキテクチャのリファクタリングが統合されています。詳細は [モジュールアーキテクチャ](docs/ARCHITECTURE.md) と [リリース署名要件](RELEASE_SECURITY.md) を参照してください。

## v0.5.0 の基盤機能

このイテレーションでは、ワークスペース管理、インポート機能、レスポンス検査、デスクトップ永続化を拡張しています。

### ワークスペース

- 作成・名前変更・削除・ドラッグによる並び替えに対応したコレクションツリー
- コレクション内のフォルダ階層をサポート
- コレクション直下またはフォルダ内に直接リクエストを作成可能
- コレクション／フォルダ間（または Unfiled）でのリクエスト複製・移動
- フォルダ削除時、配下のリクエストをコレクション直下へ自動移動
- コレクション削除時、配下のリクエストを **Unfiled** に保持
- リクエストごとにレスポンス・エラー・ローディング・キャンセル状態を持つマルチタブワークスペース
- 既存の v0.3/v0.4 ローカルワークスペースデータも `apiforge-workspace-v2` ストレージキーで継続利用可能

### OpenAPI / Swagger インポート

- JSON または YAML 形式の OpenAPI / Swagger ドキュメントをインポート
- OpenAPI 3 の `servers` および Swagger 2 の `host`/`basePath` をリクエスト URL にマッピング
- OpenAPI タグを ApiForge フォルダとして展開
- Query・Path・Header パラメータをインポート
- JSON、`application/x-www-form-urlencoded`、`multipart/form-data` リクエストボディに対応
- Swagger 2 の `body`/`formData` リクエストをサポート
- Bearer、Basic、API Key セキュリティスキームを ApiForge の認証設定へマッピング

### リクエストとレスポンス

- 対応 HTTP メソッド：GET、POST、PUT、PATCH、DELETE、HEAD、OPTIONS
- クエリパラメータおよびヘッダー編集
- 認証方式：Bearer、Basic、API Key（ヘッダー／クエリ）
- ボディモード：JSON、Raw、`application/x-www-form-urlencoded`、`multipart/form-data`
- デスクトップ版でのネイティブマルチパートファイル選択
- リクエスト／レスポンスボディに Monaco Editor を採用
- 整形 JSON、Raw、Headers、およびサンドボックス化された HTML レスポンスプレビュー
- バイナリレスポンスの画像・PDF プレビュー
- マッチ件数表示と Monaco 選択に対応したテキストレスポンス検索
- バイナリレスポンスは非可逆な UTF-8 ではなく Base64 として転送
- Rust エンジンおよびブラウザフォールバックの両方で実リクエストのキャンセルに対応
- `{{variable}}` 形式の環境変数
- urlencoded および multipart フィールドを含む cURL インポート／エクスポート

### デスクトップエンジン

- 復元機能付きの SQLite リクエスト／レスポンス履歴
- デスクトップリクエスト間で共有される RFC6265 準拠 Cookie Store
- 起動時にアプリデータディレクトリから Cookie Store を復元し、リクエスト後・変更後に保存
- Cookie マネージャー：個別 Cookie の確認・削除、更新、Jar のクリア
- ネットワーク設定：タイムアウト、リダイレクト、TLS 証明書検証、システム／カスタムプロキシ
- 高速なフロントエンド開発向けのブラウザ単体 UI プレビューフォールバック

## 安定版依存ポリシー

本プロジェクトでは意図的に安定版リリースのみを固定しており、alpha・beta・RC・canary・nightly のアプリ依存関係は使用しません。

v0.5.0 の主要フロントエンドバージョン：

- React / React DOM 19.3.0
- TypeScript 7.0.2
- Vite 8.3.0
- Tauri JS API 2.11.1 / CLI 2.11.5
- Tauri Dialog plugin 2.7.3
- Monaco Editor 0.56.0
- Zustand 5.0.15
- Lucide React 1.47.0
- YAML 2.9.1

主要 Rust バージョン：

- Tauri 2.11.6
- base64 0.23.1
- reqwest 0.13.5
- reqwest_cookie_store 0.10.0
- cookie_store 0.22.1
- rusqlite 0.40.2（`bundled` SQLite）
- Tokio 1.53.1
- tokio-util 0.7.19
- serde 1.0.229
- thiserror 2.0.20
- tauri-plugin-dialog 2.7.3

`reqwest_cookie_store 0.10.0` は `cookie_store 0.22.x` を使用しており、最小サポート Rust バージョンは 1.88 です。本リポジトリでは `rust-toolchain.toml` により Rust 1.98.1 を使用しています。

## 実行方法

前提条件：

- Node.js 22+
- Rust 1.98.1（rustup により自動インストール）
- 各 OS 向けの Tauri ビルド前提パッケージ

依存関係をインストールしてデスクトップアプリを起動：

```bash
npm install
npm run tauri dev
```

ローカルリクエストエージェントを使った Web アプリとして実行（詳細は [docs/WEB.md](docs/WEB.md)）：

```bash
npm install
npm run agent   # エージェント URL とトークンを表示
npm run dev     # その後 Settings → Request agent から接続
```

`npm run agent:web` は UI をビルドし、単一プロセス内でエージェントから配信します。

フロントエンドと Rust コードの検証：

```bash
npm run check
npm run build

cd src-tauri
cargo check
cd ..

cargo test --manifest-path crates/apiforge-engine/Cargo.toml
cargo test --manifest-path agent/Cargo.toml --locked
```

## アーキテクチャ

モジュールの責務、依存境界、永続化の互換性、検証コマンドについては [モジュールアーキテクチャ](docs/ARCHITECTURE.md) を参照してください。

```text
React + TypeScript
  ├─ コレクション / フォルダツリー
  ├─ OpenAPI / Swagger インポーター
  ├─ リクエストタブ + タブごとの実行状態
  ├─ Monaco リクエスト / レスポンスエディタ
  ├─ HTML / 画像 / PDF レスポンスプレビュー
  ├─ 環境変数 / 履歴 / Cookie マネージャー
  └─ ネットワーク設定
                 │
                 │ Tauri IPC
                 ▼
Rust
  ├─ reqwest HTTP エンジン
  ├─ キャンセル可能なリクエストタスク
  ├─ 永続 RFC6265 Cookie Store
  ├─ プロキシ / TLS / リダイレクト / タイムアウト
  ├─ multipart ファイルストリーミング
  └─ SQLite 履歴
```

リクエストデータモデルは UI から独立して設計されているため、将来の CLI、コレクションランナー、自動テストランナー、プラグインシステムからも同じリクエストエンジン契約を再利用できます。

## セキュリティと実行時の注意点

- HTML レスポンスプレビューはサンドボックス化された iframe 内で動作し、ApiForge 本体のスクリプト権限を持ちません。
- Multipart ファイルフィールドはリクエスト定義内にローカルファイルパスを保存します。ワークスペースデータを共有する前に確認してください。
- TLS 証明書検証の無効化は、信頼できる開発／テスト用エンドポイントのみで使用してください。
- Cookie 値には認証情報やセッショントークンが含まれる場合があります。デスクトップの Cookie Store はアプリデータディレクトリに永続化されるため、機密データとして扱ってください。
- ブラウザ単体モード（エージェントなし）はブラウザの CORS やセキュリティ制限を受けます。ローカルの `apiforge-agent` を使うと、HTTP リクエストでデスクトップエンジン同等のプロキシ、TLS、Digest 認証、ヘッダー処理が利用できます。SSE/WebSocket/gRPC、スクリプト、Cookie マネージャー、SQLite 履歴、ファイルピッカーは引き続き Tauri ランタイムが必要です。
- `apiforge-agent` はすべてのリクエストに Bearer トークンを要求します。リレーモードはプライベート／ループバック宛先、ローカルファイル、プロキシを拒否します。外部公開前に [docs/WEB.md](docs/WEB.md) を必ず確認してください。

## 表示言語

ApiForge はワークスペース、設定、ダイアログ、リクエストエディタ、レスポンスビュー全体で **English** と **简体中文** をサポートしています。**Settings → Language** から言語を選択するか、システム言語に従う（デフォルト）設定が可能です。中国語ロケールでは簡体字中国語、その他のロケールでは英語にフォールバックします。選択は再起動後も保持され、言語を切り替えても保存済みのコレクション／リクエスト名やリクエストデータは変更されません。

翻訳データは `src/i18n/messages.ts` にあります。英語ソースメッセージは型付きキーになっており、`{name}` プレースホルダーが表示値を補間する一方、`{{variable}}` API 変数はリテラルのまま保持されます。`npm test` で言語解決とプレースホルダーの整合性を検証します。

## CI とリリース

ツールチェーンは `rust-toolchain.toml` で Rust **1.98.1** に固定されています。`package-lock.json`、`src-tauri/Cargo.lock`、`agent/Cargo.lock` をコミットしてください（CI は `npm ci` およびロックされた Cargo ビルドを使用します）。`main` へのプッシュおよびプルリクエストでは、フロントエンド検証とリリース時と同じインストーラービルドマトリクスが実行されます：

| プラットフォーム | アーキテクチャ | インストーラー |
| --- | --- | --- |
| Windows | x86_64 | NSIS `.exe`, MSI `.msi` |
| macOS | Apple Silicon (arm64) | `.dmg` |
| macOS | Intel (x86_64) | `.dmg` |
| Linux | x86_64 | `.AppImage`, `.deb`, `.rpm` |

**AppImage** はポータブルな Linux 向け配布形式です。Ubuntu 22.04（glibc 2.35 ベースライン）でビルドされており、すべての Linux ディストリビューションで動く静的バイナリではありません（Alpine/musl などは非対応）。互換性のあるデスクトップディストリビューションとアーキテクチャで使用してください：

```bash
chmod +x ApiForge_*.AppImage
./ApiForge_*.AppImage
# FUSE がない環境の場合：
./ApiForge_*.AppImage --appimage-extract-and-run
```

公開時は `package.json`、`package-lock.json`、`src-tauri/Cargo.toml`、`src-tauri/Cargo.lock`、`src-tauri/tauri.conf.json` のバージョンを揃え、`node scripts/check-release-version.mjs` を実行してコミット＆プッシュしてからタグを打ちます：

```bash
# 現在の 0.5.0 の例。実際のリリースバージョンに置き換えてください。
git tag -a v0.5.0 -m "ApiForge v0.5.0"
git push origin v0.5.0
```

`Release` ワークフローはマニフェストとバージョンが異なるタグを拒否します。全プラットフォームのビルドが成功した場合にのみ成果物をアップロードし、GitHub Release を公開します。`v0.6.0-beta.1` のようなサフィックス付きタグはプレリリースとして公開されます。各プラットフォームには `SHA256SUMS-<platform>.txt` が含まれます。失敗したワークフローは再実行でき、同名アセットは上書きされます。ブランチでの手動実行では、リリース公開やタグ作成を行わずにダウンロード可能なアーティファクトのみをビルドします。

デフォルトのパイプラインは未署名インストーラーを生成するため、署名シークレットは不要です。署名済みビルドを配布するには、macOS の公証および Windows コード署名証明書を別途用意する必要があります。
