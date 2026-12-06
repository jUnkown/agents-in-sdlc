---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー エクスペリエンスの改善や機能追加を目的に、GitHub Copilot にいくつかのタスクを依頼しました。コードへのドキュメント追加、デザイン チームが改善できる関連ゲーム機能の作成、ハイ コントラストとライト モードの切り替えを含むアクセシビリティ機能の実装を依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを伝えて改善しましょう。

### シナリオ

生成 AI を利用しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに従います。まず、ドキュメント、関連ゲーム機能、アクセシビリティ機能に関して GitHub Copilot が提案した内容をレビューしてから、チームのほかのメンバーにもレビューを依頼します。

## GitHub Copilot クラウド エージェントのセキュリティ

Copilot クラウド エージェントは、監視されていない状態で非同期にタスクを実行します。安全性を確保するため、次のような制約があります。

- Copilot はリポジトリへの読み取りアクセスのみを持ち、書き込みアクセスはコード用に使うブランチに**限定**されます。
- クラウド エージェントは GitHub Actions 内で実行され、作業用の独立した一時環境を作成します。
- GitHub Actions のワークフローは、人間が承認するまで実行されません。
- 既定では、[外部リソースへのアクセス][agent-firewall]（MCP サーバーを含む）が制限されています。

## 生成されたドキュメントをレビューする

まず、GitHub Copilot クラウド エージェントが作成した最初のプルリクエスト (PR)、つまりコードへのドキュメント追加を、GitHub.com の標準的な PR インターフェイスで確認します。

> [!NOTE]
> PR を確認するとき、GitHub Copilot がファイアウォールでブロックされたという警告が表示されることがあります。Copilot は、外部 MCP サーバーへの呼び出しなど、既定で外部リソースへのアクセスが制限されているため、これは**想定どおり**です。必要に応じて、[クラウド エージェントのファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、PR の一覧を開きます。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR に **[WIP]** が表示されます。Copilot が作業を完了するまで待ってください。数分かかることがあります。その間、休憩したり、これまでに学んだことを振り返ったりしてください。

4. 準備ができたら **Files changed** タブを選択し、変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく追加された TSDoc のドキュメント コメントや、その他のドキュメントを確認します。具体的な変更内容は状況によって異なります。演習 2 の最初に確認したカスタム指示ファイルによって追加された、TSDoc のドキュメント コメント、TypeScript の規約、コメント ヘッダーを探します。
6. 更新内容に問題がなければ **Conversation** タブに戻り、下へスクロールします。
7. 承認待ちのワークフローがあることを示す表示を確認します。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行するボタン](../../../_images/shared-approve-workflows.png)

9. ワークフローがプルリクエストのチェック セクションにキュー登録されます。問題がなければ、単一 Astro アプリのプロジェクト チェックが成功します。完了まで数分かかることがあります。

## GitHub Copilot に変更を依頼する

Copilot との PR 作業は一方通行ではありません。チーム メンバーと同じように、PR やコードのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認し、対応するセッションを開始します。結果は予測できないため、必ずしも適切な依頼文を示せるとは限りません。たとえば、次のような変更を依頼できます。

- 各コード ファイルの先頭に、ファイルの役割を説明するコメント ヘッダーを追加する。
- TypeScript と Astro のファイルに TSDoc のドキュメント コメントを追加する。
- Astro アプリの構成を説明する README を作成する。

1. これらの例を使うか、コードベースに必要なドキュメントについて別の案を考え、**@copilot** をメンションして変更を依頼するコメントを追加します。
2. **View Session** を選択し、Copilot が作業する様子を確認します。更新のために新しいセッションが始まります。
3. **Back to pull request** を選択して PR に戻ります。

    ![プルリクエストに戻るボタン](../../../_images/ex7-back-to-pr.png)

4. Copilot の変更が完了すると、PR に新しいコミットが表示されます。
5. **Files changed** タブを選択して、変更をレビューします。

納得できるまで反復して改善してください。満足したら、ドラフト PR をレビュー可能な状態に変更して `main` ブランチにマージできます。

![PR をレビュー可能な状態にする操作](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue に対して Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルが付いた PR を選択します。
4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 更新に問題がなければ **Conversation** タブに戻り、下へスクロールします。
6. 承認待ちのワークフローがあることを示す表示を確認します。
7. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行するボタン](../../../_images/shared-approve-workflows.png)

8. ワークフローが PR のチェック セクションにキュー登録されます。問題がなければ、単一 Astro アプリのプロジェクト チェックが成功します。完了まで数分かかることがあります。
9. **省略可能:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動でテストできます。Codespace に移動してターミナルを開き、Copilot が作成したブランチ名（例: **copilot/fix-8**）に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。前の作業と同じように、Copilot クラウド エージェントに変更を依頼して反復できます。たとえば、表示する関連ゲームの数を変更したり、コード コメント ヘッダーや TSDoc コメントを追加したりできます（この issue はカスタム指示を追加する**前**に割り当てたことを思い出してください）。**Conversation** タブに新しいコメントを追加すると、Copilot が内容を確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ カスタム エージェントで実装した機能を確認します。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 の mission control で追加を依頼したライト モードの両方が含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR に **[WIP]** が表示されます。Copilot が作業を完了するまで待ってください。数分かかることがあります。

4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 実装を確認し、特に次の点に注意します。
   - モードを切り替える UI コンポーネント
   - 利用者の設定を保存するローカル ストレージの使い方
   - ハイ コントラスト モードとライト モードの CSS またはスタイルの変更
   - アクセシビリティ属性（ARIA ラベル、キーボード操作など）
   - モードの切り替えを管理する JavaScript/TypeScript コード
6. 更新内容に問題がなければ **Conversation** タブに戻り、下へスクロールします。
7. 承認待ちのワークフローがあることを示す表示を確認します。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行するボタン](../../../_images/shared-approve-workflows.png)

9. ワークフローが PR のチェック セクションにキュー登録されます。問題がなければ、単一 Astro アプリのプロジェクト チェックが成功します。完了まで数分かかることがあります。
10. **省略可能:** Codespace でこのブランチに切り替え、アクセシビリティ機能を手動でテストできます。Codespace に移動してターミナルを開き、Copilot が作成したブランチ名に置き換えて次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリケーションを起動し、ブラウザーでハイ コントラストとライト モードの切り替えをテストします。ページを再読み込みしても設定が保持されることを確認してください。

アクセシビリティ カスタム エージェントが、アクセシビリティのベスト プラクティスに沿った機能実装を Copilot に促したことが分かります。アクセシビリティに懸念や改善点がある場合は、前の PR と同様にコメントで **@copilot** に更新を依頼できます。

## 省略可能な演習 — 作業を追加で委任する

クラウド エージェントには、実際のバックログ項目を任せて、別の作業に集中する方法が効果的です。習慣にするため、リポジトリにいくつか issue を作成し、Copilot に割り当ててみましょう。たとえば、次のような作業があります。

- ゲーム詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス ヘルパーに入力検証とエラー処理を追加する。

## まとめ

クラウド エージェントのハーネスを完了しました。各レッスンを通して、次の作業を行いました。

- **このリポジトリに含まれるカスタム指示ファイルを確認し**、クラウド エージェントの出力に反映される内容を学びました。
- **issue を Copilot クラウド エージェントに割り当て**、環境のセットアップ、計画、非同期の作業を確認しました。
- **アクセシビリティ用のカスタム エージェントを作成して使用し**、ハイ コントラストとライト モードの切り替えを追加しました。
- **Copilot エージェント ページを mission control として使い**、進行中のセッションを監視して指示しました。
- **クラウド エージェントの PR をレビューして反復改善し**、`@copilot` に変更を依頼してワークフローを承認しました。

## レビューと次の手順

クラウド エージェントのハーネスはこれで完了です。引き続き学ぶ場合は、ほかのハーネスで今回の内容をさらに掘り下げられます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat のエージェント モードと MCP 統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan モードと Autopilot モード、エージェント スキル、カスタム QA エージェント、Playwright MCP、Agent Merge、クラウド エージェントへの `/delegate` による省略可能なブリッジを使い、ターミナルからレビュー済みの変更を 2 つ実装します。

ご自身のリポジトリで、次のアイデアを試してください。

- リファクタリングやテスト カバレッジの issue をクラウド エージェントに割り当てる。
- 別の分野向けのカスタム エージェントを作成する。
- 異なる技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウド エージェントのセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]
- [Copilot クラウド エージェントのファイアウォールを設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
