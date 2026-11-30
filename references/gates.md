# 게이트 — run_gates 가 돌리는 것과 PR 앞 검사

게이트 하나하나의 규칙은 검사기 코드와 정본에 있습니다. 이 문서는 「무엇을, 어느 단계에서, 어떤 명령으로」만 적습니다.

## 한 번에 돌리기

`orchestration/lesson_build/tools/run_gates.py` 가 아래 게이트를 권 종류(이론 · 실습 · 레퍼런스 · 대항전)에 맞춰 차례로 돌리고 PASS/FAIL 한 줄과 게이트별 적발 수를 냅니다. 모듈 설정(`modules/<모듈>.json`)에서 자료 환경 변수 · 모듈 낱말 · 수업일을 읽습니다. 인자 꼴과 결과 JSON 의 키는 run_gates.py 머리 주석이 정본입니다.

지키는 것:
- **저장소 경로 꼴에서 돌린다.** `…/notebooks/<과정>/NN-<모듈 폴더>/…` 꼴이 아니면 모듈 ≥ 09 게이트와 lint 팀 범위가 꺼져 헛통과합니다. validate 의 `MODULE_GATE_OFF` 경고가 보이면 결과를 버립니다(`guides/process_pitfalls.md` §5 ③).
- **`--exec` 는 run_gates 하나로 직렬.** 하네스는 동시에 둘까지이고, 셀 시간 초과 FAIL 은 부하를 먼저 의심해 단독으로 다시 돌립니다(§3-2 ②). 워크플로 안에서 여러 에이전트가 각자 `--exec` 를 돌리게 하지 않습니다.
- 하네스 cwd 는 날 폴더나 스크래치이고, 끝나면 저장소 안 산출물이 없는지 `git status --short` 의 `??` 로 봅니다(§3-2 ③).
- 게이트가 통과를 주는데 결함이 보이면 게이트가 읽은 입력 수부터 의심합니다(§5 ①②).

## 게이트 목록

| 게이트 | 명령(따로 돌릴 때) | 이론 | 실습 | 레퍼런스 · 대항전 | FAIL / 경고 |
|---|---|---|---|---|---|
| 규격 · 실행 | `python3.13 orchestration/validate_nb.py <nb> --kind basic\|practice\|reference --exec --json` (수업일 마감은 `--lesson-date`) | ○ | ○ | ○ | pass · issues 0 |
| 지양어 · 팀 규칙 | `python3.13 orchestration/house_style/lint_sec_scale.py <nb>` | ○ | ○ | ○ | FAIL 0 |
| 60자 문장 · 퀴즈 해설 | `python3.13 orchestration/house_style/sentence_len.py <nb> --max 60 [--quiz]` | ○ | ○ | ○ | 0 |
| 그림과 코드 어긋남 | `python3.13 orchestration/house_style/rebake_figures.py <nb> [--write]` | ○ | | ○ | 어긋남 0 |
| 수식 렌더 | `node orchestration/lesson_build/tools/katex_check.mjs <nb>` | ○ | ○ | ○ | 오류 0 |
| 모듈 낱말 | `python3.13 orchestration/lesson_build/tools/check_module_terms.py --config <설정> <nb>` | ○ | ○ | ○ | 적발 0 |
| 구획 0 제목 두 번 | `python3.13 orchestration/house_style/dup_section_heading.py <nb>` | ○ | ○ | ○ | 0 |
| 퀴즈 id | `python3.13 orchestration/house_style/quiz_ids.py <nb> --base <before>` (run_gates 는 `--quiz-new` · `--quiz-gone` 으로 예상한 차이를 받고, `--quiz-new` 의 id 를 그 권의 git 이력 — `quiz_ids.py --history <저장소 경로>` — 과 대조) | ○ | ○ | ○ | 전후 같음 또는 예상한 차이만, 새 id 가 이력에 없음 |
| 굵게 별표 노출 | `node orchestration/house_style/check_bold_render.mjs <nb>` | ○ | ○ | ○ | 0 |
| 채점 회귀 | `python3.13 orchestration/timeseries_v6/helper_regress.py <nb 절대경로>` | | ○ | | 전후 같음 · PASS |
| 채점 정본 | `python3.13 orchestration/grader_canon/apply_canon.py <nb> --check` | | ○ | | SAME |
| 제목 인용 | `python3.13 orchestration/house_style/check_title_cites.py <모듈 폴더>` | 폴더 | 폴더 | 폴더 | 0 |
| 코어 자수 | 앞뒤 보고: `python3.13 orchestration/lesson_build/tools/measure.py <after> --base <before> --target N --json`. 한 권만 잴 때: `python3.13 orchestration/theory_3layer/core_budget.py <nb>` | 보고 | | 보고 | 게이트 아님 |
| 밀도(구획당 소제목 · 문단의 수) | `python3.13 orchestration/lesson_build/tools/check_density.py <nb>` (run_gates 의 density, 모듈 12 이후 이론) — 구획당 `###` 4개 이하, 접힘 · 표 · 식 · 목록 · 인용 밖 줄글 문단의 수 6개 이하(수 셈은 number_density.py 의 count). 다른 모듈은 `number_density.py <nb> --base <before>` 로 보고만 | ○ (모듈 12～) | | | FAIL 0 (모듈 12～) · 그 밖은 경고 |
| 답 확인 도우미 정본 | `python3.13 orchestration/lesson_build/practice_kit/embed_kit.py <nb> --check` (run_gates 의 kit) — 노트북 방식 실습의 글 답 확인 셀이 쓰는 공용 블록이 정본과 같은가(없으면 PASS) | | ○ | | 정본과 같음 |
| 레슨 · 노드 제목 | `python3.13 orchestration/house_style/check_lesson_titles.py <콘텐츠 저장소>/courses/<과정>.yml --base main` | yml | yml | yml | 경고 |
| 위젯 | widgets.md | | | | FAIL 0 · WARN 0 |
| 대항전 꼴 | `python3.13 orchestration/lesson_build/tools/check_team.py <대항전> --answers <answers_*.json>` (run_gates 의 battle_form, `--battle-answers` 를 줄 때) | | | 대항전 | BATTLE_FORM PASS |
| 수 확인 스크립트 | run_gates `--numbers "<WD>/stage/battle_numbers.py,<WD>/stage/verify_l0_numbers*.py"` (numbers 게이트) | | | 레퍼런스 · 대항전 | 종료 0 · 끝 줄 OK, 패턴이 0개를 물면 FAIL |

- **퀴즈 id 의 예상 차이는 권별이 아니라 한 목록입니다**(run_gates.py `compare_quiz`). `--quiz-new` · `--quiz-gone` 을 명령의 모든 권에 똑같이 적용하고, 예상한 차이가 실제로 일어났는지는 보지 않습니다(차이가 없어도 PASS). 그래서 한 권에서 지울 id 가 다른 권에서 사라지거나 새 id 가 다른 권에 붙어도 통과합니다. 두 권 모두 퀴즈가 있으면 메인이 결정 문서의 권별 id 표와 `<out>/summary.json` 의 quiz_ids 줄(권마다 「새 · 지움」)을 대조합니다.
- **읽기만 하는 권의 기존 FAIL**(book `practice_mode: check` 의 짝 실습처럼 이 작업이 고치지 않는 권): 고치기 전에 저장소 꼴 사본(아직 main 판)에서 run_gates 를 한 번 돌려 기준선 `<WD>/gates/s1_base` 를 둡니다. 그 권의 FAIL 이 기준선과 같은 게이트 · 같은 적발이면 이 작업의 FAIL 로 치지 않고 S13 「남은 것」으로 보고합니다. 새로 생긴 FAIL 은 막습니다.
- 굵게 별표 노출 검사가 run_gates 에 들어 있는지는 run_gates.py 의 게이트 목록으로 확인합니다. 빠져 있으면 S6 · S10 에서 따로 돌립니다.
- 2026-10-26 부터 모듈 12 이후 이론은 밀도가 게이트입니다(마지막 구획에 소제목이 많고 수를 나열한 문단이 경고만으로 남았던 것). 자수와 달리 「줄일 글자 수」가 아니라 「구획을 나누는 법 · 수를 놓는 자리」를 고치는 기준이라 에이전트에게 그대로 줍니다. 고칠 때는 수를 지우지 않고 표 · 식 블록 · 「자세히」 접힘으로 옮깁니다.
- 코어 자수 · 레슨 제목은 보고와 경고입니다. 자수를 게이트로 에이전트에게 주지 않습니다(`guides/theory_volume_spec_20260910.md` §2 ⑤, `guides/process_pitfalls.md` §1-3 ①).
- **`core_budget.py --compare` 는 접힘을 코어로 합치는 작업(folddown) 전용입니다.** 「접힘 수가 실제로 줄어야」 등을 FAIL 로 보므로 redo · book 의 앞뒤 보고에 쓰면 엉뚱한 FAIL 이 납니다. 앞뒤 보고는 `measure.py <after> --base <before> --target N` 입니다.
- **수업일 마감(`--lesson-date`)**: run_gates 기본 `auto` = 모듈 설정의 그 날 date. validate 는 실습 마감이 「그 날 date + 14」와 같은지만 보고 오늘 날짜와 비교하지 않으므로, 이미 지난 수업일의 권을 다시 고쳐도 FAIL 이 아닙니다. 날짜를 손으로 주지 않습니다.
- 문체 검사(`orchestration/house_style/tone_check.py`)는 S9 house-tone 이 돌립니다. run_gates 에 넣지 않습니다. `--before` 를 주면 고치기 전후의 대체어 몰림 후보(`house_style/drift_check.py`)도 info 로 찍습니다(2026-10-26) — 고친 사람은 후보마다 판단을 결과에 적습니다.
- **사본 폴더의 제목 인용 검사**(2026-10-26): `check_title_cites.py` 는 노트북이 있는 폴더 안에서 인용한 제목을 찾습니다. 고친 권 한두 개만 둔 시험 폴더에서는 다른 날 제목을 못 찾아 「어긋난 인용」이 거짓으로 나오므로, 저장소 꼴 시험 폴더에 main 의 다른 권을 함께 두고 돌립니다(`day_push.py` 는 저장소 경로에서 돌아 해당 없음).
- **`--allow-title-change`**(run_gates · validate 의 인자): 실습 권의 validate 는 이론 구획 제목(`##`)이 바뀌면 제목 동결 검사로 FAIL 합니다. 이론 구획 제목을 바꾼 날에만, 실습 사본에서 그 제목을 부르는 곳을 새 제목으로 맞춘 뒤(`check_title_cites.py` 0) 메인 판단으로 run_gates 에 `--allow-title-change` 를 줍니다(day_wf 는 args `allow_title_change: true` 로 받아 S4～S8 의 모든 run_gates 명령에 붙임). 기본은 끔이고, 켜면 결과 요약에 「제목 동결 우회」가 찍히므로 S13 보고에 바꾼 제목을 적습니다. content-pr 은 실습 권 validate 를 이 인자로 돌립니다.

## 단계별로 무엇을 보나

| 단계 | 범위 | 기대값 |
|---|---|---|
| S4 뼈대 | validate `--exec`(실행 오류만), quiz_ids | 실행 오류 0, id 같음(또는 4장 표의 예상한 차이만) |
| S5 각 역할 · S8 고침 | 맡은 셀에서 모듈 낱말 · 60자 · KaTeX · lint · 지양어 — `run_gates.py <맡은 셀 권> --module <설정> --only lint,sentence_len,katex,module_terms,lexicon`(lexicon = validate 를 --exec 없이 돌려 어휘 issue 만 셈, 권 단위 issue 는 무시) | 0 (전 권 게이트는 S6) |
| S6 · S8 | run_gates 전부(사본, 저장소 경로 꼴). day_wf 는 args 의 `allow_title_change` · `quiz_new` · `quiz_gone` 을 명령에 붙임 | PASS |
| F4 · F6 (final) | run_gates 전부 + battle_form + numbers(final_wf 의 GATE) | PASS |
| S9 뒤 | run_gates 전부 | PASS |
| S10 | 저장소 파일에서 run_gates 다시, 제목 인용(모듈 폴더) | PASS, 0 |
| S12 | PR 앞 검사(아래) | STOP 0 |

## PR 앞 검사와의 관계

PR 은 content-pr 에이전트가 `orchestration/pr_worktree.sh`(레슨 삭제가 있으면 `pr_worktree_rm.sh`)로 올립니다. 그 스크립트의 「PR 앞 검사」는 run_gates 와 겹치지만 같지 않습니다.

- 커밋 전에 멈추는 것: 「STOP K-05」 <과정> 모듈 10 이후 실습 권의 [채점] 셀이 채점 정본과 다를 때, 「STOP M-18」 id 없는 퀴즈 문항 자리가 main 판과 다를 때.
- 경고: 「WARN K-22(a)～(f)」, 「WARN M-46」. 경고 줄은 PR 보고에 옮깁니다. 내용은 `guides/process_pitfalls.md` §7 「검사」 문단.
- **모듈 낱말 검사와 KaTeX 는 PR 에서 돌지 않습니다.** run_gates 가 S10 저장소 경로에서 PASS 여야만 보장됩니다. S10 뒤에 손으로 고친 셀이 있으면 run_gates 를 한 번 더 돌린 뒤 PR 로 넘깁니다.
- 검사 통과는 `gh pr checks <PR> --json name,bucket` 으로 pass · skipping 이 아닌 검사 수를 세어 판단합니다(§7 ①). `--watch` 종료 코드로 읽지 않습니다.
- 머지 뒤 `python3.13 orchestration/check_sync.py <main sha>` 가 ok 여야 LMS 에 반영된 것입니다(§8 ①).
- 커밋 서명 줄은 그 세션 하네스가 준 줄을 `CLAUDE_TRAILER` 로 넘깁니다(§7 ⑪).
- 위젯 산출물(`<콘텐츠 저장소>/widgets/<과목>/`)도 저장소 파일입니다. 노트북 PR 과 함께 올릴지 따로 올릴지는 widgets.md.

## 공용 게이트를 고쳐야 할 때

이 흐름 안에서 validate_nb · lint_sec_scale · check_docs · preflight 를 고치지 않습니다. 고칠 일이 생기면 날 작업을 멈추지 말고 메인에게 보고하고, 메인이 `guides/process_pitfalls.md` §5 ⑤(safe_patch 원자 편집) · §6-1 · §6-2 차례로 따로 고칩니다. 그 게이트를 쓰는 워크플로가 도는 동안은 미룹니다.
