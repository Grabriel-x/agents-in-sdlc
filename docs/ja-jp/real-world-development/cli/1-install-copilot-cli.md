---
title: "レッスン 1 - GitHub Copilot CLI をインストールする"
description: "Codespace に Copilot CLI をインストールして認証し、使い方を確認して、登録済みのフィルタリング issue を見つけます。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli] は、ターミナルで動作する強力なエージェント型コーディング アシスタントです。コードベースを調査し、コードを生成し、コマンドを実行し、外部 tool と連携できます。すべてコマンド ラインから行えるため、タスクを任せたり、変更を依頼したりしながら、作業の流れを維持できます。まずはツールをインストールしましょう。すでに使い慣れた方法でインストールできます。

このレッスンでは、次のことを行います。

- npm を使って GitHub Copilot CLI をインストールします。
- GitHub アカウントで認証します。
- workshop repository を信頼し、短い会話を試します。
- 組み込みの GitHub MCP server でフィルタリング issue を見つけます。

## シナリオ

チームは増え続けるバックログに対応するため、AI agent を使い始めています。Copilot CLI は、その機能を多くの開発者が日常的に使うターミナルで利用できるようにします。このレッスンではインストールと認証を済ませ、ワークショップの残りで使う準備をします。

## Copilot CLI をインストールする

Copilot CLI は [npm][install-cli]、WinGet、Homebrew でインストールできます。GitHub Codespaces には Node.js がインストール済みなので、このレッスンでは npm を使います。

1. Codespace に戻り、ターミナルを開きます。
2. Node.js がインストールされ、必要なバージョンを満たすことを確認します。

   ```bash
   node --version
   ```

   バージョン 24 以上が表示されます。

3. Copilot CLI をグローバルにインストールします。

   ```bash
   npm install -g @github/copilot
   ```

4. インストールを確認します。

   ```bash
   copilot --version
   ```

   バージョン番号が表示されます。

## GitHub で認証する

初回起動時に、Copilot CLI は GitHub アカウントでの認証を求めます。

1. Copilot CLI を起動します。

   ```bash
   copilot
   ```

2. 認証を求められたら、device code の手順に従って認証し、Copilot CLI を許可します。
3. Copilot CLI に次の prompt が表示されます。

   ```plaintext
   Copilot can read files in this folder and, with your permission, edit them or run code and shell commands. It will remember your permissions for the rest of this session.

   Do you trust the files in this folder?
   ```

4. 表示されたパスが Tailspin Toys repository であることを確認します。**Yes, and remember this folder for future sessions** を選択して、信頼を確定します。

> [!NOTE]
> Codespace では GitHub session を通じてすでに認証されている場合があります。Copilot CLI が認証を求めずに起動した場合は、そのまま進めて問題ありません。

## 基本を確認する

通常の shell prompt では Codespace で command が実行されます。Copilot CLI の起動後は自然言語が agent に送られ、slash command で会話を操作します。

1. `/model` を入力し、矢印キーで **Auto** を選択して <kbd>Enter</kbd> を押し、もう一度 <kbd>Enter</kbd> で確定します。
2. `/help` を入力し、インストール済みバージョンで使用できる command を確認します。<kbd>Esc</kbd> を押して help を閉じます。
3. 動作確認のため、Copilot に簡単な質問をします。

   ```plaintext
   What are the key files in this project?
   ```

4. 応答を読み、Copilot が回答の前に repository を調査することを確認します。
5. `/mcp list` を入力し、組み込みの GitHub MCP server が利用可能であることを確認します。
6. 次の prompt を使ってフィルタリング issue を探します。

   ```plaintext
   Using GitHub MCP, find the issue in this repository titled "Allow users to filter games by category and publisher." Give me its URL and a short summary. Don't change anything.
   ```

7. URL を開き、issue を読みます。短い変更を行った後、この issue に取り組みます。

> [!TIP]
> 通常の Copilot CLI session は、ターミナルで現在チェックアウトされているブランチを使います。自動で worktree は作成されません。各変更の前に feature branch を作成します。

## Workshop 用の shortcut を使う

通常 Copilot CLI は、許可されていない tool を使う前に確認します。このワークショップでは Codespace 内の確認 prompt を省き、演習に集中できるよう、ユーザーが許可した shortcut の `--yolo` で再起動します。

> [!CAUTION]
> `--yolo` は (`--allow-all-tools`、`--allow-all-paths`、`--allow-all-urls` を含む) 完全な自動権限を有効にします。Codespace や VM のような隔離環境でのみ使用し、日常的な開発の既定値として alias にしないでください。詳しくは [Allowing and denying tool use][allow-all-warning] を参照してください。

このワークショップでは `--enable-all-github-mcp-tools` を使い、後のレッスンで issue やプル リクエストを操作するための GitHub MCP 読み取り / 書き込み tool を有効にします。Codespace はローカル コンピューターへのアクセスを制限しますが、認証済みの GitHub resource は実際のものです。公開やマージの前に変更を確認してください。

1. `/exit` で Copilot CLI を終了します。
2. repository のルートで Copilot CLI を再起動します。

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

3. Copilot にプロジェクトについて短い質問をし、会話が動作していることを確認してから `/exit` で終了します。

Copilot は会話を自動的に保存します。後で instruction を変更したり agent を追加したりした後、`copilot --resume` を実行すると同じ機能の会話とブランチに戻れます。

## まとめと次のステップ

このレッスンでは、次のことを行いました。

- npm で GitHub Copilot CLI をインストールしました。
- GitHub アカウントで認証しました。
- workshop repository を信頼し、短い会話を試しました。
- 組み込みの GitHub MCP server でフィルタリング issue を見つけました。

次は[最初の目的を絞った変更を始め][next-lesson]、ゲーム カードに星評価を表示します。

## リソース

- [GitHub Copilot CLI をインストールする][install-cli]
- [GitHub Copilot CLI について][about-copilot-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[allow-all-warning]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli#allowing-and-denying-tool-use
