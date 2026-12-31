---
title: "演習 2 - Copilot Agent mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの小さな変更でも、通常は複数ファイルの更新やテストの実行が必要です。開発者は関係するファイルを探して変更し、テストを実行し、問題をデバッグし、漏れていたファイルを見つけて再び変更します。

このような作業を支援するのが Copilot Agent mode です。

Copilot Agent mode は IDE 内でより自律的に動作します。既存のプロジェクト構造を調べ、必要な変更を行い、テストなどのタスクを実行して、見つかった問題を自動的に修正します。Agent mode を使ってサイトに機能を追加しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる体験を提供します。Agent mode は IDE 内で作業するため、すばやくフィードバックを得ながらやり取りできます。Cloud agent はチームの一員のように非同期で動作し、issue とプル リクエストを通じて連携します。

この演習では、次のことを学びます。

- Copilot Agent mode がプロジェクトを調査し、関連ファイルを特定して、複数ファイルにまたがる変更を行う方法。
- GitHub Copilot Agent mode で UI とデータ レイヤーにまたがる機能を実装する方法。
- コードベースにマージする前に、Copilot Agent mode が生成した変更とテストをレビューする方法。

## シナリオ

ゲーム一覧が増えてきたため、ユーザーがカテゴリと発行者でゲームを絞り込めるようにします。前の演習で publishers helper を作成しました。次は Copilot Agent mode で、残りのデータ レイヤー、UI、テストを完成させます。

## Tailspin Toys Web サイトを実行する

変更を始める前に、現在の機能を把握するため Tailspin Toys Web サイトを確認します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。ゲーム一覧を表示し、ゲーム詳細ページを表示します。サイト全体は Astro app 1 つで、ページは build 時に静的 HTML としてレンダリングされます。ページは frontmatter で Drizzle ORM を使ってローカル SQLite database に直接問い合わせます。別の backend API や client-side UI framework はありません。再利用可能なデータ アクセス helper は `src/lib/` に置き、必要な動作は標準 DOM API を使う小さな Astro `<script>` で追加します。

### Web サイトを起動する

`npm run dev` task を使うと、Astro dev server を起動できます。

1. 前の演習で `main` に戻っている状態で Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、ターミナルを開きます。
3. フィルタリング用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro dev server の準備ができると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くかどうかの dialog が表示されたら、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルの `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace で terminal の localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動で転送されます。これは Codespace 上で動作する Web server への private tunnel です。

### Web サイトを確認する

サイトを起動したら、現在の機能を確認します。

- **ホーム ページ**: タイトル、画像、説明が付いたボードゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行者、カテゴリなどの情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat panel を開き、**New Chat** を選択して新しい会話を開始します。モードとモデルの指定が必要な場合は各手順で説明します。

最初の実装は動作していますが、さらに機能を追加します。template から作成したプロジェクトには issue のバックログが自動で含まれています。Copilot に一覧を表示してもらいましょう。

1. Chat view の agent dropdown で **Agent** を選択します。Agent は複数ファイルにまたがる変更を自律的に計画および実装し、ターミナル command や tool を使えます。

   ![Chat view の agent picker](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨しているわけではありません。作成時には Claude Sonnet 4.5 を使いました。LLM は確率的に動作するため、表示される提案が例と異なる場合があります。これは正常です。

> [!NOTE]
> 確率的な動作のため、Copilot が別の MCP command を使う場合がありますが、タスクは完了できます。

3. 次の prompt を送信し、バックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. issue 一覧を取得する command の実行を許可するため **Continue** を選択します。
5. Copilot が生成した issue の一覧と優先順位を確認します。

## Instruction file を確認する

Copilot にコードを生成してもらう前に、コンテキストを与える instruction file を確認します。Web サイトへの機能追加の方法が書かれた [user interface (UI)][ui-instructions] file を使います。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加のガイダンスを確認します。アーキテクチャ、component の設計、テスト容易性、アクセシビリティに関する原則と、Astro、Tailwind CSS、Drizzle などの file 向け instruction へのリンクがあります。

> [!TIP]
> Instruction file から、ほかの instruction file やプロジェクト内の file を参照できます。パスはその instruction file からの相対パスです。これにより、ガイダンスを再利用したり、小さく管理しやすい単位に分けたり、例や template を示したりできます。

## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくとも次の 3 つの変更が必要です。

- データ レイヤー (`src/lib/`) に残りのフィルタリング ロジックを追加または調整する。
- フィルタリングの動作をテストする test を追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加する。

コードベースにマージする前にテストを実行し、成功する必要もあります。Copilot Agent mode に依頼してみましょう。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** を選択し、UI instruction file を追加します。

   ![UI instruction file を選択する画面](../../../_images/ex3-select-instructions-file.png)

3. Chat view の agent dropdown で **Agent** が選択されていることを確認します。

   ![Chat view の agent picker](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの関連 issue に基づいて機能を実装するよう、次の prompt を Copilot に送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、関係するデータ レイヤー、UI、テストの file を探して更新し、テストを実行します。

   ![Copilot がプロジェクト file を調査する画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、file の更新、テストなど複数のタスクを実行します。複雑さや codebase によって数分かかる場合があります。作業中にエディターに **Keep** と **Undo** が表示されます。Copilot が完了すると、すべての変更に対してどちらかを選択できます。作業中に選ぶ必要はありません。

7. Copilot に求められたら **Continue** を選択してテストを実行します。

   ![Copilot Chat でテスト実行の許可を求める dialog](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に処理が止まったり、一時的にテストが失敗したりする場合があります。Copilot はコード生成とテストを反復し、エラーがなくなるまで対応します。

   ![Copilot Agent mode の会話が完了した画面](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot やほかの AI tool が生成したコードは、必ずレビューしてください。

10. Web サイトを起動したブラウザーに戻り、新しい機能を確認します。
11. 動作とコードを確認したら、Copilot Chat window で **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent mode を使って、Tailspin Toys Web サイトに新しい機能を追加しました。次のことを学びました。

- GitHub Copilot Agent mode で UI とデータ レイヤーにまたがる機能を実装する方法。
- Agent mode がプロジェクトを調査し、関連 file を特定して複数 file を変更する方法。
- コードベースにマージする前に、生成された変更とテストをレビューする方法。

次は、[Playwright MCP server で機能をテストし][next-lesson]、プル リクエストを作成します。

### ボーナス演習 — ページネーションを実装する

ゲームが増えたら、ページネーションが必要になります。この演習で学んだことを使って、ページネーションを実装するよう Copilot に依頼してみましょう。

- 既存の instruction file を使うなど、ベスト プラクティスに従います。
- ページ サイズをユーザーが選べるようにするか、固定値にするかを検討します。
- 希望する実装に必要なガイダンスを prompt で伝えます。
- Copilot に変更を依頼してコンテキストを提供しながら、反復する場合があります。Copilot を使う開発では通常の進め方です。

## リソース

- [Copilot の ask、edit、agent mode: 各モードの動作と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
