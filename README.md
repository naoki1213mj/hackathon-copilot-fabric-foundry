# 🚀 Azure Agentic AI Hackathon - Fabric + Foundry Configuration

[![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoft-azure&logoColor=white)](https://azure.microsoft.com)
[![Fabric](https://img.shields.io/badge/Microsoft%20Fabric-742774?logo=microsoft&logoColor=white)](https://www.microsoft.com/microsoft-fabric)
[![CAF](https://img.shields.io/badge/Azure%20CAF-Compliant-blue)](https://learn.microsoft.com/azure/cloud-adoption-framework/)

> **GitHub Copilot Enterprise 設定パック** for [microsoft/agentic-applications-for-unified-data-foundation-solution-accelerator](https://github.com/microsoft/agentic-applications-for-unified-data-foundation-solution-accelerator)

---

## 📋 概要

このリポジトリは、Microsoft 公式 Solution Accelerator と組み合わせて使用する GitHub Copilot 設定パックです。

### 技術スタック

| Layer | Service |
|-------|---------|
| **Compute** | Azure Container Apps |
| **AI** | Microsoft Agent Framework + Foundry Agent Service |
| **Data** | Microsoft Fabric (SQL Database in Fabric) |
| **Deploy** | Azure Developer CLI (azd) |

---

## 🛠️ セットアップ

### Step 1: Solution Accelerator をクローン

```bash
git clone https://github.com/microsoft/agentic-applications-for-unified-data-foundation-solution-accelerator.git
cd agentic-applications-for-unified-data-foundation-solution-accelerator
```

### Step 2: Copilot 設定パックをマージ

```bash
# この設定パックの .github/ をコピー
cp -r path/to/hackathon-copilot-fabric-foundry/.github/ .
cp path/to/hackathon-copilot-fabric-foundry/AGENTS.md .
cp path/to/hackathon-copilot-fabric-foundry/DEMO.md .
```

### Step 3: VS Code で開く

```bash
code .
```

### Step 4: Copilot Agent Mode 有効化

1. `Cmd/Ctrl + Shift + I` で Copilot Chat を開く
2. 「Agent」アイコンをクリック
3. 確認: `@workspace このリポジトリの設定について教えて`

### Step 5: デプロイ

```bash
azd auth login
azd up
```

---

## 📁 ファイル構成

```
.github/
├── copilot-instructions.md      # メイン設定
├── instructions/                # 6つの技術別ガイド
│   ├── container-apps.instructions.md
│   ├── agent-framework.instructions.md
│   ├── sql-database-fabric.instructions.md
│   ├── foundry-agent-service.instructions.md
│   ├── azd-deployment.instructions.md
│   └── python-api.instructions.md
├── prompts/                     # 7つのスラッシュコマンド
├── agents/                      # カスタムエージェント
├── chatmodes/                   # チャットモード
├── skills/                      # スキル定義
└── workflows/                   # GitHub Actions
```

---

## 🔧 スラッシュコマンド

| コマンド | 説明 |
|----------|------|
| `/setup-environment` | 開発環境セットアップ |
| `/customize-scenario` | 業界シナリオカスタマイズ |
| `/add-agent-tool` | Agent Tool 追加 |
| `/add-guardrails` | Guardrails 追加 |
| `/deploy-azd` | Azure デプロイ |
| `/final-check` | デモ前チェック |
| `/write-demo-story` | デモストーリー作成 |

---

## 🔗 参照

- [Solution Accelerator](https://github.com/microsoft/agentic-applications-for-unified-data-foundation-solution-accelerator)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Foundry Agent Service](https://learn.microsoft.com/azure/ai-foundry/agents/)
- [Microsoft Fabric](https://learn.microsoft.com/fabric/)

---

**Happy Hacking! 🎉**
