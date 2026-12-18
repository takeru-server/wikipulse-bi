# WikiPulse BI（GitHub Pages 公開用プロジェクト）

## このプロジェクトは何か
- Wikipedia の編集をリアルタイムで集計する1ファイルのWebダッシュボード（`index.html`）を、GitHub Pages で公開している。
- 公開URL：https://takeru-server.github.io/wikipulse-bi/
- リポジトリ：https://github.com/takeru-server/wikipulse-bi （**public**＝URLを知っていれば誰でも見られる）

## ファイル構成
| ファイル | 役割 |
|---|---|
| `index.html` | ダッシュボード本体。HTML・CSS・JSが全部この1ファイルに入っている |
| `README.md` | 公開URLと使い方（GitHubのトップに表示される） |
| `.nojekyll` | GitHub Pages に Jekyll の変換をさせないための空ファイル。消さない |
| `CLAUDE.md` | このファイル。作業の決まり |

- ビルドは不要。Tailwind・Chart.js・Lucide はCDNから読み込んでいる。
- 元ファイルは `Downloads\wikipulse_bi.html`（2026-12-18 受領）。公開用に `index.html` に名前を変えた。

## 直してデプロイする手順
1. `index.html` を直す。
2. ローカルで確かめる：`index.html` をブラウザで直接開けば動く（サーバー不要）。
3. コミットして push する：
   ```
   git add -A
   git commit -m "変更内容"
   git push
   ```
4. push すると GitHub Pages が自動で作り直す（1〜2分）。公開URLを開いて反映を確かめる。
   - 状態は `gh api repos/takeru-server/wikipulse-bi/pages/builds/latest --jq .status` で見られる（`built` なら完了）。

## 守ること
- **public なので、社内の情報（社内URL・人名・メールアドレス・業務データ）を入れない。**
- コミットの名前・メールは、このリポジトリだけ `takeru-server` / `108921150+takeru-server@users.noreply.github.com` に設定済み。グローバル設定の会社メールが公開されないよう、変えない。
- GitHub の操作は `gh` の takeru-server アカウントで行う（`gh auth status` で確認）。
