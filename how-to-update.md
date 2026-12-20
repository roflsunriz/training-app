# 更新手順

作業前に [findings.md](findings.md) を全文読み、固有の環境・ツール・例外条件を確認する。以下は更新と復旧の手順の正本とする。

## 開発・依存更新

Node.jsは `package.json` のengines、BunはCI・Release定義のバージョンを使用します。ユーザーデータの `progress.json` をバックアップし、作業ツリーの既存変更を確認してから更新します。

```powershell
git pull --ff-only
bun install --frozen-lockfile
bun audit
bun run lint
bun run type-check
bun run test
bun run build
```

Dependabotを含め依存を変更するときは、先に `bun install` で `bun.lock` を再生成し、package.jsonとロックの両方をレビューします。CIの `--frozen-lockfile` を外して不整合を回避しないでください。更新対象のリリースノートとNode/Viteの互換要件も確認します。

現在の開発環境はNode.js 22.13以降とBun 1.5.0を使用します。Vite 8では対応するReactプラグイン6を使用し、lintとformatはBunネイティブ機能で確認します。監査上のoverridesを変更する場合は、間接依存を含む監査0件と全検証を確認します。

## リリース

1. 前回リリースからの実際の差分を確認し、日本語の `CHANGELOG.md` のUnreleasedを整理します。
2. 互換性のない変更はmajor、互換性のある機能追加はminor、互換性のある不具合修正はpatchを上げ、package.jsonとロックを更新します。
3. 上記の監査・検証を実行し、Windowsインストーラーが必要な場合は `bun x --no-install electron-builder --win --publish never` で生成します。npxはBun用overridesの検証で停止するため使用しません。
4. 変更をmainへ反映してCI成功を確認します。
5. 公開を行うときだけ、実際のversionに一致する `vX.Y.Z` タグを作成してpushします。ReleaseワークフローがCHANGELOGから本文を抽出し、インストーラー・更新メタデータを公開します。

## 復旧

タグのソースに問題がなく、公開ワークフローだけが失敗した場合は、タグを削除・移動せずmainでワークフローを修正します。mainのCI成功後、`gh workflow run release.yml --repo roflsunriz/training-app --ref main -f release_tag=vX.Y.Z` の `vX.Y.Z` を既存タグへ置き換えて再実行します。手動実行も指定タグのソースを取得し、package.jsonのversionと照合してから同じタグへ公開します。

依存更新に問題がある場合は、package.jsonとbun.lockを同じコミット単位でrevertし、依存を再導入して上記検証を実行します。ユーザーデータは削除しません。公開済みタグの付け替えは避け、配布済みの不具合は新しいパッチバージョンで修正します。

## Dependabot PR の更新

Dependabot version update は毎月28日00:00、検証済み PR の自動マージは同日18:00（いずれも `Asia/Tokyo`）にまとめます。28日より前に自動マージせず、現在の head SHA と全 PR チェックを月末処理で再確認します。
前提は `.github/dependabot.yml` と PR 用 CI（CI）です。更新 PR の head SHA と `gh pr checks <PR番号>` の結果を確認してください。patch／minor は全チェック成功後に自動取り込みされます。初回 CI 失敗は failed jobs のみを 1 回再実行し、再失敗時は `bun.lock` の再生成を試み、修復後の CI を再実行します。変更がない場合や再度失敗した場合は PR を残します。

設定を変えたときは `actionlint .github/workflows/dependabot-automation.yml` と実際の PR の Actions 結果を確認します。問題があれば呼び出し先の共通 workflow SHA を直前の検証済み値へ戻すコミットを push します。取り込まれた依存更新に問題があれば通常の revert コミットで復旧します。

CI 完了より Dependabot の分類が遅れる場合は、`callback_workflow_file` が指す呼び出し側 workflow を `workflow_dispatch` し、同じ PR 番号・head SHA・全チェックを再確認する。呼び出し側のファイル名を変える際はこの入力も一緒に更新する。

## 系列別overrideの保守

`package.json` のversion-scoped overrideは親依存のmajor範囲を確認して更新し、同じBunでlockfile生成・固定インストール・全重大度監査・既存品質チェックを実行してください。上流が修正版を取り込んだ際は不要なoverrideを外せるか確認します。問題があれば修復コミットを通常のrevertで戻し、package.jsonとlockfileを同じ版に保ちます。今回の既知制約と配布検証は `verification.md` を参照してください。

electron-builderを更新するときは `app-builder-lib` のoverrideと `electron-builder-squirrel-windows` の解決版を要求版に揃え、Windowsインストーラーを生成して実効版を確認します。minimatch 11への更新では依存元のAPI互換性をlintと配布ビルドで確認します。
