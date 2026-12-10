<!-- @contract root-readme-title -->
# Tugite v{{release}}
<!-- @/contract -->

Tugite は Claude Code、Codex、Cursor で実装作業を進めるためのプラグインです。親エージェントが依頼内容を実装単位に整理し、適切な担当へ実装を依頼して、品質確認と最終検証まで責任を持ちます。

細かな実装時のルールは [リポジトリガイドライン](docs/repository-guidelines.md) を参照してください。

## 現行の構成

### 公開スキル

- `explain-code`: 対象機能の全体像・処理の流れと、主要処理から終了まで辿れる実際のコード実行フローを示し、各処理の意味・条件・副作用をコード根拠と観測の限界付きで説明します。
- `walkthrough-assist`: コード・テストの既存説明を利用し、処理の意味ごとに理解と妥当性をHumanと対話で確認します。質問・次・skip・終了を選び、発見事項と未確認範囲を整理します。
- `plan-align`: ソフトウェア開発の要求から大枠を提案し、必要性・失敗の許容範囲・保証する振る舞いを短いフロー中心に対話で決め、単一のプランを返して停止します。利用者が指定したときだけ使います。
- `review-propose`: 元プランを保持し、整合した推奨案と効果・複雑さ・負担の比較を返します。採用は利用者が判断します。
- `impl-plan`: 与えられたプランを、実装単位・担当・依存順序・検証が分かる委譲文書へ具体化して終了します。全体規模と分担の最終判断は利用者に残します。
- `impl-review`: 実装済み差分を専門・テスト・記法の共通基準でレビューし、修正表を返して変更前に停止します。

- `visualize-that`: 文書やデータなど任意の入力を、意味と不確実性を保った図解 HTML にします。利用可能な描画機能で実物を確認し、確認できない場合も HTML と理由を返します。利用者が指定したときだけ使います。
- `impl-lead`: 委譲文書の内容と実行時の前提を確認し、実装、コミット前の品質確認、Unit のコミットと受け入れ、最終検証、安全な取り込みまで責任を持ちます。利用者が指定したときだけ使います。
- `test-report`: 指定されたテスト範囲を実行せずに読み取り、意味的に集約した検証範囲と判断に必要な条件・境界・期待結果・根拠、静的に確認した問題、実行確認が必要な疑い、判断材料の不足を報告します。実行や修正は行いません。
- `test-verify`: report の全体・選択した指摘、または直接指定された対象を再確認し、実行結果などに基づいて検証・因果修復して最終検証まで行います。変更不要な場合も結果を返します。利用者が指定したときだけ使います。


調査は通常のエージェントへ、要求から実装方針を対話で決める場合は `plan-align` へ依頼できます。必要な skill だけを選び、各起動条件に従います。固定の自動チェーンにはしません。通常プランは `impl-plan` へ、委譲文書を指定した実装依頼は `impl-lead` へ渡します。

### 実装・レビュー・助言を担うエージェント

実装を担うエージェントは `focused-implementer`、`implementer`、`senior-implementer`、`expert-implementer` です。

<!-- @contract root-readme-risk -->
レビュー担当は `plan-adversarial-reviewer`、`responsibility-boundary-reviewer`、`test-coverage-reviewer`、`test-validity-reviewer`、`over-engineering-reviewer`、`security-side-effect-reviewer`、`static-performance-reviewer`、`writing-principles-reviewer` です。`impl-lead` でテストを追加・変更・削除する実装単位は、coverage と validity の両レビューを受けてから親が受け入れを裁定します。`impl-review` でも変更テストには両レビューを適用し、修正候補として返します。その他の作業手順の起動条件は各 workflow に従い、`writing-principles-reviewer` は作業終了時の最終文章レビューに使います。
<!-- @/contract -->

initial candidate の実装方法について、内容を変更せずに別の視点を返す担当は `plan-quality-advisor` です。レビュー担当と助言担当は判断材料を返し、採否と最終的な受け入れは親エージェントが行います。

入口の変更と使い分けは [workflow の利用先](docs/workflow-migration.md) を参照してください。

## 導入と起動

- [Claude Code プラグイン](https://github.com/akitanabe/tugite/blob/main/plugins/claude/README.md)
- [Codex プラグイン](https://github.com/akitanabe/tugite/blob/main/plugins/codex/README.md)
- [Cursor プラグイン](https://github.com/akitanabe/tugite/blob/main/plugins/cursor/README.md)

## ライセンス

MIT License です。詳細は [LICENSE](https://github.com/akitanabe/tugite/blob/main/LICENSE) を参照してください。
