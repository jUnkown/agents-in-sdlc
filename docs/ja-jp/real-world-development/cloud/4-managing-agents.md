---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習では、ユーザー エクスペリエンスの改善や機能追加を目的とする 3 つのタスクを Copilot クラウド エージェントに依頼しました。クラウド エージェントは非同期かつ自律的に作業しますが、タスクを監視することも重要です。

クラウド エージェントに割り当てたタスクを管理する方法はいくつかあります。その 1 つが GitHub.com の[エージェント ページ][agents-page]です。ここでは、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行内容を調べたり、進行中のセッションに指示を出したりできます。

このレッスンでは、次のことを行います。

- エージェント ページを使ってクラウド エージェントのタスクを監視します。
- 進行中のセッションに追加機能を依頼します。

## シナリオ

チームはハイ コントラスト モードを作成するようエージェントに依頼した後、ライト モードも追加することにしました。サイトのスタイル更新と切り替え機能を実装中のため、ライト モードも含めるのが合理的です。エージェントの作業に指示を追加し、ハイ コントラストに加えてライト モードも実装するよう依頼します。

## Copilot クラウド エージェントのタスクを確認する

Copilot クラウド エージェントに割り当てたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot エージェント ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインの両方にタスクの一覧が表示されます。次のような、Copilot に割り当てたタスクが表示されていることを確認します。
    - コードベースのドキュメントの更新
    - ゲーム変更用 API の生成
    - Web サイトへのハイ コントラスト モードの追加
3. 実行中のタスクを 1 つ選択し、Copilot が実行した作業を確認します。次のような内容があります。
    - リポジトリからコードをチェックアウトする
    - Copilot の作業環境を作成する
    - MCP サーバーをセットアップする
    - 割り当てられたタスクを完了するためのさまざまな手順を実行する

> [!NOTE]
> 表示される具体的な手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認してください。PR と変更されたファイルを確認して、進捗を監視できます。

## クラウド エージェントに追加の指示を出す

実行中のタスクを確認したので、ハイ コントラスト モードの作業中にライト モードの切り替えも追加するよう Copilot に依頼します。

1. ハイ コントラスト モードを追加するセッションを選択します。具体的なタイトルは Copilot が付けた名前や作業状態によって異なります。

    ![Mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まるまで、数分間セッションを確認します。作業開始後は、次の画面のようなメッセージが表示されます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot の作業中セッションに指示を出すダイアログ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に取り込むことを確認します。

## Copilot に作業を続けてもらう

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中だった手順を完了した後、新しい依頼を作業の流れに追加します。

ここでも完了まで数分かかります。待つ間に、これまでに学んだことを振り返りましょう。

## まとめと次の手順

このレッスンでは、GitHub Copilot クラウド エージェント タスクを監視して指示するための中心的な場所である、Copilot エージェント ページを確認しました。進行中および完了したタスクを追跡し、実行中の作業をレビューし、処理中のタスクに追加の指示を出してスコープを調整できます。

次の概念を確認しました。

- mission control とエージェント ページでクラウド エージェントのタスクを監視する
- 進行中のセッションに機能追加を依頼する

Copilot がアクセシビリティ機能を実装している間に、Copilot が作成したプルリクエストを[反復して改善する][next-lesson]方法を確認しましょう。

## リソース

- [Copilot エージェント ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
