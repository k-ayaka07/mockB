# 作業管理 Web アプリ（改修案B）

GitHub Pages で表示可能なスタティック HTML アプリケーションです。

## 概要

このアプリケーションは、現場作業の管理・報告を行うための Web UI です。

## 機能

- 現場情報、法人情報、顧客情報の表示
- 折りたたみ式の詳細情報表示
- 作業情報、見積書、サービス書、報告情報の入力
- チップベースの複合検索（場所、設備、部位、症状、原因）
- 画像アップロード・プレビュー機能
- レスポンシブデザイン対応

## ファイル構成

```
B案/
├── index.html          ← メインファイル（GitHub Pages で自動読み込み）
├── README.md           ← このファイル
├── .gitignore          ← Git 管理対象外ファイル
└── 📄 B.html           ← 旧ファイル（削除可）
```

## セットアップ

### GitHub Pages での公開方法

1. このフォルダを GitHub リポジトリとして初期化します
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. GitHub 上にリポジトリを作成し、push します
   ```bash
   git remote add origin https://github.com/your-username/your-repo.git
   git branch -M main
   git push -u origin main
   ```

3. リポジトリの **Settings** → **Pages** から、公開ブランチを `main` に設定

4. 数分後、`https://your-username.github.io/your-repo` でアクセス可能になります

## ローカルでの動作確認

簡単な HTTP サーバーで確認できます：

```bash
# Python 3
python -m http.server 8000

# または Node.js + http-server
npx http-server
```

その後、ブラウザで `http://localhost:8000` を開いてください。

## モックデータについて

現在、このアプリはモックデータを使用しています。

`index.html` 内の `mockData` オブジェクトを編集することで、表示内容をカスタマイズできます。

```javascript
const mockData = {
  items: [ /* 表示項目 */ ],
  masters: { /* マスタデータ */ },
  mapping: { /* 連動マスタ */ },
  placeList: [ /* 場所リスト */ ]
};
```

## 注意点

- 元は Google Apps Script（GAS）での実装でしたが、社外共有のため静的 HTML に変換しました
- データの保存機能はありません（ブラウザ内メモリのみ）
- サーバー側との連携が必要な場合は、別途 API サーバーの構築が必要です

## ライセンス

プロジェクト内部使用
