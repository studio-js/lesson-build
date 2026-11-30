# 검증 — 독자 운영 · 결과 받기 · 이 스킬 자체의 검증

독자 운영의 정본은 `SPEC.md` §7 페르소나 조항, 결과 검수의 정본은 `guides/process_pitfalls.md` §4, 이해 게이트는 `guides/explanation_method.md` §1-G 입니다. 아래는 이 흐름에서 그것을 어떻게 쓰는지입니다.

## S7 독자 다섯

| 독자 | 보는 것 | 받는 글 |
|---|---|---|
| user-eye-reader | 사용자가 짚어 온 지적 종류 · 이번 요청 원문 · 본보기 수준에 비추어 | nb_text 글, 이번 원문, `guides/user_directives.md` |
| theory-zero-reader | 처음 배우는 학생으로 한 번 읽고 이해 못 한 곳만(구획마다 하나) | 그 구획의 nb_text 글 |
| fact-reader | 코드 · 출력 · 퀴즈 정답 · 본문 수 · 결론 · 인용 · 실습 전후가 맞는가. 게이트를 직접 돌려 봄 | 사본 경로, nb_text 글 |
| widget-reader | 위젯을 실제로 조작해 안내대로 되는가 | 위젯 파일(아래), 안내 문안, 화면 상태 결과 |
| team-round-solver | 팀 라운드를 풀이 · 반박(틀린 관점이 확실히 틀리는가, 다른 둘이 정답이 될 수 있는가) | 해설을 뺀 문항 |

- 독자는 노트북 JSON 이 아니라 `orchestration/lesson_build/tools/nb_text.py` 로 뽑은 글을 받습니다(읽기 크기를 줄이고 다른 권을 읽는 일을 막음).
- 구획마다 독자를 나눌 때 배정 키는 셀 번호 범위입니다. 워크플로 안에서 「배정한 구획 합 == 권의 구획 수」를 assert 합니다(`guides/process_pitfalls.md` §3-5) — day_wf 는 독자 입력 준비가 낸 구획 목록 수와 [section] 카드 수가 다르면 S7 에서 멈춥니다. 대체 경로에서는 메인이 `nb_text.py <사본> --section N` 을 구획마다 뽑고 같은 대조를 합니다.
- 위젯 펜스가 있는 날은 위젯이 「그대로」여도 widget-reader 를 부릅니다(안내 글만 바뀌어도 화면과 어긋날 수 있음, day_wf 와 같음). **줄 위젯 파일**: 그 날 위젯을 고쳤으면 사본 빌드 `<WD>/widget/build/<과목>/<이름>.html`, 위젯이 「그대로」인 날(과 book)은 저장소 산출물 `<콘텐츠 저장소>/widgets/<과목>/<이름>.html`. 안내 문단은 노트북에서 nb_text 로 뽑은 글의 위젯 펜스 앞뒤입니다(day_wf `S7-widget` 의 「사본 빌드, 없으면 저장소 산출물」과 같음).
- 대체 경로의 독자 지시서 「[맡은 일]」은 day_wf.js 의 `S7-user` · `S7-facts` · `S7-zero-s<N>` · `S7-widget` · `S7-team` 문자열을 본으로 씁니다(`wf_task.py day_wf S7-widget` 처럼 꺼냄, 모드별 표는 alt-path.md).
- book 은 S7 이 워크플로 안(Read 단계: 처음 보는 학생 · 바꿔 말하기 · 위젯 펜스가 있으면 위젯 독자)에 있고, 그 뒤 보충 독자는 둘(fact-reader · user-eye-reader)입니다(stages.md 「book」 5).
- 결과에는 독자가 읽은 권의 표지 제목(cover)을 넣게 하고, 정찰 제목과 다르면 버리고 다시 띄웁니다.
- 독자는 렌더 여부를 추정하지 않습니다. 렌더 · 실행 · 앱 동작 주장은 둘이 같은 말을 해도 `SPEC.md` §4-A 사실표와 대조합니다(§4-2).
- 소개 · 복습으로 설계된 날이면 독자 지시에 「소개 수준의 얕음은 막힘이 아니다」를 넣습니다(§1-3 ③).

## S8 고침과 확인

1. blocker 마다 메인(또는 워크플로의 판정 단계)이 지금 파일과 대조해 실제로 있는지 확인합니다. 독자 결과는 양쪽으로 틀립니다.
2. blocker 가 나온 곳만 고칩니다 — 글은 section-writer(구획마다), 그림 안 글자는 figure-maker, 실습 권은 practice-writer(stages.md 「S7 · S8」 갈래). 분량을 늘리는 고침과 덜어내는 고침을 한 번에 시키지 않습니다(§1-3 ④). 고친 뒤 분량은 지금 근처에 둡니다(§1-3 ②).
3. run_gates → 확인 독자 둘(user-eye-reader · theory-zero-reader)을 고친 구획에만. 확인 독자에게는 바뀐 셀만 묶은 꾸러미를 줍니다: `python3.13 orchestration/lesson_build/tools/reader_pack.py <nb> <폴더> --changed-from <앞 판> --images <그림 폴더>`. 지난 회차 결과 파일을 함께 주고 「지난 blocker: 풀림 / 남음」부터 쓰게 합니다. 소제목 수나 차례를 바꾼 구획은 바뀐 셀만이 아니라 구획 전체를 읽힙니다(`reader_pack.py` 를 `--changed-from` 없이 돌린 `s<N>.md`) — 2026-10-26 머리 줄로 내린 자리의 이음 막힘은 구획 전체를 읽은 독자만 찾았습니다.

**고침을 보낼 때 (2026-10-26 — 자연어 8～10일차 확인 회차 새 blocker 의 대부분이 직전 고침에서 생겼다)**
- 독자 결과는 받자마자 파일로: `python3.13 orchestration/lesson_build/tools/agent_result.py <task id 또는 출력 파일> <WD>/read*/reader_*.md`. 쓰기 도구가 없는 독자의 답을 지시서가 읽을 파일로 남깁니다.
- 셀 주인별로 나누기: `python3.13 orchestration/lesson_build/tools/route_findings.py --patches <WD> <독자 결과 …> --out <WD>/route` → 묶음마다 메인 판정을 붙여 한 번에 보냅니다. 「메인 몫」(뼈대 셀 · 소제목 줄)은 메인이 고칩니다.
- **주장 전파 표**: 고침이 주장 · 이름 · 수를 바꾸면 같은 주장이 나오는 곳(정리 상자 · 구획 카드 핵심개념 · 퀴즈 해설 · 팀 라운드 · 그림 글자 · 실습 · 레퍼런스)을 grep 으로 찾아 함께 고치고, 결과에 「주장 전파 표」(셀 · 전 → 뒤)로 적게 합니다.
- **대체어 몰림**: 문체 고침의 결과에는 `tone_check.py --before` 의 「몰림 후보」마다 판단을 적게 합니다(지양어를 1:1 로 바꾸지 않는다, tone_reader_checklist B24).
- 두 번째 확인에서 남은 것이 직전 고침에서 생긴 문장 단위 지적뿐이면, 에이전트를 다시 돌리지 않고 메인이 기록(JSONL)으로 고쳐 `orchestration/house_style/apply_tone_edits.py <nb> <기록> --write` 로 넣고 `edit_audit.py` 로 대조합니다.
4. 고침은 최대 2회입니다. 두 번 뒤에도 blocker 가 남으면 남은 것을 목록으로 메인에게 넘기고 멈춥니다.
5. 끝 판을 `snapshots/s8_<권>.ipynb` 로 저장합니다(S9 의 `--before`).

## 결과 받기 (모든 워크플로 · 에이전트)

`guides/process_pitfalls.md` §4-1 ①～⑧ 을 차례로 봅니다. 요점만:
- 실패 목록 · 에러 수부터. agent() 가 null 이면 PASS 가 아닙니다. 결과 스키마에는 양수 카운트 칸(readCells · checkedFigures 같은)을 둡니다.
- 죽은 독자 · 빈 결과는 한 번 다시 띄웁니다. 그래도 비면 그 독자는 **미검증**이고, 완료 조건을 채우지 못한 채로 멈춰 보고합니다(기각이 아님).
- 「범위 밖」 · 「하지 않았습니다」 · 「사용자 요청과 다른」 같은 거부 문구를 찾습니다(지시서 머리에 원문이 빠지면 생깁니다).
- 「상한에 맞추느라」 · 「여유 N자」를 찾습니다. 깎인 것이 설명 · 접속어 · 지시한 장치면 되살립니다.
- 「들어갔다 · 끝났다」 보고는 파일로 대조합니다(diff · 검사기 직접 실행 · 핵심 수 하나 다시 계산).

## 이 스킬 자체의 검증 (설계 6절 · 8절 9 · 10번)

스킬은 정본을 가리키기만 하므로, 「스킬만 읽고도 같은 판단에 닿는가」를 따로 봅니다(`guides/process_pitfalls.md` §6-3). 채택 조건은 미리 정해 두고 바꾸지 않습니다.

**V1 스킬만 읽고 계획 세우기**
- 에이전트 둘에게 이 SKILL.md 와 references 만 주고(정본 · 옛 워크플로 · 날짜 폴더를 읽지 못하게) 「자연어 4일차를 redo 로」 · 「딥러닝 시계열 5일차 final」 실행 계획을 세우게 합니다. 함정이 있는 날(위젯 + 팀 라운드)을 꼭 넣습니다.
- 계획을 정답 체크리스트(조사 `orchestration/authoring_skill_20261014/inventory.md` 1-2 · 1-4 표에서 뽑은 20여 항목)로 채점하고, 판단이 막힌 곳(skill_gaps)을 적게 합니다.
- 조건(2026-10-14 개정, 설계 9절): ① 채점표 ★ 전부 1 · 나머지 80% 이상 ② 그대로 돌리면 결과가 틀어지는 중대한 gap 0 ③ 앞 차수 gap 의 되풀이 0 ④ 남은 gap 은 모두 비스킬 분류(정본 정리 · 사용자 결정 · 시험 조건). 채점표는 redo · final 용 `orchestration/lesson_build/verify/v1_checklist.md`, book 용 `v1_checklist_book.md`. 못 미치면 SKILL.md · references **와 같은 규칙이 든 워크플로 코드 · 역할 정의 · 도구**를 함께 고쳐 다시(문서만 고치면 되풀이됨 — 2차 채점 13건). 워크플로 분기는 `orchestration/lesson_build/verify/wfsim/` 의 모의 시험(`node test_book.mjs` · `node test_day.mjs`, 끝 줄 SIM PASS)으로 확인합니다.

**V2 이미 확인받은 하루를 다시 만들기**
- 자연어 4일차를 고치기 전 판(`orchestration/nlp_redo_20261007/day04/stage/before_l0.ipynb` · `before_l1.ipynb`)에서 S2～S9 를 새 흐름으로 다시 만듭니다. 입력은 before 판만 `orchestration/lesson_build/verify/input/` 에 두고, 저장소는 고치지 않습니다(`orchestration/lesson_build/verify/` 사본만). 지시서에 읽지 않을 경로(옛 decisions · main 판 · 옛 패치)를 적고 journal 로 확인합니다. **비교 대상은 노트북만이 아닙니다** — 위젯 원본(`scripts/widget_src/src/<이름>.html`, 머리 주석에 고친 판의 규칙 · 자료가 적혀 있음) · 그림 원본(main 판 그림 셀 · PNG)까지 「읽지 않을 것」 목록에 넣고, 위젯은 before 판 원본을 사본 폴더에 두고 `build.py --src <사본 원본 폴더> --out <WD>/widget/build` 로 만듭니다(V2 F3 · F5 — 위젯 담당이 원본 머리 주석을 읽어 비교가 오염됨). S3 결정은 옛 결정을 모르는 새 에이전트가 씁니다(검증에서만).
- 조건: ① run_gates 전부 PASS ② 독자 blocker 0 ③ 접힘 밖 글자 수가 main 판의 ±15% 안 ④ 소제목 수가 구획당 2～4 ⑤ 블라인드 비교 독자 셋(어느 쪽이 새 판인지 모름, 익명 md 만, 구획별 짝비교, 순서를 바꿔 두 번)에서 「새 판이 낫거나 같다」가 2/3 이상이고 「옛 판이 낫다」 구획이 blocker 로 이어지지 않음. 무승부는 통과로 세지 않음 ⑥ 에이전트 사망 · 미검증 0, Read 한도 오류 0, 에이전트별 입력 크기 기록.
- 못 미치면 원인이 된 references · 역할 정의를 고쳐 다시(최대 2번). 조정 뒤 홀드아웃 하루(자연어 6일차 before)로 한 번. S10～S12 는 worktree · 사본으로 리허설만 하고 PR 은 만들지 않습니다.

**V3 실제 쓰기**: 다음 모듈의 1일차(사용자가 날 구성을 확정한 뒤, build 모드).

검증 결과와 보강 내역은 `orchestration/lesson_build/verify/` 에 남깁니다.
