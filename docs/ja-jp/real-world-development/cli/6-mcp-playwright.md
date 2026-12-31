---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI の Playwright MCP を確認または設定し、ブラウザーでフィルタリング機能を調べます。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くこと以外にも、データや外部サービスの扱い、Copilot が利用できる自動化の追加などが必要です。MCP server を使うと、Copilot CLI に組み込まれた機能を拡張して、ツールやサービスを利用できます。

このレッスンでは、次のことを行います。

- Model Context Protocol (MCP) とは何か、Copilot CLI がどう使うかを理解します。
- Playwright MCP server がまだ使えない場合は追加します。
- エージェントにブラウザーを操作させ、フィルタリング機能を調べます。

## シナリオ

単体テストや end-to-end test は重要ですが、UI の変更を検証するには実際に UI を操作する必要があります。Copilot がユーザーのように開発中の Web サイトを操作できるようにし、変更が想定どおりに動くかを確認します。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI agent が外部ツールやサービスと通信する仕組みです。MCP を使うと、AI agent は外部ツールやサービスとリアルタイムに通信し、最新情報を取得したり、ユーザーに代わって操作したりできます。

これらのツールやリソースには、AI agent と外部ツールやサービスの橋渡しをする MCP server を通じてアクセスします。MCP server ごとに、AI agent が利用できるツールやリソースのセットが定義されています。

よく使われる MCP server の例を紹介します。

- **[GitHub MCP Server][github-mcp]**: GitHub repository、issue、プル リクエストを管理する API を利用できます。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ったブラウザー自動化を利用できます。

ほかにも多くの MCP server が公開されています。GitHub の [MCP registry][mcp-registry] から、エコシステム内のプロジェクトを探したり貢献したりできます。

> [!CAUTION]
> MCP server は、プロジェクトのほかの依存関係と同じように扱ってください。使用前にソース コードを確認し、公開者を検証して、セキュリティへの影響を検討します。

## Playwright MCP server を追加する

Playwright MCP server がまだ利用できない場合は追加し、Copilot がユーザーのように Web サイトを操作できるようにします。

> [!NOTE]
> Copilot CLI に Playwright MCP がすでに設定されている場合は、セットアップ手順を省略して次のセクションに進んでください。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを入力し、MCP server の追加画面を開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` と入力し、<kbd>Tab</kbd> を押します。
4. <kbd>Enter</kbd> を押して server の種類として **STDIO** を選択し、<kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次のコマンドを貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して、新しい MCP server を保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを閉じます。

## Playwright で機能を調べるよう Copilot に依頼する

前の手順では機能が想定どおりに動くか手動で確認しました。次は Copilot で利用できる Playwright MCP server を使って同じ確認を行います。

1. 次のプロンプトを使って、Playwright MCP server で機能を検証するよう Copilot に依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 通常、Copilot は指示しなくても MCP server を使う方法を判断します。ただし、使用してほしい server がわかっている場合は、そのことを明示するとよいでしょう。適切なツールが選ばれやすくなり、結果の一貫性が向上します。

2. Copilot がブラウザーで機能を確認するために実行する手順を見ます。
3. レポートを読み、すべて想定どおりに動作することを確認します。

Copilot はサーバーを起動し、Playwright で Web サイトを操作してからサーバーを停止し、結果を報告します。

## まとめと次のステップ

Copilot CLI から Playwright MCP server を使い、実際のブラウザーで機能を調べました。今回行ったことは次のとおりです。

- Model Context Protocol (MCP) とは何か、Copilot CLI がどう使うかを学びました。
- Playwright MCP server が未設定の場合に追加しました。
- エージェントにブラウザーを操作させ、機能を調べました。

次は、skill とブラウザー ツールを専門の役割に組み合わせる [QA custom agent を作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP server を追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
