---
title: "演習 5 - Agent の監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom agent][previous-lesson] |
|:--|

GitHub Copilot を agent mode で使うと、codebase を調べ、変更を提案し、file を編集して command を実行します。VS Code の Copilot Chat では、tool call と file edit がリアルタイムに表示されます。差分をその場で確認して変更ごとに受け入れるか取り消すことができ、エディターを離れずに follow-up prompt で agent に指示を追加できます。

この演習では、次のことを行います。

- アクセシビリティ agent の作業をリアルタイムで監視します。
- 提案された file の編集をレビューして、受け入れます。
- 高コントラストに加えてライト モードの切り替えも追加するよう、セッション中に agent を案内します。

## シナリオ

[演習 4][previous-lesson]で使ったアクセシビリティ custom agent が、高コントラスト モードを実装しています。作業中に、既定テーマが暗すぎると感じるユーザー向けにライト モードの切り替えも追加してほしいと、デザイン チームから依頼されました。新しい会話を始めずに、既存の session に追加の作業を依頼します。

## Copilot の進捗を監視する

Copilot Chat view には、agent が調査した file、実行した command、提案した変更が表示されます。各 file の編集は差分と **Keep** / **Undo** の操作とともに chat 内に表示されます。

1. 演習 4 で使用した Copilot Chat view に戻ります。
2. agent が作業している間、chat をスクロールして各 tool call を確認します。file の読み込みや編集、実行を求める terminal command が表示されます。
3. agent が file の変更を提案すると、差分が chat 内に表示されます。
   - **Keep** を選択すると変更を受け入れます。
   - **Undo** を選択すると変更を取り消し、agent にもう一度試させます。
4. chat 上部の **Files changed** を開くと、この session で agent が変更した file の一覧を確認できます。

> [!NOTE]
> terminal command の実行などで tool の許可を求められると、agent は処理を一時停止して **Allow** prompt を表示します。内容を確認し、許可してもよい command のみ承認してください。

5. agent が高コントラスト モードを実装するまで待ちます。完了すると変更内容の概要が表示されます。

## Agent にライト モードを追加するよう依頼する

高コントラスト モードができたので、同じ会話にライト モードの切り替えも追加します。同じ chat session を続けるため、agent は前の作業で変更した component、スタイルの方針、local storage の使い方を把握しています。

1. Copilot Chat の入力欄で、次の follow-up prompt を送信します。

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. agent はすでに行った変更を調べ、ライト モードの追加を提案します。
3. 高コントラストのときと同じように、変更が届くたびにレビューします。各差分で **Keep** または **Undo** を使います。
4. agent の進め方が希望と異なる場合 (例: toggle UI を好まない方法でリファクタリングしようとする場合) は、chat 入力欄の隣にある **Stop** ボタンで停止し、補足の follow-up message を送信します。

> [!TIP]
> 作業中の session に指示を追加すると、最初からやり直すより速く調整できます。follow-up prompt を使って、変更を依頼したり (例: 「CSS を簡潔にし、selector の重複ではなく CSS variable を使ってください」)、方針を修正したり (例: 「3 つ目の toggle は追加せず、ライト モードを既存の設定 panel に統合してください」)、範囲を広げたり (例: 「両方の toggle にキーボード ショートカットも追加してください」) できます。

## 変更された file をレビューする

変更を commit する前に、agent が編集した file を確認します。

1. VS Code の **Source Control** view を開きます。
2. 変更された file の一覧を確認します。Astro component、スタイル、関連 test などが更新されています。
3. 変更 file をいくつか開き、差分を確認します。ARIA 属性、キーボード操作、セマンティック HTML、local storage による設定保存など、custom agent が示したアクセシビリティ パターンを確認します。
4. 内容に問題がなければ **Source Control** panel から stage して commit します。次のレッスンで公開します。

## まとめと次のステップ

Copilot Chat agent mode で進行中の session を監視し、案内しました。各 file の変更をその場で確認し、受け入れるか取り消し、コンテキストを維持したまま follow-up prompt で作業を拡張しました。

このレッスンでは、次のことを行いました。

- agent の作業をリアルタイムで監視しました。
- 個々の file の変更を受け入れ、または取り消しました。
- follow-up prompt でセッション中に agent を案内しました。

次のレッスンでは、アクセシビリティの作業をプル リクエストとして公開し、ラボで作成した変更を[レビューします][next-lesson]。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [Agent mode を使う][agent-mode]

---

| [← 前のレッスン: Custom agent][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
