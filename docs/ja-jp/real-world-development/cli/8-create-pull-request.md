---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルタリング、instruction、skill の更新、QA profile、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、instruction の更新、skill の更新、品質保証 (QA) profile、テストは、すべて 1 つのブランチに保存されています。まとめてレビューし、プル リクエストを作成しましょう。星評価の PR は手動でマージしましたが、今回は **Agent Merge** にマージ プロセスを管理させます。

> [!NOTE]
> 通常は、機能、instruction の更新、skill の更新、QA agent を複数の PR に分けます。このワークショップでは流れを簡潔にするため、フィルタリングと品質ワークフローを 1 つの会話とブランチにまとめています。

このレッスンでは、次のことを行います。

- Agent Merge と、マージ ライフサイクルを自動化する方法を学びます。
- 機能全体の変更と検証の根拠を確認します。
- フィルタリングの PR を作成します。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認します。

## シナリオ

フィルタリングの作業を通じて、Copilot で機能を計画、実装、検証しました。Tailspin Toys は、開発者がマージを許可する権限を保ちながら、PR の残りの作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、プル リクエストをマージするまでに必要な残りの作業を自動化します。有効にすると、Copilot は PR を妨げている問題に対処します。たとえば、失敗した継続的インテグレーション (CI) チェックを修正し、レビュー コメントに対応し、必要に応じて rebase します。その後、リポジトリで許可されていれば GitHub の auto-merge を有効にします。

これまでは **Merge pull request** を自分で選択していました。Agent Merge にその作業を任せることもできますが、有効にする前に内容を確認し、マージしてよい状態か判断してください。

## Agent Merge で PR を管理する

コードを作成したので、すべてをレビューし、PR を作成してから、残りの作業を Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力して agent ダイアログを開きます。
3. 一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` を実行して新しい PR を作成します。
5. `/pr agentmerge` を実行して Agent Merge を有効にします。
6. Copilot が PR の継続的インテグレーションを監視します。すべてのチェックが成功すると、マージが実行されます。
7. Copilot が「PR #14 was squash-merged successfully.」のようなメッセージを表示したことを確認します。

> [!IMPORTANT]
> Agent Merge は必須の承認、ブランチ保護、マージ キュー、リポジトリ設定、権限不足を回避しません。処理がブロックされた場合は、報告された理由を確認し、リポジトリで許可される場合はレビュー済みの PR を手動でマージします。

## まとめと次のステップ

コードの生成、テストと検証、プル リクエストの処理など、開発プロセスの複数の段階を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、マージ ライフサイクルを自動化する方法を学びました。
- 変更全体と検証の根拠を確認しました。
- フィルタリングの PR を作成しました。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認しました。

次は、コンテキスト、モデル、共有、任意のクラウド委任に使える [Copilot CLI の slash command][next-lesson] を確認します。

## リソース

- [Copilot CLI でプル リクエストを管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
