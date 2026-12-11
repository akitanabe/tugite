# Implementation Playbooks

<!-- @contract implementation-playbook-catalog -->
| Playbook | WU の主目的 | 短い指示 |
| --- | --- | --- |
| Bug Fix | 合意済みの期待挙動と実挙動の差を解消する | 不具合を再現し、原因を修正して、元の不具合が解消したことを確認する。 |
| Feature | 挙動を追加する、または合意に基づいて変える | 合意済みの要求から実装し、追加・変更した期待挙動を確認する。 |
| Refactoring | 外部挙動を保ちながら構造を改善する | 維持する挙動と改善する構造を定め、変更後に両方を確認する。 |
| Performance Improvement | 性能上の問題を解消する | 計測から改善箇所を判断し、同等の条件で変更前後を比較する。 |
<!-- @/contract -->

Playbook は実装・検証の方向付けであり、保証、権限、受入条件の正本は WU と元の要求にある。必要な構造変更などは選択した Playbook に関わらず WU の範囲内で行える。

## Bug Fix の TDD 適用

<!-- @contract implementation-playbook-bug-fix-tdd -->
Bug Fix では、意味のある再現テストを低コストで作れる場合に Red → Green → Refactor を用いる。meaningful Red が成立し得ても、再現テストの作成が実用的でなく、修正前の不具合と修正後の解消を確認できる十分な代替証拠が得られる場合は、その証拠を用いてよい。再現テストを使わない理由と前後の証拠を返す。証拠が不足していれば検証成立としない。この実用性による例外は Bug Fix に限る。
<!-- @/contract -->
