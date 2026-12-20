# 変更履歴

主な変更を[Keep a Changelog](https://keepachangelog.com/)形式で記録します。バージョンは[Semantic Versioning](https://semver.org/)に従います。

## [Unreleased]

### Fixed

- READMEでfindings.mdへの案内に置き換わっていた本文を復元し、構成・開発・検証の説明をREADMEから直接読めるようにした。移動後のREADME更新は保持した。

### Changed

- TypeScriptを7.1系、Bunを1.5.0へ更新し、ESLintをBunネイティブlintへ移行した。Bunネイティブformatterを追加し、依存監査の修正版をlockfileへ反映した。
- GitHub Actions の月間利用時間を抑えるため、Dependabot version update と自動マージを毎週・即時処理から毎月28日（Asia/Tokyo）の月末一括処理へ変更した。

- 同じ参照の古いCIを取り消し、Bun依存キャッシュを再利用してWindows検証の待ち時間を短縮した。

- TypeScriptの静的解析を更新するため、typescript-eslintを8.72.1へ更新した。
- 状態管理の修正を取り込むため、Zustandを5.0.16へ更新した。
- ビルドツールの修正を取り込むため、Viteとoverrideの実効版を8.3.5へ揃えた。

### Security

- Electron 44の証明書対応と間接依存の脆弱性修正を取り込むため、Electron、fast-uri、undici、minimatchを安全版へ更新した。
- Dependabot PRのCIを停止させていたサービス拒否の脆弱性を解消するため、間接依存の `source-map-js` を1.2.2へ更新した。

- 系列別の間接依存修正版へ更新し、既存 CI の依存監査失敗を解消した。古い Electron ダウンローダー由来の機密キャッシュ問題を除くため、公式 @electron/get 5.1.0 へ限定移行した。

- Dependabot の CI で検出された間接依存の脆弱性を解消するため、`fast-uri` と `undici` の修正版を固定し、Electron と Vite の override も更新先の版に揃えた。

### Changed

- 共通指針と固有の知見を区別して参照できるよう、AGENTS・READMEなどの実現手段、例外と調査知見を `findings.md` へ分離し、着手前の全文確認と更新先を統一した。
- 保存データの検証をZod 4へ移行し、日時検証とエラー整形を現行APIへ更新した。
- Open PR #14〜#19の依存更新を統合し、ESLint 10、React Hooks 7、Node型定義26、setup-node 7.1へ移行した。Viteの実効版を8.3.4へ揃え、Electron 44.7.2、React 19.3.1、React Router 8.4、electron-vite 6など互換性のある依存更新も適用した。
- 更新後の検証環境を揃えるため、ESLint 10の要件に合わせてNode.jsの最低版を22.13へ変更した。Vitest設定を明示的なESモジュールへ移し、electron-viteの非推奨プラグイン呼び出しを現行設定へ置き換えた。

- 不具合・機能提案などの受付とPRの記入形式を揃え、プロジェクト固有の確認項目を残した。 READMEは既存の意味と手順を保ち、実装と異なる説明や読みにくい表現を修正した。

- 依存更新を安全に省力化するため、Dependabot の patch／minor PR を既存 CI の全チェック成功後に自動取り込みし、失敗ジョブを一度再実行し、必要なら `bun.lock` を限定して再生成する設定を追加した。
- Dependabot PR #2・#4・#5・#6 を取り込み、Electron 44.4.3、react-dom系、eslint-plugin-react-refresh 0.5.7、@eslint/js 10.0.1 へ更新した。devDependenciesの引き上げが `overrides` の固定版に打ち消されないよう、Electron のピンも 44.4.3 へ揃えた。
- Dependabot PR #7・#8・#10・#11 を統合し、Vite 8.3.1、React と @types/react 19.3.0、Zustand 5.0.15、Electron 44.4.5 へ更新した。
- TypeScript を 5.9.3 から 6.0.3 へ更新した。Dependabot 提案の 7.0.2 は typescript-eslint 8.x が未対応で lint が失敗するため見送り、対応版が出たら再提案時に移行する。TS6 の既定で検査対象になった CSS の副作用importを解決するため、`vite/client` 型参照を追加した。

### Fixed

- 配布時に更新後のelectron-builderが使われるよう、app-builder-libと関連パッケージの解決版を揃えた。
- 自動更新機能の修正を取り込むため、electron-updaterを6.8.11へ更新した。
- CI と Dependabot の分類の実行順が前後しても更新を取りこぼさないよう、同じ PR 番号と head SHA を再照合する経路を追加した。
- Bun用の依存固定をnpmが拒否して配布に失敗する問題を防ぐため、インストーラー生成をBun経由へ統一。既存タグを保持して公開処理を復旧できる手動実行を追加した。
- 次回の公開でも廃止予定の実行環境へ依存しないよう、公開アクションをNode.js 24対応のv3.0.3へ更新した。

## [0.1.5] - 2026-09-13

### Security

- 配布アプリと開発・配布ツールの既知脆弱性を解消するため、Electron、React、ルーター、自動更新関連の依存と間接依存を更新し、CIとReleaseにも `bun audit` を追加した。

### Changed

- Vitest 5へ移行し、Bunのロックファイル、Node.jsの最低要件、CIのBunバージョンを揃えた。Vite 8に対応するReactプラグインと現行GitHub Actionsへ更新し、非推奨設定を解消した。
- 型チェックが実際にnode/web両プロジェクトを検査するようbuildモードへ修正し、更新・検証・参加・サポート手順を整備した。
- 作業開始時の共通指針見落としを防ぐため、調査やコマンド実行より前に `COMMON-AGENTS.md` を先頭から末尾まで読み、EOFを確認する必須ゲートを追加した。

### Fixed

- 更新した依存との型整合性を保つため、ルーターの読み込み先、保存状態の抽出、空のトレーニングメモの扱い、SVGの無効属性を修正した。

## [0.1.4] - 2026-03-29

### Changed

- 設定ページのアップデート進捗表示をテキストからダウンロードプログレスバーに変更
- アップデートのダウンロード完了後に自動で再起動して更新を適用するように変更

## [0.1.3] - 2026-03-24

### Fixed

- アイコンが適切に表示されるように修正

## [0.1.2] - 2026-03-23

### Fixed

- 「今日のトレーニング完了」判定がUTC基準だったためJST午前9時で日が切り替わっていた問題をJST（Asia/Tokyo）基準に修正
- `isSameDay` の日付比較をJST基準に統一
- データエクスポートのファイル名日付をJST基準に統一

## [0.1.1] - 2026-03-23

### Added

- オレンジから赤のグラデーションと腹筋運動のシルエットを使ったアプリアイコンを追加。

### Fixed

- 自動更新のバージョン確認に必要な `latest.yml` をReleaseへ同梱。
- 差分更新に必要な `.exe.blockmap` をReleaseへ同梱。
- リリースノートをCHANGELOG.mdの該当バージョンから抽出するよう変更。

## [0.1.0] - 2026-03-23

### Added

- electron-vite、React、TypeScript、Tailwind CSSを使う初期構成を追加。
- A/Bセッションを交互に行う3段階のトレーニングプログラムを追加。
- セッション完了記録のローカルJSON保存を追加。
- 次の段階へ進む条件の判定を追加。
- 初回利用時の案内を追加。
- 過去14日間の履歴による進捗確認を追加。
- データのエクスポートとリセットを行う設定ページを追加。
- electron-updaterによる自動更新確認を追加。
