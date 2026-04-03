# 育児ログ PWA — ホーム画面追加手順

## ファイル構成
```
ikuji-pwa/
├── index.html   ← アプリ本体
├── manifest.json
├── sw.js
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

---

## STEP 1｜GitHub にアップロード（無料・5分）

1. https://github.com にアクセスしてアカウント作成（または既存アカウントでログイン）
2. 右上の「+」→「New repository」
3. Repository name に好きな名前（例：`ikuji-log`）を入力
4. **Public** を選択 → 「Create repository」
5. 「uploading an existing file」をクリック
6. このフォルダ内のファイルを全部ドラッグ＆ドロップ
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icons/icon-192.png`
   - `icons/icon-512.png`
7. 「Commit changes」をクリック

---

## STEP 2｜GitHub Pages を有効化

1. リポジトリの「Settings」タブをクリック
2. 左メニューの「Pages」をクリック
3. Source を「Deploy from a branch」に設定
4. Branch を「main」→「/(root)」に設定して「Save」
5. 数分待つと `https://あなたのユーザー名.github.io/ikuji-log/` でアクセスできる

---

## STEP 3｜スマホのホーム画面に追加

### iPhoneの場合
1. Safari でアプリのURLを開く
2. 下の共有ボタン（四角から矢印が出てるやつ）をタップ
3. 「ホーム画面に追加」をタップ
4. 「追加」をタップ

### Androidの場合
1. Chrome でアプリのURLを開く
2. 右上「⋮」→「ホーム画面に追加」をタップ
3. 「追加」をタップ

---

## 完成！
ホーム画面のアイコンをタップするとアプリとして起動します。
データはスマホ内に保存されるので、オフラインでも使えます。
