---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つの pull request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフローで GitHub Copilot CLI を使いました。このレッスンでは、次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを調べ、用意されたフィルタリング issue を見つけました。
- 星評価を追加し、転送したブラウザーで結果を確認して、最初の pull request（PR）を手動でマージしました。
- フィルタリング issue から始め、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム命令でエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol（MCP）サーバーを追加し、実際のブラウザーでフィルタリングを確認しました。
- 品質保証（QA）カスタム エージェントを作成して選択し、要件、カバレッジ、スキルの結果、ブラウザーでの根拠を評価しました。
- フィルタリングの変更全体を確認し、フィルタリング PR の Agent Merge を許可しました。
- コンテキスト、モデル、共有、cloud agent への任意の委任に使う slash command を確認しました。

## リリースした内容

ワークショップでは、更新した `main` からそれぞれ別のブランチを作成し、2 つの PR を完成させました。

1. **星評価:** 既存の `starRating` と評価がない状態をゲーム カードに表示します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、命令を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルと関連テストを追加します。

フィルタリングの計画から PR の作成までは、同じ会話とブランチを使いました。ワークショップを簡潔にするため、作業を 1 つの PR にまとめました。

## さまざまな検証方法

自動テスト、自分で行うブラウザー確認、MCP を使った Copilot のブラウザー操作という複数の方法でコードを確認しました。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA は、要件とテスト カバレッジのレビューをその結果にまとめてから、PR に進みました。

追加するテストは、実際の不足を補う必要があります。QA の実行で新しいテストが不要と判断される場合もあります。マージを許可する前に、コードと根拠を確認してください。変更を加えた後は、影響する根拠を更新します。

## ベスト プラクティス

Copilot に与えるコンテキストとツールは、作業の結果に影響します。このワークショップでは、命令を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズは会話をまたいで再利用し、チームの必要に合わせて調整できます。命令は標準を設定し、スキルは繰り返し行うタスクを説明し、カスタム エージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて **モードとモデル**を選びます。**Plan** は実装前に方針を検討するとき、**Interactive** は小さな変更を確認しながら進めるとき、**Autopilot** は範囲を明確に定めたタスクに使います。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

インフラストラクチャと同じくらい、コンテキストも重要です。**何を**作るか、**なぜ**必要か、**どのように**作るかを明確に説明すると、結果が大きく変わります。

## さらに確認する

中心的なワークフローは完了しました。Copilot CLI には、他にも確認できる機能があります。

- `/review` を使って、コード レビュー エージェントに変更を分析してもらいます。
- `/rubber-duck` を使って、問題を説明し、別の視点を得ます。
- `/fleet` を使って、独立したサブタスクを並列で調整します。
- `/worktree` を使って、別のタスクを分離します。
- `/delegate` を使って、Copilot cloud agent にタスクを依頼します。

## 次のステップ

どのツールも、使い続けることが上達への近道です。本番コード、趣味のコード、長年作りたいと思っていた小さなアプリなどで活用してください。チームと学びを共有し、他の人から学びましょう。そして、ドキュメントを確認してください。

ターミナルから Tailspin Toys を拡張する場合は、オプションの[Foundry Backer Concierge シリーズ][foundry]に進みます。他の環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI で pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
