---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Agent の管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、GitHub Copilot にユーザー体験の改善と機能追加を依頼してきました。コードへのドキュメント追加、デザイン チームが改善を重ねられる関連ゲーム機能、高コントラストとライト モードを含むアクセシビリティ機能を依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックして、変更を改善しましょう。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードは必ずレビューし、通常の DevOps プロセスを進めます。チーム全体の code review を有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能に関する GitHub Copilot の提案を確認します。

## GitHub Copilot cloud agent とセキュリティ

Copilot cloud agent は非同期かつ監視なしでタスクを実行するため、安全性を保つためのセキュリティ制約が設定されています。

- Copilot はリポジトリに対する読み取り権限のみを持ち、コード変更に使うブランチに限り書き込み権限を持ちます。
- cloud agent は GitHub Actions 内で、作業用の一時的な独立環境を作成して実行されます。
- GitHub Actions workflow は、人間が承認するまで実行されません。
- [外部リソースへのアクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP server も対象です。

## 生成されたドキュメントをレビューする

まず、Copilot cloud agent が生成した最初のプル リクエスト (PR)、つまりコードへのドキュメント追加を確認します。GitHub.com の標準 PR 画面を使用します。

> [!NOTE]
> PR を確認すると、Copilot が firewall によってブロックされたという警告が表示される場合があります。外部リソースや外部 MCP server へのアクセスは既定で制限されているため、これは想定どおりです。必要に応じて、[Copilot cloud agent の firewall をカスタマイズまたは無効化できます][agent-firewall]。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、PR の一覧を開きます。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。その場合は Copilot が完了するまで待ちます。数分かかる場合があるので、休憩したり、ここまでに学んだことを振り返ったりしてください。

4. PR の準備ができたら **Files changed** タブを選択し、変更をレビューします。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 更新されたコードを確認します。新しい TSDoc doc comment やその他のドキュメントが含まれます。具体的な変更はタスクによって異なります。Exercise 2 で確認した custom instruction file に基づき、TSDoc doc comment、TypeScript の規約、コメント ヘッダーが使われているか確認します。
6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. workflow の承認待ちを示す表示があることを確認します。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションで workflow がキューに入ったことを確認します。問題がなければ、単一 Astro app のプロジェクト チェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilot と PR で作業する方法は、一方向だけではありません。チーム メンバーと同じように、PR やコードへの inline comment で Copilot にメンションできます。Copilot はコメントを受け取ると、それに対応する新しい session を開始します。結果は非決定的なため、決められたプロンプトはありません。依頼例は次のとおりです。

- 各コード ファイルの先頭に、役割の概要を示すコメント ヘッダーを追加します。
- TypeScript と Astro file に TSDoc doc comment を追加します。
- Astro app の構造を説明する README を作成します。

1. Copilot に **@copilot** とメンションして、生成されたドキュメントへの変更を依頼します。上記の例や、コードベースに追加してほしい別の内容を使います。
2. **View Session** を選択し、Copilot が作業を進める様子を確認します。Copilot は更新のための新しい session を開始します。
3. **Back to pull request** を選択すると PR に戻れます。

   ![プル リクエストに戻る](../../../_images/ex7-back-to-pr.png)
4. Copilot が変更を完了すると、PR に新しい commit が表示されます。
5. **Files changed** タブを選択し、変更をレビューします。

満足できるまで反復できます。問題がなければ PR を draft から ready に変更して、`main` ブランチにマージします。

![PR をレビュー可能な状態にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue に対して Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルが付いた PR を選択します。
4. **Files changed** タブで生成されたコードをレビューします。
5. 問題がなければ **Conversation** タブに戻り、下へスクロールします。
6. workflow の承認待ちを示す表示を確認します。
7. 承認待ちの場合は **Approve and run workflows** を選択します。
   
   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR の checks セクションで workflow がキューに入ったことを確認します。問題がなければ、単一 Astro app のプロジェクト チェックが成功します。完了まで数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動で試すこともできます。Codespace でターミナルを開き、Copilot が作成したブランチ名（例: **copilot/fix-8**）に `<branch-name>` を置き換えて、次のコマンドを実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

関連ゲーム機能ができました。前と同じように cloud agent と反復して修正を依頼できます。たとえば、表示する関連ゲームの数を調整したり、コメント ヘッダーと TSDoc doc comment を追加したりできます（この issue は custom instruction の更新前に割り当てました）。**Conversation** タブでコメントを追加すると、Copilot が新しい session を開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ custom agent が実装した機能を確認します。この PR には、Exercise 3 で依頼した高コントラスト モードと、Exercise 4 で mission control から依頼したライト モードの両方が含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot が作業中の場合、PR に **[WIP]** が含まれます。Copilot が完了するまで数分待ちます。

4. **Files changed** タブで生成されたコードをレビューします。
5. 実装を確認し、次の点に注目します。
   - 表示モードを切り替える UI component
   - ユーザー設定を保持する local storage の利用
   - 高コントラスト モードとライト モードの CSS またはスタイル変更
   - ARIA label、キーボード操作などのアクセシビリティ属性
   - モード切り替えを管理する JavaScript/TypeScript code
6. 問題がなければ **Conversation** タブに戻り、下へスクロールします。
7. workflow の承認待ちを示す表示があることを確認します。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションで workflow がキューに入ったことを確認します。問題がなければ、単一 Astro app のプロジェクト チェックが成功します。完了まで数分かかる場合があります。
10. **任意:** Codespace でブランチに切り替え、アクセシビリティ機能を手動で試せます。Codespace のターミナルで `<branch-name>` を Copilot が作成したブランチ名に置き換えて、次のコマンドを実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   次にアプリケーションを起動し、ブラウザーで高コントラスト モードとライト モードの切り替えを試します。ページを再読み込みした後も設定が維持されることを確認してください。

アクセシビリティ custom agent は、アクセシビリティのベスト プラクティスに沿った機能の実装を Copilot に促します。アクセシビリティ上の懸念や改善点があれば、前の PR と同じように comment で **@copilot** に修正を依頼できます。

## オプションの演習 — 追加の作業を委任する

cloud agent は、実際のバックログ項目を割り当てて別の作業に集中するときに役立ちます。習慣を身に付けるため、リポジトリに issue を追加して Copilot に割り当ててみましょう。例:

- ゲーム詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。これらのレッスンを通じて、次のことを行いました。

- このリポジトリに含まれる custom instruction file を確認し、cloud agent の出力への影響を確認しました。
- issue を Copilot cloud agent に割り当て、環境を準備して非同期に計画と実行を行う様子を確認しました。
- アクセシビリティ用の custom agent を作成して使い、高コントラストとライト モードを追加しました。
- Copilot agents page を mission control として使い、作業中のアクセシビリティ session を監視して案内しました。
- Copilot のプル リクエストをレビューして改善し、**@copilot** に変更を依頼して workflow を承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。学んだ内容をさらに広げるには、別のハーネスも試してください。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE で Copilot Chat agent mode と MCP integration を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot mode、agent skill、QA agent、Playwright MCP、Agent Merge、cloud agent への任意の `/delegate` 連携を使って、レビュー済み変更を 2 つリリースします。

自分のリポジトリでは、次のアイデアを試してください。

- リファクタリングやテスト カバレッジに関する issue を cloud agent に割り当てます。
- ほかの分野向けに custom agent を作成します。
- 異なる技術スタック向けに `copilot-setup-steps.yml` を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ workflow のベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent firewall を設定する][agent-firewall]

---

| [← 前のレッスン: Agent の管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
