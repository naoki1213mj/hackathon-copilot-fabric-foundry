# ASSUMPTIONS.md - 前提条件

## 環境前提

- Azure サブスクリプション（Contributor以上）
- Microsoft Fabric F2 Capacity 以上
- Azure OpenAI アクセス承認済み
- GitHub Copilot Enterprise

## ツール前提

- Azure CLI 2.60+
- Azure Developer CLI (azd) 1.21+
- Docker
- Python 3.11+
- Node.js 18+

## Solution Accelerator 前提

- [microsoft/agentic-applications-for-unified-data-foundation-solution-accelerator](https://github.com/microsoft/agentic-applications-for-unified-data-foundation-solution-accelerator) をベースとして使用

## セキュリティ前提

- 認証: Entra ID + Managed Identity
- 認可: RBAC（最小権限）
- 通信: TLS 1.3
