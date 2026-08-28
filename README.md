# ハウスモニター v1.0

自宅の シーリングライト、PC、エアコンを Web アプリから制御するスマートホームシステム。

## リポジトリ構成
```text
house-monitor/ ← このリポジトリ（親、統合管理）
├── house-monitor-docs （submodule）
├── house-monitor-src （submodule）
└── docker-compose.yml
```

## 開発状況

- [ ] Phase A: リポジトリ・環境構築
- [ ] Phase B: インストーラビルド基盤
- [ ] Phase C: バックエンド API
- [ ] Phase D: フロントエンド UI
- [ ] Phase E: デバイス管理（Python）
- [ ] Phase F: Arduino スケッチ
- [ ] Phase G: CI/CD・リリース
- [ ] Phase H: 本番環境テスト

## 初期セットアップ

```bash
git clone https://github.com/onknk25/house-monitor.git
cd house-monitor
git submodule update --init --recursive
docker-compose up -d
```

## ライセンス
Private Project
