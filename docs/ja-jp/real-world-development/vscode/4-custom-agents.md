---
title: "演習 4 - Custom agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agent とは

GitHub Copilot の [custom agent][custom-agents-concept] を使うと、開発ワークフローにおける特定のタスクや分野に合わせた AI assistant を作成できます。リポジトリの `.github/agents` folder にある Markdown file で agent を定義し、特定の作業をより効果的に実行するための専用 instruction、ベスト プラクティス、コーディング パターン、分野固有の知識を Copilot に提供します。たとえば、[WCAG][wcag] への準拠を確認するアクセシビリティ agent、安全なコーディング プラクティスに従う security agent、一貫した test pattern を維持する testing agent など、チームの専門知識を再利用可能な agent にできます。

Custom agent は、プロジェクトの `.github/agents` folder またはグローバルの `~/.copilot/agents` にある Markdown file で定義します。各 file には `name` と `description` を含む YAML frontmatter と、agent の動作、専門知識、instruction を定義する Markdown prompt が必要です。

### Custom agent と agent skill の比較

Custom agent と [agent skill][agent-skills-concept]には共通点があります。どちらも主に Markdown file で定義し、AI に操作の実行方法を伝えます。分かりやすく言えば、**custom agent は作業者、skill はツール**です。

Custom agent は独自の context window を持ち、作業の一環として skill やほかの agent を調整します。この演習では、アクセシビリティ custom agent がアクセシビリティ ガイドラインに照らしてサイトをレビューおよび更新します。その作業で、プル リクエスト workflow skill や、テストを実行および管理する skill を使うこともできます。

> [!NOTE]
> Custom agent を作成する唯一の正しい方法はありません。AI のほかの活用と同様、使用する環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みに関係なく、すべてのユーザーがクラウドファンディング プラットフォームを利用できるように取り組んでいます。現在のダーク テーマは、テキストと背景色のコントラストが不十分で読みにくいという意見が利用者から寄せられています。このアクセシビリティ上の課題に対応するため、デザイン チームはユーザーがオン・オフを切り替えられる高コントラスト モードを求めています。

アクセシビリティは重要です。custom agent を使って、この機能を速やかに実装します。

この演習では、次のことを行います。

- 既存のアクセシビリティ custom agent を確認します。
- Copilot Chat でアクセシビリティ agent を使い、高コントラスト モードを実装します。

## アクセシビリティ custom agent を確認する

アクセシビリティ用の custom agent はすでに作成されています。Copilot を案内する内容を確認しましょう。

Codespace に戻り、ターミナルで `main` から新しいアクセシビリティ用ブランチを作成します。Exercise 3 のフィルタリング PR とは分けて作業します。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. YAML frontmatter に `name` と `description` があることを確認します。

> [!CAUTION]
> Custom agent には `name` と `description` を含む frontmatter が必要です。

3. アクセシブルな Web サイトのコードを生成する際の役割、アクセシビリティのベスト プラクティス、HTML、CSS、JavaScript の例、一般的な注意点を確認します。

## Copilot Chat で custom agent を使う

VS Code は `.github/agents` で定義された各 custom agent を Copilot Chat view の下部にある agent dropdown に表示します。custom agent を選択すると、その agent の instruction と tool に合わせて chat session が設定されます。

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat panel を開き、**New Chat** を選んで新しい会話を始めます。モードとモデルの選択方法は各手順で説明します。

1. Chat view の agent dropdown で **Agent** を選択します (まだ選択されていない場合)。

   ![Chat view の agent picker](../../../_images/shared-chat-mode-selector.png)

2. Chat view の下部にある agent dropdown を選択します。既定では、現在の agent として **default** が表示されます。
3. 利用可能な agent の一覧から **Accessibility agent** を選択します。
4. 次の prompt をアクセシビリティ agent に送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat が codebase を調べ、変更を提案して、プロジェクト file を編集します。編集内容は file path とレビュー可能な差分とともに chat 内に表示されます。
6. agent が変更した file が増えると、**Files changed** の表示も更新されます。

> [!NOTE]
> この処理には数分かかる場合があります。Copilot は Astro component、CSS、関連 test など、repository 内の既存 file を実際に変更しています。

次の演習では、進行中の作業をレビューし、方向付けします。

## まとめと次のステップ

GitHub Copilot の [custom agent][custom-agents] は、特定のタスクや分野に合わせた専門 AI assistant です。チームの専門知識と標準を、Copilot の作業を案内する再利用可能な agent にまとめられます。

この演習では、次のことを行いました。

- custom agent の定義方法を確認しました。
- Copilot Chat の agent mode で custom agent を使用しました。

次は、[agent の作業を監視して案内します][next-lesson]。変更を確認し、同じ session にライト モードの切り替えを追加します。

## リソース

- [Custom agent について][custom-agents]
- [IDE で custom agent を作成する][creating-custom-agents-ide]
- [VS Code の custom agent][custom-agents-vscode]
- [Custom agent の設定][custom-agents-config]
- [awesome-copilot の custom agent][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP server で機能をテストする][previous-lesson] | [次のレッスン: Agent の監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
