# 단계 자세히 (S0～S13 · 모드별 차이 · 모델)

역할이 읽을 정본의 장은 역할 정의 파일(`.claude/agents/<역할>.md`)의 「읽을 정본」 표가 정본입니다. 이 문서는 단계의 입력 · 산출물 · 통과 조건과 메인이 할 일만 적습니다. 장은 `python3.13 orchestration/lesson_build/tools/section.py <문서> <장>` 으로 뽑아 읽습니다.

## 날 폴더

한 날의 작업은 `orchestration/lesson_build/runs/<모듈>_dayNN/` 에 모읍니다(스크래치는 재시작 때 지워집니다. `guides/process_pitfalls.md` §10 ⑦). 기본 배치는 아래와 같고, 정확한 파일 이름은 `orchestration/lesson_build/day_wf.js` 머리 주석이 정본입니다.

| 자리 | 무엇 |
|---|---|
| `state.json` | 끝난 단계 · args · 스냅숏 경로 · 저장소 sha |
| `anchor.md` | 이번 요청의 사용자 원문(날짜 포함) |
| `diag.md` · `decisions.md` | S2 진단, S3 메인 결정 |
| `stage/notebooks/<과정>/<모듈 폴더>/` | 저장소 꼴 사본(모듈 ≥ 09 게이트가 켜지는 경로) |
| `snapshots/` | 고치기 전 판(before), S8 끝 판(S9 의 `--before`), S10 반영 전 저장소 판 |
| `widget/` | 위젯 빌드 사본(`build.py --out`), 화면 상태 캡처 |
| `readers/` | 독자 결과(JSON), 고침 기록 |

## S0 모듈 준비 (모듈 설정 파일이 없을 때만)

- 입력: 사용자 원문, 지금 모듈 권들, `guides/lesson_calendar_20260912.md`, `courses/<과정>.yml`(<콘텐츠 저장소> 안), 모듈 함정 문서 `guides/pitfalls_<모듈>.md`.
- 할 일: ① lesson-diagnoser 를 날마다 병렬로 띄워 진단 한 장씩 ② 메인이 모듈 계획 `runs/<모듈>/module_plan.md`(공통 결정 · 낱말 바꿈표 · 날 사이 이름 · 일정 · 물을 것 둘 이하) ③ 사용자 답 원문을 같은 폴더 `decisions_user.md` 에 ④ 낱말 바꿈표를 `guides/glossary_terms.md` 끝 모듈 절로 ⑤ `modules/<모듈>.json` 작성 · 확인(module-config.md, `module_plan` 칸이 ② 를 가리킴).
- 통과: `zsh orchestration/preflight.sh` PASS, 대체어 후보가 `lint_sec_scale.py --terms` 에 걸리지 않음, 설정 필수 키, 모듈 낱말 검사 `orchestration/lesson_build/tools/check_module_terms.py --demo`.
- 함께 읽을 정본: `guides/process_pitfalls.md` §2 · §9, `guides/explanation_method.md` §1-L, `guides/glossary_terms.md` 머리(새 이름 고르는 법).

## S1 지시서 머리

- 메인이 `anchor.md` 를 쓰고 args 를 만듭니다. 원문은 이번 요청의 것이고, 대화 마지막 메시지가 다른 주제여도 이 작업이 유효하다는 문장을 붙입니다.
- 머리 블록(워크플로가 모든 역할 지시서에 붙임, day_wf · final_wf 의 HEAD 와 같은 차례): ① 사용자 원문(날짜 포함, 「이 작업은 유효합니다」 문장) ② 사용자 지시 모음 `guides/user_directives.md` 가리킴(「머리와, 머리의 「작업 종류별 읽을 장」 표에서 이 작업의 종류에 해당하는 장만 읽습니다」 — 항목은 날짜가 아니라 작업 종류로 고름) ③ [개인 정보] ④ 팀 금지사항 정본 `guides/team_prohibitions_20260925.md` 가리킴과 학생 말 · 제작자 말을 나눔(지시서의 낱말 · 예문을 교안에 옮기지 않음) ⑤ 작업 폴더 `<WD>` · 모듈 설정 · 날 결정 · 사본 경로. 기준 `guides/process_pitfalls.md` §1-1 ①～⑥.
- **대체 경로(Agent 도구로 역할을 직접 부를 때)도 이 머리 블록 다섯을 모두 메인이 붙입니다.** 워크플로가 자동으로 붙이던 것이라 빠뜨리기 쉽고, 빠지면 「범위 밖」 거부와 사용자 지적 재발이 생깁니다.
- 통과: day_wf 머리의 assert(원문 길이 하한 · 설정 필수 키). 대체 경로는 같은 조건을 명령으로: `python3.13 orchestration/lesson_build/tools/module_config.py <설정>` 문제 0 과 `anchor.md` 원문 20자 이상(alt-path.md S1). 새 워크플로 스크립트를 쓴 경우 `node orchestration/check_workflow_refs.mjs --wf-header <스크립트>` 경고 0 과 `node orchestration/check_parse.mjs <스크립트>`.

## S2 날 진단 — lesson-diagnoser

- 입력: 그 날 이론 · 실습 권(main 판), 모듈 계획, 사용자 원문.
- 모듈 계획의 자리는 모듈 설정 `module_plan` 칸 하나입니다(기본 `orchestration/lesson_build/runs/<모듈>/module_plan.md`, day_wf 가 이 칸을 읽고 없으면 건너뜀). 사용자 결정 원문 `decisions_user.md` 는 같은 폴더에 둡니다. 옛 흐름에서 S0 이 끝난 모듈은 옛 계획과 옛 decisions_user 를 이 자리로 복사합니다 — 2026-10-14 정리 단계에서 모듈 11(`dlts_redesign_20260929/plan_v5_light.md`) · 12(`nlp_redo_20261007/module_plan.md` · `decisions_user.md`)를 복사했고, 모듈 10 은 계획 문서가 없어 `module_plan` 이 null 입니다(설정 `nulls` 의 이유).
- 산출물: `diag.md` — 잰 값(코어 자수 · 소제목 수 · 그림 · 위젯 · 퀴즈 수), 사용자 지적 종류별 적발, 새 차례 안, 그림 · 위젯 · 팀 라운드 재료, 실습 글, 크기 판정.
- 통과: 결과 첫 줄이 그 권 표지 제목과 같음(다른 권을 읽은 결과를 버림).

## S3 날 결정 — 메인

`decisions.md` 는 장 다섯입니다. 장 번호와 제목은 역할 정의가 「decisions.md N장」으로 읽는 자리라 이 꼴 그대로 씁니다(figure-maker · widget-maker 3장, team-round-writer 4장, practice-writer 5장).

| 장 | 제목 | 채울 것 |
|---|---|---|
| `## 1. 차례` | 차례 | 구획 · 소제목(구획당 소제목 2～4). 소제목마다 한 줄: 「핵심 문장 · 코어에 둘 것 · 접힘으로 보낼 것」(설명 방향과 난이도를 여기서 정함. 「설명이 어렵다」는 요청은 이 칸으로 받음). 구획 카드의 제목 · 구분 · 유형 · 시간. 분량 목표 N |
| `## 2. 낱말` | 낱말 | 이 날 바꿀 낱말 · 날 사이 이름(module_plan 의 바꿈표에서), 새 낱말 후보는 `lint_sec_scale.py --terms` 통과 뒤에만 |
| `## 3. 그림과 위젯` | 그림과 위젯 | 그림마다 그대로 · 고쳐 그림 · 표로 · 뺌, 위젯마다 그대로 · 고침 · 새로 · 뺌(위젯이 보여 줄 것은 widgets.md 「하지 않는 것」 둘째 줄) |
| `## 4. 팀 라운드` | 팀 라운드 | 그대로 · 해설만 · 새로 가운데 하나. 새로면 틀린 관점 자리(A · B · C 가운데)와 id(물음이 바뀌면 새 id, S4 「퀴즈 id」), 해설만이면 고칠 문장 |
| `## 5. 실습` | 실습 | 보이는 글만 · v7 새로, 고칠 셀 범위 |

- 머리에 「정본 차례: 이 문서 > module_plan > diag」.
- **읽을 정본**(1장 설명 방향 · 난이도를 정할 때): `guides/explanation_method.md` §1-C(주인공 개념 = 아는 것 + 달라진 하나) · §1-K(한 대목의 틀 · 구획 0 의 꼴) · §1-L(모델 이론 먼저, 이 자료 적용은 맨 끝) 을 section.py 로 뽑아 읽습니다. 소제목 수는 §1-F 끝(주제가 바뀌는 곳에서만, 구획당 둘에서 넷).
- 메인은 교수자로서 판정하고 되묻지 않습니다(`guides/process_pitfalls.md` §11 ③④).
- 분량은 「목표 N자 안팎, 넘으면 빼지 말고 보고」로 적습니다(§1-3 ①). **N 은 세 가지를 함께 보고 정합니다**(V2 F22): ① 지금 main 판의 코어 자수(`core_budget.py` 로 잼) ② 사용자 원문의 분량 방향(「분량이 너무 늘어났네」처럼 줄이라는 말이 있으면 그쪽) ③ `guides/theory_volume_spec_20260910.md` §2 의 설계 목표 15,000(⑥, 게이트 아님) · 운영 상한 20,000(②) · 다시 고치는 날은 지금 분량을 넘지 않음(③). N 을 정한 이유를 한 줄 적습니다.
- **지금 코어가 15,000 을 크게 넘으면** 1장에 「접힘으로 내릴 목록」을 적습니다: 첫 구획의 파일 · 출처 설명, 정리 구획의 새 내용, 소제목 물음에서 벗어난 문단(곁가지). 고침 단계(S8)도 이 목록을 따릅니다.
- **1장 체크 줄**(메인이 결정을 쓰며 확인): 예측 문항 자리는 `explanation_method.md` §1-K(끝에 퀴즈가 있는 구획에는 두지 않음, 권마다 0～3개) · 소제목에 「A 와 B」 꼴 없음(§1-I 제목 꼴) · **정리 구획의 시각 자료는 앞 구획 그림 · 표의 회수로 채우고 새 그림 · 새 예시를 들이지 않음**(V2 보강 3). **그림이 든 셀 · 접힘을 다른 구획으로 옮기거나 빼면, 남는 구획마다 시각 자료가 1개 이상인지 세고 0 이 되는 구획에는 회수할 그림을 결정 문서에 적는다**(2026-10-16 자연어 1일차: 정리 구획의 접힘을 옮겨 시각 자료 0 → 뼈대가 메인 결정을 물었지만 워크플로는 S5 까지 돌고 S6 validate 에서 멈춤).
- **퀴즈 문항 · 보기 줄의 낱말 고침 허용 여부**를 1장에 한 칸으로 적습니다(V2 F11): 「허용 — 뜻 · 보기 차례 · 정답 · id 가 그대로일 때만, 고치는 이는 메인(또는 지정한 역할)」 또는 「불허」. 고치기 전부터 있던 지양어가 문항 줄에 있으면 어느 역할도 고칠 권한이 없어 게이트에서 멈추기 때문입니다.
- **넘었을 때의 차례**(두 지시 「넘으면 빼지 말고 보고」와 「지금 분량 근처」가 부딪칠 때, final-day.md 레퍼런스 줄과 같은 처리): ① 곁 코드 · 둘째 예시 · 긴 손계산을 접힌 상자(「자세히」)로 옮기고 같은 사실의 되풀이를 뺍니다 ② 설명 · 이음말 · 사용자가 지시한 장치(정의 · 작은 수 · 그림 읽기 · 용어 카드)는 깎지 않습니다 ③ 그래도 넘으면 넘은 채로 보고합니다(구획별 수와 이유). 판정은 메인이 S10 읽기에서 합니다.
- 옛 흐름의 같은 날 결정(시작 차례 4)을 읽었으면 「옛 결정에서 그대로 둔 것 · 뒤집은 것과 까닭」을 끝에 적습니다.

## S4 뼈대 — lesson-scaffolder

- 입력: main 판(before 스냅숏으로 복사), decisions.md.
- 산출물: 저장소 꼴 사본에 새 차례 셀 · 그림 자리 · 위젯 자리, 집필 나눔(gA · gB …)과 구획별 요지, `layout.md`.
- 통과: `validate_nb.py --exec` 실행 오류 0, `quiz_ids.py <사본> --base <before>` 전후 같음.
- 퀴즈 id(2026-10-14 메인 결정 — 이론 팀 라운드 · 대항전 공통): 이미 배포된 권은 기존 퀴즈 id 를 그대로 두고, 새로 만든 문항(물음이 바뀐 문항)만 새 id 를 붙이며, 다른 문항에 옛 id 를 다시 쓰지 않습니다. **새 id 는 그 슬러그에서 한 번도 쓰지 않은 번호**입니다 — 지금 판만이 아니라 이력의 모든 판(옛 실습의 자동 `q1`～`qN`, 지운 문항 · 예비 문제의 id 포함). 확인: `python3.13 orchestration/house_style/quiz_ids.py --history <콘텐츠 저장소>/notebooks/<과정>/<모듈 폴더>/<권>` 이 찍는 번호를 피합니다. run_gates 의 quiz_ids 게이트가 `--quiz-new` 의 id 를 같은 이력과 대조해 겹치면 FAIL 합니다. 새 id 가 생기는 날은 S3 4장에 유지 · 새 · 지운 id 표를 적고, day_wf args `quiz_new` · `quiz_gone` 으로 넘깁니다 — run_gates 가 `--quiz-new` · `--quiz-gone` 으로 「예상한 차이만」 PASS 시킵니다(게이트를 빼지 않음). 표현할 수 없는 경우만 `skip_gates: ['quiz_ids']` 이고 메인이 표와 대조한 결과를 state.json 에 적습니다.
- **팀 라운드를 새로 쓰는 날**(4장 「새로」): 새 문항 자리(raw [quiz] 셀과 새 id 줄)는 뼈대가 놓고 layout.md 에 적습니다. team-round-writer 는 그 자리에 패치합니다(뼈대가 자리를 놓지 않으면 try_patch 의 줄 대조 경고가 납니다). day_wf 는 args `team_round: 'new'` 일 때 뼈대 지시에 이 줄을 넣습니다.

## S5 병렬 제작

| 역할 | 맡는 것 | 산출 | 통과 |
|---|---|---|---|
| section-writer | 맡은 구획의 셀 | 패치 JSON | 맡은 셀에서 모듈 낱말 · 60자 · KaTeX · lint · 지양어(run_gates `lexicon`) 0 |
| figure-maker | decisions 의 그림 칸(모두 「그대로」면 day_wf args `figures: 'keep'` 로 띄우지 않음) | 그림 패치 · 표 문안 | 시제품을 본보기 `guides/exemplars/` 와 고치기 전 그림과 나란히 Read |
| widget-maker | decisions 의 위젯 칸(모두 「그대로」면 `widgets: 'keep'`) | 위젯 원본 · 사본 빌드 · 안내 문안 | widgets.md 의 통과 조건 |
| team-round-writer | 이론 마지막 팀 라운드 — 4장 값대로(`team_round`: keep 이면 띄우지 않음 · hint 면 해설만 · new 면 뼈대가 놓은 자리에 새로) | 패치 JSON · 수 확인 셀 | `guides/quiz_format.md` §4-1 꼴 |
| practice-writer | 실습 권 | 실습 사본 | helper_regress 전후 같음, apply_canon `--check` SAME. 노트북 방식(채점 셀 없음)은 글 답 확인 셀이 공용 도우미(`orchestration/lesson_build/practice_kit/answer_check.py`, 넣기 `embed_kit.py`)를 쓰고 kit 게이트 PASS |

같은 파일을 두 역할이 직접 고치지 않습니다. 이론 사본은 패치로만 받고 S6 에서 한 번에 넣습니다.

## S6 합치기 — day-assembler

패치 적용(`orchestration/lesson_build/tools/try_patch.py` 경고 0) → 권 전체 이음 → `orchestration/lesson_build/tools/run_gates.py` → `rebake_figures.py --write` → 분량 · 소제목 수 · 이음말 비율(`orchestration/lesson_build/tools/measure.py`) → 이 날을 가리키는 다른 날 문장 목록(cites_to_fix). 분량은 넘어도 깎지 않고 보고합니다.

## S7 · S8 독자와 고침

verify.md. 독자에게는 노트북이 아니라 `orchestration/lesson_build/tools/nb_text.py` 로 뽑은 글을 넘깁니다. 고침은 blocker 가 나온 곳만, 최대 2회입니다. 갈래(V2 F14): 그림 안 글자(blocker 의 `fig` = 그림 셀 id) → figure-maker, 실습 권(`book` = l1) → practice-writer, 위젯 → widget-maker, 팀 라운드 → team-round-writer, 나머지 글 → 구획마다 section-writer. 고침은 줄기 밖 대목을 본문에 더하지 않고 접힘으로 내리고, 확인 독자(user-eye-reader)는 고침이 넣은 곁가지 · 정리 구획의 새 내용 · 분량 증가도 봅니다. S8 끝 판을 `snapshots/s8_<권>.ipynb` 로 저장합니다.
- **지양어를 고칠 때(S8 · S9 공통, V2 F18)**: 대체어 하나가 고친 곳의 절반을 넘지 않게 문맥마다 고르고, 고친 뒤 대체어마다 개수를 세어 보고합니다(예: 「붙이다」 13곳을 모두 「부여하다」로 바꾸지 않음). 게이트 FAIL 을 줄이려고 낱말을 기계적으로 바꾸지 않습니다.

## S9 문체 — house-tone 스킬

house-tone 스킬을 통째로 따릅니다. 이 문서는 입력과 뒤처리만 정합니다.
- 대상: 저장소 꼴 사본의 이 날 권(바뀐 셀 중심). `--before` 는 S8 끝 스냅숏.
- 뒤처리: run_gates 다시, 문체 단계에서 바뀐 셀만 theory-zero-reader 한 번(뜻이 바뀌지 않았는지). 바뀐 셀 id 는 `python3.13 orchestration/lesson_build/tools/nb_text.py <사본> --changed-from <WD>/snapshots/s8_<권>.ipynb --list-ids` 로 뽑고, 그 셀만의 글은 같은 명령에서 `--list-ids` 를 빼고 `--out <WD>/readers/s9_changed.md` 로 냅니다(지운 셀은 머리 주석 한 줄).
- 지양어 고침은 S7 · S8 절의 「지양어를 고칠 때」와 같습니다 — 대체어 하나가 고친 곳의 절반을 넘지 않게, 고친 뒤 대체어 개수를 세어 보고(고치기 전 판과 비교해 새로 늘어난 낱말이 있는지).
- 새 종류 승격은 house-tone 의 마지막 단계와 `guides/process_pitfalls.md` §6-1 다섯 곳.

## S10 저장소 반영 — day-assembler + 메인

메인이 Agent 도구로 day-assembler 를 반영 모드로 부릅니다(워크플로 밖. day_wf 는 S8 에서 멈춤). 반영 전 저장소 판을 스냅숏에 백업 → 사본을 저장소 경로로 → 저장소 경로에서 run_gates → 다른 날 인용 고침(모듈 폴더 `check_title_cites.py` 0) → 위젯 반영(widgets.md W8, widget-maker 의 S10 모드. day-assembler 는 노트북만).

수업일 대조: run_gates 의 기본 `--lesson-date auto` 가 권마다 모듈 설정의 그 날 date 로 맞춥니다(날짜를 손으로 주지 않음). validate 의 마감 대조는 「마감 == 그 날 date + 14」 일치만 보고 오늘 날짜와 비교하지 않으므로, 이미 지난 수업일의 권도 FAIL 이 아닙니다(gates.md).

**이 날을 위해 다른 날 권을 고친 경우**(다른 날 인용 · 위젯 안내 문구):
- 먼저 그 날을 맡은 다른 작업이 없는지 봅니다(그 날 run 폴더의 state.json, 열린 PR). 있으면 고친 줄을 그 작업에 넘기고 이 날 PR 에는 넣지 않습니다.
- S10 run_gates 명령에 그 권을 함께 넣습니다(`run_gates.py <이 날 권들> <다른 날 권> --module …`).
- Colab(S11)은 그 권의 코드 셀이 바뀐 때만 함께 돌립니다(글만 바꿨으면 돌리지 않음).
- PR(S12)은 이 날 PR 에 함께, 파일 목록의 종류를 `kind: legacy` 로 넣고 본문에 「어느 날 · 몇 줄 · 무엇을」 적습니다.

**그다음 메인이 저장소 판을 처음부터 읽고** 직접 고칩니다(모든 날, 다른 날 권을 고쳤든 아니든): 구획 0 결론 먼저, 구획 카드의 예측 답 누설, 지양어. yml 레슨 제목 · 노드 설명은 `guides/lms_lesson_title_rule.md`. 배포된 레슨 제목은 바꾸지 않는 쪽이 기본입니다(`guides/RUNBOOK.md`). 읽으며 고친 셀이 있으면 run_gates 를 한 번 더 돌린 뒤 S11 로 갑니다.

## S11～S13

**공용 도구로 한 번에(2026-10-26)**: 대체 경로나 메인이 직접 올릴 때는 `orchestration/lesson_build/tools/day_push.py <spec.json>` 이 S10 반영 · 저장소 경로 run_gates · S12 push(`pr_worktree.sh`) · LMS 반영 확인(`verify_lms.py`)을 차례로 하고, 작업 트리의 대상 파일이 main 과 다르면(다른 작업의 편집) 멈춥니다. spec 꼴은 그 도구 머리 주석. `--dry-run` 으로 사본에서 게이트만 먼저 봅니다. 노트북 방식 실습(채점 셀 없음)의 Colab 은 `orchestration/lesson_build/tools/colab_nb_run.sh <nb> <폴더>` 이고, 끝에 출력 비교 · 셀별 시간 · [선택] 뺀 필수 셀 합을 찍습니다(colab_report.py).

S11 colab.md. S12 content-pr 에이전트에 파일 목록 · kind(이 날 이론 `basic` · 실습 `practice` · 레퍼런스와 대항전 `reference` · 고친 다른 날 권 `legacy` · 위젯 `widget` · yml `guide`) · 바뀐 점을 넘깁니다(gates.md 「PR 앞 검사」). S13 보고 표: 권마다 소제목 수 · 코어 자수 앞/뒤 · 그림 · 위젯 · 바꾼 낱말 · 남은 것.

## 단계가 통과하지 못할 때

| 단계 | 흔한 원인 | 할 일 |
|---|---|---|
| S0 | 대체어 후보가 지양어에 걸림 | 다른 후보, 전 권에 걸치면 사용자에게(멈추는 자리) |
| S1 | assert 실패(원문 짧음 · 설정 키 없음) | 원문 전문을 다시 넣거나 설정 칸을 채우고 다시 띄움 |
| S2 | 결과 제목이 다른 권 | 그 진단만 다시(경로를 절대경로로) |
| S4 | `--exec` 실행 오류 | 뼈대가 셀 순서를 바꿔 이름이 앞에서 정의되지 않음이 흔함. 뼈대 역할에 되돌려 한 번 |
| S5 | 맡은 셀 게이트 적발 | 그 역할 안에서 고침(역할 정의의 반환 꼴), 두 번째도 남으면 S6 에 남은 것으로 넘김 |
| S6 | run_gates FAIL | 어느 패치의 셀인지 찾아 그 역할만 다시. 게이트 쪽 헛통과 · 오탐이 의심되면 gates.md 「공용 게이트를 고쳐야 할 때」 |
| S7 | 독자 사망 · 빈 결과 | 한 번 다시, 그래도 비면 미검증으로 멈춤(verify.md) |
| S8 | 2회 뒤에도 blocker | 남은 blocker 목록을 메인에게. 메인이 결정을 고치거나(S3) 직접 고침 |
| S9 | house-tone 이 FAIL | house-tone 스킬 안의 순서대로. 뜻이 바뀐 고침은 되돌림 |
| S10 | 저장소 경로에서만 FAIL | 모듈 게이트가 사본에서 꺼져 있었던 것(gates.md). 그 셀을 고치고 S10 다시 |
| S11 | Colab 오류 | 오류 셀을 로컬에서 재현 → 고침 → S10 run_gates → S11 그 권만 |
| S12 | STOP · CHECKS FAILED | content-pr 보고를 끝 줄까지 읽고 `guides/process_pitfalls.md` §7 대로 |

## 모드별 차이

**book** — 차례를 두고 설명만 다시 씁니다. 정본 방법 `guides/explanation_method.md` §5 · §6. 워크플로는 `orchestration/theory_3layer/theory_book_wf.js` **하나를 최상위로 직접** 띄웁니다(day_wf 는 book 을 받지 않고 멈춥니다. 하위 workflow() 로 부르지 않음).

1. **S1 준비(메인)**: 본보기 — 설정 `exemplars.theory` 가 비면 본보기 없이 띄웁니다. 메인이 근거(그 권을 두고 한 사용자 원문)가 있는 권을 넣을 때만 이 작업에 넘길 config 사본에 넣고 그 원문을 `extra` 에 인용합니다(설정 파일은 고치지 않음). 옛 결정(시작 차례 4)은 사용자가 확인한 것만 `extra` 의 「지킬 옛 결정」 줄로 넘깁니다(book 에는 S3 결정 문서가 없음): `decisions_user.md` 가 있으면 그것, 없는 모듈(모듈 10)은 `old_workdir` 의 `decisions*.md` 가운데 사용자 원문을 인용한 결정만. 날 폴더 `<WD>` = `orchestration/lesson_build/runs/<모듈>_dayNN/` 에 `anchor.md`, 저장소 판을 `<WD>/stage/before_l0.ipynb` · `before_l1.ipynb` 로 복사(main 과 다르면 SKILL 시작 차례 5 의 `git show`), 같은 판을 저장소 꼴 사본 `<WD>/stage/notebooks/<과정>/<모듈 폴더>/<권>` 으로 복사하고 짝 실습 사본도 같은 폴더에(읽기 전용 — 실습을 고쳐도 된다는 요청이 없으면 고치지 않음). 같은 모듈의 다른 날 권도 그 폴더에 읽기용으로 둡니다(제목 인용 검사). 코어를 잽니다: `python3.13 orchestration/theory_3layer/core_budget.py <before_l0>`. 실습을 읽기만 하면 기준선 run_gates 도 여기서 돌립니다(gates.md 「읽기만 하는 권의 기존 FAIL」).
2. **args**: `nb` = 사본 절대 경로(저장소 판이면 워크플로가 멈춤), `scr` = `<WD>/book_scr`, `anchor` = 원문 전문(머리 블록 다섯은 워크플로가 붙임), `core_target` = 잰 main 코어(목표 — 넘으면 보고, 게이트 아님), `config` = 모듈 설정 객체(모듈 낱말 · 이론 본보기 `exemplars.theory` · 함정 문서를 여기서 읽음), `extra` = 주제별 목표표(주제 · 지금 자수 · 목표, 「넘으면 빼지 말고 보고」)와 이 권만의 지시 — 표가 없으면 주제마다 목표 = 지금 자수, `team_round` = `hint`(기본, 해설만) · `keep` · `new`(+ `team_ids`), `practice_nb` = 짝 실습 사본(**짝 실습이 있으면 늘 줌** — 실습 정합 단계가 돈다. 짝 실습이 없는 권만 `no_practice: true`, 둘 다 없으면 반환이 미검증), `practice_mode` = `check`(기본, 실습은 읽기만) · `fix`(요청이 실습을 고쳐도 된다고 할 때만).
3. **고정 목록**(바꾸지 않음): 구획 제목 · 구획 수 · 소제목 수와 차례 · 소제목 글자 · 구획 카드 · 퀴즈 자리 · 퀴즈 id · 그림 · 위젯. 바꿔야 할 것이 보이면 book 이 아니라 redo 로 다시 정합니다. **예외 하나**: `team_round: new` 는 팀 라운드 문항 하나의 물음 · id 만 바꿉니다(새 id 는 S4 「퀴즈 id」 규칙, `team_ids` 와 run_gates `--quiz-new`). 그 밖의 퀴즈 id 는 그대로입니다. `new` 로 바꾸는 때는 요청이 팀 라운드를 바꾸라고 했거나, Team 단계가 「새 꼴로 바꿀 문항」(셋 모두 옳은 옛 꼴)을 보고해 메인이 바꾸기로 정했을 때입니다(바꾸지 않으면 S13 「남은 것」). 유지 · 새 · 지운 id 표는 `<WD>/team_ids.md` 에 적고 뒤의 run_gates 에 `--quiz-new` · `--quiz-gone` 으로 넘깁니다. 워크플로가 끝난 뒤 정했으면 다시 띄우지 않고 Team 단계만 부릅니다(두 경로 모두 `theory_book_wf:team` 본, TEAM = new · TEAM_IDS = 새 id).
4. **결과 받기**: 반환의 `status` 가 「ok」 또는 「blocker 남음」이고 `reads_expected == reads_got`, `unverified` 0, **`reasons` 0** 이어야 다음으로 갑니다. 「미검증」은 둘 중 하나입니다(통과가 아님): ① 죽은 독자 · 다른 권을 읽은 독자가 한 번 다시 띄운 뒤에도 비었음 ② 끝까지 돌았지만 `reasons` 가 있음 — 편집자가 결과를 내지 못한 주제(`edits_missing`), 팀 라운드(`team_round` ≠ keep) · 실습 정합 결과 없음 또는 ok false, `practice_mode: check` 인데 실습 파일이 바뀜 · `fix` 인데 안 바뀜, 최종 게이트 ok false, 짝 실습을 넘기지 않음. 원인을 보고 그 단계만 대체 경로 표(alt-path.md 「book」)대로 다시 부르거나 같은 args 로 다시 띄웁니다. 그 밖은 verify.md 「결과 받기」. 받은 뒤 메인이 run_gates 를 한 번 돌립니다(이론 + 짝 실습, `--before <WD>/stage --out <WD>/gates/book`) — 워크플로 Gates 단계는 katex · module_terms · dup_heading · quiz_ids · bold_render 를 돌리지 않습니다.
5. **보충 독자 둘(메인이 Agent 도구로, 병렬)**: fact-reader(불변 대조: 구획 · 소제목 수와 차례, 코드 셀 · 퀴즈 문항 · 보기 · 정답 · id, 실습 사본이 before 와 같음(`practice_mode: check`), 새로 생긴 수의 출처, **실습 정합 — 다시 쓴 이론의 용어 · 구획 제목을 짝 실습 글이 같은 말로 부르는가**) · user-eye-reader(사용자 지적 종류 · 이번 원문). 입력 계약은 redo 의 decisions · diag 대신 「고정 목록이 결정」이고 지시 문안은 alt-path.md 「book 보충 독자 지시」. 결과 받기는 verify.md 와 같게(제목 대조 · 한 번 다시 · 미검증). **위젯 독자는 보충 독자가 아닙니다** — 위젯 펜스가 있으면 워크플로의 Read · Confirm 단계가 widget-reader 한 석을 돌립니다(대체 경로도 같은 자리). 그래서 보충 독자 수는 위젯이 있든 없든 둘입니다.
6. **고침(S8)**: 워크플로의 확인 뒤에도 남은 blocker 와 보충 독자의 blocker 는 theory-editor(고침 모드 — 조각 하나에 하나) → theory-finisher(되붙이기 · 게이트) → 확인 독자 둘(user-eye-reader · theory-zero-reader, 고친 구획만). 워크플로 안의 고침을 1회로 쳐서 최대 2회입니다. 조각은 합친 사본을 `<WD>/book_scr_s8` 로 다시 나누고(`nb_topic_split.py split`), 「[맡은 일]」 본은 `theory_book_wf:fx:<주제>` · `theory_book_wf:merge2` 이며 그 안의 조각 폴더 자리(`${SCR2}`)를 `<WD>/book_scr_s8` 로 바꿉니다.
7. **S8 끝 스냅숏(메인)**: run_gates PASS(`--out <WD>/gates/s8`) 뒤 `cp <사본> <WD>/snapshots/s8_<권>.ipynb`, state.json 의 `stages["BOOK"]` · `stages["S8"]`(SKILL 실행 3). 그 뒤 S9～S13 은 redo 와 같고 차이는 셋입니다: ① **S10 반영은 이론 권 하나** — day-assembler 반영 모드 지시(redo 의 패치 · layout 대신): 이론 사본 → 같은 저장소 경로, 백업 `<WD>/stage/repo_before_install_l0.ipynb`, 실습 사본 · 위젯은 쓰지 않음(`practice_mode: fix` 로 실습도 고친 날만 둘), 「S9 뒤 run_gates PASS · blocker 0 확인함」 한 줄, 저장소에서 돌릴 명령은 ② ② S10 run_gates 는 **저장소 경로의** 이론과 짝 실습으로 돌립니다(`run_gates.py <저장소 이론> <저장소 짝 실습> --module … --before <WD>/stage`) — 한 폴더에 있어야 제목 동결 · 제목 인용이 맞게 대조됩니다. check 면 먼저 `cmp <실습 사본> <WD>/stage/before_l1.ipynb` 로 같음을 확인합니다 ③ Colab 은 이론만(실습을 고치지 않았으면 돌리지 않음).
8. **대체 경로(Workflow 가 없을 때)**: 워크플로 11단계와 1:1 인 표가 alt-path.md 「book」입니다(조각 나누기 → 편집 → 합치기 → 독자(처음 보는 학생 · 바꿔 말하기 · 위젯) → 다시 조각 → 고침 → 합치기 → 확인 → 게이트 → 팀 라운드 해설 → 실습 정합 → 보충 독자 둘). 지시서 머리는 S1 머리 블록 다섯을 메인이 붙입니다.

**build** — 처음 만드는 모듈 · 날. S0 을 lesson-design 스킬이 대신해 설계 · 자료 원장 · 날마다 설명서(`orchestration/<모듈>_design_<날짜>/briefs/dNN_theory.md` · `dNN_practice.md`) · 모듈 설정을 냅니다. 날마다:
- 메인이 설명서가 있는지 봅니다(`ls`). **있으면** 그것을 결정 문서로 보고 redo 경로로 갑니다: day_wf 를 `mode: 'build'`, `day_spec` = 설명서 경로(실습은 `day_spec_practice`)로 띄웁니다. S2 진단과 S3 결정은 설명서가 대신하므로 day_wf 는 S4 부터 돕니다(뼈대가 설명서에서 셀을 배치, 저장소에 권이 있으면 before 로 복사). **없으면** day_wf 가 멈추므로 lesson-design 스킬로 설명서를 먼저 만듭니다.
- 실습은 v7 새로(practice-writer, 모듈 설정 `practice.mode`). S5 이후는 redo 와 같습니다. 첫 실제 사용 때 이 절을 보강합니다.

**final** — final-day.md. **check** — check.md.

## 모델 · effort

| 역할 · 단계 | model | effort |
|---|---|---|
| lesson-diagnoser (S0 · S2 · final F1 · F2) | opus | high (F2 구성안 초안 · 고침은 xhigh) |
| lesson-scaffolder · section-writer · figure-maker · widget-maker · team-round-writer (S4 · S5 · S8) | opus | xhigh |
| practice-writer | opus | high |
| day-assembler (S6 · S10) | opus | xhigh |
| user-eye-reader · theory-zero-reader · fact-reader · widget-reader · team-round-solver (S7 · S8 확인) | opus | high |
| tone-reader (S9, house-tone 안) | opus | high |
| book: theory-editor (Edit · Fix, 조각 하나) | opus | high |
| book: theory-finisher (Merge · Merge2) | opus | medium |
| book: 기계 단계(Split · Resplit · Gates) | opus | low |
| book: 독자(처음 보는 학생 · 바꿔 말하기 · 위젯) · 팀 라운드 해설 · 실습 정합 | opus | high |
| content-pr (S12) | opus | medium |
| 기계 단계(게이트만 돌리는 에이전트) | opus | medium |

이 표의 값은 워크플로 코드(day_wf · final_wf · theory_book_wf 의 agent() effort)와 같습니다. 한쪽을 바꾸면 다른 쪽도 같이 바꿉니다. model 의 opus 는 claude-opus-5-5 입니다. 적지 않으면 메인 모델을 물려받습니다(`guides/process_pitfalls.md` §1-1 ⑥). 비용 규율은 §3-3.
