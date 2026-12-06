---
title: "レッスン 2 - 星評価の追加で小さな成果を得る"
description: "GitHub Copilot app で最初のエージェント セッションを開始し、ゲーム カードに小さな変更を加えて、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

前のレッスンでは、ワークスペースを確認してクイックチャットを試しました。次は**エージェント セッション**を開始し、プロジェクトに最初の変更を加えます。変更は小さく、ゲーム データにはすでに星評価がありますが、ホーム ページのゲーム カードには表示されていません。エージェントに表示を依頼し、変更をレビューして、最初のプルリクエストとしてマージします。

このレッスンでは、次の作業を行います。

- エージェント セッションを開始し、セッションの構造を学びます。
- 小さく対象を絞った変更をエージェントに依頼します。
- ワークスペースの差分ビューで変更をレビューします。
- アプリをローカルで実行して、ブラウザーで変更を確認します。
- 最初のプルリクエストを開いてマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページにはすでに表示されています。しかし、ホーム ページのゲーム カードにはタイトル、カテゴリ、発行元、説明しか表示されていません。最初のセッションの練習として、既存の評価を各カードに表示します。小規模で自己完結した変更に取り組みましょう。

## セッションの構造

**セッション**は、独立したワークスペースで実行されるエージェントとの会話です。各セッションには**専用の Git worktree とブランチ**が割り当てられます。そのため、あるセッションで機能を追加しながら、別のセッションでバグを修正するなど、変更を競合させず複数の作業を同時に進められます。セッションはリポジトリごとにサイドバーにまとめて表示されます。選択するとセッションを切り替えられます。

セッション内では、エージェントとの**会話**、ファイルを調査して編集する際の**ツール アクティビティ**、差分とともに表示される**変更ファイルの一覧**を確認できます。

## セッションを開始して変更を依頼する

新しいセッションを開始して、プロジェクトを調べ、機能を実装します。[アプリのセットアップ][prior-lesson]で、GitHub リポジトリからプロジェクトを追加しました。そのリポジトリの新しいセッションを作成して、変更を依頼しましょう。

1. GitHub Copilot app に戻るか、アプリを開きます。
2. サイドバー上部の **+** を選択してセッションを開始します。
3. リポジトリとして `tailspin-toys` を選択します。
4. プロンプト欄の下で **new working tree** と **Interactive** モードを選びます。次のプロンプトを使って変更を依頼します。

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. <kbd>Enter</kbd> を押して、プロンプトを Copilot に送信します。

Copilot app は新しい worktree、つまりプロジェクトの分離されたコピーを作成して作業を開始します。次にプロジェクトを調べ、新機能に必要なファイルを見つけてコードを作成します。Copilot app を使って新機能を追加できました。

## 差分をレビューする

小さな変更でも、マージする前に AI が生成した変更をレビューしてください。Copilot app で内容を確認しましょう。

1. アプリの右上にある **Toggle review panel** を選択します。パネルが開いたら **Changes** を選択し、変更したファイルと差分を確認します。

    ![Create PR ボタンの右側にある Toggle review panel ボタンを矢印で示した GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲームの表示に使われる中心的なファイル `GameCard.astro` にコードが追加されていることを確認します。評価があれば表示し、`starRating` が `null` なら `No rating yet` を表示する、次のような小さなブロックです。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot の出力は、ほかの生成 AI ツールと同様に確率的であり、毎回同じにはなりません。コードは上記と異なる場合がありますが、動作が同等であることを確認してください。

## 変更を確認する

ブラウザーを開く前に、エージェントが自動チェックした結果をレビューします。数値の `starRating` と、値が `null` の場合の代替表示をテストしていることを確認してください。前提条件が不足していたり、チェックがスキップされていたりする場合は成功ではありません。インストールの要求は内容を確認してから承認します。

コードを読むだけで動作すると判断せず、Copilot に Web サイトを起動させ、ブラウザー キャンバスで更新された UI を確認しましょう。

> [!TIP]
> キャンバスは、Copilot app 内で使えるインタラクティブなウィジェットです。後のレッスンでカスタム キャンバスを確認して作成しますが、ここでは組み込みのブラウザー キャンバスを使います。

1. アプリを起動し、ブラウザー キャンバスで開くよう、次のプロンプトで Copilot に依頼します。

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. しばらくするとアプリが起動し、Copilot app の中にブラウザー ウィンドウが開きます。
3. 評価が付いたゲーム カードに、5 点満点の評価が表示されることを確認します。
4. 確認が終わったら、次のプロンプトを使って、このセッションで起動した開発サーバーを停止するよう Copilot に依頼します。

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 最初のプルリクエストを開いてマージする

機能を作成できました。次は、コードベースにマージするためのプルリクエスト (PR) を作成します。

1. 右上隅の **Create PR** を選択します。
2. 認証を求められた場合は **Sign in with your browser** を選択し、画面の指示に従います。
3. リポジトリのポリシーにより PR 作成前に関連する issue が必要だと Copilot が伝えた場合は、その手順に従うよう確認します。
4. Copilot が PR を作成します。
5. チャットのすぐ上にある **PR** バブルを選択し、レビューペインで PR を開きます。必要に応じて内容をレビューします。
6. 準備ができたら **Ready to merge** を選択します。
7. 表示されるダイアログで **Merge pull request** を選択し、PR をマージします。

## まとめと次の手順

GitHub Copilot app で最初の変更を公開しました。具体的には、次の作業を行いました。

- エージェント セッションを開始し、セッションの構造を学びました。
- ゲーム カードに小さく対象を絞った変更を加えるようエージェントに依頼しました。
- ワークスペースの差分ビューで変更をレビューしました。
- アプリをローカルで実行し、ブラウザーで星評価を確認しました。
- PR 1 を開き、チェック結果をレビューして、明示的にマージしました。

次は[フィルタリング issue から始め、Plan と Autopilot モードを使って][next-lesson]、より大きな機能を構築します。

## リソース

- [GitHub Copilot app でエージェント セッションを操作する][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で issue とプルリクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#github-copilot-app-をインストールして構成する
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
