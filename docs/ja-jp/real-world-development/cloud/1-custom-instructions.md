---
title: "演習 1 - カスタム指示 (クラウド エージェント)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot クラウド エージェント →][next-lesson]

生成 AI を使ううえで、コンテキストは重要です。作業の手順に決まりがある場合や、Copilot に知っておいてほしい背景情報がある場合、その情報にアクセスできるようにしましょう。[指示ファイル][instruction-files]を使うと、Copilot に「何を」するかだけでなく、「どのように」実行するかも伝えられます。

この演習では、次の作業を行います。

- リポジトリのカスタム指示とパスを対象とする指示ファイルを使って、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加します。

> [!NOTE]
> VS Code および CLI のハーネスとは異なり、この演習ではプロンプトの実行前後を比較しません。Copilot クラウド エージェントは GitHub issue を非同期に処理するため、リアルタイムの比較が難しいためです。このハーネスの後半で、クラウド エージェントが作成したプルリクエストをレビューするときに、指示ファイルの効果を確認できます。

## 指示ファイル

### シナリオ

優れた開発チームである Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば、次のとおりです。

- データ レイヤーには必ずユニット テストを用意します。
- UI はダーク モードにし、現代的な見た目にします。
- TSDoc のドキュメント コメントをコードに追加します。
- 各ファイルの先頭に、そのファイルの役割を説明するコメント ブロックを追加します。

指示ファイルを使って、Copilot がこれらの開発手法に沿って作業できるようにします。

### カスタム指示

カスタム指示を使うと、Copilot にコンテキストや希望を伝え、コーディング スタイルや要件を理解したうえで、より適切な提案やコード スニペットを生成できるようになります。規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体に適用する指示も、特定のファイルやタスクに適用する指示も作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**要求で Copilot に送信される単一の指示ファイルです。技術スタック、開発中の内容の概要、ベスト プラクティスなど、ほとんどのチャットや CLI 要求に関係するプロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類に指示を適用するためのファイルです。TypeScript や Astro などの言語、UI コンポーネントの作成、ユニット テストの追加といった作業を対象にできます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われます。コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot クラウド エージェントは、リポジトリ レベルの指示と `applyTo` フロントマターで適用先を指定した `*.instructions.md` ファイルの両方を使います。
>
> Copilot は、AGENTS.md や CLAUDE.md など、ほかの標準形式の指示ファイルにも対応しています。[対応する指示ファイル形式][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベスト プラクティス

指示ファイルの作成方法について詳しく説明することは、このワークショップの範囲外です。ただし、サンプル プロジェクトには代表的な構成例があります。基本的には、次の点を意識してください。

- `copilot-instructions.md` には、作成中のものやプロジェクト構成、全体のコーディング標準など、プロジェクト全体に関する指示を記載します。
- `*.instructions.md` には、ユニット テスト、Astro コンポーネント、データ レイヤーなどのファイルの種類や、特定タスクに関する指示を記載します。
- 自然な言葉で、明確な指示と例を使います。

指示ファイルの作成方法も、AI の使い方と同様に一つだけではありません。実際に試し、プロジェクトやシナリオに合った方法を見つけましょう。

> [!TIP]
> GitHub Copilot を使う各プロジェクトには、充実した指示ファイルのセットを用意することをお勧めします。このプロジェクトのファイルを確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまな作業向けの指示があることに気付くでしょう。
>
> Copilot に指示ファイルの生成を依頼することもできます。操作方法は利用する環境によって異なります。たとえば VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` を使います。各環境のレッスンで、該当する操作を説明します。
>
> テンプレートや出発点を探していますか？指示ファイル、カスタム エージェント、その他のリソースを集めたリポジトリ [awesome-copilot][awesome-copilot]を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる指示ファイルを確認してください。中心となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** にある **GitHub Actions Workflows** の指針も確認してください。これらは、Copilot とのあらゆるやりとりに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ レイヤー、テストなどに関する指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象のファイルを決める glob を指定しています。ここでは、`**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. このプロジェクトのユニット テストを作成する際の指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` の末尾までスクロールします。`unit-tests.instructions.md` などの別の指示ファイルや、プロジェクト内の既存ファイルへのリンクがあります。大きな指示セットを小さく再利用可能なファイルに分け、Copilot が参照できる例を示せます。ここに記載されたパスは、リポジトリのルートではなく指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションではプロジェクトのコーディング標準を説明していますが、コード内のドキュメントはまだ必須ではありません。次の手順で、TSDoc のドキュメント コメントとファイル ヘッダーのルールを追加します。

## 新しいリポジトリ標準を追加する

ここで行う編集は、コード内のドキュメントを TSDoc のドキュメント コメントとファイル レベルのコメント ヘッダーで記述する、というプロジェクト全体のルールを追加することです。後続の演習で issue を割り当てると、クラウド エージェントはこのルールに従います。

編集の前に、作業用のブランチを作成します。クラウド エージェントは issue の対象ブランチにある指示を読み取りますが、編集内容も整理してコミットしておきます。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前の説明のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を伝えるファイルです。リポジトリのコーディング標準を記載し、コード提案の改善に役立てましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。ここではプロジェクトのコーディング標準を説明していますが、コード内のドキュメントに関するルールがありません。そのため、生成されたヘルパーにドキュメント コメントがありませんでした。
3. 既存の標準の直後に、次の Markdown 行を追加します。これにより、Copilot にファイル ヘッダーと TSDoc のドキュメント コメントを追加するよう指示できます。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ レベルの `.github/copilot-instructions.md` には全体に適用する指示を、`*.instructions.md` には言語、ファイルの種類、特定のタスクに関する指示を記載します。ここで追加したドキュメント コメントのルールのように、プロジェクト全体に適用する標準はリポジトリ レベルのファイルが適しています。

## 指示の変更をコミット、プッシュ、マージする

クラウド エージェントは、issue の対象ブランチから指示ファイルを読み取ります。次の演習で Copilot に issue を割り当てると、Copilot は `main` からブランチを作成します。そのため、クラウド エージェントが変更した指示を読み取れるように、`main` にマージする必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開き、マージします。次の演習で issue に割り当てると、クラウド エージェントがこの指示を読み取ります。

> [!TIP]
> このワークショップで `main` に直接作業する場合は、ブランチを作成せずに `main` へコミットできます。ここでは、実際のプロジェクトと同じ手順を体験できるようブランチを使っています。

## まとめと次の手順

このプロジェクトの指示ファイルが Copilot にコンテキストを伝える方法を確認し、リポジトリ全体に適用される標準を追加しました。このハーネスの後半で、クラウド エージェントが作成するプルリクエストを確認し、追加した標準が適用されていることを確認できます。

次は、[最初の issue を Copilot クラウド エージェントに割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 向けのより良いカスタム指示を書くための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどを集めたリソース][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
