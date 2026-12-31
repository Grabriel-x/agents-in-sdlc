---
title: "レッスン 4 - custom instruction で Copilot を案内する"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合は、Copilot がそのガイダンスを利用できるようにします。[instruction file][instruction-files] を使うと、必要なコードだけでなく、その構成方法も伝えられます。フィルタリング機能を作成したので、Copilot が使った instruction を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- repository instruction とパス単位の instruction file が agent にどのように伝わるかを確認します。
- instruction file を更新し、コーディング標準に従わせます。
- instruction file がコードに与える影響を確認します。

## シナリオ

優れた開発チームと同様に、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。

- データ レイヤーには常に単体テストが必要です。
- UI はダーク モードで、モダンな印象にします。
- コードには TSDoc doc comment を追加します。
- 各ファイルの先頭に、そのファイルの役割を説明するコメント ブロックを追加します。

instruction file を使って、これらのプラクティスに沿ってタスクを実行するために必要な情報を Copilot に伝えます。

## Instruction file

Custom instruction は、コーディング スタイルや要件などのコンテキストを Copilot に伝え、より適切な提案やコード スニペットを得るために使います。好みのコーディング規約、使用するライブラリ、含めたいコメントの種類などを指定できます。instruction はリポジトリ全体にも、特定のファイル種別にも適用できます。

Instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、このリポジトリへの**すべて**のリクエストで Copilot に送信される単一の instruction file です。使用する技術スタック、構築対象の概要、ベスト プラクティス、グローバル ガイダンスなど、ほとんどの chat や CLI リクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro のような言語や、UI component、単体テストなどの作業向けにガイダンスを提供します。

> [!NOTE]
> IDE で作業している場合、instruction file は Copilot Chat でのコード生成にのみ使用されます。コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時に repository-level instruction file と、`applyTo` frontmatter を持つ `*.instructions.md` file の両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準を使った instruction file][custom-instructions-support]にも対応しています。

### Instruction file を管理するためのベスト プラクティス

instruction file の作成について詳しく説明することは、このワークショップの範囲外です。ただし、サンプル プロジェクトに含まれるファイルは代表的な方法を示しています。基本的な考え方は次のとおりです。

- `copilot-instructions.md` には、構築するものの説明、プロジェクト構造、グローバルなコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` は、単体テスト、Astro component、データ レイヤーなどのファイル種別や、特定のタスク向けのガイダンスに使います。
- 自然言語で明確に記述し、望ましいコードと望ましくないコードの例を示します。

instruction file の作り方にも AI の使い方にも、唯一の正解はありません。試行錯誤しながら、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、充実した instruction file を用意してください。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けの file があります。
>
> Copilot は instruction file の生成も支援できます。利用する画面によって方法は異なります (例: VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。必要に応じて、各環境向けのレッスンで方法を説明します。
>
> template や出発点を探す場合は、instruction file、custom agent、そのほかのリソースを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの custom instruction file を確認する

このリポジトリに含まれている instruction file を確認します。中核となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` file があります。エディターまたは GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明に加えて、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内にある **GitHub Actions Workflows** のガイダンスにも注目してください。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` folder を開き、Astro file、Drizzle データ レイヤー、テストなどの instruction を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` は、instruction を適用する file を決める glob (repository root からの相対パス) です。この例では `**/*.test.ts` に一致する TypeScript の test file が対象になります。
5. このプロジェクトの単体テスト作成に特化した instruction を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾までスクロールします。`unit-tests.instructions.md` など、別の instruction file やプロジェクト内の file へのリンクを確認します。大きな instruction を小さな再利用可能な単位に分けたり、生成時に Copilot が参照する例を示したりできます。(そこにあるパスは repository root ではなく、instruction file からの相対パスです。)

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションには、このプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で TSDoc doc comment とファイル コメント ヘッダーのルールを追加します。

## 作業用ブランチを作成する

変更用のブランチを作成します。

1. Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. ブランチを作成して切り替えます。

   ```bash
   git checkout -b game-filters-cli
   ```

## instruction を更新する*前に* Copilot CLI を使う

custom instruction の効果を確認するため、まず現在の instruction でコードを生成します。その後 instruction を更新し、同じ prompt を再度実行します。

> [!TIP]
> **Copilot CLI session を開始する**
>
> 次の演習を始める前に Codespace に戻り、ターミナルを開きます (まだ開いていない場合は <kbd>Ctrl</kbd>+<kbd>\`</kbd>)。`--yolo` と `--enable-all-github-mcp-tools` を付けて Copilot CLI を起動します。
>
> ```bash
> copilot --yolo --enable-all-github-mcp-tools
> ```
>
> 新しい session を始める代わりに、プロジェクトで直近の session を引き継ぐ場合は `copilot --yolo --enable-all-github-mcp-tools --continue` を実行します。前の演習から Copilot CLI が起動したままの場合は `/clear` を送信し、新しい会話を始めてください。
>
> `--enable-all-github-mcp-tools` を指定すると、現在の session で GitHub MCP の読み取り / 書き込み tool が有効になります。これにより、ワークショップで Copilot がバックログを読み取り、プル リクエストを作成できます。

> [!CAUTION]
> `--yolo` は (`--allow-all-tools`、`--allow-all-paths`、`--allow-all-urls` を含む) 完全な自動権限を有効にします。Codespace や VM のような隔離環境でのみ使用し、日常の開発で既定の alias にしないでください。詳しくは [Allowing and denying tool use][allow-all-warning] を参照してください。

[allow-all-warning]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/allowing-tools

1. `.github/copilot-instructions.md` が自動的に読み取られるよう、Copilot CLI session が **repository root** から実行されていることを確認します。
2. Copilot CLI の prompt で、フィルタリング UI が使う publishers helper を生成するよう依頼します。

   ```plaintext
   Create a new data-access helper at src/lib/publishers.ts to return a list of all publishers. It should return the name and id for all publishers. Do not run the tests yet.
   ```

3. Copilot CLI はプロジェクトを調査し、計画を提案して、`--yolo` session で file を書き込みます。ターミナルの出力を確認し、その後エディターで変更をレビューします。
4. エディターで生成された `src/lib/publishers.ts` を開きます。
5. helper が型付き関数として生成され、最初の引数に `db` client を受け取り、型付き publisher 配列を返していることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約によるものです。
6. 生成されたコードに TSDoc doc comment とファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合も問題ありません。instruction 更新後に動作が一貫することを確認するのが重要です。

## 新しいリポジトリ標準を追加する

`.github/copilot-instructions.md` は、プロジェクト レベルの情報を Copilot に伝えるための file です。コード提案を改善するため、repository のコーディング標準を追加します。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。ここにはコーディング標準が記載されていますが、コード内ドキュメントのルールはありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準のすぐ下に、次の Markdown 行を追加して、ファイル コメント ヘッダーと TSDoc doc comment を Copilot に追加させます。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction file は repository-level (`.github/copilot-instructions.md`) にグローバル ガイダンスを記載することも、言語、file 種別、特定のタスク向けに `*.instructions.md` を使うこともできます。今回追加した doc comment ルールのようなプロジェクト全体の標準は、repository-level file に適しています。

## Prompt を再実行して変更を確認する

instruction に doc comment のルールを追加したので、先ほど生成した publishers file を更新するよう Copilot CLI に依頼します。同じ標準が更新後のコードに反映されます。

1. Copilot CLI session で `/clear` を送信し、新しい会話を開始します。
2. 次の prompt を送信します。

   ```plaintext
   Update src/lib/publishers.ts to follow the latest documentation conventions in .github/copilot-instructions.md.
   ```

3. 編集後に `src/lib/publishers.ts` をもう一度開きます。
4. file の先頭に、次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 生成された関数に、次のような TSDoc doc comment があることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

6. 更新した file はそのまま残します。次の演習では、このフィルタリングの最初のデータ スライスを土台にします。

## フィルタリングの最初のスライスを commit して push する

1. ターミナルで変更された file を確認します。

   ```bash
   git status
   ```

2. instruction と helper を stage します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   ```

3. 変更を commit します。

   ```bash
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチを push します。

   ```bash
   git push -u origin game-filters-cli
   ```

## まとめと次のステップ

このプロジェクトの instruction file から Copilot がコンテキストを取得する方法を確認し、Copilot CLI で次のことを行いました。

- 既存の instruction を使い、フィルタリング用 publishers data-access helper の土台を生成しました。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。
- prompt を再実行し、生成し直したコードに新しい標準が適用されることを確認しました。
- instruction の更新と helper の土台を commit して push しました。

次は、[コード生成の演習][next-lesson]で instruction を適用しながら、バックログの作業を実装します。

## リソース

- [GitHub Copilot をカスタマイズする instruction file][instruction-files]
- [Custom instruction を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 向け custom instruction を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
