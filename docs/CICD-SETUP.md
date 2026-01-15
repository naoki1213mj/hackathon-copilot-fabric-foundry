# CI/CD Setup Guide - DevSecOps パイプライン構築

> **Last Updated**: 2026/1/15

このガイドでは、GitHub Actions + Azure OIDC認証を使用したCI/CDパイプラインのセットアップ手順を説明します。

---

## 📋 目次

1. [概要](#概要)
2. [パイプライン構成](#パイプライン構成)
3. [Azure OIDC認証の設定](#azure-oidc認証の設定)
4. [GitHub設定](#github設定)
5. [ワークフロー詳細](#ワークフロー詳細)
6. [セキュリティスキャン](#セキュリティスキャン)
7. [運用手順](#運用手順)
8. [トラブルシューティング](#トラブルシューティング)

---

## 概要

### アーキテクチャ

```
Developer → GitHub PR → CI (lint/test) → Security Scan → Merge
                                                           ↓
                                                     Deploy (dev)
                                                           ↓
                                                      E2E Test
                                                           ↓
                                              手動トリガー or タグ
                                                           ↓
                                                  Deploy (staging)
                                                           ↓
                                                      承認待ち
                                                           ↓
                                                   Deploy (prod)
```

### 特徴

| 項目 | 説明 |
|------|------|
| **認証方式** | OIDC (シークレットレス) |
| **デプロイツール** | Azure Developer CLI (azd) |
| **セキュリティ** | Microsoft Security DevOps, Trivy, Gitleaks |
| **承認フロー** | GitHub Environments + Required Reviewers |

---

## パイプライン構成

### ワークフロー一覧

| ファイル | トリガー | 目的 |
|----------|----------|------|
| `ci.yml` | PR, develop push | Lint, Test, Build |
| `deploy.yml` | main push | dev環境デプロイ |
| `deploy-prod.yml` | タグ, 手動 | staging/prod デプロイ |
| `security-scan.yml` | main/develop push, 週次 | セキュリティスキャン |
| `e2e-test.yml` | deploy後, 手動 | E2Eテスト |

### ブランチ戦略

```
feature/* → develop → main → v* (tag)
     ↓         ↓        ↓       ↓
    CI       CI+Dev   Dev    Prod
```

---

## Azure OIDC認証の設定

### Step 1: アプリ登録の作成

```bash
# Azure CLIでログイン
az login

# アプリ登録を作成
APP_NAME="hackathon-github-oidc"
az ad app create --display-name "$APP_NAME"

# appIdを取得
APP_ID=$(az ad app list --display-name "$APP_NAME" --query "[0].appId" -o tsv)
echo "APP_ID: $APP_ID"

# サービスプリンシパルを作成
az ad sp create --id $APP_ID
```

### Step 2: Federated Credentialの追加

```bash
# 変数設定（実際の値に置換）
GITHUB_ORG="naoki1213mj"
GITHUB_REPO="hackathon-copilot-fabric-foundry"

# mainブランチ用
az ad app federated-credential create \
  --id $APP_ID \
  --parameters "{
    \"name\": \"github-main\",
    \"issuer\": \"https://token.actions.githubusercontent.com\",
    \"subject\": \"repo:${GITHUB_ORG}/${GITHUB_REPO}:ref:refs/heads/main\",
    \"audiences\": [\"api://AzureADTokenExchange\"]
  }"

# develop ブランチ用
az ad app federated-credential create \
  --id $APP_ID \
  --parameters "{
    \"name\": \"github-develop\",
    \"issuer\": \"https://token.actions.githubusercontent.com\",
    \"subject\": \"repo:${GITHUB_ORG}/${GITHUB_REPO}:ref:refs/heads/develop\",
    \"audiences\": [\"api://AzureADTokenExchange\"]
  }"

# staging環境用
az ad app federated-credential create \
  --id $APP_ID \
  --parameters "{
    \"name\": \"github-env-staging\",
    \"issuer\": \"https://token.actions.githubusercontent.com\",
    \"subject\": \"repo:${GITHUB_ORG}/${GITHUB_REPO}:environment:staging\",
    \"audiences\": [\"api://AzureADTokenExchange\"]
  }"

# prod環境用
az ad app federated-credential create \
  --id $APP_ID \
  --parameters "{
    \"name\": \"github-env-prod\",
    \"issuer\": \"https://token.actions.githubusercontent.com\",
    \"subject\": \"repo:${GITHUB_ORG}/${GITHUB_REPO}:environment:prod\",
    \"audiences\": [\"api://AzureADTokenExchange\"]
  }"

# PR用（オプション）
az ad app federated-credential create \
  --id $APP_ID \
  --parameters "{
    \"name\": \"github-pr\",
    \"issuer\": \"https://token.actions.githubusercontent.com\",
    \"subject\": \"repo:${GITHUB_ORG}/${GITHUB_REPO}:pull_request\",
    \"audiences\": [\"api://AzureADTokenExchange\"]
  }"
```

### Step 3: ロール割り当て

```bash
SUBSCRIPTION_ID=$(az account show --query id -o tsv)

# サブスクリプションレベルのContributor（本番用）
az role assignment create \
  --assignee $APP_ID \
  --role "Contributor" \
  --scope "/subscriptions/$SUBSCRIPTION_ID"

# Azure OpenAI権限
az role assignment create \
  --assignee $APP_ID \
  --role "Cognitive Services OpenAI User" \
  --scope "/subscriptions/$SUBSCRIPTION_ID"

# リソースグループ限定の場合（よりセキュア）
# RG_NAME="rg-aiagent-prod-jpe"
# az role assignment create \
#   --assignee $APP_ID \
#   --role "Contributor" \
#   --scope "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/$RG_NAME"
```

### Step 4: 確認

```bash
# 作成された設定を確認
az ad app federated-credential list --id $APP_ID --output table

# ロール割り当てを確認
az role assignment list --assignee $APP_ID --output table
```

---

## GitHub設定

### Variables の設定

リポジトリ Settings > Secrets and variables > Actions > Variables

| Name | Value | 取得方法 |
|------|-------|----------|
| `AZURE_CLIENT_ID` | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` | `az ad app list --display-name "hackathon-github-oidc" --query "[0].appId" -o tsv` |
| `AZURE_TENANT_ID` | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` | `az account show --query tenantId -o tsv` |
| `AZURE_SUBSCRIPTION_ID` | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` | `az account show --query id -o tsv` |

### Environments の設定

リポジトリ Settings > Environments

#### dev
- Protection rules: なし

#### staging
- Protection rules:
  - ✅ Required reviewers: 1名
  - Reviewers: (チームメンバーを追加)

#### prod
- Protection rules:
  - ✅ Required reviewers: 2名
  - Reviewers: (チームリーダー等を追加)
  - ⏱️ Wait timer: 15 minutes (オプション)

---

## ワークフロー詳細

### ci.yml - PRチェック

```yaml
on:
  pull_request:
    branches: [main, develop]

jobs:
  python-check:   # Ruff lint + pytest
  frontend-check: # npm lint + build
  infra-check:    # Bicep validation
```

### deploy.yml - 開発環境デプロイ

```yaml
on:
  push:
    branches: [main]

jobs:
  deploy:
    # OIDC認証 → azd up
```

### deploy-prod.yml - 本番デプロイ

```yaml
on:
  push:
    tags: ['v*']
  workflow_dispatch:
    inputs:
      environment: [staging, prod]
      confirm: "deploy"  # prod確認用

jobs:
  validate:        # 環境判定
  build:           # ビルド・テスト
  security:        # セキュリティスキャン
  deploy-staging:  # staging デプロイ
  deploy-prod:     # prod デプロイ (承認後)
```

---

## セキュリティスキャン

### スキャンツール一覧

| ツール | 対象 | 検出内容 |
|--------|------|----------|
| Bandit | Python | セキュリティ問題 |
| ESLint | JavaScript | コード品質・セキュリティ |
| Trivy | コンテナ | 脆弱性 |
| Terrascan | IaC (Bicep) | 設定ミス |
| pip-audit | Python依存関係 | 既知の脆弱性 |
| npm audit | Node依存関係 | 既知の脆弱性 |
| Gitleaks | Git履歴 | シークレット漏洩 |
| Checkov | Bicep/ARM | IaCセキュリティ |

### 結果の確認

1. **GitHub Security タブ**: Code scanning alerts
2. **Actions Summary**: 各ワークフローのサマリー
3. **PR コメント**: 重要な問題はPRにコメント

---

## 運用手順

### 日常の開発フロー

```bash
# 1. feature ブランチ作成
git checkout -b feature/new-feature

# 2. 開発・コミット
git add .
git commit -m "feat: add new feature"
git push origin feature/new-feature

# 3. PR作成
gh pr create --title "Add new feature" --body "Description"

# 4. CI確認 → レビュー → マージ

# 5. main → dev自動デプロイ
```

### 本番リリース

```bash
# Option A: タグでリリース
git tag v1.0.0
git push origin v1.0.0
# → 自動でstaging → (承認) → prod

# Option B: 手動トリガー
gh workflow run deploy-prod.yml -f environment=prod -f confirm=deploy
```

### ロールバック

```bash
# 前のバージョンに戻す
git checkout v0.9.0
azd up --no-prompt
```

---

## トラブルシューティング

### OIDC認証エラー

**症状**: `AADSTS700024: Client assertion is not within its valid time range`

**原因**: Federated Credentialの`subject`が一致していない

**解決**:
```bash
# 現在の設定を確認
az ad app federated-credential list --id $APP_ID

# subjectを確認
# - ブランチ: repo:OWNER/REPO:ref:refs/heads/BRANCH
# - 環境: repo:OWNER/REPO:environment:ENV_NAME
```

### azd up タイムアウト

**症状**: デプロイが30分以上かかって失敗

**解決**:
```yaml
- name: Deploy
  run: azd up --no-prompt
  timeout-minutes: 45  # タイムアウト延長
```

### Security スキャンが失敗

**症状**: SARIF アップロードエラー

**解決**:
```yaml
permissions:
  security-events: write  # 必須
```

### 承認が通らない

**症状**: prod デプロイが承認待ちのまま

**確認**:
1. Settings > Environments > prod > Required reviewers が設定されているか
2. 指定されたレビュアーがPending deploymentsを確認しているか

---

## チェックリスト

### 初期セットアップ

- [ ] Azure アプリ登録作成
- [ ] Federated Credential追加（main, develop, staging, prod, PR）
- [ ] ロール割り当て（Contributor, OpenAI User）
- [ ] GitHub Variables設定（3つ）
- [ ] GitHub Environments作成（dev, staging, prod）
- [ ] ワークフローファイルをリポジトリに追加

### 動作確認

- [ ] PRでci.ymlが動作
- [ ] mainプッシュでdeploy.ymlが動作
- [ ] security-scan.ymlでセキュリティタブに結果表示
- [ ] deploy-prod.ymlで承認フローが動作

---

## 参考リンク

| リソース | URL |
|----------|-----|
| GitHub Actions | https://docs.github.com/en/actions |
| Azure OIDC | https://learn.microsoft.com/azure/developer/github/connect-from-azure |
| azd | https://learn.microsoft.com/azure/developer/azure-developer-cli/ |
| Microsoft Security DevOps | https://learn.microsoft.com/azure/defender-for-cloud/github-action |
| Trivy | https://aquasecurity.github.io/trivy/ |
