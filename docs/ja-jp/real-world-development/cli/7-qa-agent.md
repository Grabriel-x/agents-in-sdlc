---
title: "レッスン 7 - QA agent を作成して使う"
description: "issue の要件、quality-checks skill、Playwright MCP を組み合わせた QA custom agent を作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill を使って自動チェックを実行し、Playwright MCP でブラウザー上のフィルタリングを確認しました。これらを明確に定義された QA プロセスを持つ custom agent に組み合わせます。

このレッスンでは、次のことを行います。

- custom agent が instruction、skill、MCP tool とどのように連携するかを確認します。
- 再利用可能な品質保証 profile を作成して確認します。
- QA agent を選択し、フィルタリング issue に照らして結果をレビューします。

## シナリオ

Tailspin Toys では、プル リクエスト (PR) を作成する前に、要件、コード品質、自動チェック、テスト カバレッジ、ブラウザーでの動作を一貫して確認する必要があります。custom agent を使うと、この QA プロセスを調整して再利用可能なレポートを作成できます。

## Custom agent とは

Custom agent は、Markdown profile で定義する Copilot の専門的な役割です。profile には、agent の目的、instruction、使用できる tool を記載します。このワークショップでは、`.github/agents/qa.agent.md` に QA 役割を定義して、Copilot CLI で選択します。

これまでに利用したカスタマイズは、それぞれ異なる役割を持ちます。リポジトリの instruction はチームの標準を説明します。`quality-checks` skill は繰り返し使えるチェックをまとめます。Playwright MCP はブラウザー ツールを提供します。QA profile はこれらの機能を使って要件を評価し、結果を報告する方法を Copilot に伝えます。これらを置き換えるものではなく、別の会話も必要ありません。

## QA profile を作成する

機能の PR を作成する前に、再利用可能な QA profile を Copilot に作成してもらいます。この profile では、実行するチェックと守るべき範囲の両方を定義します。

1. Codespace に戻り、フィルタリングの会話が Interactive モードになっていることを確認します。
2. 既定の agent に、次の custom agent を作成するよう依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Profile を確認する

agent を使用する前に、Copilot が意図した QA ワークフローと制限を profile に設定したことを確認します。これにより、検証だけを依頼したのに不完全または範囲が広すぎる agent がコードを変更することを防げます。

1. `/diff` を実行し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は省略可能ですが、含めると agent の表示名が明確になります。
3. profile の instruction を読み、QA が要件から確認を始め、リポジトリの instruction に従い、`quality-checks` skill と Playwright MCP を使うことを確認します。
4. QA が根拠を添えて結果を報告し、実装コードを変更する前に確認を求め、commit やプル リクエストの作成を行わないことを確認します。
5. これらの役割や制限が抜けている場合は、続行する前に既定の agent に修正を依頼します。

## issue に対して QA を実行する

Copilot CLI は会話の開始時にプロジェクトの agent を読み込みます。profile を作成したあと、同じフィルタリングの会話を再開し、QA を選択します。これにより、すでに会話にある issue と計画を利用できます。

1. 次の prompt を使って agent を有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> agent を作成した直後は、利用可能な agent の一覧に表示されない場合があります。コマンドを実行すると有効化できます。

2. 次の prompt で、機能をレビューするよう QA agent に依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent が作業を開始します。
4. 完了したら、レポートを確認します。

## まとめと次のステップ

再利用可能な専門的役割を追加し、その作業をレビューしました。このレッスンでは、次のことを行いました。

- custom agent が instruction、skill、MCP tool とどう連携するかを確認しました。
- 再利用可能な品質保証 profile を作成して確認しました。
- QA agent を選択し、issue に照らして機能をレビューしました。

実装、skill の更新、QA profile、テスト、検証レポートがそろいました。次は、これらを[機能 PR にまとめ、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用 custom agent を作成する][create-agents]
- [Custom agent の設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
