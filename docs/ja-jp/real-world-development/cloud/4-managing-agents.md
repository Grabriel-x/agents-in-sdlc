---
title: "演習 4 - Agent の監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent にユーザー体験の改善と機能追加に関する 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクの監視も重要です。

cloud agent に割り当てたタスクは、GitHub.com の [agents page][agents-page] など、さまざまなツールで管理できます。この mission control では、オープンなプル リクエスト (PR) があるすべての agent task を確認できます。実行された操作を調べ、進行中のセッションに案内を追加することもできます。

このレッスンでは、次のことを行います。

- agents page で cloud agent のタスクを監視します。
- 進行中のセッションに機能追加を依頼します。

## シナリオ

高コントラスト モードを作成するよう依頼したあと、チームはライト モードも追加するとよいことに気づきました。サイトのスタイルを更新して切り替え機能を追加しているので、一緒に実装するのが合理的です。高コントラストだけでなくライト モードも加えるよう、agent の作業を案内します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの状態を確認します。

1. [Copilot agents page](https://github.com/copilot/agents) に移動します。
2. メイン ペインと左側のペインに表示されたタスクの一覧を確認します。たとえば、コードのドキュメントの更新、ゲーム操作用 API の生成、Web サイトへの高コントラスト モードの追加などが表示されます。
3. 実行中のタスクを選び、Copilot が行った作業を確認します。リポジトリのチェックアウト、作業環境の作成、MCP server のセットアップ、タスクを完了するための各種操作などが表示されます。

> [!NOTE]
> 表示される手順は、Copilot の作業状態や採用した方法によって異なります。

4. 右側に表示される pull request (PR) ペインも確認します。ここから PR と変更ファイルを確認できます。

## Cloud agent に追加の指示を送る

進行中のタスクを確認したので、高コントラスト モードを実装している間にライト モードの切り替えも追加するよう Copilot に依頼します。

1. 高コントラスト モードの追加に関するセッションを選びます。表示されるタイトルは Copilot が使った名前や現在の作業状態によって異なります。

   ![mission control のアクセシビリティ session](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まるまで数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次の prompt を追加します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Copilot が作業中の agent task と、指示ダイアログを表示する画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押して prompt を送信します。
5. Copilot が prompt を受け取り、作業に組み込むことを確認します。

## Copilot の作業を待つ

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行中の手順が完了したあと、新しい依頼が作業に反映されます。

これにも数分かかります。その間に、これまで学んだ内容を振り返ってください。

## まとめと次のステップ

Copilot agents page を使って、cloud agent のタスクを監視し、案内する方法を学びました。mission control では、進行中または完了したタスクを追跡し、作業をレビューし、進行中のタスクに追加指示を送信できます。

このレッスンでは、次のことを行いました。

- mission control と agents page から cloud agent のタスクを監視しました。
- 進行中のセッションに追加機能を依頼しました。

Copilot がアクセシビリティ機能を完成させたら、[Copilot が作成したプル リクエストを反復的に改善します][next-lesson]。

## リソース

- [Copilot agents page][agents-page]
- [Custom agent について][custom-agents]

---

| [← 前のレッスン: Custom agent][previous-lesson] | [次のレッスン: Copilot の作業を改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
