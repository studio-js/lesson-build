# 위젯 — 원본 · 빌드 · 검사 · 반영

교안의 인터랙티브 위젯(LMS 가 iframe 으로 띄우는 HTML)을 새로 만들거나 고치는 날의 차례입니다. 위젯의 시각 규격과 설계 원칙은 정본에 있습니다: `guides/interactive_design.md` 5-C(커스텀 위젯 표준) · 5-D(알고리즘 주제의 위젯 순서), `guides/figure_style.md` 7 · 7-1(시각 언어 · 구조 규칙), edu-figures 스킬. 안내 문안은 `SPEC.md` §1 의 위젯 안내(라벨 없는 번호 목록: 조작 → 화면에서 보이는 것 → 물음표로 끝나는 확인 물음, 굵은 라벨 `해 보기` · `관찰` · `확인 질문` 없음, 2026-10-15)와 `guides/interactive_design.md` 5-D.

## 자리

| 무엇 | 자리 |
|---|---|
| 원본 | `scripts/widget_src/src/<이름>.html` (공용 `common.css` · `selfcheck.js` 가 빌드 때 끼워짐, `scripts/widget_src/README.md`) |
| 빌드 | `scripts/widget_src/build.py` |
| 산출물(저장소) | `<콘텐츠 저장소>/widgets/<과목>/<이름>.html` — 과목 폴더는 모듈 설정의 위젯 과목 값 |
| 직접 관리 위젯 | build.py 의 `NO_BUILD`(chain-lab · hand-lab · step-lab). 원본이 없고 산출물을 직접 고침 |
| 노트북 펜스 | 본문의 위젯 펜스 `{"src": "<과목>/<이름>"}`. 산출물 자리와 같아야 함 |

**산출물을 손으로 고치지 않습니다.** 다음 빌드가 덮습니다. NO_BUILD 위젯만 예외입니다.

## 차례

| # | 단계 | 누가 | 통과 |
|---|---|---|---|
| W1 | 결정: 그대로 · 고침 · 새로 · 뺌(S3 decisions.md 위젯 칸). 먼저 「정적 그림 · 표로 같은 이해가 되는가」를 묻고, 되면 뺌. 남기는 위젯은 조작 하나 · 고르는 단계 없음 · 안내 세 줄 이하(`guides/interactive_design.md` §5-E, 2026-10-16 사용자 지적: 고르고 조작할 것이 너무 많음) | 메인 | 안내 세 줄 이하 |
| W2 | 원본 고침 · 새 원본 | widget-maker | |
| W3 | 사본 빌드: `python3.13 scripts/widget_src/build.py --out <날 폴더>/widget/build <과목>/<이름>` → `<날 폴더>/widget/build/<과목>/<이름>.html` | widget-maker | 빌드 오류 0 |
| W4 | 정적 · 런타임 검사: `python3.13 ~/.claude/skills/edu-figures/scripts/check_widget.py --shots <날 폴더>/widget/shots <사본 html>` | widget-maker | FAIL 0 · WARN 0 |
| W5 | 화면 상태: `python3.13 orchestration/lesson_build/tools/widget_states.py …` (상태마다 PNG · 화면 글자 · 자료 대조, 안내 칩 대조) | widget-maker | 대조 불일치 0 |
| W6 | 안내 문안: 본문에 넣을 안내 · 이 위젯을 쓰는 다른 날 안내 | widget-maker | 안내의 칩이 화면 글자에 그대로 있음 |
| W7 | 조작 독자(S7) | widget-reader | blocker 0 |
| W8 | 저장소 반영(S10): 같은 명령을 `--out` 없이(`python3.13 scripts/widget_src/build.py <과목>/<이름>`) → 산출물 자리 `<콘텐츠 저장소>/widgets/<과목>/<이름>.html` 에, 검사 W4 다시 | widget-maker(S10 모드, 메인이 반영을 지시할 때). day-assembler 는 노트북만 반영하고 위젯 산출물을 쓰지 않음 | FAIL 0 |

- **S6 뒤 위젯 안내 글의 정본은 노트북 위젯 셀입니다**(V2 F15). S6 합치기에서 `guide_*.md` 를 한 번 넣은 뒤로는 section-writer 가 노트북 셀을 고치므로, S8 에서 위젯을 다시 빌드하면 위젯 화면이 바뀐 수 · 단추 이름만 노트북 셀에서 맞추고 `guide_*.md` 로 덮지 않습니다.
- `--src <폴더>` 는 원본 폴더를 바꿉니다(기본 `scripts/widget_src/src`). 검증 · 시험에서 before 판 원본으로 빌드할 때 씁니다(`--out` 과 함께).
- build.py 는 **인자 없이 돌리지 않습니다**(기본 목록의 위젯 여섯을 저장소에 다시 씁니다). 이름을 「과목/이름」으로 줍니다.
- `--out` 은 S5 에서 저장소를 건드리지 않으려고 둔 인자입니다(설계 8절 7번, 쓰는 꼴은 build.py 머리 주석). 저장소 산출물은 S10 에서 `--out` 없이 같은 명령으로만 씁니다.
- 새 위젯이 새 과목 폴더에 가면 build.py 의 SUBJECT 사전에 등록하거나 「과목/이름」으로 부릅니다. build.py 는 공용 파일이라 고칠 때 한 사람만 맡고, 고친 뒤 기존 위젯 하나를 다시 지어 산출물이 같은지 확인합니다.
- 화면 상태 도구의 본은 `orchestration/dl3_redo_20261006/widget/shoot_states.py`(상태마다 헤드리스로 눌러 PNG · 화면 글자 · 자료 대조) · `check_guide.py`(안내 칩 · 굵게 가리킨 요소 · 답 확인 수 대조)입니다. 공용 `orchestration/lesson_build/tools/widget_states.py` 가 없으면 이 둘을 날 폴더에 복사해 위젯에 맞게 고쳐 씁니다.

## 통과 조건 (widget-maker · widget-reader 공통)

- check_widget FAIL 0 · WARN 0(정적 · 런타임 · 상태 순회).
- LMS 읽기 단 폭 830 에서 높이 고정, 가로 넘침 0. 조작 중 높이가 변하면 iframe 스크롤바가 깜빡입니다.
- 보간 중의 값(움직이는 중간 숫자)을 리드아웃에 보이지 않습니다.
- 헤드리스 화면이 멈춘 채 재서 통과하는 일이 없도록, 상태를 바꾼 뒤 화면 글자가 실제로 바뀌었는지 대조합니다(`guides/process_pitfalls.md` §5 ①).
- 안내의 칩(인라인 코드)은 위젯 화면 글자 그대로입니다. validate 의 `WIDGET_CHIP_MISSING` 이 노트북 쪽에서 같은 대조를 합니다.
- 위젯 문구도 학생이 읽는 글이라 house-tone 대상입니다(S9 에서 함께, `tone_check.py` 는 .html 을 받음).

## PR

위젯 산출물은 저장소 파일입니다. 노트북과 위젯이 함께 바뀐 날은 한 PR 에 넣어도 되고, 위젯만 바뀐 날은 위젯 PR 하나로 올립니다. 파일 목록에 원본(`scripts/widget_src/src/…`)은 넣지 않습니다(<콘텐츠 저장소> 저장소 밖). 머지 뒤 학생 화면에서 위젯이 뜨는지 S13 에서 확인합니다.

## 하지 않는 것

- 위젯 엔진 공용 파일(`common.css` · `selfcheck.js`)을 날 작업 안에서 고치지 않습니다. 고칠 일이 생기면 보고하고, 모든 위젯을 다시 지어 비교하는 별도 작업으로 합니다.
- 위젯이 무엇을 보여 줄지(결과인지, 규칙이 작동하는 걸음인지)는 decisions.md 에서 정하고, 기준은 `guides/interactive_design.md` 5-D 를 장째로 읽어 따릅니다.
