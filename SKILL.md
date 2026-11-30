---
name: lesson-build
description: 이 과정의 교안(이론 · 실습 노트북)을 만들고 고치고 점검하는 입구. 「○○ 교안 만들어 줘」 · 「○○ 교안 고쳐 줘」 · 「자연어 4일차 다시 써 줘」 · 「○일차 다시 써 줘」 · 「설명 방법대로 이 권 다시 써 줘」 · 「마지막 날(레퍼런스 · 대항전) 만들어 줘」 · 「개강 전 점검해 줘」 · 「○○ 과정 설계해 줘」 · 「○○ 모듈 새로 만들어 줘」처럼 하루치 이상 교안의 제작 · 고침 · 점검을 요청받으면 이 스킬로 모드를 고르고 S0～S13 흐름을 끝까지 진행한다. 진단 · 집필 · 그림 · 위젯 · 팀 라운드 · 실습 글 · 독자 검토 · 문체 · Colab · PR 이 한 흐름이다. 그림만 고치기는 edu-figures, 문체만 다듬기는 house-tone, PR 만 올리기는 content-pr 에이전트, 새 모듈의 리서치 · 설계만은 lesson-design 스킬로 보낸다.
---

# lesson-build — 교안 제작 흐름의 입구 (2026-10-14)

사용자 지시(2026-10-14): 교안 제작에 필요한 위젯, 시각화, 리서치 작업을 파이프라인과 스킬로 정리해 「○○ 교안 제작해 줘」라는 요청 한 번으로 그 흐름대로 진행되게 할 것. 설계: `orchestration/lesson_build/design.md`.

경로는 모두 교안 제작 프로젝트의 최상위 폴더 기준입니다. 폴더 이름에 대괄호가 있으면 zsh 에서는 경로를 따옴표로 감쌉니다(대괄호가 glob 으로 읽힙니다).

## 이 스킬이 하는 일과 하지 않는 일

- 하는 일: 요청을 모드 하나로 정하고, 단계 순서 · 부를 역할 · 통과 조건 · 사람이 판단할 자리를 지킵니다. 무거운 단계는 워크플로로 띄웁니다.
- 하지 않는 일: 규칙 문장을 여기 적지 않습니다. 규칙은 정본(`SPEC.md` · `guides/`)에, 역할의 일은 `.claude/agents/<역할>.md` 에, 단계의 자세한 설명은 `references/` 에 있습니다. 이 파일과 references 는 그 자리를 가리키기만 합니다.
- 정본 문서의 장은 통째로 읽지 않고 그 장만 뽑아 읽습니다: `python3.13 "orchestration/lesson_build/tools/section.py" <문서> <장>` (예: `guides/process_pitfalls.md 3-1`. 장 번호 꼴은 section.py 머리 주석이 정본).

## 요청 → 경로

| 요청의 꼴 | 모드 · 경로 | 먼저 읽을 references |
|---|---|---|
| 「○○ ○일차 다시 써 줘」 · 「○○ 교안 고쳐 줘」(차례 · 그림 · 위젯을 바꾸는 다시 쓰기. 「설명이 어렵다 · 소제목이 잘다」처럼 구획 · 소제목 수를 바꾸는 요청도 차례 변경이라 redo) | **redo** — S0～S13, `day_wf.js` | stages.md |
| 「설명 방법대로 이 권 다시 써 줘」(차례는 그대로, 설명만. 고정 목록 — stages.md 「book」 3 — 을 바꿔야 하면 redo 로 다시 정함) | **book** — S0 · S1 → `orchestration/theory_3layer/theory_book_wf.js` 를 **최상위로 직접** → 보충 독자 · S8 끝 스냅숏(메인) → S9～S13 | stages.md 「book」 |
| 「○○ 과정 새로 만들어 줘」 · 「○○ 모듈 새로 만들자」 · 「○○ 과정 설계해 줘」 | **build** — S0 에서 lesson-design 스킬(날 설명서까지) → 날마다 `day_wf`(mode build, 설명서를 결정 문서로) | stages.md 「build」, module-config.md |
| 「마지막 날(레퍼런스 · 대항전) 만들어 줘」. 모듈 설정 `last_day` 의 날은 「○일차 다시 써 줘」로 요청받아도 final(day_wf 가 마지막 날을 거부함) | **final** — `final_wf.js` | final-day.md(이미 있는 마지막 날이면 「이미 있는 마지막 날을 다시 만들 때」) |
| 「개강 전 점검해 줘」 · 「○○ 모듈 확실하게 확인해 줘」 | **check** — `check_wf.js`, 저장소를 고치지 않음 | check.md |
| 실습을 v7 규격으로 새로 짜기 | redo 의 한 칸(모듈 설정 `practice` 값, practice-writer) | stages.md S5 |
| 대항전 해설판(HTML 덱) | final 의 F9(대항전을 새로 쓰거나 고치면 필수). 해설판만 요청받으면 그 칸만 | final-day.md 「해설판」 |
| 강의 덱(PDF · HTML 덱) | 이 흐름 밖: edu-html-builder 또는 edu-pptx-builder 스킬 + `guides/deck_style.md`, 틀 `orchestration/rnn_lstm_deck/deck_wf.js`. 덱 글의 문체는 house-tone | |
| 프로젝트 가이드 권 | 이 흐름 밖: `validate_nb.py --kind guide` + house-tone + content-pr | gates.md |
| 그림만 · 위젯만 · 문체만 · PR 만 | 부품: edu-figures 스킬 · widgets.md + edu-figures · house-tone 스킬 · content-pr 에이전트 | |

**다루지 않는 것**: LMS 앱(<LMS 앱 저장소>) 코드, 운영 DB 작업, 프로덕션 배포, 공용 게이트(validate_nb · lint_sec_scale · check_docs · preflight) 규칙 고침(그 일은 `guides/process_pitfalls.md` §5 ⑤ · §6 절차로 따로), 다음 기수 사본 운영.

모드를 정할 수 없으면(다시 쓰기인지 설명만인지) 사용자에게 한 번 묻습니다. 그 밖의 판단은 메인이 교수자로서 내립니다(`guides/process_pitfalls.md` §11 ③④).

## 멈추는 자리

이 표의 자리 말고는 멈추지 않고 끝까지 진행합니다.

| 자리 | 누가 | 무엇 |
|---|---|---|
| S0 모듈 계획의 「물을 것」 | 사용자 | 둘 이하로 추려 묻고, 답 원문을 `orchestration/lesson_build/runs/<모듈>/decisions_user.md` 에 적음 |
| S0 · S3 전 권에 걸칠 새 낱말 | 사용자 | 후보를 내기 전에 `python3.13 orchestration/house_style/lint_sec_scale.py --terms "후보1,후보2"` |
| S3 날 결정 문서 | **메인** | 차례 · 낱말 · 그림과 위젯 · 팀 라운드 · 실습 범위를 메인이 판정(사용자에게 넘기지 않음) |
| final 구성안 | 사용자 | 구성안을 보이고 확인을 받은 뒤 제작 |
| S10 메인 읽기 | **메인** | 저장소 판을 처음부터 읽고 직접 고침, 레슨 제목 판정 |
| S11 Colab 인증 | 사용자 | 로그인이 끊기면 사용자가 터미널에서 직접(값을 대화에 옮기지 않음) |
| S13 화면 확인 | 사용자 | 앞뒤 수 보고 뒤 학생 화면에서 확인 |
| LMS 배포 · 운영 DB | 사용자 | 이 스킬의 범위 밖. 사용자가 따로 지시한 때만 |
| Workflow 도구 사용 | 사용자 | 이번 작업에서 워크플로를 처음 띄우기 전에 한 번 동의를 받음. 동의가 없으면 「대체 경로」(references/alt-path.md). **세션 도구 목록에 Workflow 가 없으면 묻지 않고 대체 경로**로 갑니다 |

## 시작 차례 (부를 때마다)

1. 이번 요청의 사용자 원문을 날짜와 함께 그대로 적어 둡니다(뒤에서 `anchor.md` 가 됨).
2. 위 「요청 → 경로」 표로 모드를 정하고, 대상 모듈 · 날을 정합니다. 날 번호는 모듈 안 번호(파일 이름의 `-N-`)입니다.
3. `orchestration/lesson_build/modules/<모듈>.json` 이 있는지 봅니다. 없으면 그 모듈의 첫 호출이므로 S0 부터(build 모드는 lesson-design 스킬부터). 설정이 있으면 S0 은 건너뜁니다(「모듈 첫 날」은 1일차가 아니라 「설정 파일이 없는 첫 호출」입니다).
4. `orchestration/lesson_build/runs/<모듈>_dayNN/state.json` 이 있으면 끝난 단계를 읽고 그다음부터 갑니다(`ls "orchestration/lesson_build/runs/<모듈>_dayNN/state.json"`). 같은 날을 다른 세션 · 워크플로가 맡고 있지 않은지 봅니다: 열린 PR `(cd "<콘텐츠 저장소>" && gh pr list --state open --search "<슬러그>")` — 검색은 부분 일치라 `<과목>-1-l1` 이 `deep-<과목>-1-l1` 을 함께 물어 옵니다. 나온 PR 마다 `gh pr view <N> --json files --jq '.files[].path'` 로 모듈 폴더와 파일 이름이 **완전히 같은** 것만 셉니다. 그다음 다른 run 폴더 · 날짜 작업 폴더의 최근 state · journal.
   옛 결정은 두 자리를 다 봅니다: ① 모듈 단위 — 설정 `module_plan` 이 가리키는 `orchestration/lesson_build/runs/<모듈>/` 의 `module_plan.md` · `decisions_user.md`(옛 흐름의 것은 정리 단계에서 이 자리로 복사됨) ② 날 단위 — 설정 `old_workdir` 의 작업 폴더마다 `dayNN/decisions.md`(예: `orchestration/nlp_redo_20261007/day04/`)와 그 폴더 루트의 `decisions*.md`. S3 의 참고로 읽고, 사용자가 확인한 결정(decisions_user)을 뒤집을 때는 이유를 새 `decisions.md` 에 적습니다.
5. 대상 권이 main 과 같은지(작업 트리에 머지 안 된 편집이 있는지) 봅니다: `git -C "<콘텐츠 저장소>" fetch origin` 뒤 `git -C "<콘텐츠 저장소>" diff --stat origin/main -- notebooks/<과정>/<모듈 폴더>/<권>` 가 비어 있어야 합니다. main 이 아닌 판에서 시작하지 않습니다. **다르면**: 누구의 편집인지 봅니다(열린 PR · 다른 run 폴더의 state.json · 날짜 작업 폴더의 최근 기록). 다른 작업의 편집이면 그 작업이 끝나기를 기다리거나 사용자에게 알리고, 남은 편집이 아니면(버려진 작업 트리 변경) 작업 트리는 건드리지 않고 `git -C "<콘텐츠 저장소>" show origin/main:notebooks/<과정>/<모듈 폴더>/<권> > <WD>/stage/before_l0.ipynb`(l1 도 같게)로 main 판을 따로 떠서 before 로 씁니다(뼈대에 그 자리를 알림).
6. 이번 작업에서 Workflow 도구를 쓸 수 있는지 봅니다: 세션 도구 목록에 Workflow 가 없으면 묻지 않고 대체 경로로 갑니다. 있으면 사용자 동의를 한 번 확인합니다(멈추는 자리 표 마지막 줄).
7. 아래 「단계」 표대로 진행합니다.

## 모드별로 도는 단계

| 모드 | 도는 단계 | 워크플로가 맡는 범위 |
|---|---|---|
| redo | S0(설정이 없을 때) → S1～S13 | day_wf: S2 · S4～S8(S8 끝 스냅숏에서 멈춤). S3 · S9～S13 은 메인 |
| book | S0 · S1 → theory_book_wf(최상위) → 보충 독자 둘 · S8 스냅숏(메인) → S9～S13 | theory_book_wf: 조각 편집 · 합치기 · 독자(처음 보는 학생 · 바꿔 말하기 + 위젯 펜스가 있으면 위젯 독자, 한 번 다시 · 미검증) · 고침 · 확인 · 게이트 · 팀 라운드 해설 · 실습 정합(실습은 읽기만이 기본). day_wf 는 book 을 받지 않음 |
| build | lesson-design(S0, 날 설명서까지) → 날마다 S1 · S4～S13(S2 · S3 = 설명서) | day_wf(mode build, args `day_spec` = 설명서). 설명서가 없으면 day_wf 가 멈추므로 lesson-design 을 먼저 |
| final | F0～F9(final-day.md) | final_wf: 재료 정리 · 구성안 · 제작 · 검토 · 고침 |
| check | C0～C7(check.md) | check_wf: 권별 · 모듈 단위 점검 |

## 단계

redo 모드 기준입니다. 다른 모드의 차이는 references/stages.md 의 모드 절.

| # | 단계 | 읽을 references | 역할(`.claude/agents/`) | 통과 조건 | 사람 판단 |
|---|---|---|---|---|---|
| S0 | 모듈 준비(모듈 설정 파일이 없을 때만): 모듈 계획 · 설정 파일 · 용어집 모듈 절 · 모듈 낱말 | stages.md, module-config.md | 메인 + lesson-diagnoser (build 는 lesson-design 스킬) | `orchestration/preflight.sh` PASS, 설정 필수 키, `--terms` 통과 | 물을 것 둘 이하 |
| S1 | 지시서 머리(사용자 원문 · 사용자 지시 모음 `guides/user_directives.md` · 개인 정보 · 팀 금지) · args | stages.md, pitfalls.md | 메인 | day_wf 머리 assert 통과(원문 길이 · 설정 키) | |
| S2 | 날 진단 | stages.md | lesson-diagnoser | 결과 첫 줄 = 그 권 표지 제목 | |
| S3 | 날 결정 문서 `decisions.md` | stages.md | **메인** | 다섯 칸이 모두 채워짐 | 메인 판정 |
| S4 | 뼈대(저장소 꼴 사본) | stages.md, gates.md | lesson-scaffolder | validate `--exec` 실행 오류 0, 퀴즈 id 전후 같음 | |
| S5 | 집필 · 그림 · 위젯 · 팀 라운드 · 실습 글(병렬) | stages.md, widgets.md | section-writer · figure-maker · widget-maker · team-round-writer · practice-writer | 맡은 셀 게이트 0, 그림은 본보기와 나란히 확인, check_widget FAIL 0 | |
| S6 | 합치기 · 온 권 게이트 · 분량 보고 | gates.md | day-assembler | run_gates 전부 PASS, 분량은 보고만 | |
| S7 | 독자 다섯(병렬) | verify.md | user-eye-reader · theory-zero-reader(구획마다) · fact-reader · widget-reader · team-round-solver | 결과 제목 대조, 죽은 독자 = 미검증 | |
| S8 | 고침(최대 2회) · 확인 독자 둘 | verify.md | section-writer · user-eye-reader · theory-zero-reader | blocker 0, 끝 스냅숏 저장 | |
| S9 | 문체 | stages.md S9 | **house-tone 스킬** | house-tone 완료 조건, 뒤이어 run_gates · 바뀐 셀 theory-zero-reader 한 번 | 새 종류 승격 |
| S10 | 저장소 반영 · yml · 다른 날 인용 · 위젯 반영 | stages.md, widgets.md | 메인이 Agent 도구로 day-assembler(반영 모드, 노트북) · widget-maker(S10 모드, 위젯이 바뀐 날만)를 부름 + 메인 | 저장소 경로에서 run_gates 다시, check_title_cites 0, 위젯 check_widget FAIL 0 | **메인이 처음부터 읽음**, 레슨 제목 |
| S11 | Colab(설정 `colab.gpu` 의 장치, null 이면 CPU) | colab.md | 셸(`orchestration/lesson_build/tools/colab_run.sh`) | 이론 오류 0, 실습 helper_regress PASS | 인증 |
| S12 | PR | gates.md 「PR 앞 검사」 | content-pr | merged · 검사 bucket pass · check_sync ok | |
| S13 | 보고 | stages.md S13 | 메인 | 앞뒤 수 표 | 사용자 화면 확인 |

## 실행

1. **모듈 설정과 원문을 메인이 읽는다.** 워크플로는 파일을 읽지 못합니다. 메인이 `orchestration/lesson_build/modules/<모듈>.json` 과 이번 요청의 사용자 원문(날짜 포함)을 읽어 args 로 넘깁니다. `<모듈>` 이름은 `ls orchestration/lesson_build/modules/` 로 확인합니다.
2. **날마다 최상위 워크플로 하나.** 하위 workflow() 를 부르는 부모 스크립트를 쓰지 않습니다(부모를 resume 하면 끝난 날이 처음부터 다시 쓰입니다. `guides/process_pitfalls.md` §3-1 ②).

| 모드 | 스크립트 | 넘길 것 |
|---|---|---|
| redo · build | `orchestration/lesson_build/day_wf.js` | `{module, day, mode, config, anchor, start_at}` + 결정 문서 값(`team_round` · `figures` · `widgets` · `allow_title_change` · `quiz_new` · `quiz_gone`), build 는 `day_spec` |
| final | `orchestration/lesson_build/final_wf.js` | `{module, day, config, anchor, plan_file, start_at}` (+ 다시 만들 때 `battle_ids` · `quiz_new` · `quiz_gone`) |
| check | `orchestration/lesson_build/check_wf.js` | `{module, config, anchor, sha}` |
| book | `orchestration/theory_3layer/theory_book_wf.js`(최상위로 직접, day_wf 의 하위가 아님) | `{nb: <WD> 사본, scr, anchor, core_target, config, extra?, team_round?, practice_nb?, practice_mode?}` — stages.md 「book」 |

   키 이름과 필수 값은 각 스크립트 머리 주석이 정본입니다. `anchor` 는 「[사용자 지시 원문] (날짜) 「원문」 …」 꼴 전문입니다(`guides/process_pitfalls.md` §1-1 ①).
3. **진행 상태.** `orchestration/lesson_build/runs/<모듈>_dayNN/state.json` 에 단계 · args · 스냅숏 경로 · 저장소 sha 를 남깁니다. 키 꼴은 하나입니다: `stages["<단계>"] = {"done": true|false, "note": "<한 줄>", "files": [<만든 파일>]}` 와 맨 위 `args` 칸(`{module, day, mode, start_at}`).
   - 워크플로 안 단계(redo S2 · S4～S8, final F1～F6)는 그 단계의 역할이 끝날 때 씁니다(day_wf · final_wf 의 STATE 지시).
   - 메인은 워크플로 밖 단계를 같은 꼴로 씁니다: 시작 차례(args 칸이 없으면 만듦) · S3 · S9～S13, final 은 F0 · F2 사용자 확인(`done: true` 로 바꿈) · F7～F9. S10 은 반영 전 저장소 sha, S12 는 PR 번호 · main sha 를 `note` 에 적습니다.
   - final 의 F8(= redo 의 S10～S13)은 키 하나 `stages["F8"]` 이고 note 에 「반영 전 sha · Colab 결과(results.json 경로 · 오류 수) · PR 번호 · main sha」를 한 줄로 적습니다(단계마다 끝날 때 note 를 늘려 씀).
   - book 은 워크플로가 state.json 을 쓰지 않으므로 메인이 씁니다: `stages["BOOK"]`(theory_book_wf 반환의 status · reads_expected · reads_got · unverified · reasons, 반환 JSON 경로), `stages["S8"]`(보충 독자 · 고침 · 스냅숏 `snapshots/s8_<권>.ipynb`, `<권>` = 노트북 파일 이름), 그다음 S9～S13 은 redo 와 같습니다. 대체 경로는 단계마다 `BOOK-<단계>` 키를 더 씁니다(alt-path.md 「진행 기록」).

   다시 들어갈 때는 state.json 의 마지막 끝난 단계 다음을 `start_at` 으로 넘겨 새로 띄웁니다. resume 은 단계 중간에 죽은 최상위 워크플로에만 씁니다(pitfalls.md).
4. **날 하나에 세션 하나**가 기본입니다. 같은 노트북을 두 워크플로가 동시에 맡지 않습니다.
5. **결과를 받으면** 먼저 실패 · 빈 결과 · 거부 문구 · 결과 제목을 봅니다(verify.md 「결과 받기」). 그다음 state.json 을 고치고 다음 단계로 갑니다.
6. day_wf 는 S2 와 S4～S8 만 맡고 S8 끝 스냅숏에서 멈춥니다(S2 로 시작하면 S2 뒤에도 멈춤). S3 · S9～S13 은 워크플로 밖에서 메인이 진행합니다: S3 결정, S9 문체(house-tone), **S10 반영은 메인이 Agent 도구로 day-assembler 를 반영 모드로 부르고**(위젯이 바뀐 날은 widget-maker 를 S10 모드로 함께) 그 뒤 메인이 저장소 판을 읽음, S11 Colab, S12 PR(content-pr), S13 보고.

**대체 경로(Workflow 동의가 없거나 세션에 Workflow 도구가 없을 때)**: 메인이 Agent 도구로 같은 역할을 같은 순서로 부릅니다. **모드(redo · final · book)마다 단계 × 역할 × 「[맡은 일]」 본(label) × 통과 조건 표는 references/alt-path.md 하나**이고, 워크플로 경로와 단계가 1:1 로 같습니다(빼거나 합치지 않음). **지시서 머리는 references/stages.md S1 「머리 블록」 전부**를 메인이 붙입니다(워크플로는 HEAD 로 자동으로 붙이지만 이 경로에서는 빠뜨리기 쉽습니다). 「[맡은 일]」 본은 `python3.13 orchestration/lesson_build/tools/wf_task.py <워크플로 이름(예: final_wf)> <label>` 로 그 단계만 꺼냅니다. state.json 은 결과를 받은 뒤 메인이 씁니다.

## 부품 스킬 · 에이전트

| 단계 | 따를 것 | 이 스킬이 적지 않는 것 |
|---|---|---|
| S0 (build) · 새 모듈 설계 | lesson-design 스킬(`.claude/skills/lesson-design/SKILL.md`) | 리서치 · 설계 절차 |
| S5 그림 · 고침 단계의 그림 | edu-figures 스킬(figure-maker 가 읽음) | 그림 규격 · 렌더 검수 |
| S5 · S10 위젯 | references/widgets.md + edu-figures 스킬 | 위젯 시각 규격 |
| S9 문체 · 대항전 해설 · 덱 글 | house-tone 스킬(`.claude/skills/house-tone/SKILL.md`) 을 통째로 | 문체 단계의 안쪽 순서 |
| S12 PR | content-pr 에이전트(한 번에 하나) | PR 절차 |

## 모델 · effort 기본값

제작 · 합치기 opus / xhigh, 진단 · 독자 opus / high, PR opus / medium. book(theory_book_wf)은 조각이 작아 편집 high · 합치기 medium · 기계 단계 low 입니다. 표는 references/stages.md 「모델」(코드의 값과 같게 둠). 워크플로의 모든 agent() 에 model 과 effort 를 적습니다.

## 완료 조건

다섯을 모두 만족해야 그 날이 끝납니다. 하나라도 비면 「끝났다」고 보고하지 않습니다.

1. run_gates PASS(저장소 경로 꼴에서, S10 뒤 마지막 실행). 모듈 12 이후 이론은 밀도(구획당 소제목 ≤4 · 문단의 수 ≤6), 실습은 답 확인 도우미 정본(kit)까지 포함합니다. 읽기만 한 권의 기존 FAIL 은 gates.md 「읽기만 하는 권의 기존 FAIL」.
2. 독자 blocker 0. 죽은 독자 · 빈 결과는 통과가 아니라 미검증이고, 한 번 다시 띄운 뒤에도 비면 「미검증」으로 멈춰 보고합니다.
3. house-tone 완료 조건.
4. Colab 오류 0 — 장치는 모듈 설정 `colab.gpu`(T4 또는 null = CPU), 실습은 helper_regress PASS 포함. 노트북 방식 실습(채점 셀 없음)은 `tools/colab_nb_run.sh` 의 출력 비교에서 맥과 다른 줄이 설치 줄뿐인지 봅니다.
5. main 반영(PR 이면 merged · 검사 bucket pass), `check_sync.py <main sha>` ok, `tools/verify_lms.py` 로 LMS 저장본 sha · 그림 · 과제 마감 일치.

## 날마다 쓰는 공용 도구 (2026-10-26)

손으로 되풀이하던 일을 `orchestration/lesson_build/tools/` 에 모았습니다. 모두 `--demo` 자체 시험이 있고 사전 점검(⑦-O · ⑦-P)이 돌립니다.

| 할 일 | 도구 |
|---|---|
| 독자 결과를 받자마자 파일로 | `agent_result.py <task id · 출력 파일> <저장 경로>` |
| 독자 지적을 셀 주인(집필 묶음)별로 | `route_findings.py --patches <WD> <결과 …> --out <WD>/route` |
| 독자 꾸러미(글 + 그림), 확인 회차는 바뀐 셀만 | `reader_pack.py <nb> <폴더> --images … [--changed-from <앞 판>]` |
| 고침 기록(JSONL) 적용 · 대조 | `orchestration/house_style/apply_tone_edits.py <nb> <기록> --out <사본>` · `edit_audit.py <옛 판> <새 판> <기록>`(셀 번호 + before/after 꼴과 셀 id + old/new 꼴을 모두 받음) |
| 밀도(구획당 소제목 · 문단의 수) | `check_density.py <nb>` (run_gates density) |
| 대체어 몰림 후보 | `orchestration/house_style/tone_check.py <nb> --before <앞 판>` 의 info(`drift_check.py`) |
| 노트북 방식 실습 Colab + 출력 비교 · 시간 | `colab_nb_run.sh <nb> <폴더>` (끝에 `colab_report.py`) |
| 글 답 확인 셀의 공용 도우미 | `orchestration/lesson_build/practice_kit/answer_check.py` · `embed_kit.py` (run_gates kit) |
| 하루 올리기(반영 → 게이트 → push → LMS 확인) | `day_push.py <spec.json> [--dry-run]` — 명세의 경로는 절대 경로, main 판에도 있던 FAIL 은 「기존 FAIL」로 알리고 새 FAIL 만 막음(2026-10-26) |
| LMS 반영 확인만 | `verify_lms.py <저장소 기준 경로 …>` |

## 보고

사용자에게는 한국어 평문으로, 번호 매긴 짧은 문장(대상 → 앞/뒤 한 줄)으로 보고합니다. 소제목 수 · 코어 자수 · 그림 · 위젯 · 바꾼 낱말 · 남은 것. 내부 단계 이름(S 번호 · 게이트 이름 · 역할 이름)은 보고에 쓰지 않습니다(`guides/process_pitfalls.md` §11 ②).

## references

| 파일 | 언제 읽나 |
|---|---|
| `references/stages.md` | 모든 모드. 단계마다 입력 · 산출물 · 역할 · 모델 표, 모드별 차이 |
| `references/gates.md` | S4～S6 · S10 · S12. run_gates 가 돌리는 게이트와 명령, PR 앞 검사와의 관계 |
| `references/module-config.md` | S0, 새 모듈 설정을 만들 때 |
| `references/final-day.md` | final 모드, 해설판 |
| `references/check.md` | check 모드 |
| `references/widgets.md` | 위젯을 새로 만들거나 고치는 날 |
| `references/colab.md` | S11 |
| `references/verify.md` | S7 · S8, 워크플로 결과를 받을 때, 스킬 자체를 검증할 때 |
| `references/pitfalls.md` | 워크플로를 띄우거나 다시 띄우기 전 |
| `references/alt-path.md` | Workflow 도구가 없거나 동의가 없을 때 — 모드별 단계 × 역할 × label × 통과 조건 |
