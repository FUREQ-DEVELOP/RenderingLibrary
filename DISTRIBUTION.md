# 配布方針

## 現行の分割配布

[基本 SDK v0.1.4 Preview](https://github.com/FUREQ-DEVELOP/RenderingLibrary/releases/tag/v0.1.4) は Graphics、D3D11/D3D12、公開ヘッダー、Visual Studio サンプル、`tools/DownloadComponent.ps1` を含みます。Bloom と Module Framework のライブラリは含みません。基本 ZIP を展開した後、必要なプロジェクトで `tools/DownloadComponent.ps1 -ProjectRoot <project> -Component Bloom -Version 0.1.0` を実行すると、[Bloom v0.1.0](https://github.com/FUREQ-DEVELOP/RenderingLibrary/releases/tag/component-bloom-v0.1.0) をそのプロジェクトの `Components/bloom/0.1.0` に取得します。Module Framework は `-Component ModuleFramework -Version 0.1.0` で[別の配布物](https://github.com/FUREQ-DEVELOP/RenderingLibrary/releases/tag/component-module-framework-v0.1.0)から取得します。取得ツールは GitHub CLI を使い、ZIP と各ファイルの SHA-256 を照合します。共有インストール先はありません。

v0.1.4 の ZIP と `.sha256` を公開先から再取得して照合し、公開 ZIP 内の取得ツールで Bloom をプロジェクト内に導入しました。基本 ZIP に Bloom のライブラリが入らないことも確認しました。従来の [v0.1.2 Preview](https://github.com/FUREQ-DEVELOP/RenderingLibrary/releases/tag/v0.1.2) は分割前の統合 ZIP として残ります。

このリポジトリは ATMERA 描画 SDK の配布先です。開発・変更・ビルドは [RenderingWorkspace](https://github.com/FUREQ-DEVELOP/RenderingWorkspace) で行います。ここには `.sln`、Visual Studio プロジェクト、C++/C# 実装ソース、開発用テストや Studio のソースを置きません。

完成した SDK は GitHub Releases の資産として配布します。資産には利用者がリンクまたは実行するライブラリ、バックエンド DLL、必要な公開ヘッダー、利用手順、チェックサム、[ATMERA ライセンス](LICENSE)を含めます。クレジット表記付きの完成済みアプリ・ゲームには、未改変の ATMERA 実行 DLL を一体として同梱できます。SDK・エンジン本体の単体再配布や改変は書面許可制です。ヘッダーは SDK 利用のための成果物であり、このリポジトリの編集可能なソースツリーには配置しません。公開前に Workspace の Visual Studio ソリューションで Release ビルドとテストを通し、バージョン、対象アーキテクチャ、依存ランタイム、ライセンス、チェックサムを確認します。Microsoft 製 DXC DLL は ATMERA のライセンス対象外であり、この SDK 資産には含めません。

[v0.1.0 Preview](https://github.com/FUREQ-DEVELOP/RenderingLibrary/releases/tag/v0.1.0) は最初の配布候補です。Release|x64 のビルド・回帰テストに合格した Workspace コミットを `manifest.json` に記録し、公開後にダウンロードした ZIP と `.sha256` の一致も確認しました。D3D12 のランタイム HLSL コンパイルには、利用者が Microsoft の条件に従って DXC DLL を別途用意する必要があります。

モジュール配布では `module-<id>-v<major>.<minor>.<patch>` タグと `<id>-<version>-win-x64.dll` / 同名の `.sha256` / `LICENSE` 資産を使います。これらは Workspace の `Tools/SearchModules.ps1` と `Tools/DownloadModule.ps1` が参照する形式です。

配布ZIPの `examples/PackagedSdk` は外部アプリ向けの利用例です。ライセンス第2節の限定例外に従い、完成済みアプリ・ゲームの開発に向けて例のコードを編集できます。ATMERA のヘッダー・ライブラリ・DLL の改変許可ではありません。

[v0.1.1 Preview](https://github.com/FUREQ-DEVELOP/RenderingLibrary/releases/tag/v0.1.1) は、展開したZIPのみでVisual Studio 2022の外部サンプルをビルドできる版です。D3D11/D3D12のWARP検証と公開資産のSHA-256再照合に合格しました。

[v0.1.2 Preview](https://github.com/FUREQ-DEVELOP/RenderingLibrary/releases/tag/v0.1.2) は、Module Frameworkの公開ランタイム取得APIを同梱します。接続検証専用の [atmera.test v0.1.0 Preview](https://github.com/FUREQ-DEVELOP/RenderingLibrary/releases/tag/module-atmera.test-v0.1.0) はDLL・SHA-256・LICENSEを配布し、両取得経路で照合とプロジェクト内インストールを確認しました。
