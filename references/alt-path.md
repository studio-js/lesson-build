# 대체 경로 — Workflow 도구 없이 같은 단계를 메인이 차례로 부를 때

Workflow 동의가 없거나 세션 도구 목록에 Workflow 가 없으면 이 표대로 갑니다(SKILL.md 시작 차례 6). **워크플로 경로와 단계 · 역할 · 통과 조건이 1:1 로 같아야 합니다.** 이 표에 없는 단계를 빼거나 합치지 않습니다(2026-10-15 3차 채점: book 대체 차례에 실습 정합 · 위젯 독자 · 바꿔 말하기 독자 · 팀 라운드 해설이 빠져 있었음).

## 부르는 법 (모든 모드 공통)

1. **역할** = 표의 subagent_type. 세션에 그 에이전트가 등록돼 있지 않으면 `.claude/agents/<역할>.md` 전문을 general-purpose 지시서 머리에 넣습니다(`guides/process_pitfalls.md` §10 ③). 「general-purpose」 칸은 역할 정의 없이 지시서만으로 부르는 단계입니다.
2. **지시서 머리**는 stages.md S1 「머리 블록」 다섯을 메인이 붙입니다(사용자 원문 · `guides/user_directives.md` 가리킴 · [개인 정보] · 팀 금지사항과 학생 말 · 제작자 말 · 작업 폴더). 워크플로가 자동으로 붙이던 것이라 빠뜨리기 쉽습니다.
3. **「[맡은 일]」 본문**은 같은 단계의 워크플로 문자열을 그대로 씁니다. 코드 본문을 통째로 읽지 않고 그 단계만 꺼냅니다:
   ```
   python3.13 "orchestration/lesson_build/tools/wf_task.py" <워크플로 이름(예: final_wf)> <label>
   ```
   `${HEAD}` · `${ROLE(…)}` · `${COMMON}` 은 1 · 2 의 것으로, `${RUN}` 은 날 폴더 `<WD>` 로, 그 밖의 `${…}` 는 같은 이름의 args · 설정 값으로 바꿉니다(book 의 함수 변수 여섯은 아래 「book 본의 함수 변수 풀이」). 끝의 `${STATE(…)}`(진행 기록 지시) 줄은 **빼고**, 결과를 받은 뒤 메인이 state.json 을 씁니다(아래 「진행 기록」). 같은 앞부분의 label 이 여럿이면(예: 고침 단계의 구획 · 위젯 · 팀) 도구가 모두 찍으므로 맞는 것을 고릅니다.
4. **병렬 단계**(표의 「병렬」)는 한 메시지에 여러 Agent 호출로 띄웁니다. 기계 단계(입력 준비 · 조각 나누기)는 메인이 명령을 직접 돌려도 됩니다.
5. **결과 받기**는 verify.md 「결과 받기」와 같습니다: 결과 제목 대조, 죽은 독자 · 빈 결과는 한 번 다시, 그래도 비면 미검증으로 멈춤, 거부 문구. 독자 역할(theory-zero-reader · user-eye-reader · fact-reader · widget-reader · team-round-solver)은 쓰기 도구가 없으니 결과 JSON 은 **메인이** `<WD>/readers/` 에 옮겨 적습니다 — 독자 지시서에 파일 쓰기를 시키지 않습니다(V2 F12).
6. 이 문서의 「`<워크플로>:<label>`」 가리킴은 `wf_task.py --check` 가 코드의 label 과 대조합니다(preflight ⑦-O). label 이 바뀌면 이 문서를 같이 고칩니다.

## 진행 기록 (state.json)

워크플로 경로에서는 역할이 STATE 지시로 씁니다. 대체 경로에서는 **메인이 단계 결과를 받은 뒤** 같은 꼴(SKILL 실행 3)로 씁니다: `stages["<단계>"] = {"done": true, "note": "<한 줄>", "files": [...]}`. 다시 들어갈 때는 마지막 `done: true` 다음 단계부터 같은 표대로 부릅니다.
- redo · final: 키는 워크플로와 같습니다(`S2` · `S4` … `S8`, `F1` … `F6`).
- book: 워크플로가 state 를 쓰지 않으므로 대체 경로는 단계마다 `BOOK-<단계>`(`BOOK-Split` · `BOOK-Edit` · `BOOK-Merge` · `BOOK-Read` · `BOOK-Fix` · `BOOK-Merge2` · `BOOK-Confirm` · `BOOK-Gates` · `BOOK-Team` · `BOOK-Practice`)로 쓰고, 끝나면 워크플로 경로와 같은 `stages["BOOK"]`(status · reads_expected · reads_got · unverified · reasons)를 씁니다. 워크플로 경로는 start_at 이 없어 끊기면 같은 args 로 처음부터 띄웁니다.
- 스냅숏 이름의 `<권>` 은 노트북 파일 이름입니다(예: `snapshots/s8_<과목>-4-l0.ipynb`).

## redo (day_wf.js)

| 단계 | 역할(subagent_type) | 「[맡은 일]」 본 | 입력 | 통과 조건 |
|---|---|---|---|---|
| S1 | 메인 | — | 원문 · 설정 | `python3.13 orchestration/lesson_build/tools/module_config.py <설정>` 문제 0, `<WD>/anchor.md` 원문 20자 이상(날짜 포함). day_wf 머리 assert 와 같은 조건 |
| S2 | lesson-diagnoser | `day_wf:S2-diagnose` | main 판 이론 · 실습, 모듈 계획 | `diag.md` 첫 줄 = 표지 제목 |
| S3 | **메인** | — | diag.md | decisions.md 다섯 장(stages.md S3) |
| S4 | lesson-scaffolder | `day_wf:S4-scaffold` | decisions.md | run_gates `--only path,validate,quiz_ids` 실행 오류 0 · id 같음(또는 예상한 차이) |
| S5 병렬 | section-writer(묶음마다) · figure-maker · widget-maker · team-round-writer · practice-writer | `day_wf:S5-write-<묶음>` · `day_wf:S5-figures` · `day_wf:S5-widget` · `day_wf:S5-team` · `day_wf:S5-practice` | brief_*.md · layout.md | 맡은 셀 게이트 0. 결정이 「그대로」인 역할은 부르지 않음(그림 · 위젯 · 팀). 실습 권이 있으면 practice-writer 는 늘 |
| S6 | day-assembler | `day_wf:S6-assemble` | patch_*.json | run_gates 전부 PASS, 분량은 보고만 |
| S7 준비 | 메인(기계) | `day_wf:S7-prepare` | 사본 | 구획마다 `nb_text.py --section N`, 「배정 구획 수 == [section] 카드 수」 |
| S7 병렬 | user-eye-reader · fact-reader · theory-zero-reader(구획마다) · widget-reader(위젯 펜스가 있으면, 위젯이 「그대로」여도) · team-round-solver(팀 라운드가 있으면) | `day_wf:S7-user` · `day_wf:S7-facts` · `day_wf:S7-zero-s<N>` · `day_wf:S7-widget` · `day_wf:S7-team` | nb_text 글 · 그림. 위젯 파일은 사본 빌드 `<WD>/widget/build/<과목>/<이름>.html`, 없으면 저장소 산출물 | 제목 대조, 죽은 독자 = 미검증 |
| S8 고침(≤2회) | section-writer(구획마다) · figure-maker(blocker 의 fig = 그림 셀 id) · practice-writer(blocker 의 book = l1) · widget-maker · team-round-writer → day-assembler | `day_wf:S8-fix<회>-<구획>` · `day_wf:S8-fix<회>-fig` · `day_wf:S8-fix<회>-practice` · `day_wf:S8-apply<회>` | blocker. 그림 안 글자 → 그림 담당, 실습 권 → 실습 담당, 나머지 글 → 구획 집필(V2 F14) | run_gates PASS |
| S8 확인 | user-eye-reader · theory-zero-reader(고친 구획) | `day_wf:S8-prepare<회>` · `day_wf:S8-confirm-user<회>` · `day_wf:S8-confirm-zero<회>-s<N>` | 다시 뽑은 글 | blocker 0 |
| S8 끝 | day-assembler(기계) | `day_wf:S8-snapshot` | 사본 | 스냅숏 `s8_<권>`, 마지막 run_gates PASS |
| S9～S13 | SKILL 단계 표와 같음(워크플로 밖이라 두 경로가 같음) | | | |

## final (final_wf.js)

| 단계 | 역할 | 「[맡은 일]」 본 | 통과 조건 |
|---|---|---|---|
| F0 | 메인 | — | final-day.md 차례 F0 |
| F1 병렬 | lesson-diagnoser(앞 날 셋씩 + 마지막 날 지금 판) | `final_wf:F1-inv-<날들>`(둘 다 찍힘 — 앞 것이 앞 날, 뒤 것이 마지막 날) | 결과 첫 줄 = 각 권 표지 제목 |
| F2 초안 | lesson-diagnoser | `final_wf:F2-draft` | plan.md |
| F2 비판 병렬 | user-eye-reader · team-round-solver(반박) | `final_wf:F2-critic-ref` · `final_wf:F2-critic-battle` | 죽은 비판은 plan_critique.md 에 미검증으로 |
| F2 고침 | lesson-diagnoser | `final_wf:F2-fix` | **멈춤: 사용자 확인** |
| F3 | lesson-scaffolder(final 모드) | `final_wf:F3-scaffold` | run_gates `--only path,validate` 실행 오류 0 |
| F3 병렬 | section-writer(레퍼런스 모드, 묶음마다) · figure-maker · team-round-writer(대항전 모드 — 문항과 문항 밖 셀) | `final_wf:F3-ref-<묶음>` · `final_wf:F3-figures` · `final_wf:F3-battle` | 수 확인 스크립트 끝 줄 OK, BUILD_BATTLE · BATTLE_FORM PASS |
| F4 | day-assembler | `final_wf:F4-assemble` | 아래 GATE 한 줄 PASS |
| F5 준비 | 메인(기계) | `final_wf:F5-prepare` | ref.md · battle_full.md · battle_blind.md |
| F5 병렬 | user-eye-reader · fact-reader(레퍼런스) · team-round-solver 풀이 셋 · 반박 · fact-reader(조건 대조) · team-round-solver(진행 점검) | `final_wf:F5-ref-user` · `final_wf:F5-ref-facts` · `final_wf:F5-bat-solve<N>` · `final_wf:F5-bat-rebut` · `final_wf:F5-bat-conditions` · `final_wf:F5-bat-run` | 죽은 독자 = 미검증 |
| F6 고침(≤2회) | section-writer · team-round-writer → day-assembler → 확인 둘 | `final_wf:F6-fix<회>-ref` · `final_wf:F6-apply<회>` · `final_wf:F6-prepare<회>` · `final_wf:F6-confirm-ref<회>` · `final_wf:F6-confirm-bat<회>` | 매 회 GATE PASS, blocker 0 |
| F6 끝 | day-assembler(기계) | `final_wf:F6-snapshot` | `<WD>/gates/f6_final/summary.json` 에서 battle_form · numbers PASS |
| F7～F9 | final-day.md 와 같음 | | |

**F4 · F6 의 GATE 한 줄**(final_wf 의 GATE 와 같은 인자, `<회>` 마다 `--out` 만 바꿈):
```
python3.13 orchestration/lesson_build/tools/run_gates.py <레퍼런스 사본> <대항전 사본> --module orchestration/lesson_build/modules/<모듈>.json \
  --before <WD>/stage --out <WD>/gates/f4 --battle-answers <WD>/haeseol/answers_<수업일 숫자>.json \
  [--battle-ids <결정 3장 id 차례>] [--quiz-new …] [--quiz-gone …] --numbers "<WD>/stage/battle_numbers.py,<WD>/stage/verify_l0_numbers*.py"
```

## book (theory_book_wf.js)

워크플로 11단계와 같은 차례입니다. 조각 하나에 편집자 하나, 독자는 주제마다 둘(처음 보는 학생 · 바꿔 말하기)에 위젯 펜스가 든 주제는 위젯 독자 하나를 더합니다.

| 단계 | 역할 | 「[맡은 일]」 본 | 통과 조건 |
|---|---|---|---|
| Split | 메인(기계) | `theory_book_wf:split` — `python3.13 orchestration/theory_3layer/nb_topic_split.py split <사본> <WD>/book_scr` | 셀 0 제목 · 주제 목록 · 주제마다 지금 자수 · 위젯 펜스 목록(src · 든 주제) |
| Edit 병렬 | theory-editor(주제마다) | `theory_book_wf:ed:<주제>` | 조각 게이트 0, 결과가 없는 주제가 있으면 그 주제만 다시 — 그래도 없으면 미검증 |
| Merge | theory-finisher | `theory_book_wf:merge` | ok, 게이트 |
| Read 병렬 | theory-zero-reader(주제마다) · general-purpose 바꿔 말하기 독자(주제마다, 페르소나 `orchestration/persona_v4/personas/learner_weak.md`) · widget-reader(위젯 펜스가 든 주제마다) | `theory_book_wf:zeroAsk` · `theory_book_wf:wk:<주제>` · `theory_book_wf:widgetAsk` | 제목 · 주제 대조, 죽은 독자 = 미검증. 위젯 파일은 저장소 산출물 `<콘텐츠 저장소>/widgets/<과목>/<이름>.html`(book 은 위젯을 다시 빌드하지 않음) |
| Resplit | 메인(기계) | `theory_book_wf:resplit` | |
| Fix 병렬 | theory-editor(blocker 가 있는 주제마다) | `theory_book_wf:fx:<주제>` | |
| Merge2 | theory-finisher | `theory_book_wf:merge2` | ok |
| Confirm 병렬 | theory-zero-reader(고친 주제) · widget-reader(위젯 blocker 가 있던 주제) | `theory_book_wf:zeroAsk` · `theory_book_wf:widgetAsk`(확인 문장을 덧붙임) | 죽은 독자 = 미검증 |
| Gates | theory-finisher | `theory_book_wf:gates` | 게이트 전부 · 불변(구획 · 소제목 · 퀴즈 id 차례) |
| Team | general-purpose(`team_round` ≠ keep) | `theory_book_wf:team` | ok · 결과 있음 |
| Practice | general-purpose(짝 실습이 있으면 늘) | `theory_book_wf:practice` | ok · check 면 실습 파일 그대로 · fix 면 바뀜 |
| 보충 독자 병렬 | fact-reader · user-eye-reader | 아래 「book 보충 독자 지시」 | 제목 대조, 죽은 독자 = 미검증 |
| S8 · S9～S13 | stages.md 「book」 6 · 7 과 같음 | | |

**book 본의 함수 변수 풀이**(args · 설정 이름이 아니라 「부르는 법」 3 의 바꾸기로는 채울 수 없는 것. `orchestration/theory_3layer/theory_book_wf.js` 의 같은 이름 const · 함수 정의). 도구 경로는 `orchestration/` 아래(`validate_nb.py` · `house_style/sentence_len.py` · `house_style/lint_sec_scale.py` · `house_style/check_title_cites.py` · `theory_3layer/nb_topic_split.py`), `<사본 폴더>` = 이론 사본이 든 폴더:

| 변수 | 쓰는 본 | 메인이 채울 값 |
|---|---|---|
| `${GATE(nb)}` | merge · merge2, PREVIEW 안 | 「게이트: `sentence_len.py <nb> --json` 초과 0, `validate_nb.py <nb> --kind basic --json` pass · issues 0 · 경고 수 편집 전 이하, `lint_sec_scale.py <nb>` 0건, `check_title_cites.py <사본 폴더>` 0건」 — `--exec` 없음(최종 Gates 에서 한 번) |
| `${PREVIEW(scr, 주제)}` | ed: · fx: | 「`nb_topic_split.py preview <사본> <scr> <주제> <scr>/preview_<주제>/notebooks/<과정>/<모듈 폴더>/<권 파일>` 로 저장소 꼴 미리보기를 만들고(짝 실습 사본이 있으면 같은 폴더에 복사), 그 미리보기에 `${GATE}`」. `<scr>` = ed: 는 `<WD>/book_scr`, fx: 는 `<WD>/book_scr_fix`(S8 고침은 `<WD>/book_scr_s8`) |
| `${MEASURE}` | split · ed: · resplit | 명령이 아니라 정의 문장 그대로: 「조각 코어 글자 수 = 마크다운 셀에서 <details>…</details> 를 뺀 본문의 공백 · 줄바꿈 제거 문자 수(raw · code 셀 제외).」 |
| `${WFILE(src)}` | widgetAsk | `<콘텐츠 저장소>/widgets/<src>.html`(src 는 split 결과 widgets 의 값, 예: `time-series/ar-ma-lab`) |
| `${FIXPART}` | practice | `practice_mode` 에 따라 FIXPART 정의의 두 문단 가운데 하나: check 면 「(2) 실습은 읽기만 한다」 문단, fix 면 「(2) 실습 노트북의 보이는 글을 고친다」 문단을 그대로 |
| `${extraLine}` | zeroAsk · widgetAsk | Read 단계는 빈 문자열(줄을 지움). Confirm 단계는 처음 보는 학생 「고친 뒤 판을 다시 읽는 확인입니다. 이해하지 못한 곳만 blockers 로 냅니다.」, 위젯 독자 「고친 안내 문단을 다시 따라 하는 확인입니다. 화면과 어긋난 곳만 blockers 로 냅니다.」 |

**보충 독자 수**: 두 경로 모두 **둘(fact-reader · user-eye-reader)** 입니다. 위젯 독자는 보충 독자가 아니라 Read · Confirm 단계의 한 석이라(워크플로도 같음) 보충 단계에서 다시 부르지 않습니다. 위젯 펜스가 있는데 Read 에 위젯 독자 결과가 없으면 그 단계가 미검증입니다.

**book 보충 독자 지시**(redo 의 decisions · diag 대신 「고정 목록이 결정」):
- fact-reader — 입력: 합친 사본 · `<WD>/stage/before_l0.ipynb` · 짝 실습 사본과 `before_l1.ipynb` · nb_text 글. 맡은 일: 불변 대조(구획 · 소제목 수와 차례, 코드 셀, 퀴즈 문항 · 보기 · 정답 · id), 실습 사본이 before 와 같음(`practice_mode: check`), 새로 생긴 수의 출처, 그리고 **실습 정합 — 다시 쓴 이론의 용어 · 구획 제목을 짝 실습 글이 같은 말로 부르는가**(실습 쪽 어긋남은 「실습(보고만)」).
- user-eye-reader — 입력: nb_text 글 · 그림 · 이번 원문 · `guides/user_directives.md`. 결정 문서 대신 「차례는 그대로, 설명만」이 기준.

**결과 받기(book 끝)**: status 「ok」 또는 「blocker 남음」 · `reads_expected == reads_got` · `unverified` 0 · `reasons` 0(편집자 결과 없음 · 팀 · 실습 결과 없음 · 실습 파일 상태 어긋남 · 최종 게이트 ok false — 워크플로가 「미검증」으로 돌려주는 이유와 같음). 대체 경로에서는 메인이 단계마다 같은 것을 셉니다.
