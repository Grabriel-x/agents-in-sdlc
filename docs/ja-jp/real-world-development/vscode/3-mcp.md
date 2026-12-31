---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: Custom agent →][next-lesson]

Agent mode でフィルタリング機能を作成しました。プル リクエストを開く前に、ブラウザーで実際に動くことを確認します。自分でアプリを操作する代わりに **Playwright MCP server** を接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と、MCP server が Copilot に tool を追加する方法を学びます。
- Playwright MCP server を workspace に追加します。
- Copilot にブラウザーでフィルタリング機能を手動テストするよう依頼します。
- ブランチを公開し、フィルタリングの PR を作成します。

## Model Context Protocol (MCP) とは

Agent mode は、エディターの外にあるツールを利用できると、さらに強力になります。Copilot がそれを実現する方法が Model Context Protocol (MCP) です。MCP は、agent が外部ツールやサービスと通信するための標準です。

![agent mode の内部と、MCP server や VS Code extension が提供する tool を含む context、LLM、tool の相互作用を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI agent が外部ツールやサービスと通信する方法を提供します。MCP を利用すると、resource から最新情報にアクセスしたり、tool を使ってユーザーの代わりに操作したりできます。

これらの tool と resource には、AI agent と外部ツールやサービスの間を仲介する MCP server を通じてアクセスします。MCP server は、AI agent と外部 tool (既存の API や NPM package のようなローカル tool など) の通信を管理します。MCP server ごとに、AI agent が利用できる tool と resource のセットが異なります。

よく使われる MCP server の例を紹介します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub repository、issue、プル リクエストを管理する API を提供します。AI agent は repository の作成や更新、issue とプル リクエストの管理などを行えます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化を提供します。Web ページへの移動、フォーム入力、ボタン選択などを AI agent が行えます。

ほかにも、さまざまな tool や resource にアクセスする MCP server があります。GitHub はエコシステムへの貢献と発見を促進するため、[MCP registry](https://github.com/mcp) を提供しています。

> [!CAUTION]
> セキュリティの観点から、MCP server はプロジェクトのほかの依存関係と同じように扱ってください。利用前にソース コードと公開者を確認し、セキュリティへの影響を検討します。信頼できる MCP server のみを使用し、機密リソースや操作へのアクセス許可には注意してください。

## MCP の設定を確認する

`.vscode/mcp.json` は、この VS Code workspace で使える MCP server を設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` server が設定されています。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この `github` entry はプロジェクト template に含まれています。そのため、前の演習で Copilot が issue のバックログを読み取れました。[remote GitHub MCP server][remote-github-mcp-server]を使用するので、ローカルへのインストールは不要です。VS Code は HTTP で接続し、Copilot が初めて tool を使うときに GitHub で認証します。

## Playwright MCP server を追加する

次に 2 つ目の server を追加します。[Playwright MCP server][playwright-mcp-server] により Copilot がブラウザーを操作できるようになります。機能のテストに適した server です。

1. `.vscode/mcp.json` の `github` の隣に `playwright` entry を追加し、次の内容にします。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. file を保存します。

remote の `github` server と異なり、`playwright` は **local** server です。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` flag により、ブラウザーを表示せずに Playwright を実行します。表示用のデスクトップがない Codespace では、この設定が必要です。

> [!NOTE]
> Tailspin Toys project は end-to-end test に Playwright を使うため、必要なブラウザーは通常すでにインストールされています。ブラウザーが見つからないと Copilot が報告した場合は、`npx playwright install chromium` を実行して再度試すよう依頼します。

## Server を起動して信頼する

VS Code は MCP server を**必要になったときに**起動します。Copilot が最初に server の tool を使うと、VS Code は server を起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` entry の上に **Start** action が表示されます。選択して server を起動し、設定が正しいことを確認します。
2. VS Code から server を信頼するか尋ねられたら、設定を確認して信頼し、起動します。

手動での起動は任意です。省略した場合は、次の手順で Copilot が tool を初めて使うときに VS Code が起動し、信頼を確認します。

## フィルタリング機能をテストする

[Playwright MCP server][playwright-mcp-server] を使うと、Copilot が実際のブラウザーを操作できます。自分でアプリを操作する代わりに、agent にページを開かせ、移動し、filter を適用して結果を読み上げてもらい、内容を要約できます。会話を続けたまま、機能が想定どおりに動くかをすばやく確認できます。

Playwright MCP server は screenshot ではなく、ページの [accessibility tree][playwright-mcp-server] を使います。そのため、agent は button、link、list item など、名前が付いた構造化要素を使って推論します。これは assistive technology の動作と同様であり、機能確認と合わせて基本的なアクセシビリティも確認できます。

server を接続しアプリを起動した状態で、フィルタリング機能を試すよう Copilot に依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server を通じてブラウザーを起動し、各手順を実行して結果を報告します。レポートを issue の受け入れ基準と比較します。問題がある場合は、プル リクエストを開く前に質問を続けるか、コードの修正を依頼します。

> [!NOTE]
> このテストでは、アプリが `http://localhost:4321` で起動している必要があります。dev server を停止している場合は、prompt を送信する前に再起動します。Copilot が Playwright MCP server を初めて使うときは、ブラウザーをダウンロードする場合があります。ブラウザーが見つからないと報告された場合は、`npx playwright install chromium` を実行して再度試すよう依頼してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプル リクエストを作成する

機能の動作を確認できたので、チームがレビューできるようにプル リクエスト (PR) を作成します。最初に `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** panel に移動し、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更を stage します。
3. **Sparkle** ボタンを使って commit message を生成します。

   ![変更されたファイルを表示する Source Control panel](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチを repository に push します。

## プル リクエストを作成する

github.com や GitHub command-line interface (CLI) など、複数の方法で PR を作成できます。ここでは GitHub Copilot に PR を作成してもらいます。関連する issue を探し、PR と結び付けられます。

1. Copilot Chat panel に移動し、**New Chat** を選んで新しい session を始めます。
2. Copilot が GitHub tool を使えるように、agent dropdown で **Agent** を選択します。
3. 次のように Copilot に依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 情報収集や操作の実行を許可するため、必要に応じて **Continue** を選択します。GitHub tool を初めて使うときは、GitHub への認証を求められる場合があります。画面の手順に従って許可してください。
5. Copilot が issue を検索し、該当するものを見つけて PR を作成する様子を確認します。
6. Copilot が作成した link を選び、PR をレビューします。ただし、まだ**マージしないでください**。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol (MCP) と、MCP server が Copilot に tool を追加する方法を学びました。
- Playwright MCP server を workspace に追加しました。
- ブラウザーでフィルタリング機能を手動テストしました。
- ブランチを公開し、フィルタリング作業の PR を作成しました。

MCP server を使って機能を**テスト**しましたが、MCP は Copilot を拡張する方法の 1 つにすぎません。次は、アクセシビリティのレビューなどに特化したタスクを効率化するため、[custom agent を作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
