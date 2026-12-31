---
title: "演習 3 - Custom agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agent とは

GitHub Copilot の [custom agent][custom-agents-concept] を使うと、開発ワークフローの特定のタスクや分野に合わせた AI assistant を作成できます。リポジトリの `.github/agents` フォルダーにある Markdown file で agent を定義し、特定の作業をより効果的に実行するための専用 instruction、ベスト プラクティス、コーディング パターン、分野固有の知識を Copilot に提供できます。チームの専門知識を再利用できる agent にまとめられます。たとえば、[WCAG][wcag] への準拠を確認するアクセシビリティ agent、安全なコーディング プラクティスに従う security agent、一貫した test pattern を維持する testing agent などです。

Custom agent は、プロジェクトの `.github/agents` フォルダーまたは `~/.copilot/agents` に Markdown file として定義します。各 file には `name` と `description` を含む YAML frontmatter と、agent の動作、専門知識、instruction を記述する Markdown prompt が含まれます。

### Custom agent と agent skill の違い

Custom agent と [agent skill][agent-skills-concept] には重なる部分があります。どちらも主に Markdown file で定義され、AI が作業を行う方法を指定します。簡潔に言うと、**custom agent は作業者、skill はツール**です。

Custom agent は独自のコンテキスト ウィンドウを持ち、作業の一部として skill（ほかの agent も含む）を調整できます。このラボでは、アクセシビリティ custom agent がサイトをアクセシビリティ ガイドラインに照らしてレビューおよび更新します。その作業で、プル リクエスト workflow skill や、テストを実行および管理する skill を呼び出すこともできます。

> [!NOTE]
> Custom agent を作成する唯一の正しい方法はありません。AI のほかの活用方法と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習では、custom agent を使って次のことを行います。

- custom agent の定義方法を学びます。
- custom agent にタスクを割り当てます。

## シナリオ

Tailspin Toys は、視覚能力や好みに関係なく、すべてのユーザーがクラウドファンディング プラットフォームを利用できるように取り組んでいます。現在のダーク テーマでは、テキストと背景色のコントラストが十分でなく、読みにくいという利用者からの意見がありました。このアクセシビリティ上の課題に対応するため、デザイン チームはユーザーが切り替えられる高コントラスト モードを求めています。

アクセシビリティは重要なため、custom agent を使って機能をできるだけ早く作成します。

## アクセシビリティ custom agent を確認する

アクセシビリティ用の custom agent はすでに作成されています。Copilot を案内する内容を確認しましょう。

Codespace に戻り、アクセシビリティ custom agent file を確認します。

1. `.github/agents/accessibility.md` を開きます。
2. 必須の `name` と `description` が YAML frontmatter にあることを確認します。

> [!CAUTION]
> Custom agent には、`name` と `description` を含む frontmatter が必要です。

3. 次に、アクセシブルな Web サイトのコードを生成する際の役割、アクセシビリティのベスト プラクティス、HTML、CSS、JavaScript のコード例、一般的な注意点を確認します。

## issue を作成して割り当てる

Mission control は、環境内のすべての agent を操作できる場所です。Copilot cloud agent にタスクを割り当て、進捗を監視し、案内を追加できます。高コントラスト モードの作成を Copilot に依頼します。

1. リポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、**Blank issue** を選びます。
4. **Title** に `Add high contrast mode to website` と入力します。
5. **Description** に次の内容を入力します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

6. **Create** を選択して issue を作成します。
7. 右側の **Assign to Copilot** を選択します。
8. 一覧から **Accessibility agent** を選択します。

   ![Accessibility agent を選択した cloud agent の割り当て画面](../../../_images/ex5-select-custom-agent.png)

9. **Assign** を選択します。

Copilot はバックグラウンドで作業を開始します。

## まとめと次のステップ

[custom agent][custom-agents] は、特定のタスクや分野向けに調整された専門の AI assistant です。チームの専門知識や標準を再利用できる agent にまとめる方法を学びました。

この演習では、次のことを行いました。

- custom agent の定義方法を学びました。
- custom agent にタスクを割り当てました。

Copilot が高コントラスト モードを実装している間に、[mission control から agent session を監視して案内します][next-lesson]。

## リソース

- [Custom agent について][custom-agents]
- [組織で custom agent を使う準備][org-custom-agents]
- [Enterprise で custom agent を使う準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: Agent を監視および管理する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
