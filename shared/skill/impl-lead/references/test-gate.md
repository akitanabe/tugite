# Test Gate

## Identity and responsibility

Test Gate は changed test artifact 自体の coverage / validity を確認する。保証の evidence としての信頼性は Verification Gate が確認する。

<!-- @contract impl-lead-test-gate-policy -->
```toml
policy_id = "impl-lead-test-gate-v1"
applicability = "candidate diff changes automated test, fixture, oracle, or executable test contract"
test_only = "applicable"
production_only = "not-applicable"
reviewers = ["test-coverage-reviewer", "test-validity-reviewer"]
snapshot = "same uncommitted Candidate Snapshot and comparison base"
reviewer_access = "fresh / context-isolated; read-only / report-only"
parent_ownership = ["obligation", "oracle", "validation plane", "Expected Observation", "necessary verification", "mutation applicability", "finding adjudication", "Unit acceptance"]
correction = "implementation correction; revalidate affected evidence per Unit Lifecycle"
```
<!-- @/contract -->

## Applicability and input packet

`../../../references/implementation-review.md` の Changed-test applicability and evidence を正本として適用する。
親は Candidate Snapshot の comparison base と exact diffに対して適用条件を確認し、共通 packet と Unit Data、Verification Gate baseline evidence を両 reviewer に渡す。
この gate は同一の未コミット Candidate Snapshot と comparison base に観測を束縛する。mutation applicability と evidence generation は Verification Gate / execution に残す。

親は共有基準に従う coverage の見逃し・欠落と validity の識別能力・正当変種の誤拒否を合わせ、双方向の反例と counterevidence を受入判断へ反映する。制約の原因と誤拒否の影響が同じ finding は重複を整理する。各 reviewer に両方向の網羅を課さず、obligation / Expected Observation と finding 採否は親に残す。静的確認、実行を要する疑い、材料不足を区別し、必要な実証の不足は Pass で埋めない。

## Programmatic Flows

<!-- @contract impl-lead-test-gate-flow -->
### test-acceptance-review-control

Trigger: Verification Gate と applicable Risk Gate が通過し、未コミット Candidate Snapshot が固定されている。

Inputs: Unit Data、expected accepted baseline、Candidate Snapshot / immutable diff、changed test artifact 一覧、applicability、共通 input packet、repository state。

Procedure:

1. HEAD が expected accepted baseline と一致し、index / working tree の対象と差分が Candidate Snapshot に一致することを確認する。不一致では reviewer を起動しない。
2. changed test artifact がない場合は `not-applicable` を返す。ある場合は同じ immutable candidate snapshot と共通 input packet を両 reviewer に渡す。
3. fresh / context-isolated な `test-coverage-reviewer` と `test-validity-reviewer` を起動し、read-only / report-only で finding Data を回収する。両結果の回収まで target に writer を入れず、回収後に同一性を確認する。不一致や結果不足では `stop-incomplete` とする。
4. 両結果を `parent-adjudication-required` として親へ返す。Flow 内で finding の採否や Unit acceptance を決めない。

Outcomes: `not-applicable`、`parent-adjudication-required`、または candidate integrity / input / reviewer result の不足を伴う `stop-incomplete`。
<!-- @/contract -->
<!-- @only codex -->

fresh test reviewer を起動する場合は `fork_turns = "none"` を指定する。
<!-- @/only -->

## Parent adjudication and correction

親は両 reviewer の finding を evidence、AC、scope、risk と照合して `adopted`、`rejected`、`unresolved` に裁定する。material finding がないことや reviewer Pass だけを accept 根拠にしない。必要な evidence が十分で、adopted correction が完了し、acceptance を妨げる unresolved finding がない場合だけ `test-accepted` とする。

adopted finding は通常の implementation correction として`execution.md` の dispatch / handoff に従って渡す。semantic な test correction を含められるため、Writing Gate の writing-only bounded correction には制限しない。変更後は Unit Lifecycle に従って影響する証拠と適用条件を再確認し、影響する coverage / validity goal を fresh reviewer に再観測させて親が再裁定する。

AC、production behavior、scope、Unit responsibility の変更が必要な finding は gate 内で意味を再設計せず、既存の authority / incomplete boundary へ返す。input authority 内で閉じない、必要な evidence を得られない、同じ evidence で進展しない場合は `stop-incomplete` とする。

`test-accepted` または `not-applicable` の結果と根拠を Writing Gate へ渡す。
