---
title: "演習 1 - Custom instruction (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で行う必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、その情報を利用できるようにします。Copilot にコンテキストを伝える方法はいくつかあります。重要な方法の 1 つが、コード生成についてのガイダンスを提供する [instruction file][instruction-files] です。

この演習では、次のことを行います。

- repository custom instruction とパス単位の instruction file を使って、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- 現在の instruction を使って、フィルタリング用の最初のデータ スライス (publishers helper) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する新しい標準を追加します。
- 同じ prompt を再実行し、生成コードが新しい標準を採用する様子を確認します。
- instruction の更新とフィルタリングの土台を `main` に commit し、次の演習で Copilot が更新後のガイダンスを使えるようにします。

> [!CAUTION]
> 生成されたコードは、設定した標準から外れる場合があります。Copilot は確率的に動作します。この演習の目的は、instruction の更新後に動作の傾向がどう変わるかを確認することであり、出力を 1 文字単位で一致させることではありません。

## Instruction file

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。

- データ レイヤーには常に単体テストが必要です。
- UI はダーク モードで、モダンな印象にします。
- コードには TSDoc の doc comment を追加します。
- 各ファイルの先頭に、そのファイルの役割を説明するコメント ブロックを追加します。

instruction file を使って、Copilot がこれらのプラクティスに沿ってタスクを実行できるようにします。

### Custom instruction

Custom instruction は、コーディング スタイルや要件などのコンテキストを Copilot に伝えるためのものです。リポジトリ全体や特定の種類のファイルに適用できます。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送信される単一の instruction file です。技術スタック、構築対象の概要、ベスト プラクティスなど、プロジェクト全体に関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別に対する instruction です。TypeScript や Astro などの言語や、UI component、単体テストなどの作業向けにガイダンスを提供します。

> [!NOTE]
> IDE で作業する場合、instruction file は Copilot Chat でのコード生成にのみ使用されます。コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時に repository-level instruction と、`applyTo` frontmatter を持つ `*.instructions.md` file の両方を使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準を使った instruction file][custom-instructions-support]にも対応しています。

### Instruction file を管理するためのベスト プラクティス

instruction file の詳しい作り方は、このワークショップの対象範囲外ですが、サンプル プロジェクトの内容から代表的な方法を確認できます。

- `copilot-instructions.md` には、構築対象、プロジェクト構造、グローバルなコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` は、単体テスト、Astro component、データ レイヤーなどのファイル種別や、特定のタスクに関する指示に使います。
- 自然言語で明確に書き、コードの望ましい例と避けるべき例を示します。

instruction file の作成方法にも AI の使い方にも、唯一の正解はありません。試行錯誤しながらプロジェクトに適した方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、充実した instruction file を用意しましょう。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまな作業向けの file があります。
>
> Copilot は instruction file の生成も支援できます。利用する画面によって方法が異なります (例: VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。各画面向けのレッスンで必要な手順を説明します。
>
> template や出発点を探す場合は、instruction file、custom agent、そのほかのリソースが集まる [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの custom instruction file を確認する

このリポジトリに含まれる instruction file を確認します。中核の `copilot-instructions.md` と、さまざまな作業用の `*.instructions.md` file があります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** にある **GitHub Actions Workflows** のガイダンスにも注目してください。これらは Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、Astro file、Drizzle データ レイヤー、テストなどの instruction を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` が instruction の適用対象を決める glob (リポジトリのルートからの相対パス) であることを確認します。この例では `**/*.test.ts` に一致する TypeScript のテスト file が対象です。
5. このプロジェクトの単体テスト作成向け instruction を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾までスクロールし、ほかの instruction file やプロジェクト内の file へのリンクを確認します。大きな instruction を小さく再利用可能な単位に分け、Copilot が従う例を参照できます。(記載されたパスはリポジトリのルートではなく、instruction file からの相対パスです。)

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で TSDoc doc comment とファイル コメント ヘッダーのルールを追加します。

## 変更用ブランチを作成する

変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. ブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instruction を更新する*前に* Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の手順を始める前に Codespace に戻り、Copilot Chat panel を開き、**New Chat** を選んで新しい会話を始めます。モードやモデルの選択方法は演習ごとに異なります。必要な場合は該当箇所で説明します。

Custom instruction の効果を確認するため、まず現在の instruction を使って prompt を送信します。その後 instruction を更新し、同じ prompt を再送信して違いを確認します。

1. 前の演習で開いたエディター タブを閉じ、Copilot に渡すコンテキストを整理します。
2. `src/lib/publishers.ts` を開き、helper の作成場所を Copilot に伝えます。
3. Chat view の agent dropdown で **Agent** を選択し、ファイル変更を適用できるようにします。

   ![Chat view の agent picker](../../../_images/shared-chat-mode-selector.png)

4. 次の prompt を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調査し、helper とテストなどのファイルを更新します。
6. 作成された helper が型付き関数で、最初の引数に `db` client を受け取り、型付き publisher 配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約によるものです。
7. 生成されたコードに TSDoc doc comment とファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示しなくても doc comment を追加する場合があります。その場合も問題ありません。instruction の更新後に一貫性が向上することが重要です。

## 新しいリポジトリ標準を追加する

`.github/copilot-instructions.md` にリポジトリ全体のコーディング標準を記録し、コードの提案を改善します。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近の **Code formatting requirements** セクションを探します。ここにはコーディング標準が記載されていますが、コード内ドキュメントの規則はありません。
3. 既存の標準の直下に、次の Markdown を追加して、ファイル コメント ヘッダーと TSDoc doc comment を Copilot に追加させます。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、instruction file はグローバルなガイダンス向けの repository-level (`.github/copilot-instructions.md`) にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` にも作成できます。doc comment のようなプロジェクト全体の標準は repository-level file に記載します。

## Prompt を再実行して変化を確認する

instruction に doc comment のルールを追加したので、Copilot Chat に `publishers.ts` を更新してもらいます。

1. Copilot Chat に戻り、**New Chat** を選んで会話をクリアします。
2. `src/lib/publishers.ts` を選択し、Copilot の対象ファイルを設定します。
3. 前と同じ prompt を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案された file の先頭に、次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc comment があることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

次の演習では、このフィルタリングの最初のデータ スライスを土台として使用します。

## instruction と変更を commit してブランチを push する

1. VS Code で新しいターミナルを開きます。
2. instruction と helper の変更があることを確認します。

   ```bash
   git status
   ```

3. instruction と helper の変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## プル リクエストを作成してマージする

ブランチを push したら、バックログのドキュメント標準 issue に関連付けたプル リクエストを作成します。GitHub tool が接続されているため、Copilot に issue を探して PR を作成し、マージするよう依頼できます。

> [!NOTE]
> この演習では Copilot が GitHub 上で操作します。project template では GitHub tool が事前に接続されています。初めて tool を使うときに、VS Code から GitHub へのサインインを求められる場合があります。表示される手順に従ってください。後の module で、この接続の仕組み (Model Context Protocol) を学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat view を開き、agent picker で **Agent** を選択します。
3. instruction 更新と publishers helper の土台を説明し、関連 issue を閉じる PR を現在のブランチから作成するよう依頼します。

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探して PR を作成します。
5. GitHub 操作の **Allow** を求められたら、コマンドを確認して適切な場合に許可します。
6. PR ができたら、次の prompt でマージし、ローカル ブランチを `main` に戻すよう依頼します。

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作や shell command の実行を許可するよう求められたら、コマンドを確認して適切な場合に許可します。

GitHub Copilot を使ってプル リクエストを作成し、マージできました。

## まとめと次のステップ

このプロジェクトの instruction file から Copilot がコンテキストを得る方法を確認し、VS Code の Copilot Chat で次のことを行いました。

- 既存の instruction でコード生成 prompt を実行し、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。
- 同じ prompt を再実行し、提案されたコードに新しい標準が反映されることを確認しました。
- instruction の更新と helper の土台を `main` に commit し、次の演習に備えました。

次は [agent mode][next-lesson] で instruction を適用し、コードベース全体にまたがる機能を追加します。

## リソース

- [GitHub Copilot をカスタマイズする instruction file][instruction-files]
- [Custom instruction を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot の custom instruction を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用 custom instruction][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
