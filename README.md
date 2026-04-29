# 売上予測 SalesCast

SalesCast は、CSVデータを貼り付けるだけで売上予測グラフを表示できるWebアプリです。  
「需要予測は使いたいが、既存ツールは高額・導入が重い」という課題に対して、**小さく始められる予測体験**を提供することを目的に個人開発しました。

## ビジネス概要

- **解決したい課題**: 予測ツール導入のコストと運用ハードル
- **提供価値**: 専門知識がなくても、CSVから短時間で将来売上を可視化
- **想定ユーザー**: 小売・飲食・ECなどで日次/週次の売上を管理する個人・小規模チーム
- **利用シーン**: 発注計画、在庫調整、販促タイミングの検討

## 主な機能

- CSVアップロード / 貼り付け入力
- 日付列・数値列の自動検出
- 予測期間の調整（7〜180日）
- 信頼区間付き予測グラフ
- 表示範囲の絞り込みと統計（平均・最大・最小・合計）
- グラフPNGダウンロード
- 日本語 / 英語UI
- APIレート制限（1IPあたり10リクエスト/分）

## 技術構成

| レイヤー | 使用技術 |
| --- | --- |
| フロントエンド | React (Vite) + Recharts |
| バックエンド | FastAPI (Python) |
| 予測エンジン | Prophet |
| インフラ | Vercel (Frontend) + Render (Backend) |

### Prophetを採用した理由

Prophet は季節性を扱いやすく、少ないパラメータで実用的な予測を作りやすいため、  
「CSVを受け取ってすぐ予測する」という本プロダクトのシンプルな体験と相性が良いと判断しました。

## ディレクトリ構成

- `frontend/`: Reactアプリ（Vite）
- `backend/`: FastAPI API と Prophet予測ロジック

## ローカル実行方法

### 1. Backend起動

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

API: `http://localhost:8000`

### 2. Frontend起動

別ターミナルで実行:

```bash
cd frontend
npm install
npm run dev
```

Frontend: 通常 `http://localhost:5173`

## API概要

### `GET /`

- ヘルスチェック
- レスポンス: `{"status":"ok"}`

### `POST /predict?periods=30`

- `multipart/form-data` で `file` (CSV) を送信
- 制約:
  - CSVのみ
  - 最大5MB
  - 最低10行
  - 文字コード: UTF-8 / Shift-JIS
- 主なレスポンス項目:
  - `actual`（実績）
  - `forecast`（未来予測）
  - `full_forecast`（実績+予測の全期間）
  - `summary`（件数・最終実績日・平均など）

## 開発メモ

- 本番CORSは許可ドメインを明示して制限
- Render無料プランのコールドスタートを考慮し、フロントでローディング表示を実装

## Frontend scripts

`frontend/` で実行:

- `npm run dev`
- `npm run build`
- `npm run preview`
- `npm run lint`
