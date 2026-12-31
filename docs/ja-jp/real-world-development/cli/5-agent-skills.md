---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認し、レポート形式をカスタマイズしてフィルタリング機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以外にも、手動で動作を確認したり、instruction file を使って標準に従わせたりできます。では、テストや lint、継続的インテグレーション (CI) のほかの処理はどうでしょうか。

このような作業には **agent skill** が適しています。skill を使うと、Copilot にこうした操作を適切に実行する方法を伝えられます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認します。
- 結果のレポート形式をカスタマイズします。
- skill を再読み込みして実行します。

## シナリオ

Tailspin Toys では、単体テスト、lint、型チェックに `quality-checks` skill を使います。チームは結果を読みやすくするため、レポートを改善したいと考えています。

## Instruction、script、resource

Agent skill は、agent が必要に応じて読み込む再利用可能な task instruction、実行可能な script、補助 resource をまとめます。skill は基本的に、skill 名の folder と、その中の Markdown file `SKILL.md` で構成されます。Markdown file には skill の名前と説明を定義する frontmatter、skill の概要、呼び出すべき状況のガイダンスを記載します。folder に script などの resource 用 subfolder を加えることもできます。

> [!NOTE]
> skill に追加の folder や file は必須ではありません。Tailspin Toys の `quality-checks` skill はプロジェクトにある command を使うため、`SKILL.md` のみで構成されています。

skill は、チームで共有して再利用するためにプロジェクトの `.github/skills` folder に置くか、ユーザーの skill folder `~/.copilot/skills` に置けます。

## Skill を確認する

Tailspin Toys チームが単体テスト、lint、型チェックに使う `quality-checks` skill を確認します。

1. Codespace に戻り、Codespaces editor で `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭の `name` と `description` を読みます。description によって Copilot は skill を呼び出すタイミングを判断します。
3. instruction を読み、テストと lint の手順をどう案内しているか確認します。
4. まだ **Results output formatting** セクションがないことを確認します。

## 変更前に skill を実行する

Copilot CLI から直接、または自然言語で依頼して skill を呼び出せます。Copilot に 3 つのチェックを実行してもらいます。

1. Interactive mode のフィルタリング会話に戻ります。
2. 次の prompt を使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されたレポートを確認します。

## レポートをカスタマイズする

実行内容、成否、tool が報告した情報が分かるレポートが必要です。skill を更新します。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. 次のセクションを file の末尾に追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. file は自動的に保存されます。

## 更新した skill を実行する

Copilot CLI は会話を再起動しなくても、編集した skill を再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 前と**まったく同じ** prompt を使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されたレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして使用しました。このレッスンでは、次のことを行いました。

- 単体テスト、lint、型チェック用の `quality-checks` skill を確認しました。
- 結果のレポート形式をカスタマイズしました。
- skill を再読み込みして実行しました。

この変更はフィルタリング機能の PR に含めます。次は、[Playwright MCP server で Copilot がサイトを直接操作できるようにします][next-lesson]。

## Skill の例

以下のコミュニティの例は参考用であり、演習の対象ではありません。

- [Agent Skills の仕様][skill-spec]
- [貢献 workflow: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図と bundled export script: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
