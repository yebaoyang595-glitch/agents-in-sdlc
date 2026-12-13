---
title: "演習 4 - エージェントを監視・管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の数回の演習では、Copilot cloud agent にユーザー体験の改善と機能追加に関する3つのタスクを依頼しました。cloud agent は非同期に自律して動作しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。GitHub.com の[エージェントのページ][agents-page]もその1つです。ここでは、開いているプルリクエスト (PR) があるすべてのエージェントタスクを確認できます。エージェントが実行した操作を調べ、進行中のセッションに追加のガイダンスを与えることもできます。

このレッスンでは、次のことを行います。

- エージェントのページで cloud agent のタスクを監視します。
- 進行中のセッションをガイドし、機能の追加を依頼します。

## シナリオ

ハイコントラストモードの作成をエージェントに依頼した後、チームはライトモードも追加するよい機会だと考えました。サイトのスタイルを更新し、切り替え機能を追加しているため、ライトモードも含めるのが自然です。エージェントの作業をガイドし、ハイコントラストモードとライトモードの両方を実装してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左側のペインにあるタスク一覧を確認します。Copilot に割り当てた、次のようなタスクが表示されます。
   - コードベースのドキュメントの更新
   - ゲーム変更用 API の生成
   - Web サイトへのハイコントラストモードの追加
3. 実行中のタスクを選択し、Copilot が実行した作業を確認します。次のような操作が含まれます。
   - リポジトリのチェックアウト
   - Copilot が作業する環境の作成
   - MCP サーバーのセットアップ
   - 割り当てられたタスクを完了するための各種作業

> [!NOTE]
> 表示される手順は、Copilot の作業状況や進め方によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。ここから PR と変更されたファイルを確認できます。

## cloud agent をガイドする

実行中のタスクを確認できたので、Copilot がハイコントラストモードに取り組んでいる間に、ライトモードの切り替え機能も追加するよう依頼します。

1. ハイコントラストモードを追加しているセッションを選択します。正確なタイトルは Copilot が使用した名前や作業状態によって異なります。

    ![Mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セッションを数分確認し、セットアップが完了して作業が始まったことを示すメッセージが表示されるまで待ちます。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Agents ページで、Copilot が作業中のセッションをガイドするダイアログが強調表示されたスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを認識し、作業に含めることを確認します。

## Copilot に作業を進めてもらう

これまでと同じように、Copilot が更新したタスクに取り組みます。メッセージを送信した時点で実行中の手順を終えると、追加の依頼をワークフローに組み込みます。

今回も数分かかります。待つ間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

Copilot cloud agent のタスクを監視してガイドする中心的な場所である Copilot agents ページを確認しました。mission control から、進行中と完了済みのタスクを追跡し、作業内容をレビューして、進行中のタスクに追加のガイダンスを与えられます。

このレッスンでは、次の概念を確認しました。

- mission control と agents ページで cloud agent のタスクを監視する。
- 進行中のセッションに追加の機能を依頼する。

Copilot がアクセシビリティ機能に取り組んでいる間に、[Copilot が作成したプルリクエストを反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
