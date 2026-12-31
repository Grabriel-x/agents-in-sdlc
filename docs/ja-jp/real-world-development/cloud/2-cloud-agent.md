---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom instruction][previous-lesson] |
|:--|

多くの組織が、未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能要望などの技術的負債を抱えています。GitHub Copilot cloud agent は、コードの更新や機能追加などを自律的に実行できます。作業が終わると、人間の開発者がレビューできる draft PR を作成します。これにより、面倒な作業を任せ、開発者はより大きな課題に集中できます。

この演習では Copilot cloud agent を使って、次のことを行います。

- コード生成の環境をカスタマイズします。
- 操作を安全に実行する方法を確認します。
- issue の範囲を明確に定める重要性を学びます。
- issue を Copilot に割り当てます。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。サイトの初期版を作成した開発者はドキュメントを残していません。まず、アプリケーションのエクスポート関数すべてに TSDoc doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示して、閲覧を続けられるようにします。まずは UX の受け入れテストに使える実装があればよく、優先度の高いほかの issue に遅れないようにします。

どちらも後回しになりやすいタスクです。Copilot cloud agent に割り当てると、開発者が別の作業を進めている間に非同期で処理できます。その後、作業に戻って Copilot の結果をレビューできます。

## GitHub Copilot cloud agent を使う

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドで作業できます。[GitHub issue を Copilot に割り当てる][assign-issue]など、複数の方法でタスクを依頼できます。割り当てると、Copilot は進捗を記録する draft pull request を作成し、環境を準備してタスクを開始します。作業中または完了後にセッションを確認できます。提案された解決策のレビュー準備が整うと、プル リクエストで通知されます。

## 範囲を明確にした instruction の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。単純に見える操作にも複雑さが伴うため、[cloud agent のタスク範囲を慎重に定めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階的に進め、学び、試し、調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリの custom instruction

前の演習では custom instruction と Copilot の案内方法を確認しました。custom instruction のハンズオンをすでに行った場合は、`.github/copilot-instructions.md` の効果を確認済みです。まだの場合は、cloud agent に作業を依頼する前に、このリポジトリに含まれる instruction file を読み取り専用で確認し、後からその影響を見つけられるようにします。

- `.github/copilot-instructions.md` を開き、特に TypeScript の規約と TSDoc doc comment の要件を定めた **Code standards** セクションを確認します。
- `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` frontmatter が `**/*.test.ts` ファイルに instruction を適用することを確認します。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てると、後の演習で TSDoc doc comment、TypeScript の規約、コメント ヘッダーが PR に反映されているか確認できます。

## Copilot cloud agent の開発環境をセットアップする

開発には通常、必要なツールや依存関係を利用できる環境とセットアップが必要です。Copilot にタスクを割り当てる場合も同じです。cloud agent は [GitHub Actions][github-actions] を使って作業環境を準備します。作業を始める前に実行する[特別なセットアップ ワークフロー][setup-workflow]を `.github/workflows/copilot-setup-steps.yml` に作成できます。これにより、必要な開発ツールや依存関係を利用できます。このラボでは、単一の Astro app に Node.js、プロジェクトの依存関係、end-to-end test 用のブラウザー、マイグレーションおよび seed 済みの SQLite database を利用できるよう、事前に設定されています。

```yaml
name: "Copilot Setup Steps"

# リポジトリの「Actions」タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 手順に必要な最小限の権限を設定します。Copilot は操作用に独自の token を受け取ります。
    permissions:
      # 依存関係のインストールなど、セットアップ手順で repository を clone する場合は `contents: read` 権限が必要です。clone しない場合は手順の完了後に Copilot が自動で clone します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / app のセットアップ - Node.js (app 全体は Astro + Drizzle/libSQL です)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # build と test で使えるように、ローカル SQLite database を migrate して seed します。
      - name: Set up the database
        run: npm run db:setup
```

通常の GitHub workflow と同じ形式ですが、主な点は次のとおりです。

- `copilot-setup-steps` という単一の job を含みます。GitHub Copilot がプル リクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` によって、リポジトリの **Actions** タブから手動実行できます。Copilot が使うまで待たずに workflow の動作をテストできます。

## ドキュメントを追加する

ドキュメントは重要ですが、情報が古かったり、まったくなかったりするプロジェクトもあります。このような技術的負債は放置されやすく、生産性を下げ、コードの保守や新しい開発者の参加を難しくします。Copilot はドキュメント作成を得意とするため、cloud agent に任せるのに適した issue です。バックグラウンドで必要なドキュメントを生成します。後の演習で結果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue の画面を開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当て画面を開きます。

   ![issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

   ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 作成された PR を開きます。タイトルは `[WIP]: Code lacks documentation` のようになります。新しい PR が表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後に Copilot が todo list を作成したことを確認します。

> [!NOTE]
> PR に Copilot の todo list が表示されるまで数分かかる場合があります。Copilot は環境（前述の workflow を含む）を作成し、プロジェクトを分析して、問題に取り組む方法を決めています。

13. todo list と、実行するタスクを確認します。
14. プル リクエストのタイムラインを下へスクロールし、Copilot が issue の作業を開始したことを確認します。
15. **View session** ボタンを選択します。

   ![Copilot session の表示](../../../_images/ex4-view-session.png)

16. ライブ セッションを読み、Copilot がコードを調査して状態を理解し、計画を決め、コードを作成する様子を確認します。

> [!CAUTION]
> 更新された状態を確認するには、ブラウザーを更新する必要がある場合があります。

Copilot cloud agent は非同期に作業するため、その間に別の作業を進められます。もう 1 つタスクを割り当て、アプリケーションの機能を作成する時間を有効に使います。

## ゲーム詳細ページに関連ゲームを追加する

cloud agent の利点の 1 つは、作業を分担できることです。デザイン チーム向けに関連ゲームを追加する作業は短時間で済むかもしれませんが、その時間を別のタスクに使うこともできます。cloud agent に依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択し、**Blank issue** を選びます。
4. **Title** に `Show related games on the game details page` と入力します。
5. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

6. **Create** を選択して issue を作成します。
7. 右側の **Assign to Copilot** を選択し、**Assign** を選択します。

   ![issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

その後、issue の最初のコメントに 👀 が表示されたら、Copilot が作業を開始した合図です。

![Copilot が issue に取り組んでいることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組みます。人間の開発者と同様に作業するため、完了まで監視し続ける必要はありません。後で結果をレビューできます。次は custom agent の作成と使用に進みます。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents]を使って、issue を Copilot に割り当て、非同期で実行できることを確認しました。技術的負債の解消、新機能の作成、別の framework へのコード移行などに活用できます。

この演習では、次のことを行いました。

- コード生成の環境をカスタマイズしました。
- 操作を安全に実行する方法を確認しました。
- issue の範囲を明確に定める重要性を学びました。
- issue を Copilot に割り当てました。

cloud agent がバックグラウンドで作業している間に、custom agent を作成して使います。[Copilot cloud agent は MCP server も利用できます][cloud-agent-mcp]。前の演習で custom instruction も設定しました。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ workflow のベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: Custom agent →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
