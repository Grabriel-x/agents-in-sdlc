---
title: "レッスン 0 - 前提条件"
description: "Tailspin Toys のコピーを作成し、Copilot CLI ワークショップ用の GitHub Codespace を準備します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI のレッスンを始める前に環境を準備します。Tailspin Toys リポジトリのコピーを作成し、[Codespace][codespaces] を起動します。次のレッスンでは、統合ターミナルを使って Copilot CLI をインストールし、実行します。

このレッスンでは、次のことを行います。

- template から Tailspin Toys project のコピーを作成します。
- Codespace を作成し、プロジェクトの準備ができていることを確認します。

## ラボ リポジトリを設定する

独自の Tailspin Toys project のコピーを使って作業します。[template repository][tailspin-template] から今すぐ作成します。新しいリポジトリにはラボに必要なすべてのファイルが含まれています。

1. 新しいブラウザー ウィンドウで [Tailspin Toys template][tailspin-template] に移動します。
2. **Use this template**、次に **Create a new repository** を選択して、リポジトリのコピーを作成します。
3. GitHub または Microsoft が主催するイベントでワークショップを受講している場合は、メンターから提供された手順に従います。それ以外の場合は、GitHub Copilot を利用できる組織にリポジトリを作成します。
4. 後で参照するため、作成したリポジトリのパス (`organization-or-user-name/repository-name`) を控えてください。

> [!NOTE]
> template からリポジトリを作成すると、GitHub issue のバックログも自動的に作成されます。ワークショップを通じてこれらの issue を使います。自分で登録する必要はありません。

ワークショップ template の新しいコピーを使用してください。repository instruction、アプリケーション コード、テスト、`quality-checks` skill、演習で使うバックログが含まれています。古いコピーを使う場合は、必要なファイルがそろっているか進行役に確認してください。

## Codespace を作成する

次に Codespace を使ってワークショップを進めます。

[GitHub Codespaces][codespaces] は、ブラウザーから直接コードを作成、実行、デバッグできるクラウドベースの開発環境です。複数のプログラミング言語、extension、tool に対応した機能豊富な editor を利用できます。

1. 作成したリポジトリに移動します。
2. **Code** を選択します。
3. **Codespaces** タブを選択し、**Create codespace on main** を選択します。
4. Codespace のセットアップが終わるまで待ちます。template がプロジェクトの依存関係、Playwright Chromium、ローカル database をインストールします。
5. **Do you trust the authors of the files in this folder?** と尋ねられたら、**Trust Folder & Continue** を選択します。
6. リポジトリのルートでターミナルを開き、アプリケーションを起動します。

   ```bash
   npm run dev
   ```

7. Codespaces でポート `4321` が利用可能と表示されたら、**Open in Browser** を選び、Tailspin Toys のサイトが読み込まれることを確認します。
8. ターミナルに戻り、<kbd>Ctrl</kbd>+<kbd>C</kbd> で開発サーバーを停止します。

## まとめと次のステップ

準備ができました。このレッスンでは、次のことを行いました。

- template から Tailspin Toys project のコピーを作成しました。
- Codespace を作成し、プロジェクトの準備ができていることを確認しました。

次は Codespace に [GitHub Copilot CLI をインストール][next-lesson]し、GitHub アカウントで認証します。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [template からリポジトリを作成する][template-repository]
- [Codespaces を使い始める][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-install-copilot-cli/
[codespaces]: https://github.com/features/codespaces
