# Verification Judgment

<!-- @contract verification-judgment-axes -->
同じ Snapshot・比較元・合意済みの要求と制約・利用可能な証拠に対して、検証証拠の十分性と、変更した恒久テストの妥当性を別々に判断する。production-only / no-change でも証拠の十分性を確認し、恒久テスト差分の判断だけを非適用とする。
<!-- @/contract -->

## 検証証拠の十分性

obligation、oracle、Expected Observation、validation plane を照合し、oracle と期待観測の根拠を対象実装・テストから独立した要求、不変条件、責務、境界に求める。根拠が不明なら実装から要求を逆算せず未確認とする。対象の誤挙動を証拠が識別できるか、削除・skip・弱体化で必要な証拠が失われていないか確認する。不足する場合は未観測事項と判定に必要な最小限の検証を特定する。証拠が十分なら追加を要求しない。

<!-- @contract verification-judgment-mutation -->
mutation evidence は behavior、test、executable contract に applicable な場合だけ必須とする。親は検証方向と必要な evidence を選び、要求違反の変種では obligation の meaningful violation を対応する assertion が検出するか、正当変種では独立した要求・契約を満たす変更を誤拒否しないかを別々に確認する。正当性は対象 test や現実装だけから導出せず、provenance / 適用範囲と成立条件を保持する。outside-slice decoy が誤反応しないことも applicable な場合に確認する。
<!-- @/contract -->

対象 assertion の観測と setup・runner・環境の失敗を区別する。未実施、未確認、別 Snapshot の結果、reviewer Pass、件数・点数だけで必須証拠の欠落を埋めない。

## 恒久テストの妥当性

`permanent-test-design.md` を使い、追加・変更・削除した恒久テストについて、維持すべき回帰の検出漏れ、正当な変種の誤拒否、維持価値と必要最小限性を確認する。最初から恒久テストとして書かれた探索も今後の回帰防止に必要か判断する。今回限りの探索は残さず、過剰なテストは既存保証を保って整理する。無関係な既存スイートは棚卸しせず、必要な証拠として参照できる。

changed test artifact は normal、boundary、error / exception、side-effect failure の applicable case、observable What、oracle independence、削除・skip・弱体化、mock / stub leakage を確認する。Gunte predicate は empty / overbroad slice、decoy、custom parser、Gunte 自身の projection / serialization / drift 保証との重複を避ける。

<!-- @contract verification-judgment-scope -->
受入証拠が十分でも、必要な回帰検出能力の不足・喪失や変更テストの規範不適合には、必要最小限の恒久テストの修正を特定する。範囲外の有意な問題、任意改善、未確認の懸念は根拠と確認状態を残し、合意済み保証の欠陥や必須証拠不足と区別する。検出した問題から保証・実装範囲を独断で広げない。
<!-- @/contract -->

Implementation Playbook が明示されていれば `implementation-playbooks.md` に照らし、なければ要求と変更目的を根拠にする。不具合の原因と解消、追加・変更した期待挙動、維持する外部挙動と構造改善、同等条件による性能の比較など、目的に必要な観測を選ぶ。Playbook 遵守や TDD 未実施だけを問題にせず、証拠の十分性・妥当性で判断する。
