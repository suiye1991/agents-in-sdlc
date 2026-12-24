---
title: "レッスン 4 - カスタム命令で Copilot を導く"
description: "リポジトリの命令を確認し、ドキュメント標準を追加して、フィルタリング コードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを進めたい場合は、その指針を Copilot が参照できるようにします。[命令ファイル][instruction-files]には、作成するコードだけでなく、その構成方法も記述します。フィルタリング機能を作成したので、Copilot が使った命令を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリ全体やパス単位の命令がエージェントに適用される方法を確認します。
- コーディング標準に従うよう命令ファイルを更新します。
- 命令ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。

- コメントではコードを言い換えるのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポート関数では、目的、パラメーター、戻り値を TSDoc/JSDoc で文書化します。`db` 引数を注入できる場合は、それも記述します。
- 再利用可能な Astro コンポーネントでは `Props` の契約を文書化し、関連コードの変更時にはコメントも最新の状態に保ちます。
- 既存の書式設定と lint の指針を維持します。

命令ファイルを使って、Copilot がこうした実践方法に沿ってタスクを実行できるようにします。

## 命令ファイル

カスタム命令を使うと、コーディング スタイルや要件を Copilot に伝え、より適切な提案やコード スニペットを得られます。リポジトリ全体に適用する命令も、特定の種類のファイルに適用する命令も作成できます。

命令ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対するすべてのリクエストで Copilot に送られる単一の命令ファイルです。多くのリクエストに関係するプロジェクト全体の情報を記述します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル形式、タスクに関するガイドラインです。

> [!NOTE]
> 他の命令形式とサポート状況は環境によって異なります。特定の形式を利用する前に、[カスタム命令のサポート リファレンス][custom-instructions-support]を確認してください。

## プロジェクトのカスタム命令を確認する

スターター プロジェクトには命令ファイルが用意されています。変更する前に、内容と効果を確認しましょう。

1. Codespace に戻ります。
2. Codespaces エディターで `.github/copilot-instructions.md` を開きます（ターミナルではありません）。
3. プロジェクトの簡単な説明とコーディング ガイダンスを確認します。この命令は、リポジトリでの Copilot とのやり取りすべてに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データ層、テストなどの命令があります。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この値によって命令が適用されるファイルの glob が決まります。
6. `.github/instructions/drizzle.instructions.md` を開き、他の命令ファイルや既存のプロジェクト ファイルへのリンクを確認します。大きな命令を再利用できる小さなファイルに分け、参考資料へのリンクを設定できます。

## チームの指針に合わせて命令ファイルを更新する

既存の命令はよい出発点ですが、まだ不足があります。新しく生成する TypeScript に TSDoc コメントを追加するため、基本となる `copilot-instructions.md` を更新します。

1. `.github/copilot-instructions.md` を開き、35 行目付近にある **Code formatting guidance** セクションを探します。
2. 最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新した指針を使う

Copilot CLI は会話の開始時にリポジトリの命令を読み込みます。命令を保存した後、フィルタリングの会話を終了して再開し、機能のコンテキストを保持したまま新しい指針を読み込ませます。

1. フィルタリングの会話がまだ開いている場合は、`/exit` で終了します。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートから `game-filters-cli` ブランチで、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択を求められた場合は、フィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。

3. Copilot に更新した指針を適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を実行し、変更された TypeScript ファイルを確認します。新しく追加された TSDoc コメントが正確にコードを説明していることを確認します。

## まとめと次のステップ

Copilot CLI がコンテキストを取り込む方法を確認し、機能に新しい標準を適用しました。このレッスンでは、次のことを行いました。

- リポジトリ全体やパス単位の命令がエージェントに適用される方法を確認しました。
- コーディング標準に従うよう命令ファイルを更新しました。
- 命令ファイルがコードに与える影響を確認しました。

次は、既存の agent skill を[カスタマイズして実行][next-lesson]し、lint とテストを一貫して実行できるようにします。

## リソース

- [Copilot CLI 用カスタム命令を追加する][instruction-files]
- [カスタム命令のサポート][custom-instructions-support]
- [効果的なカスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — 命令ファイルなどのコレクション][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
