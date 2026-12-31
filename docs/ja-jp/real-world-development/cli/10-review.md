---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプル リクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連の作業を進めました。具体的には、次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを調べ、登録済みのフィルタリング issue を見つけました。
- 星評価を追加し、転送したブラウザーで変更を確認して、最初のプル リクエスト (PR) を手動でマージしました。
- フィルタリング issue から作業を始め、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- custom instruction でエージェントを案内し、既存の `quality-checks` skill をカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) server を追加し、実際のブラウザーでフィルタリングを調べました。
- Quality assurance (QA) custom agent を作成して選択し、要件、カバレッジ、skill の結果、ブラウザーでの確認結果を評価しました。
- フィルタリングの変更全体をレビューし、Agent Merge にフィルタリング PR の処理を許可しました。
- コンテキスト、モデル、共有、任意の cloud 委任に使う slash command を確認しました。

## リリースした内容

このワークショップには、更新済み `main` ブランチから作成した、2 つの PR の節目があります。

1. **星評価:** 既存の `starRating` と、評価がない場合の表示をゲーム カードに追加します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` のレポート形式を変更します。QA profile と関連するテストも含みます。

フィルタリングを計画してから PR を作成するまで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、作業を 1 つの PR にまとめています。

## 異なる種類の検証

自動テスト、自分で行うブラウザー確認、MCP を通じた Copilot のブラウザー操作でコードを検証しました。`quality-checks` skill は単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA agent は要件とテスト カバレッジのレビューと、これらの結果をまとめました。

追加のテストは、実際の不足を補う必要があります。QA の実行で新しいテストが不要な場合もあります。マージを許可する前にコードと根拠を確認し、変更後は影響を受けた検証結果を更新してください。

## ベスト プラクティス

Copilot に渡すコンテキストとツールは、その作業に影響します。このワークショップでは instruction を更新し、skill をカスタマイズし、QA profile を作成し、MCP server を設定しました。これらのカスタマイズは複数の会話で再利用し、チームの必要に応じて調整できます。instruction は標準を、skill は繰り返し実行するタスクを、custom agent は専門的な役割を、MCP server は外部ツールとの接続を定義します。エージェントの要約だけでなく、実際の変更と tool の結果を確認してください。

タスクに合った **モードとモデル** を選択します。アプローチの検討には **Plan**、対象を絞った変更を対話しながら進めるには **Interactive**、範囲が明確なタスクには **Autopilot** を使用できます。定型的な変更には高速なモデル、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同じくらい、コンテキストも重要です。何を、なぜ、どのように作るかを明確に伝えると、結果が大きく変わります。

## さらに確認する

中心的なワークフローを完了しました。Copilot CLI には、ほかにも次のような機能があります。

- `/review` で code review agent に変更を分析させます。
- `/rubber-duck` で問題を説明し、別の視点を得ます。
- `/fleet` で独立したサブタスクを並列に調整します。
- `/worktree` で別タスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを送信します。

## 次のステップ

どのツールも、使い続けることが上達への近道です。業務コードや趣味のコード、長年作りたいと思っていた小さなアプリなどで試してください。学んだことをチームと共有し、ほかのメンバーからも学びましょう。ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張するには、[Foundry Backer Concierge のオプション シリーズ][foundry]に進みます。ほかの環境と比較する場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプル リクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
