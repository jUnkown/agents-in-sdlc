---
title: "演習 2 - GitHub Copilot クラウド エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能リクエストなど、さまざまな課題があります。GitHub Copilot クラウド エージェントは、コードの更新や機能の追加といった作業を自律的に実行できます。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。これにより、面倒な作業を委任して開発を加速し、開発者がより大きな課題に集中できるようになります。

このレッスンでは、Copilot クラウド エージェントを使って次のことを行います。

- コード生成環境をカスタマイズします。
- 操作を安全に行う方法を確認します。
- 明確にスコープを定めた issue の重要性を学びます。
- issue を Copilot に割り当てます。

## シナリオ

Tailspin Toys には、解消したい技術的負債があります。最初のサイトを作成した委託先は、ドキュメントを十分に整備しませんでした。まず、アプリケーションのエクスポートされたすべての関数に TSDoc のドキュメント コメントを追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示し、利用者がほかのゲームも引き続き閲覧できるようにします。今の段階では完成度の高い実装は必要ありません。UX の受け入れテストに使えるものを求めています。この作業は現在のブロッカーですが、さらに優先度の高い issue が残っています。

このような作業は後回しになりやすく、Copilot クラウド エージェントに任せるのに適しています。クラウド エージェントに非同期で作業させれば、開発者はほかの作業に集中し、あとで戻って結果をレビューできます。

## GitHub Copilot クラウド エージェントの紹介

[GitHub Copilot クラウド エージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)は、人間の開発者と同じようにバックグラウンドで作業できます。たとえば、[GitHub issue を Copilot に割り当てる][assign-issue]方法があります。割り当てると、Copilot は進捗を記録するドラフト プルリクエストを作成し、環境をセットアップして作業を開始します。作業中でも完了後でも、Copilot のセッションを詳しく確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 適切なスコープの指示が重要

GitHub Copilot に魔法はありません。考える手間を省けるわけではありません。一見簡単そうな作業でも、掘り下げると複雑なことがあります。[クラウド エージェントに依頼するタスクのスコープ][cloud-agent-best-practices]を慎重に定めてください。AI ペア プログラマーとして、段階を踏んで学び、試し、状況に応じて調整しましょう。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習ではカスタム指示と、その指示が Copilot に伝える内容を学びました。カスタム指示のハンズオンを完了していれば `.github/copilot-instructions.md` の効果を確認済みです。まだの場合は、ここで簡単に確認しましょう。Copilot クラウド エージェントに作業を割り当てる前に、このリポジトリに含まれる指示ファイルを読み取り専用で確認して、あとで効果を比べられるようにします。

GitHub の Web UI または、起動済みの場合は Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc のドキュメント コメントに関する指示を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` フロントマターで、指示の適用先が `**/*.test.ts` ファイルに限定されていることを確認します。

次のセクションで **Code lacks documentation** issue をクラウド エージェントに割り当てたら、作成される PR にこれらの指示が反映されているか確認しましょう。後の演習で PR をレビューするときにも取り上げます。

## Copilot クラウド エージェント用の開発環境をセットアップする

誰がコードを書く場合でも、通常は適切な環境と、必要なツールや依存関係を整えるセットアップ処理が必要です。SWE と同様に作業する Copilot にタスクを割り当てる場合も同じです。

クラウド エージェントは、作業環境に [GitHub Actions][github-actions]を使います。`.github/workflows/copilot-setup-steps.yml` に設定する[専用のセットアップ ワークフロー][setup-workflow]を作成すると、エージェントが作業を始める前に実行するツールや依存関係を準備できます。学習しやすいよう、このラボでは必要な設定があらかじめ用意されています。Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、単一 Astro アプリ用にマイグレーションとシードを済ませた SQLite データベースを Copilot が利用できるようにします。

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローに見えますが、いくつか重要な点があります。

- `copilot-setup-steps` という 1 つのジョブが含まれています。このジョブは、Copilot がプルリクエストで作業を開始する前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーにより、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot の実行を待たずに、ワークフローが成功するか確認できます。

## ドキュメントの追加

誰もがドキュメントの重要性を理解していますが、情報が古かったり、ドキュメント自体がなかったりするプロジェクトは少なくありません。このような技術的負債は放置されがちで、生産性を落とし、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメントの作成に役立ちます。クラウド エージェントに任せる issue として最適です。バックグラウンドで必要なドキュメントを作成するため、後の演習で結果を確認しましょう。

1. 新しいブラウザー タブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

    ![issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。一覧に PR が表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が todo リストを作成したことを確認できます。

> [!NOTE]
> Copilot の todo リストが PR に表示されるまで数分かかることがあります。Copilot は先ほど説明したワークフローを実行して環境を作り、プロジェクトを分析して、作業の進め方を決めています。

13. リストと、実行予定のタスクを確認します。
14. プルリクエストのタイムラインを下へスクロールし、Copilot が issue の作業を開始したことを確認します。
15. **View session** ボタンを選択します。

    ![Copilot のセッションを表示する画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示が見えない場合は、ページを更新してください。

16. ライブ セッションをスクロールして、Copilot がどのように問題を解決しているか確認します。コードを調べて状態を理解し、適切な計画を考えて判断し、コードを作成する様子を確認できます。

作業には数分かかることがあります。クラウド エージェントの主な目的は、作業を非同期に行い、ほかのタスクに集中できるようにすることです。この機能を活用し、もう 1 つのタスクをクラウド エージェントに割り当ててから、アプリに機能を追加するコードを書きましょう。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot クラウド エージェントの利点の 1 つは、作業を分担できることです。デザイン チーム向けの関連ゲーム表示に長時間かからないとしても、その時間をほかの作業に使えます。クラウド エージェントに割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. 空のテンプレートを使うため、**Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

    ![issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Copilot が作業を始めたことを示す 👀 が issue の最初のコメントに表示されます。

![issue の作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot クラウド エージェントは SWE と同じように作業するため、常に監視する必要はありません。完了したらレビューできます。次は、カスタム エージェントの作成と使用を確認しましょう。

## まとめと次の手順

このレッスンでは [GitHub Copilot クラウド エージェント][copilot-agents]について学びました。issue を Copilot に割り当て、非同期に作業を実行できます。技術的負債への対処、新機能の作成、別のフレームワークへのコード移行などに活用できます。

次の概念を確認しました。

- コード生成環境のカスタマイズ
- 操作を安全に行う方法
- 明確にスコープを定めた issue の重要性
- issue の Copilot への割り当て

クラウド エージェントがバックグラウンドで作業している間に、カスタム エージェントの作成と使用を始めましょう。[クラウド エージェントは MCP サーバーも利用できます][cloud-agent-mcp]。また、前のモジュールで扱ったカスタム指示も利用できます。

## リソース

- [Copilot クラウド エージェントについて][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウド エージェントのセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
