# 配布用フォルダ（GitHub Pages 用）

この `deploy/` の中身をそのまま公開すれば、友達がブラウザだけで遊べます。

中身:
- `index.html` … ゲーム本体（デバッグ機能は除去済み・免責/出典クレジット入り）
- `cases.js`   … 症例バンク
- `images/`    … 症例画像

## 公開前の確認
- `cases.js` の症例に**偏りが無いか**を確認（所見が1種類に偏っていないこと）。
  偏っていたら `casebank/fetch_and_build.py` を**シャッフル修正版で再生成**し、
  新しい `cases.js` と `images/` をこの `deploy/` に上書きコピーしてください。

## GitHub Pages で公開する手順
1. https://github.com でアカウントを作成（無料）してログイン。
2. 右上の「＋ → New repository」。Repository name を例: `radiology-game`、
   **Public** を選んで「Create repository」。
3. 作成後の画面で「uploading an existing file」をクリック。
   この `deploy/` の中身（`index.html`・`cases.js`・`images` フォルダ）を
   まとめてドラッグ＆ドロップ → 下の「Commit changes」。
   ※ 画像が数百枚ある場合、ブラウザアップロードは不安定なので Git 推奨（下記）。
4. リポジトリの「Settings → Pages」を開く。
   「Build and deployment → Source」を **Deploy from a branch**、
   Branch を **main / (root)** にして Save。
5. 1〜2分待つと、同ページに
   `https://<ユーザー名>.github.io/radiology-game/` が表示される。
   その URL を友達に共有すれば完成。

### Git に慣れている場合（画像が多いとき推奨）
```
cd deploy
git init && git add . && git commit -m "deploy radiology game"
git branch -M main
git remote add origin https://github.com/<ユーザー名>/radiology-game.git
git push -u origin main
```
あとは手順4と同じ。

## 注意
- パスは相対指定なので、`/radiology-game/` のようなサブパスでも動きます。
- 公開する画像は NIH ChestX-ray14（米国 NIH Clinical Center、商用可）。
  出典クレジットは画面に表示済みですが、リポジトリの説明にも記載すると丁寧です。
- これは教育目的のデモであり、実際の診断には使用できません（画面にも明記）。
