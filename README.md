# 🧰 DevBox — ブラウザで完結する開発者ツール箱

> JSONを整形したい。JWTの中身を見たい。Cron式を読み解きたい。
> その「ちょっと調べたい」を、外部サイトに貼らずに済ませるためのツール箱です。

デモ（GitHub Pages）: https://nuanmalingmu-spec.github.io/devbox/

## ✨ 特徴

- **完全クライアントサイド** — 入力データがサーバーに送信されることはありません。トークンや本番データを貼っても安心です
- **依存ライブラリなし・単一HTMLファイル** — ビルド不要。開けばすぐ動きます
- **10ツール1ページ** — 下記すべてが1つのページに揃っています
- **キーボード操作** — `Ctrl+K` でツール検索、`1`〜`9`・`0` でツール切替

## 🛠 ツール一覧

| ツール | できること |
|---|---|
| **JSON** | 整形・検証（エラー位置つき）/ 最小化 / キーソート / TypeScript型の推論 / CSV変換 |
| **エンコード** | Base64（UTF-8往復対応）・ URL エンコード/デコード |
| **JWT** | ヘッダー・ペイロード分解、有効期限（exp）の判定、iat / nbf / sub / iss / aud 表示 |
| **正規表現** | フラグ `g i m s u` 対応、マッチ箇所ハイライト、キャプチャ・名前付きグループ表示 |
| **タイムスタンプ** | Unix秒／ミリ秒 ⇄ 日時（JST固定で解釈）。桁数から単位を自動判定、相対時刻表示 |
| **ハッシュ / UUID** | SHA-1 / 256 / 384 / 512（Web Crypto）、UUID v4 複数生成 |
| **パスワード** | `crypto.getRandomValues` による生成、エントロピー推定、紛らわしい文字の除外オプション |
| **カラー変換** | HEX ⇄ RGB ⇄ HSL、CSS変数・Tailwind任意値形式のコピー |
| **テキスト差分** | 行単位のLCS差分（追加/削除ハイライト） |
| **Cron** | 5フィールド式の解説、次回実行時刻を5件表示。`MON` `JAN` 等の名前指定、dom/dow の OR 仕様にも対応 |

## 🔒 プライバシーについて

すべての処理はブラウザ内で行われます。ネットワーク送信コードは含まれていません。
「JWTデコーダ」は表示専用で、署名検証は行いません（本番では必ずサーバー側で検証してください）。

## 🚀 ローカルで動かす

```bash
git clone https://github.com/nuanmalingmu-spec/devbox.git
cd devbox
# index.html をブラウザで開く（または python -m http.server 8000）
```

ハッシュ・UUID機能は Web Crypto を使用するため、HTTPS または `localhost` での表示を推奨します（GitHub Pages版はそのまま使えます）。

## 📦 技術スタック

- HTML / CSS / Vanilla JavaScript（依存ライブラリなし）
- Web Crypto API / Clipboard API / Canvas不使用

## 📄 ライセンス

MIT
