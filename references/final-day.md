# final 모드 — 모듈 마지막 날 (복습 레퍼런스 + 팀 대항전)

모듈의 마지막 날은 두 레슨입니다: 이론 슬러그(`…-l0`)는 `[레퍼런스]` 복습 권, 실습 슬러그(`…-l1`)는 `팀 대항전`. 프로젝트 · 미니 프로젝트 · 실습 v7 골격은 두지 않습니다. 정본: `SPEC.md` §2-P, `guides/practice_v7_quiz_first.md` §7(레퍼런스), `guides/quiz_format.md` §6(대항전).

**대항전 꼴**(2026-10-15 정본 정리로 practice_v7 §7 표도 맞춤 — 그 전의 「점수 문항 여섯과 예비 둘」은 옛 꼴): 날짜가 늦은 `guides/quiz_format.md` §6-2(2026-10-12)를 따릅니다: 문항 여섯(초급 · 중급 · 고급 둘씩) + 초심화 하나, 점수와 예비 문제 없음, 정답 · 해설은 퀴즈에 두지 않고 해설판 사본에.

모듈 설정 `last_day` 의 날은 「○일차 다시 써 줘」로 요청받아도 이 모드입니다(day_wf.js 는 마지막 날을 거부합니다).

## 이미 있는 마지막 날을 다시 만들 때

이미 배포된(수업한) 마지막 날을 다시 만드는 경우의 차이입니다. 차례(F0～F9)는 같습니다.

- **before = 지금 main 판.** 메인이 F0 에서 늘 origin/main 판으로 떠 둡니다(차례 F0 줄의 명령). 대항전 본보기가 비는 날은 F1 부터 머리의 꼴 기준이 `before_l1` 을 가리키므로 F1 전에 있어야 하고, F3 뼈대는 있으면 덮지 않습니다(없을 때만 저장소 판을 복사).
- **슬러그 · yml 레슨 제목은 그대로 씁니다(재사용)**. 바꾸지 않는 쪽이 기본입니다(`guides/RUNBOOK.md`).
- **옛 정답 · 해설판은 보관한 뒤 새로 만듭니다.** 옛 자리는 모듈 설정 `old_answers` 칸입니다(정답 파일과 해설판 HTML의 경로. 사용자에게 준 사본은 `~/Downloads/` 의 같은 이름. 옛 꼴 대항전은 null). 그 파일들을 `<WD>/haeseol/old/` 로 복사해 두고, 새 사본의 날짜는 **설정 `days.<날>.date`** 입니다(다시 만드는 날도 같음. 새 수업일이 정해졌으면 설정 date 를 먼저 고친 뒤 띄움 — 아래 「대항전」). 사용자에게 주는 새 해설판 사본은 `~/Downloads/<옛 사본과 같은 이름>_<작업일 YYYYMMDD>.html` 로 둡니다 — 옛 사본을 덮지 않습니다(정답이 공개된 옛 판을 사용자가 비교할 수 있게).
- **본보기(2026-10-15 확정).** 설정 `exemplars.final` 은 `{reference: [...], battle: [...]}` 둘로 나뉩니다. `battle` 에는 `guides/quiz_format.md` §6-2 꼴(2026-10-12 — 점수 · 예비 없음, 정답 · 해설은 해설판 사본) 대항전만 둡니다. 옛 꼴 대항전은 레퍼런스 본보기만 남기고 대항전 본보기에서 뺐습니다. 지금 대항전 본보기는 한 권입니다. final_wf 는 두 목록에서 이 날 권 자신을 빼고 지시서 머리(F1 부터)와 진행 점검 독자 · 대항전 집필자에게 넘깁니다. **자기 자신을 빼서 대항전 본보기가 비면**(본보기인 권을 다시 만드는 날) 꼴 기준은 「quiz_format §6-2 + 이 날 before_l1(§6-2 꼴일 때만 꼴을 참고, 문항 내용은 본으로 쓰지 않음)」이고 final_wf 가 그 문장을 넣습니다. 옛 목록 꼴 설정은 final_wf 가 거부합니다. 다른 본보기를 쓰려면 **F1 을 띄우기 전에** `decisions.md` 머리(본보기 줄)를 먼저 씁니다 — 나머지 장은 F2 확인 뒤에 채웁니다(결정 문서가 설정보다 우선).
- **퀴즈 id** (2026-10-14 메인 결정):
  - 이미 배포된 권은 기존 퀴즈 id 를 그대로 둡니다. id 줄이 없는 문항은 `python3.13 orchestration/house_style/quiz_ids.py <사본> --base <WD>/stage/before_l1.ipynb --write` 로 옛 순번을 id 로 적고, run_gates 의 quiz_ids(`--before <WD>/stage`)로 전후 같음을 확인합니다.
  - **새로 만든 문항만 새 id 를 붙입니다.** 물음(무엇을 묻는가)이 바뀌면 새 문항입니다. 같은 물음의 보기 · 상황 · 해설을 손질한 문항은 기존 id 를 유지합니다.
  - **다른 문항에 옛 id 를 다시 쓰지 않습니다**. 새 id 는 그 슬러그에서 한 번도 쓰지 않은 번호입니다(이론 팀 라운드와 같은 규칙, stages.md S4 「퀴즈 id」): 지운 예비 문제의 `q17` · `q18`, 지운 문항의 id, 같은 슬러그 옛 실습의 자동 id `q1`～`qN` 을 다시 쓰지 않습니다. 쓴 번호는 `python3.13 orchestration/house_style/quiz_ids.py --history <콘텐츠 저장소>/notebooks/<과정>/<모듈 폴더>/<대항전 권>` 이 판마다 모아 찍고(예: q1～q5 · q11～q19), run_gates 의 quiz_ids 게이트가 `--quiz-new` 의 id 가 이 목록과 겹치면 FAIL 합니다.
  - 새 id 가 생기거나 문항을 지운 날은 메인이 `decisions.md` 3장에 「유지 id · 새 id · 지운 id」 표를 적고, final_wf args 로 넘깁니다: `quiz_new` · `quiz_gone`(run_gates `--quiz-new` · `--quiz-gone` — 예상한 차이만 PASS, 게이트를 빼지 않음)과 `battle_ids`(대항전 기대 id 차례 → check_team `--ids`). 확인 결과는 state.json 과 S13 보고에 적습니다. 두 권 모두 퀴즈가 있으면 id 표를 권별로 적고 게이트 상세와 대조합니다(이유는 gates.md 게이트 목록 아래 「퀴즈 id 의 예상 차이」).

## 차례

| # | 단계 | 누가 | 통과 · 사람 판단 |
|---|---|---|---|
| F0 | 1～N-1 일이 main 에 머지됐는지, LMS 에 반영됐는지, 고치는 중인 앞 날이 없는지 | 메인 | 앞 날 권마다 `git -C "<콘텐츠 저장소>" diff --stat origin/main -- <권들>` 이 비어 있음(먼저 `fetch origin`), 그리고 `python3.13 orchestration/check_sync.py $(git -C "<콘텐츠 저장소>" rev-parse origin/main)` 이 ok(main sha 하나로 한 번. check_sync 는 sha 하나를 받음). 1～N-1 일을 맡은 열린 PR 이 없고(SKILL 시작 차례 4 — 파일 이름 완전 일치로 셈) `orchestration/lesson_build/runs/<모듈>_dayNN/state.json` 가운데 S12 가 끝나지 않은 앞 날이 없음. 하나라도 있으면 final 을 시작하지 않음(그 날이 머지된 뒤 재료가 바뀜). 통과하면 before 둘을 뜸: `git -C "<콘텐츠 저장소>" show origin/main:notebooks/<과정>/<모듈 폴더>/<이론 슬러그>.ipynb > <WD>/stage/before_l0.ipynb`(실습 슬러그 → `before_l1` 같게) |
| F1 | 재료 정리: 날마다 핵심 질문 · 결론 · 규칙 · 대표 그림/표 · 흔한 실수 · 대항전 재료(실제로 나온 실수) · 수와 출처 셀 | final_wf(lesson-diagnoser, 날 셋씩 병렬 + 마지막 날 지금 판). 대체 경로는 alt-path.md 「final」(역할 · label 같음) | 결과 첫 줄 = 각 권 표지 제목 |
| F2 | 구성안: 레퍼런스 카드 목록 · 그날 새 내용 한 장 · 대항전 문항 후보(난이도 · 노리는 실수 · 정답 근거) → 비판 → 고침 | final_wf 1회차(start_at 없이 띄우면 F1 · F2 를 돌고 구성안에서 멈춤). 초안 · 고침 = lesson-diagnoser, 비판 = user-eye-reader · team-round-solver(반박) — 대체 경로도 같은 역할 | **사용자에게 구성안을 보이고 확인 뒤 제작**. 확인 뒤 메인이 결정 문서(아래) |
| F3 | 뼈대 · 제작: 레퍼런스 · 대항전(병렬). 뼈대(lesson-scaffolder final 모드)가 같은 모듈 다른 날 권 · 원자료를 사본 폴더에 읽기용으로 복사하므로 F4 의 제목 인용 검사가 모듈 전체를 봄. 대항전 문항 밖 셀(진행 방법 · 공통 자료 · 공통 그림 · 구획 카드 제목)은 뼈대가 자리만 놓고 team-round-writer 대항전 모드가 `patch_battle_frame.json` 으로 씀 | final_wf 2회차(lesson-scaffolder → section-writer · figure-maker · team-round-writer) | 맡은 셀 게이트 0, 대항전 수 확인 셀 assert, 수 확인 스크립트 `battle_numbers.py`(team-round-writer) · `verify_l0_numbers_<묶음>.py`(section-writer 레퍼런스 모드) 끝 줄 OK |
| F4 | 합치기 · 게이트 | final_wf(day-assembler) | run_gates PASS — 레퍼런스 · 대항전 종류 게이트에 battle_form(대항전 꼴) · numbers(수 확인 스크립트)가 함께 돔(아래 「도구」) |
| F5 | 검토: 레퍼런스 독자 둘, 대항전 풀이 셋 + 반박 + 조건 대조 + 진행 점검 | 아래 「검토」 | blocker 0, 죽은 독자 = 미검증 |
| F6 | 고침(최대 2회) · 확인 | section-writer · team-round-writer · 확인 독자 | blocker 0 |
| F7 | 문체(레퍼런스 · 대항전 문면 · 해설 사본) | house-tone 스킬. `--before` = `<WD>/snapshots/f6_<권>.ipynb`. 해설 사본은 json 그대로 받습니다: `python3.13 orchestration/house_style/tone_check.py <WD>/haeseol/answers_<수업일>.json --before <WD>/snapshots/answers_<수업일>.json --scope <대항전 사본>`(해설 칸마다 lint · 60자, 문항 id · 수 · 칩 · 인용이 같아야 함). 고친 해설은 json 에 직접 되넣고 `build_battle.py` 는 다시 돌리지 않습니다(문항 셀은 그대로) | house-tone 완료 조건, 뒤이어 run_gates(GATE 와 같은 인자) |
| F8 | 저장소 반영 · yml · 메인 읽기 · Colab · PR · 보고 | redo 의 S10～S13 과 같음. state 키 `F8` 하나(SKILL 실행 3) | 완료 조건 다섯. 레퍼런스의 「CPU 3분」은 colab.md `--cpu` |
| F9 | 해설판 HTML — **대항전을 새로 쓰거나 고치면 필수** | general-purpose(opus · xhigh, 지시서 = 머리 다섯 + 아래 「해설판」 장 + `guides/deck_style.md` §7). 해설 글의 문체는 house-tone | 해설판 검사 PASS, 보고에 해설판 경로 |

차례는 F7 → (F9 ∥ F8 의 S10～S12) → F8 의 S13 보고입니다. F9 는 F7 에서 정답 사본이 확정된 뒤에 돌고, 보고에 해설판 경로가 들어가므로 보고 앞에 끝냅니다.

final_wf.js 는 F1～F6 을 맡습니다. F2 구성안 확인을 사이에 두므로 두 번 띄웁니다: 구성안까지 한 번(`start_at` 없음, 구성안에서 멈춤), 사용자 확인 뒤 `plan_file` 과 `start_at` 을 넘겨 제작부터 한 번. 정확한 args 는 final_wf.js 머리 주석. state.json 기록은 SKILL.md 「실행」 3(F0 · F2 확인 · F7～F9 는 메인이 씀).

**결정 문서(F2 뒤, 메인).** 사용자 확인을 받은 뒤 메인이 `<WD>/decisions.md` 를 씁니다(본보기 줄만은 F1 전에 — 위 「본보기가 자기 자신이면」). 사용자 답 원문은 `<WD>/decisions_user.md` 에 그대로 적습니다. final_wf 는 이 문서를 「있으면 우선」으로 모든 역할에 넘깁니다. 장 번호는 역할 정의가 읽는 자리입니다(team-round-writer 3장, figure-maker 4장).

| 장 | 채울 것 |
|---|---|
| `## 1. 카드` | 레퍼런스 카드 목록과 차례, 카드마다 출처 날 · 분량 목표 |
| `## 2. 새 내용 한 장` | 그날 새로 가르치던 내용을 줄인 카드 한 장의 범위 |
| `## 3. 대항전` | 문항마다 난이도 · 노리는 실수 · 정답 · 문제에 넣을 조건과 수, id 표(다시 만들 때는 유지 · 새 · 지운 id) |
| `## 4. 그림` | 옮길 그림(출처 셀) · 새 그림 · 표로 바꿀 것 |
| `## 5. 해설판` | 만듦 여부(대항전을 새로 쓰거나 고치면 만듦) · 산출 자리 |

머리에는 본보기 권(다시 만들 때의 예외 포함)과 「정본 차례: 이 문서 > plan.md > inventory」를 적습니다.

## 레퍼런스

- 앞 날을 한 장씩(카드 10장 안팎), 장마다 핵심 질문 · 결론 · 규칙 · 대표 그림이나 표 · 흔한 실수, 끝에 모듈 결정 규칙 표. 쓰는 법은 `guides/practice_v7_quiz_first.md` §7.
- 그날 새로 가르치던 내용은 카드 한 장으로 줄이고, 그 카드는 혼자 닫혀야 합니다(수와 규칙을 카드 안에).
- **분량은 접힌 상자 밖 13,000～18,000자**(`guides/theory_volume_spec_20260910.md` §2 ④). 넘으면 설명을 깎지 않고 곁 코드 · 긴 예시를 「자세히」로 옮기고 되풀이를 뺍니다. 에이전트에게는 목표로 주고 넘으면 보고하게 합니다. 하한 아래는 경고하지 않습니다.
- 메타: `lms.lessonType: reading`, `lms.readingModel: reference`. 게이트는 validate `--kind reference`(REFERENCE_CORE 경고 포함).
- 다른 날은 날짜 번호(「셋째 날」)가 아니라 날 사이 이름(모듈 설정 `day_names`)으로 부릅니다. 레퍼런스의 카드 제목 괄호와 규칙 표의 「카드」 칸은 예외로 날 번호를 적어도 됩니다.
- 앞 날 그림은 그날 이론의 숨긴 그림 셀을 코드째(그림 엔진 셀과 함께) 옮기되 가벼운 그림만 옮깁니다. 무거운 그림은 그날 노트북이 읽는 결과 파일을 읽어 그리게 고치거나 작은 표로 바꿉니다. 권 전체 실행은 Colab CPU 에서 3분 이하여야 합니다(F8 Colab 결과로 확인). 레퍼런스에는 위젯을 두지 않습니다.
- 앞 날 그림을 옮긴 hidden 셀은 출처를 따라 바뀌지 않습니다. 출처 그림을 고친 날이 있으면 사본도 다시 옮깁니다.

## 대항전

- 「그 모듈에서 실제로 나온 실수」의 출처는 1～N-1 일 교안 안의 것입니다: 흔한 실수 · 함정 상자 · 실습 오답 사례 · 팀 라운드의 틀린 관점. **LMS 학생 응답을 읽는 일은 사용자 결정 대기입니다. 기본은 읽지 않습니다**(운영 자료를 읽게 되므로 사용자가 허락한 때만).
- 문항 내용 `guides/quiz_format.md` §6-1: 그럴듯한 오답 둘 이상(그 모듈에서 실제로 나온 실수), 정답 하나, 오답은 교안의 규칙이나 수 하나로 확실히 틀림, 물음에 교안의 기준을 밝힘, **해설이 쓰는 조건과 수를 모두 문제의 상황 · 자료에**, 난이도는 시계열 6일차 대항전보다 한 단계 위.
- 문항 형식 §6-2: 셀 꼴 · 반론 줄 · 보기 길이 · id(`q11`～`q16`, 초심화 `q19`. 옛 실습 자동 id 와 겹치지 않게. 다시 만들 때는 위 「퀴즈 id」 — 결정 3장 id 표를 final_wf args `battle_ids` 로 넘기면 뼈대 · 게이트가 그 차례를 씀) · 수를 부르는 법.
- **진행 방법 글 · 공통 자료 · 공통 그림 · 구획 카드 제목은 team-round-writer(대항전 모드)가 씁니다**(2026-10-15 확정 — 그 전에는 담당이 없어 옛 판 셀이 새 문항과 어긋난 채 남을 수 있었음). 뼈대는 자리만, 레퍼런스 집필자는 대항전 권을 고치지 않습니다.
- 정답 줄 · 해설 · 핵심 키워드는 `orchestration/lesson_build/runs/<모듈>_dayNN/haeseol/answers_YYYYMMDD.json` 에 둡니다(퀴즈의 `힌트:` 칸에는 두지 않음). **`YYYYMMDD` 는 그 날 수업일**입니다(모듈 설정 `days.<날>.date` 에서 하이픈을 뺀 것, final_wf.js 의 ANS). 작업한 날짜가 아닙니다.
- 문항 셀과 정답 사본은 설계 JSON(`<WD>/stage/battle_spec.json`)에서 `orchestration/lesson_build/tools/build_battle.py --spec … --nb <대항전 사본> --patch-out <WD>/stage/patch_battle.json --answers-out <ANS> --check` 로 만듭니다(설계 칸은 그 도구 머리 주석, 뼈대가 놓은 퀴즈 자리를 id 로 찾음).
- 문항의 수는 원자료나 노트북 계산에서 확인하고 숨긴 코드 셀에 assert 로 고정합니다.
- **이미 수업한 대항전을 다시 만들 때**: 구성안의 문항 후보에 지금 판 문항마다 유지 · 손질 · 새로와 이유를 적고, F2 사용자 확인에서 정합니다(요청이 「다시 만들어 줘」뿐이어도). id 는 위 「퀴즈 id」.
- 같은 모듈 이론 팀 라운드와 같은 물음이면 정답이 하나로 닫히게 좁히고 두 해설이 어긋나지 않게 합니다.

## 검토 (F5)

| 대상 | 독자 | 기준 |
|---|---|---|
| 레퍼런스 | user-eye-reader, fact-reader | 사용자 지적 종류 · 본보기 수준, 수 · 결론 · 인용이 앞 날 권과 같은가 |
| 대항전 | team-round-solver 셋(꼼꼼히 읽는 학생 · 훑어 읽는 학생 · 수만 보는 학생). 해설 · 정답을 뺀 문면만 줌 | 꼼꼼한 학생은 정답에 닿고, 셋의 답이 나뉘어야 함 |
| 대항전 | team-round-solver(반박) | 오답을 정답으로 만들 근거 0 |
| 대항전 | fact-reader(조건 대조) | 해설의 수 · 기준이 모두 문제에 있거나 문제의 수로 계산됨(§6-3) |
| 대항전 | team-round-solver(진행 점검 모드, 역할 정의 3-4) | 수업에서 돌아가는가: 문항마다 읽기 · 개인 답 · 팀 토론 시간 어림과 그 합이 수업 시간 안인가, 난이도가 앞 모듈 대항전보다 조금 위이고 지나치지 않은가, 상황 글이 LMS 에서 문단이 이어 붙어도 읽히는가, 반론 줄이 정답을 누설하지 않는가, 앞 날 팀 라운드와 같은 물음을 다른 답으로 내지 않는가. 대항전 도구(아래 「도구」)와 게이트를 직접 실행 |

- 검토용 문면(정답을 가린 판)은 문항 원문에서 힌트 · 난이도 · id 를 뺀 글입니다. `축:` 줄은 남깁니다 — 노리는 실수가 아니라 보기마다의 짧은 라벨(예: 「A=… | B=… | …」)이고, 학생 화면의 「내 입장」 칸에 보입니다(`guides/quiz_format.md` §4 「`축:`」). 만드는 법의 본: `orchestration/nlp_battle_check_20261011/README.md` 「자료」 행. 진행 점검 독자는 전문(진행 방법 글 포함)과 정답 · 해설 사본을 함께 받습니다(누설 대조에 필요).
- 레퍼런스 독자 지시에는 「복습 날의 소개 수준 얕음은 막힘이 아니다」를 넣습니다(verify.md S7 끝 줄, `guides/process_pitfalls.md` §1-3 ③). 레퍼런스 카드는 앞 날을 줄인 것이라 깊이를 따지면 늘어나기만 합니다.
- 조건 대조(§6-3)와 진행 점검은 다른 일입니다. 하나가 다른 하나를 대신하지 않습니다.

## 도구

2026-10-14 정리 단계에서 대항전 꼴 검사와 셀 만들기를 공용 자리 `orchestration/lesson_build/tools/` 로 올렸고, run_gates 가 레퍼런스 · 대항전 게이트와 함께 돌립니다. 날짜 폴더로 복사하거나 상수를 고치는 차례는 없어졌습니다.

| 도구 | 누가 · 언제 | 명령 · 통과 |
|---|---|---|
| `tools/check_team.py` — 대항전 셀 꼴(id 차례 · 줄 차례 · 반론 · 보기 길이 비 · 정답 자리 · 해설 꼴) | run_gates 의 battle_form 게이트(F4 · F5 진행 점검 · F6, final_wf 가 `--battle-answers <ANS>` 를 늘 넘김). 따로 돌릴 때 | `python3.13 orchestration/lesson_build/tools/check_team.py <대항전 사본> --answers <ANS 또는 haeseol 폴더> [--ids …]` → `BATTLE_FORM PASS · 적발 0`(종료 0) |
| `tools/build_battle.py` — 설계 JSON → 퀴즈 셀 패치 + 정답 사본 | F3 team-round-writer(대항전 모드) | `--spec … --nb … --patch-out … --answers-out … --check` → `BUILD_BATTLE PASS` |
| 대항전 수 확인 `<WD>/stage/battle_numbers.py` | F3 team-round-writer 가 씀(본: `orchestration/dl5_battle_check_20261011/verify_team_numbers_repo.py` · `orchestration/dl5_review_20261007/stage/verify_team_numbers.py`). run_gates numbers 게이트가 F4 · F6 에서 돌림 | 종료 0 · 끝 줄 OK |
| 레퍼런스 카드 수 확인 `<WD>/stage/verify_l0_numbers_<묶음>.py` | F3 section-writer(레퍼런스 모드)가 묶음마다 씀(카드의 수를 원자료 · 그 날 노트북 계산으로 다시 계산). 모듈마다 원자료가 달라 본(`orchestration/nlp_redo_20261007/day10/stage/verify_l0_numbers.py` · `orchestration/dl5_review_20261007/stage/verify_l0_numbers.py`)을 보고 새로 씀. run_gates numbers 게이트가 패턴 `verify_l0_numbers*.py` 로 돌림 | 종료 0 · 끝 줄 OK, 패턴이 0개를 물면 FAIL |

- 수 확인 스크립트 이름은 이 표가 정본입니다(대항전 `battle_numbers.py`, 팀 라운드 `team_numbers.py`, 레퍼런스 `verify_l0_numbers_<묶음>.py`). 옛 이름 `verify_team_numbers.py` 는 본(읽기만)의 이름입니다.
- 워크플로가 끝나면(F6 끝 판) 메인은 `<WD>/gates/f6_final/summary.json` 에서 battle_form · numbers 가 PASS 인지 확인합니다. FAIL 이 있으면 F4 통과로 적지 않습니다.
- 옛 꼴(예비 `q17` · `q18`)의 점검 스크립트는 쓰지 않습니다. 이미 배포한 옛 꼴 대항전을 점검할 때 run_gates 는 battle_form 을 SKIP 합니다(정답 사본을 받지 않으면) — 새 꼴과 비교해 보려면 `--only battle_form`.

옛 기록 판(읽기만): `orchestration/dl5_review_20261007/stage/build_team.py`(10-07 꼴 대항전 노트북 전체를 만들던 판 — 진행 방법 · 점수표 · 그림 셀의 본), `run_team_gates.sh` · `run_gates_l0.sh`(옛 게이트 묶음, 지금은 run_gates 로 대신), `orchestration/dl5_review_20261007/verify_question_numbers.py`(문항 수 대조).

구성안 단계의 본: `orchestration/dl5_review_20261007/design_wf.js`(앞 모듈 마지막 날 틀 분석 → 정리 → 축소안 → 문항 후보 → 구성안 → 비판). 결정 기록의 본: `orchestration/dl5_review_20261007/decisions_final.md`. 재료 정리 칸의 본: `orchestration/nlp_redo_20261007/day10/build10_wf.js` 의 INV_SPEC(대항전 꼴은 그 파일 머리의 「여섯 · 예비 둘」이 옛 꼴이니 따르지 않음).

본보기 권(모듈 설정 `exemplars.final`, 위 「본보기」): 레퍼런스 권 둘(모듈 설정에 따라 하나 더), 대항전 권 하나. 다시 만들 권은 final_wf 가 본보기에서 뺍니다.

## 해설판 (F9)

강사가 대항전 정답과 해설을 공개할 때 쓰는 HTML 덱입니다. **대항전을 새로 쓰거나 고치면 필수**입니다: 정답 · 해설을 LMS 퀴즈에 두지 않으므로(`guides/quiz_format.md` §6-2) 해설판이 학생에게 정답이 공개되는 유일한 자리입니다. 대항전을 그대로 둔 날만 건너뜁니다. 규칙 `guides/deck_style.md` §7(한 번 누르면 한 장, 문항마다 문제 장 → 정답 장 → 오답 장, 표지는 제목과 목차만).

| 도구 | 자리 |
|---|---|
| `build_haeseol.py`(answers json → HTML) · `template.html` | `orchestration/dl5_battle_check_20261011/haeseol/` |
| `lint_haeseol.py`(덱 글의 지양어 · 60자) | 같은 곳, 끝 줄 `HAESEOL_LINT PASS` |
| `check_haeseol.mjs`(넘침 · 키 조작 · 인쇄 쪽수 · 오프라인) | 같은 곳, 끝 줄 `HAESEOL_CHECK PASS` |

- 세 도구는 딥러닝 시계열 판(노트북 · 정답 사본 · 출력 파일 이름에 더해 문항 배치 `LAYOUT` · 계산표 `keys.py` · 시드 값이 머리에 박힘)이라 `<WD>/haeseol/` 로 복사해 그 경로와 문항별 상수를 이 날 것으로 고쳐 씁니다. 공용 판으로 올리는 일은 다음 해설판 제작 때입니다(migration.md 끝 「B3 대기」).
- **산출 자리는 `orchestration/lesson_build/runs/<모듈>_dayNN/haeseol/`**(저장소 밖, PR 에 넣지 않음). 사용자에게 줄 사본은 `~/Downloads/` 에 하나 두되, 같은 이름의 옛 사본이 있으면 `<이름>_<작업일 YYYYMMDD>.html` 로 둡니다(덮지 않음). S13 보고에 두 경로를 적습니다.
- 해설 글의 문체는 house-tone 스킬로 봅니다. 오답 해설 첫 문장을 모두 같은 꼴로 쓰지 않고, 상황을 모두 「당신은」으로 열지 않습니다(`guides/quiz_format.md` §6-3).

## 머지 뒤

레슨 슬러그는 재사용합니다(옛 이론 → 레퍼런스, 옛 실습 → 대항전, `guides/content_repo.md` §6-1). 옛 실습의 과제가 LMS 과제 목록에서 사라졌는지 확인합니다.
