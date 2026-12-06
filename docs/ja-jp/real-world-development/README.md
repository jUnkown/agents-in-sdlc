---
title: "実践的な開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完全なアプリケーション、共有バックログを使って、ソフトウェア開発ライフサイクル全体で GitHub Copilot を活用しましょう。変更の計画、コードの作成、動作のテスト、プルリクエストのレビュー、エージェントによる作業の管理を反復して行います。

## シナリオ

開発者として、ボード ゲームのクラウドファンディングを提供する架空の会社 Tailspin Toys に参加します。チームのバックログは GitHub issue として作成済みです。フィルタリングやページネーションなどの機能開発に加えて、アクセシビリティやコーディング標準の改善も含まれています。

## 作業環境を選ぶ

GitHub Copilot は、利用する環境に合わせて使えます。開発方法に合った環境を選択してください。各ワークショップでは、独自のセットアップを行い、共通の Tailspin Toys シナリオを使います。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使います。Plan モードと Autopilot モード、指示、スキル、カスタム エージェント、Playwright MCP、Agent Merge、実用的なスラッシュ コマンドを学びます。

### [GitHub Copilot アプリ][app]

デスクトップ アプリでエージェント セッションを並行して実行し、セッション モードを切り替え、キャンバスで共同作業し、GitHub issue とプルリクエストを管理します。

### [GitHub Copilot クラウド エージェント][cloud]

非同期エージェントに GitHub issue を割り当て、作業に指示を出し、進行状況を監視して、作成されたプルリクエストをレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使います。エディターを離れずに、Copilot Chat のエージェント モード、MCP サーバー、カスタム エージェントを利用します。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
