---
slug: ja-jp/real-world-development
title: "実践的な開発"
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成したアプリケーション、共有バックログを使って、ソフトウェア開発ライフサイクル全体で GitHub Copilot を活用します。変更の計画、コード作成、動作テスト、プル リクエストのレビュー、エージェントを使った作業管理を反復的に進めます。

## シナリオ

あなたは、開発者をテーマにしたボードゲームのクラウドファンディングを提供する架空の企業 Tailspin Toys に新しく加わった開発者です。チームのバックログは GitHub issue として登録済みで、すぐに作業を始められます。機能面ではフィルタリングやページネーション、品質面ではアクセシビリティやコーディング標準の改善などが含まれています。

## 作業環境を選択する

GitHub Copilot は、どの環境でも利用できます。開発スタイルに合った環境を選択してください。各ワークショップには個別のセットアップがあり、共通の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使います。Plan モードと Autopilot モード、instruction、skill、custom agent、Playwright MCP、Agent Merge、実用的な slash command を扱います。

### [GitHub Copilot app][app]

デスクトップ アプリでエージェント セッションを並行して実行し、セッション モードを切り替え、Canvas で共同作業し、GitHub issue とプル リクエストを管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub issue を非同期エージェントに割り当て、作業を案内し、進捗を確認し、作成されたプル リクエストをレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使います。エディターを離れずに、Copilot Chat の agent mode、MCP server、custom agent を活用します。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
