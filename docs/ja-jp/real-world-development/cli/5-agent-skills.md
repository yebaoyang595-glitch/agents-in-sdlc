---
title: "レッスン 5 - 品質チェック用スキルをカスタマイズして使う"
description: "既存の quality-checks スキルを確認し、レポート形式をカスタマイズして、フィルタリングの検証に使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以外にも、ソフトウェア開発には多くの作業があります。これまでは、コードが動くことを手動で確認し、指示ファイルでコーディング規約に従うようにしてきました。では、テストや lint、継続的インテグレーション (CI) のほかの作業はどうでしょうか。

こうした作業には、**エージェントスキル**が最適です。スキルを使うと、これらの操作を正しく実行する方法を Copilot に伝えられます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` スキルを確認します。
- 結果の表示形式をカスタマイズします。
- スキルを再読み込みして実行します。

## シナリオ

Tailspin Toys では、単体テスト、lint、型チェックに `quality-checks` スキルを使っています。チームは、結果を読みやすくするため、レポートを改善したいと考えています。

## 指示、スクリプト、リソース

エージェントスキルは、エージェントが必要に応じて読み込む、再利用可能なタスク指示、実行可能なスクリプト、補助リソースをまとめたものです。基本的には、スキル名のフォルダーと、その中にある `SKILL.md` という Markdown ファイルで構成されます。この Markdown ファイルには、スキルの内容と呼び出すタイミングを定義する `name` と `description` の frontmatter、および概要と使用方法が記載されています。フォルダーには、スキルの実行時に使うスクリプトやその他のリソースをサブフォルダーとして追加できます。

> [!NOTE]
> スキルに追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` スキルは、プロジェクトにある既存のコマンドを使うため、`SKILL.md` だけで構成されています。

スキルはプロジェクトの `.github/skills` フォルダーに配置するとチームで共有・再利用できるリポジトリアセットになり、ユーザーのスキルフォルダー `~/.copilot/skills` に配置することもできます。

## スキルを確認する

Tailspin Toys チームが単体テスト、lint、型チェックを実行するために作成した `quality-checks` スキルを確認しましょう。

1. Codespace に戻ります。Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. ファイルの冒頭にある `name` と `description` を読みます。description によって Copilot がスキルを呼び出すタイミングを判断できることを確認します。
3. 指示を読み、テストと lint の手順がどのように案内されているかを確認します。
4. まだ **Results output formatting** セクションがないことに注目してください。

## 変更前にスキルを実行する

スキルは、Copilot CLI から直接呼び出すことも、自然言語で指示することもできます。まず、Copilot に3種類のチェックを実行してもらいましょう。

1. Interactive モードでのフィルタリングの会話に戻ります。
2. 次のプロンプトを使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

何が実行され、成功したか、ツールが実際に何を報告したかがわかる、より良いレポートにしましょう。スキルを更新して、その形式でレポートを作成できるようにします。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## 結果の表示形式

   完了したら、実行した各コマンドと、その結果が成功、失敗、または阻害されたかを報告します。テスト件数、所要時間、エラー、警告、その他の指標は、ツールが報告した場合にのみ記載します。失敗や阻害要因がある場合は次に行う対応を示し、スキップまたは未完了のチェックを成功と表現してはいけません。
   ```

3. ファイルは自動的に保存されます。

## 更新したスキルを実行する

変更を加えました。Copilot CLI では、会話を再起動せずに編集したスキルを再読み込みできます。

1. 次のコマンドを入力します。

   ```plaintext
   /skills reload
   ```

2. 変更前と**まったく同じプロンプト**を使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存のエージェントスキルをカスタマイズして使用しました。このレッスンでは、次のことを行いました。

- 単体テスト、lint、型チェック用の `quality-checks` スキルを確認しました。
- 結果の表示形式をカスタマイズしました。
- スキルを再読み込みして実行しました。

この変更は、フィルタリング機能の PR に含めます。次は、Playwright MCP server を使って Copilot がサイトを直接操作できるようにします。[次のレッスン][next-lesson]に進んでください。

## スキルの例

以下はコミュニティによる参考例であり、追加の課題ではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューションのワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図とエクスポートスクリプト一式: `drawio`][drawio-example]
- [ブラウザーテスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
