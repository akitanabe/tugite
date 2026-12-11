# Execution Orchestration

## Identity and responsibility boundary

この reference は確定済み Implementation Unit の dispatch、implementation context、monitoring を所有する。Unit の再設計、acceptance、review finding の裁定は親に残す。

## Dispatch readiness

<!-- @contract impl-lead-dispatch-integrity -->
親は dependency が accepted または外部 precondition が満たされ、Unit の8 field、selected isolation、明示した Writable Scope assignment と target membership、verification environment が実行可能であることを確認する。dispatch 直前に current HEAD が expected accepted baseline と一致することを確認する。初回 dispatch と変更を残していない再試行では許可済み repository state と照合する。同じ Unit の correction や変更を引き継ぐ再試行では、現在の Candidate Snapshot と許可された Unit-owned 差分に一致することを確認する。expected accepted baseline は最初の Unit では固定した run base、次の Unit では直前の accepted commit とする。他者所有の変更、未承認の変更、snapshot drift は許容しない。不足、不一致、または material repository / execution drift が結果を変える場合は dispatch せず `stop-incomplete` とする。
<!-- @/contract -->

準備済み委譲文書の route / tier / handoff を利用する。担当や環境が利用できない場合は相違を示し、黙って別の分担へ置き換えない。

<!-- @contract impl-lead-fresh-dispatch -->
初回実装・修正・再試行は fresh context を既定とする。continuation は同じ Unit の同じ担当が、実行中のプロセスなど安全に引き継ぎにくい現在の状態を保持する必要がある場合に限り、その状態と理由を親が記録する。同じ Unit というだけでは理由にならない。別 Unit・別責務・失効した前提・独立観測には fresh context を使う。
<!-- @/contract -->
<!-- @only codex -->

fresh Implementer を起動する場合は `fork_turns = "none"` を指定する。
<!-- @/only -->

fresh / continuation のどちらにも、元の Unit Data と指示、追加指示、base、現在の repository state / Candidate Snapshot、修正・再試行の対象と根拠、必要な surrounding context と検証条件を渡す。以前の判断は根拠を現状と照合してから利用する。handoff はさらに、`../../../references/writable-scope.md` の Writable Scope Method に従って親が確定した assignment / target membership を含む。実装方針、保証範囲、検証方法、finding の採否、受け入れは親が所有する。Implementer に assignment の推測や暗黙拡張をさせない。追加 region が Unit scope 内なら親が explicit assignment update と target membership を確定して再 handoff し、Unit scope の拡張を要するなら update せず `stop-incomplete` とする。

<!-- @contract impl-lead-playbook-handoff -->
親は実装開始時に `../../../references/implementation-playbooks.md` を参照し、選択済みの Playbook を適用する。初回委譲、修正、再試行では同じ Playbook 名と対応する短い指示を渡す。Bug Fix では TDD 適用条件も引き継ぐ。direct route でも同じ規定を適用する。Playbook 未記載の既存計画は共通規則で進め、未記載だけを readiness 不足としない。明示された未知の名称や矛盾する選択は、範囲や要件を変えず上流に確認する。
<!-- @/contract -->

<!-- @contract impl-lead-permanent-test-handoff -->
親は初回・修正・再試行の既存 handoff に `../../../references/permanent-test-design.md` の共通規範を含める。実装者は追加・変更・削除する恒久テストにこの規範を適用する。direct route でも同じ規範を使う。
<!-- @/contract -->

Bug Fix の TDD 適用は Playbook の共通定義に従う。それ以外では、Implementer は Red → Green → Refactor で外部から観測可能な振る舞いを実装する。全 Playbook と共通経路で、正常、境界、異常、failure path、side effect の order / retry / partial failure / idempotency を applicable な範囲で検証する。meaningful Red が成立しない変更では failing test を捏造せず、pre-change evidence、理由、alternative verification を返す。commit は `impl-lead` 親が所有し、Implementer は commit しない。

## Monitoring

<!-- @contract impl-lead-monitoring -->
Human が明示した monitoring / intervention criteria は15分の既定より優先する。既定の elapsed time は最後の meaningful progress、output、state change を起点にする。そこから15分未満は status inquiry を行わず、15分経過は inquiry を許すだけで abnormality や mandatory poll を意味しない。elapsed time だけでは interrupt しない。tool failure、明示された block、contradictory evidence、user interruptionなど concrete signal がある場合だけ必要な介入を判断する。
<!-- @/contract -->

返却された diff と evidence は worker report を真と仮定せず、親が repository state から再観測して Verification Gate へ渡す。
