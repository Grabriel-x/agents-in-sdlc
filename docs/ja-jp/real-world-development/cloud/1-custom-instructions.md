---
title: "演習 1 - Custom instruction (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進めたい場合や、Copilot が知っておくべき背景情報がある場合は、そのコンテキストを利用できるようにします。[instruction file][instruction-files] を使うと、何をするかだけでなく、どのように進めるかも Copilot に伝えられます。

この演習では、次のことを行います。

- repository custom instruction とパス単位の instruction file を使って、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準がどのように Copilot に伝わるかを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する新しい標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスと異なり、ここではプロンプトの実行前と実行後を比較しません。Copilot cloud agent は GitHub issue に対して非同期に動作するため、リアルタイムに横並びで影響を確認するのが難しいからです。instruction file の影響は、後の演習で cloud agent が作成したプル リクエストをレビューするときに確認できます。

## Instruction file

### シナリオ

優れた開発組織と同様に、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。

- データ レイヤーには常に単体テストが必要です。
- UI はダーク モードで、モダンな印象にする必要があります。
- コードには TSDoc の doc comment を追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

instruction file を使って、ここで取り上げたプラクティスに沿って Copilot がタスクを実行できるようにします。

### Custom instruction

Custom instruction を使うと、コーディング スタイルや要件を Copilot に伝え、より適切な提案やコード スニペットを得られます。好みのコーディング規約、使用するライブラリ、含めたいコメントの種類などを指定できます。instruction はリポジトリ全体に対して設定することも、特定の種類のファイルに適用してタスク単位のコンテキストを与えることもできます。

Instruction file には次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction file です。使用する技術スタック、構築対象の概要、ベスト プラクティス、グローバルなガイダンスなど、ほとんどの chat や CLI リクエストに関連するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro などの言語や、UI component や単体テストの作成など、特定の作業向けのガイダンスを設定できます。

> [!NOTE]
> IDE で作業している場合、instruction file は Copilot Chat でのコード生成にのみ使われます。コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時に repository-level instruction file と `applyTo` front matter を持つ `*.instructions.md` ファイルの両方を使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準を使った instruction file][custom-instructions-support] にも対応しています。

### Instruction file を管理するためのベスト プラクティス

Instruction file の作成についての詳しい説明は、このワークショップの対象範囲外です。サンプル プロジェクトに含まれるファイルは、代表的な方法を示しています。基本的な考え方は次のとおりです。

- `copilot-instructions.md` には、構築対象の説明、プロジェクト構造、グローバルなコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` は、単体テスト、Astro component、データ レイヤーなどのファイル種別や、特定のタスクに関するガイダンスに使います。
- 自然言語で明確に書き、コードのよい例と避けるべき例を示します。

instruction file の作り方にも AI の使い方にも、唯一の正解はありません。試しながらプロジェクトやシナリオに適した方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、instruction file を充実させてください。このプロジェクトには、[UI の更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルがあります。
>
> Copilot は instruction file の生成も支援できます。利用する画面によって方法が異なります（たとえば VS Code の **Configure Chat → Generate Agent Instructions** や、Copilot CLI の `/init` など）。必要に応じて、各画面向けのレッスンで説明します。
>
> テンプレートや出発点を探す場合は、instruction file、custom agent、そのほかのリソースを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの custom instruction file を確認する

このリポジトリに含まれる instruction file を確認します。中核となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** にある **GitHub Actions Workflows** のガイダンスにも注目してください。Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ レイヤー、テストなどに関する instruction を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、instruction の適用対象となるファイルを決める glob（リポジトリのルートからの相対パス）です。この例では、`**/*.test.ts` などに一致する TypeScript のテスト ファイルが対象です。
5. このプロジェクトの単体テスト作成に特化した instruction を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などのほかの instruction file や、プロジェクト内のファイルへのリンクに注目してください。instruction を小さな再利用可能な単位に分けたり、参照する例を示したりできます。（記載されているパスはリポジトリのルートではなく、instruction file からの相対パスです。）

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションには、このプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で TSDoc doc comment とファイル コメント ヘッダーのルールを追加します。

## リポジトリ標準を追加する

cloud agent は issue の対象となるブランチの instruction file を読み取ります。次の演習で Copilot に issue を割り当てると、`main` からブランチが作成されます。変更を適切に commit するため、まず作業ブランチを作成します。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を伝えるファイルです。コード提案の質を高めるため、リポジトリのコーディング標準を記録しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。コーディング標準は記載されていますが、コード内ドキュメントのルールはまだありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準のすぐ下に、次の Markdown 行を追加します。これにより、ファイル コメント ヘッダーと TSDoc doc comment を Copilot に追加させます。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、instruction file はグローバルなガイダンスを記載するリポジトリ レベル（`.github/copilot-instructions.md`）にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` にも作成できます。今回追加した doc comment のようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## instruction の更新を commit し、push してマージする

cloud agent は issue の対象ブランチから分岐して instruction を読み取ります。次の演習で割り当てる issue は `main` を起点とするため、cloud agent が instruction を使えるよう、変更を `main` に取り込みます。

1. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けたプル リクエストを作成し、マージします。次の演習で issue を割り当てると、cloud agent は更新済みの instruction を読み取ります。

> [!TIP]
> このワークショップでは `main` に直接作業することもできます。その場合はブランチ手順を省略し、`main` に直接 commit してください。ここでは実際のプロジェクトで行う方法に近づけるため、ブランチを使っています。

## まとめと次のステップ

このプロジェクトの instruction file を Copilot がどのように利用するかを確認し、`.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加しました。後の演習では、cloud agent が作成したプル リクエストに、この標準が反映されているかを確認します。

次は、[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot をカスタマイズする instruction file][instruction-files]
- [Custom instruction を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot の custom instruction を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
