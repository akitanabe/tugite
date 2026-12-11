<!-- @only claude -->
---
name: impl-lead
description: >-
  明示起動時だけ、委譲計画の実行準備を確認し、実装、Verification Gate、受入、final verification、安全な統合まで所有する public workflow。
disable-model-invocation: true
---
<!-- @/only -->
<!-- @only codex -->
---
name: impl-lead
description: >-
  明示起動時だけ、委譲計画の実行準備を確認し、実装、Verification Gate、受入、final verification、安全な統合まで所有する public workflow。
---
<!-- @/only -->
<!-- @only cursor -->
---
name: impl-lead
description: >-
  明示起動時だけ、委譲計画の実行準備を確認し、実装、Verification Gate、受入、final verification、安全な統合まで所有する public workflow。
disable-model-invocation: true
---
<!-- @/only -->

# impl-lead

## Identity and authority

`impl-lead` は Human が明示的に起動した場合だけ、request、Plan、または established direction から implementation work を受け取る public workflow である。自然言語の実装依頼だけから暗黙に起動せず、別 workflow から自動遷移しない。

<!-- @contract impl-lead-execution-ownership -->
<!-- @anchor impl-lead-execution-ownership-relation -->
親は委譲計画の実行時 readiness、execution capability、execution orchestration、Acceptance Gates、Unit commit / acceptance、run-wide final verification、integration / closeout を一つの run として所有する。Model Construction は mandatory phase にしない。
<!-- @/contract -->

<!-- @contract impl-lead-authority-boundary -->
入力 Plan、request、established direction の outcome、Acceptance Criteria、scope、constraints、authority を input authority とし、run の上限にする。要求成果を成立させるために input authority 外の material work が必要なら、blocking authority gap として上流または Human へ返し、`stop-incomplete` とする。要求成果と独立した input authority 外の material finding は obligation へ昇格させず report-only incidental finding として保持し、run acceptance を阻止しない。
<!-- @/contract -->

<!-- @contract impl-lead-external-effects-pointer -->
`../../references/external-effects.md` が、implementation、verification、integration、cleanup を含む run 全体に適用する external Action の cross-cutting pre-action safety boundary と適用手順を所有する。
<!-- @/contract -->

親は各 Action に同 reference を適用し、実行 eligibility と result safety を裁定する。Git / worktree 固有の procedure は `references/run-owned-lifecycle.md`、post-diff specialized review は `references/risk-gate.md` が所有する。

## 委譲文書の受領と実行準備

実装対象の委譲文書がある場合は、その内容を受け取る。名前・書式だけで有効と判断せず、元プランとの対応、Unit Data、担当・引継ぎ・順序・検証と前提の不足を確認する。
通常の Plan / request / established direction から実装する場合で委譲計画がまだないときだけ、`../impl-plan/SKILL.md` の計画責務を利用して委譲文書を用意する。実装を依頼する input authority がある場合は、その範囲で計画から実行へ進める。
選択済み Playbook の適用と、Playbook を記載していない既存計画の扱いは `references/execution.md` に従う。
impl-plan 単独の呼び出しは文書を返して終了する。文書の存在や種類から実行許可を導かず、毎回固定の追加承認も要求しない。

<!-- @contract impl-lead-plan-consumption -->
Unit Data の正本は `../impl-plan/SKILL.md` である。親は準備済み委譲計画の分解・担当・引継ぎ方針を保持し、無条件に Unit Design や委譲計画を作り直さない。
<!-- @/contract -->

## Programmatic Flows

### delegation-readiness-control

Trigger: 委譲文書を受領し、実行が未開始である。

Inputs: 委譲文書、元プランと input authority、current repository / dependency state、担当・環境の可用性、Unit ID と dependency 対応。

Procedure:

1. 元プランとの対応、8 field、担当・context・順序・検証・前提の存在と Unit ID の一意性、dependency の参照先を確認する。
2. current state と計画の前提、担当・環境の可用性、変更範囲と実行権限を照合する。
3. 不足・不一致がある場合は、相違と実行できない理由を返して execution を停止する。

Outcomes: 計画に沿って readiness 確認済みの Unit 集合、または理由を伴う `stop-incomplete`。

前提が崩れた場合は黙って別計画へ置き換えず、影響と不足を上流または Human へ返す。新しい意味判断が必要なら現在の実行を継続しない。

## Run lifecycle

<!-- @contract impl-lead-isolation-selection -->
execution 前に integration target と selected isolation の repository / worktree identity、canonical path、base / current HEAD、tracked / untracked / ignored state、task path collision、ownership、single-writer 条件、integration / cleanup authority を確認する。Human の checkout / isolation constraint がある場合は、安全性を確認したうえでその指定を既定より優先する。指定された user-owned resource の作成、integration、cleanup は `impl-lead` の暗黙の所有範囲にせず、個別に与えられた authority の内側だけで扱う。Human の指定がない場合は `references/run-owned-lifecycle.md` の run-owned route を選ぶ。
<!-- @/contract -->

通常は Unit を dependency order で serial execution する。parallel implementation はこの workflow の policy に含めない。

<!-- @contract impl-lead-unit-lifecycle -->
各 Unit は次の順で進める。Verification Gate、Risk Gate、Test Gate、Writing Gate を Acceptance Gates と呼ぶ。親が finding の採否と各 Gate の通過可否を裁定し、条件付き Gate の `not-applicable` と未実行・未解決を区別する。

1. Implementation: `references/execution.md` により readiness、route、tier、context、Writable Scope、TDD、monitoring を確定して実装する。
2. Verification Gate: `references/verification-gate.md` により全 Unit の AC に対する保証と evidence を確認する。
3. Risk Gate: concrete risk が受入判断を変え得る場合に限り、`references/risk-gate.md` により専門的観測と裁定を行う。external Action の safety / risk precondition は Action より前に確認する。
4. Test Gate: changed test artifact がある場合に `references/test-gate.md` により coverage / validity を確認する。該当しない場合は `not-applicable` とする。
5. Writing Gate: 全 Unit で `references/writing-gate.md` により成果物と親のコミットメッセージ案を確認する。
6. Commit: 全 applicable Gate の有効な通過証拠が揃った後、確認済みの成果物とメッセージを親が一つの commit に固定する。
7. Accepted: commit が成立し内容の一致を確認した場合だけ到達する Unit の終了状態とする。
<!-- @/contract -->

### Candidate Snapshot and correction

<!-- @contract impl-lead-snapshot-integrity -->
Candidate Snapshot は未コミットの検証・レビュー対象を同定する。親は expected accepted baseline / comparison base、追加・削除を含む exact diff / content identity、index / working tree の owned state、対象 membership を固定する。Unit 外・他者所有の変更と一時的な mutation artifact を除外する。各 Gate では同じ snapshot を使い、観測前後に current state と照合し、レビュー中は writer を入れない。整合を確認できない観測を通過証拠に使わない。

採用した finding は未受入 Unit 内の Implementation correction とし、メッセージだけの修正は親が行う。修正後に snapshot を更新し、before / after diff から影響する証拠と適用条件を特定して必要な検証・レビューをやり直す。影響しない証拠は有効性を確認して保持する。Writing Gate の bounded correction は専用 reference に従う。必要な証拠が得られない、権限内で閉じない、または同じ証拠で進展しない場合は `stop-incomplete` とする。
<!-- @/contract -->

### Commit and Accepted

<!-- @contract impl-lead-commit-closure -->
親は全 applicable Gate の通過証拠と、確認済み Candidate Snapshot・コミットメッセージの一致を確かめてから、当該 Unit の成果物だけを 1 Unit = 1 Commit として固定する。Commit 工程では新たな意味判断、実装修正、メッセージ作成を行わない。commit の親/base、成果物、メッセージ、HEAD / index / working tree を確認し、確認済み成果物・メッセージおよび許可された既存 state との一致が確認できたときだけ Accepted とする。failure、unknown result、mismatch では Accepted とせず、state と evidence を保持し既存 safety / incomplete boundary に従う。accepted commit は amend、reopen、renormalize しない。
<!-- @/contract -->

<!-- @contract impl-lead-final-verification -->
<!-- @anchor impl-lead-final-verification-relation -->
全 Unit の acceptance 後に run-wide final verification を実行する。全 accepted commit を含む selected execution tip を対象に、各 Unit の run-wide verification と repository-native required gate を実行する。結果は `passed`、`failed`、`not run`、`unverified` を区別し、external environment を利用できない結果は `unverified` とする。required gate が `failed`、`not run`、`unverified` のいずれかなら Green としない。親は累積 diff と commit range を一次情報として、accepted commit 全体で名称、comment、DocBlock、document の意味が相互に矛盾しないことを確認する。

accepted Unit は reopen、amend、renormalize しない。Final Correction Unit は run-wide final verification 後の bounded exception であり、Implementation Unit Design の軽量版ではない。次の8条件をすべて満たす場合だけ、親は Final Correction Unit を直接構成できる。

1. failure が一つの具体的な correction obligation に閉じている。
2. owner を一つの既存 accepted Unit に一意に帰属できる。
3. correction が input authority の内側にある。
4. owner Unit の purpose、Acceptance Criteria、responsibility boundary を変更しない。
5. owner Unit の既存 `scope.change` の内側だけで修正でき、`scope.exclude` に触れない。
6. owner Unit の semantic dependency、public contract、external effect、accept / rollback boundary を変更しない。
7. observable な correction postcondition に対応する focused verification と run-wide final verification を事前に確定できる。
8. split / merge、Unit boundary、semantic dependency、independent acceptability の再判断を必要としない。

Final Correction Unit の8 fieldは既存 boundary と failure evidence から一意に導出する。`id` は run 内一意、`purpose` は具体的な failure の局所解消、`acceptance_criteria` は failure observation の解消を証明する observable postcondition、`scope` は owner Unit の既存 `scope.change` 内、`implementation_freedom` は局所的な実装方法、`constraints` は owner Unit と input authority から継承する制約、`depends_on` は owner Unit への semantic dependency と全 accepted commit を含む selected execution tip の repository precondition、`verification` は確定済みの focused verification と run-wide final verification とする。Final Correction Unit 自体の accept / revert boundary は新しい correction commit とする。

Final Correction Unit は同じ run で1つだけ構成できる。親が correction の主目的に合う Playbook を `../../references/implementation-playbooks.md` から一つ選ぶ。fresh `focused-implementer` がその Playbook で実装し、通常の Unit Lifecycle に従って applicable Gate を通した後に親が新しい commit として固定する。accepted 後に run-wide final verification を再実行し、`passed` でなければ新しい Final Correction Unit を連鎖させず `stop-incomplete` とする。8条件の一つでも満たさない failure も `stop-incomplete` とする。
<!-- @/contract -->

final verification が Green の場合だけ、run-owned route では `references/run-owned-lifecycle.md` により integration と cleanup eligibility を別々に裁定し、Human 指定 route では明示された ownership / authority の内側だけで closeout する。external Action がある場合は `../../references/external-effects.md` を適用する。

## Completion and report

`accepted` は全 Unit accepted、run-wide final verification Green、要求された integration が確認済みで、必須 external Action が verified `実行済み` または Human により明示的に不要化され、blocking authority gap がない場合だけ返す。必須 external Action が `未実行` または `結果不明` なら evidence / retention state を保持して `stop-incomplete` とする。`stop-incomplete` となった run の accepted commits は selected execution ref に保持し、部分 integration しない。

conversation final report には Unit 状態、commit / branch / integration、Verification Gate / verification、Risk Gate の結果 / applicability、Test Gate の結果 / applicability、Writing Gate、external effect state、final verification、residual risk、cleanup / retention、blocking authority gap、report-only incidental finding を記す。Verification Gate で見つかった保証・検証範囲の不足の可能性と範囲外の有意な問題は、確認状態と根拠を添えてこの報告へ含める。固定 ledger や persistent report schema は作らない。

## Reference ownership

- `../impl-plan/SKILL.md`: Unit Data と委譲計画の作成責務
- `references/execution.md`: implementation dispatch と monitoring
- `references/verification-gate.md`: mandatory Verification Gate と Test QA baseline
- `references/risk-gate.md`: risk-directed specialized review
- `references/test-gate.md`: changed test artifact の coverage / validity acceptance
- `references/writing-gate.md`: 成果物とコミットメッセージ案の writing review
- `references/run-owned-lifecycle.md`: worktree、integration、cleanup
- `../../references/external-effects.md`: repository 外も含む side-effect safety

## Non-goals

- scope 外 outcome、Acceptance Criteria、authority の追加
- execution-time renormalization、parallel implementation、persistent execution ledger
- Model Construction、Issue / PR 更新、release、version 更新の暗黙実行
