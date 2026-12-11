# Verification Gate

## Identity and inputs

Verification Gate は direct / delegated の全 Unit に必須であり、親が acceptance oracle と最終裁定を所有する。親は Task Specification、comparison base、Acceptance Criteria、diff、evidence、surrounding context を固定し、同じ input variant 内で evidence identity を維持する。input variant が変わっても共通の parent oracle を維持する。

<!-- @contract impl-lead-verification-gate -->
親は obligation、oracle、validation plane を確定し、reviewer の Pass や Implementer の report を Unit acceptance の根拠にしない。
<!-- @/contract -->

## Baseline self-QA

<!-- @contract impl-lead-verification-gate-applicability -->
meaningful Red または changed behavioral test の妥当性を acceptance evidence に使う場合だけ BMO を適用する。適用時は Expected Observation の導出前に、配布相対 path `../../../references/behavior-model-observation.md` を load し、identity `# Behavior Model Observation` と `Identity and boundary`、`Inputs and ownership`、`Method`、`Result contract`、`Stop boundary and reintegration` の各 section を検証する。load、identity、required section の不足・不一致では対象 evidence の QA を推測で続けず `stop-incomplete` とする。

resolved Behavior と評価対象から独立した authoritative context を BMO consumer input とし、Expected Observation と meaningful variation を評価対象の diff / test から逆算せず導出する。BMO が unresolved meaning を返した場合、親が authority を再解決できなければ accept しない。BMO は actual verification や verdict を所有しない。

mutation evidence は behavior、test、executable contract に applicable な場合だけ必須とする。親は検証方向と必要な evidence を選び、要求違反の変種では obligation の meaningful violation を対応する assertion が検出するか、正当変種では独立した要求・契約を満たす変更を誤拒否しないかを別々に確認する。正当性は対象 test や現実装だけから導出せず、provenance / 適用範囲と成立条件を保持する。outside-slice decoy が誤反応しないことも applicable な場合に確認する。

実行前に baseline と変種の exact target、byte / diff identity、owned dirty state、既知 failure、runner / command / environment / membership、対象 assertion と予測される観測、復元手順と復元確認を固定する。対象 assertion への到達と結果を追い、syntax / setup / runner / 環境 failure、別 Case の failure、未実行を対象の検出や誤拒否の実証と混同しない。復元後は同じ baseline identity と既知 failure に照らして再確認し、baseline が Green なら Green へ戻ったことを確認する。

すべての終了経路で、後続の修正・review・commit より前に baseline byte / diff と owned dirty state を復元して確認する。task-owned かつ安全に完全復元できる範囲だけを一時変更し、mutation-only test / fixture / helper / config / dependency を candidate / deliverable に含めない。復元が不明なら後続の write / commit を止め、状態の evidence を残して stop-incomplete とする。mutation が安全に適用不能なら、その理由と代替 evidence が acceptance に十分か親が裁定し、不足なら accept しない。恒久的な contract mutation test を作らない。
<!-- @/contract -->

親は Expected Observation を automated test、Gunte predicate / contract、fixture / oracle、明示された場合の EVAL、または native inspection の適切な validation plane に対応させる。prose layout、reviewer Pass、test 数、Gunte check だけから semantics を推論しない。

changed test artifact は normal、boundary、error / exception、side-effect failure の applicable case、observable What、oracle independence、削除・skip・弱体化、mock / stub leakage を確認する。Gunte predicate は empty / overbroad slice、decoy、custom parser、Gunte 自身の projection / serialization / drift 保証との重複を避ける。

Verification Gate は diff 全体について AC coverage、scope / exclude、responsibility boundary、dependencies、適用した場合の TDD evidence または代替証拠、side-effect safety、focused / related verification、baseline failure と未実行事項を一次確認する。missing evidence は reviewer で補わない。

親がこの Gate を直接実行する。テストの妥当性を裁定するための独立の reviewer は起動しない。obligation、oracle、validation plane、Expected Observation、necessary verification、mutation applicability と最終 adjudication は親が所有する。

<!-- @contract impl-lead-playbook-evidence -->
受入は合意済み保証に対する証拠の十分性と妥当性で裁定する。Playbook への準拠は受入条件にしない。TDD を適用した場合はその証拠を評価し、適用しなかった場合は代替証拠を評価する。TDD 未実施だけでは差し戻さず、必須証拠が不足する場合は通過させない。
<!-- @/contract -->

## 受入証拠と恒久テストの裁定

<!-- @contract impl-lead-verify-test-design -->
親は同じ Candidate Snapshot に対して、今回の受入証拠と、変更した恒久テストの維持価値・回帰検出能力を別々に裁定する。恒久テストは `../../../references/permanent-test-design.md` に従い、追加・変更・削除した範囲を確認する。
<!-- @/contract -->

受入証拠の判断では、期待値を合意済みの挙動と照合し、対象の誤挙動を識別できるか、削除や弱体化で必要な証拠が失われていないかを確認する。足りない観測を特定して判定に必要な最小限の検証を行う。証拠が十分なら追加を求めない。

恒久テストの判断では、維持すべき回帰に対する検出漏れと、正当な変種の誤拒否を既存の根拠と反例に照らす。最初から恒久テストとして書かれた探索も維持価値を確認する。受入証拠が十分でも、必要な回帰検出能力の喪失や変更テストの規範不適合は修正する。広い探索に維持の根拠がなければ必要最小限に整理し、無関係な既存スイートの棚卸しは行わない。既存テストは必要な受入証拠として参照できる。production-only / no-change では恒久テスト差分の確認は非適用でも、受入証拠の確認は必要である。

## Transient Acceptance Verification

<!-- @contract impl-lead-targeted-verification -->
通常の検証で合意済み保証の証拠が十分なら、高度な検証は追加しない。必要な場合だけ、Unit の保証対象、既存証拠の不足と具体的リスクに合う手法を選ぶ。
<!-- @/contract -->

- Property-based Testing は入力の組み合わせに対する不変条件を確かめる。
- Model-based Testing はモデルから導いた操作列・状態遷移で実装を確かめる。
- Model Checking はモデルの状態空間で不変条件の破壊や矛盾を探す。実装の証拠として扱うには、観測に関係する状態・遷移・前提が実装と対応することを確かめる。
- Mutation Testing は永続テストの検出漏れ・過剰制約を確かめる。適用判断と双方向の証拠は上記 Baseline self-QA に従う。

<!-- @contract impl-lead-transient-verification -->
一時検証は task-owned で安全に復元できる範囲で行い、上記の baseline identity、観測の妥当性、実行エラーの区別、終了経路ごとの復元確認を適用する。検証専用コード・モデル・変異・fixture・helper・スクリプト・dependency は Candidate Snapshot と deliverable に含めず、保証に必要な実装・永続テストの修正だけを反映する。復元が確認できなければ既存の停止境界に従う。判定不能な結果を成功の証拠にせず、必須証拠が不足する場合は通過させない。
<!-- @/contract -->

必要な証拠と裁定を保持する。例えば再現に必要なら入力・seed・操作列・モデルと実装の対応・反例を記録する。恒久基盤、mutation score 管理、永続台帳や固定報告 schema は要求しない。

## Finding の裁定

採用前に、観測と前提の妥当性、合意済みの要求・不変条件・責務・境界との関係を親が確認する。入力・操作・状態の正当性を独立した要求から判断する。不正状態でも実装が不変条件を破って作れるならその生成原因を修正する。検証モデルや前提だけが不正状態を作るなら検証を修正する。

合意済み保証に欠陥があれば原因を修正し再検証する。合意済み保証の必須証拠不足には必要な検証を行い、恒久テストの見逃し・誤拒否や規範不適合は必要な範囲で修正する。必須証拠の不足や必要な回帰検出能力の喪失が残る状態では通過させない。保証対象外の変異や成立しない仮定のために実装・テストを足さない。guard、重複 validation、retry、抽象化、テストを追加する前に、既存構造の修正・削除で保証を回復できるか確認する。指標改善のためだけの追加、範囲外 refactoring、無条件な横展開は行わない。

<!-- @contract impl-lead-report-scope-findings -->
保証・検証範囲に不足がある可能性や範囲外の有意な問題は、内容と根拠を既存の完了報告へ残す。未確認の懸念は確認済み欠陥と区別し、合意済み保証の必須証拠不足と混同しない。これらの発見から保証・実装範囲や完了阻害条件を独断で追加しない。合意済み要求の成立に不可欠な authority 外の対応は既存 authority gap / incomplete boundary に従う。
<!-- @/contract -->

採用した修正は Unit Lifecycle の Implementation correction に戻し、Candidate Snapshot の更新と影響を受けた証拠・適用条件の再確認につなげる。
