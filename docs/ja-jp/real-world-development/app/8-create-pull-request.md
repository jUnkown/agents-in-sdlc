---
title: "レッスン 8 - 機能 PR の作成とマージ"
description: "フィルタリング、指示、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルタリングの実装、指示の更新、スキルの更新、品質保証 (QA) プロファイル、テストを 1 つのブランチに保存しました。すべてをまとめてレビューし、プルリクエストを開きます。星評価のプルリクエスト (PR) は自分でマージしました。今回は **Agent Merge** にプロセスを任せます。

> [!NOTE]
> 通常は、機能、指示の更新、スキルの更新、QA エージェントを複数の PR に分けます。ワークショップを簡潔にするため、フィルタリングと品質ワークフロー全体を 1 つのセッションとブランチで進め、1 つの PR にまとめています。

このレッスンでは、次の作業を行います。

- Agent Merge と、マージ ライフサイクルを自動化する方法を学びます。
- 機能 PR 全体と検証の証拠を確認します。
- レビュー後に限って Agent Merge を許可し、PR がマージされたことを確認します。

## シナリオ

フィルタリングのワークフローで、Copilot を使って機能を計画、実装、検証しました。Tailspin Toys は、マージの許可を開発者が管理しながら、PR の残りの作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、GitHub Copilot app でプルリクエストをマージするまでの残りの作業を自動化します。有効にすると、アプリのセッションはプルリクエストを読み込み、CI チェックの失敗、レビュー コメント、必要に応じたリベースなど、マージを妨げる問題に対処します。GitHub が許可するとマージし、バックグラウンドで作業を続けます。アプリを再起動しても作業は継続し、PR がマージされると自動的に停止します。

これまでは自分で **Merge pull request** を選択していました。Agent Merge にその作業を任せることもできますが、コードの編集やマージには明示的な許可が必要です。マージを許可する前に、許可する操作と作業内容をレビューしてください。

## Agent Merge で PR を管理する

コードの作成とレビューが終わったら、Agent Merge に PR の処理を任せます。

1. エージェント ピッカーで **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択して処理を開始します。ドロップダウンの選択だけでは始まりません。

Agent Merge は次の作業を行います。

- タイトルと説明を付けてプルリクエストを作成します。
- issue からセッションを開始した場合は、説明本文に関連 issue を含めます。
- リベースを行うか、ターゲット ブランチとのマージ競合に対処します。
- CI を監視し、すべてのチェックが成功するようにします。
- 他の開発者や Copilot コード レビューからのフィードバックを監視し、コメントを解決する変更を加えます。
- すべてのチェックが成功したら、必要に応じて PR を自動的にマージします。

チェックが成功した後に Agent Merge が PR もマージするよう設定しましょう。

5. マージを許可する前に、PR の差分と検証の証拠をレビューします。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** の横にチェックが付いていることを確認します。
8. エージェントに明示的にマージを依頼します。

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 進捗を確認し、報告されたブロッカーに対処します。続行前に、マージ権限の設定やエージェントの実行中表示だけでなく、PR の状態が **Merged** になっていることを確認します。

> [!IMPORTANT]
> Agent Merge は、リポジトリの保護や権限不足を回避しません。続行する前にブロッカーに対処してください。

## まとめと次の手順

コードの生成、テストと検証に加えて、プルリクエストのプロセスも自動化しました。このレッスンでは、次の作業を行いました。

- Agent Merge と、マージ ライフサイクルを自動化する方法を学びました。
- 機能 PR 全体と検証の証拠を確認しました。
- レビュー後に限って Agent Merge を許可し、PR がマージされたことを確認しました。

次は[既存のキャンバスを使い、トリアージ キャンバスを作成し][next-lesson]、エージェントと一緒に作業を調べ、計画し、視覚化する方法を学びます。

## リソース

- [GitHub Copilot app で issue とプルリクエストを管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
