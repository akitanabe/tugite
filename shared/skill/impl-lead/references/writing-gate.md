# Writing Gate

## Identity and inputs

Writing Gate は全 Unit 必須の writing-only 確認である。親が finding を裁定する。Scope-bound Verification、一般 implementation review、Unit Design は扱わない。

<!-- @contract impl-lead-writing-message -->
親はコミットメッセージ案を作成し、未コミット Candidate Snapshot と共通 packet に添えて `writing-principles-reviewer` に渡す。`../../../references/implementation-review.md` の Writing review と共通 input / finding handling を適用する。
<!-- @/contract -->
<!-- @only codex -->

fresh `writing-principles-reviewer` を起動する場合は `fork_turns = "none"` を指定する。
<!-- @/only -->

## Programmatic Flows

### writing-review-control

Trigger: Verification Gate と applicable Risk Gate / Test Gate が通過し、Candidate Snapshot とコミットメッセージ案が固定されている。

Inputs: Unit Data、expected accepted baseline、Candidate Snapshot、コミットメッセージ案、AC、verification evidence、先行 Gate の結果 / applicability、repository state。

Procedure:

1. HEAD が expected accepted baseline に一致し、index / working tree の対象と差分が Candidate Snapshot に一致することを確認する。不一致では `stop-incomplete` とする。
2. fresh / context-isolated な `writing-principles-reviewer` を一度起動し、read-only / report-only で finding Data を回収する。観測中は writer を入れない。
3. snapshot とメッセージ案を照合し、同一性または結果を確認できなければ `stop-incomplete` とする。
4. finding Data を `parent-adjudication-required` として親へ返す。

Outcomes: `parent-adjudication-required`、または理由付き `stop-incomplete`。

## Parent adjudication and bounded correction

親は各 finding を `adopted`、`rejected`、`unresolved` に裁定する。通過を妨げる unresolved finding は `stop-incomplete` とする。finding がない場合も、親が成果物とメッセージ案について独立観測と根拠を確認して通過を裁定する。

<!-- @contract impl-lead-writing-correction -->
採用した finding は observable behavior、scope、Unit responsibility、public contract、test semantics を変えない局所修正に限る。メッセージだけの修正は親が行い、成果物の writing-only correction は fresh `focused-implementer` に渡す。semantic な修正が必要なら writing-only として扱わず既存の authority / incomplete boundary へ返す。

修正後は before / after の成果物とメッセージを照合し、採用事項に閉じた局所性、非 semantic 性、repository state、先行 Gate の適用条件と証拠の有効性を確認する。影響する証拠を再確認し、影響しない証拠は保持する。親がこれらを確認できる場合は writing reviewer を反復せず、更新された Candidate Snapshot とメッセージを確認済みとして Commit に渡す。確認できない場合は `stop-incomplete` とする。
<!-- @/contract -->
