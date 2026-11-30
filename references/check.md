# check 모드 — 개강 전 점검

모듈의 모든 날을 만들고 머지한 뒤, 수업이 열리기 전에 main 판 그대로를 한 번 더 기계로 확인하는 단계입니다. **저장소 파일을 고치지 않습니다.** 고칠 곳이 나오면 보고하고, 고침은 그 날의 redo(작은 고침이면 S10～S12 만) 또는 content-pr 로 따로 갑니다.

본보기: `orchestration/nlp_check_20261011/automated.md`(자연어 2026-10-11, 결론 · 권별 표 · 모듈 단위 점검 · 외부 자원 · 높음/중간/낮음).

## 차례

| # | 단계 | 누가 | 결과 |
|---|---|---|---|
| C0 | 대상 sha 정하기: 저장소 origin/main 의 커밋(작업 트리가 아님) | 메인 | `args.sha` |
| C1 | main 판 사본: `git -C <콘텐츠 저장소> archive <sha>` 로 뽑아 `orchestration/lesson_build/runs/<모듈>_check/repo/` 에 풂(저장소 경로 꼴이 유지되어 모듈 게이트가 켜짐) | 메인(셸) | 사본 경로. validate 경고에 `MODULE_GATE_OFF` 0 |
| C2 | 권별 기계 점검 | check_wf.js | 권별 표 |
| C3 | 모듈 단위 점검 | check_wf.js | 모듈 표 |
| C4 | Colab 실행 | 메인(셸), colab.md | 결과 JSON |
| C5 | 학생 화면 캡처 | 메인(셸) | 화면 PNG, 렌더 결함 목록 |
| C6 | (선택) 대항전 블라인드 풀이 · 반박 · 문체 | check_wf.js 또는 final-day.md 「검토」 | 풀이 · 반박 결과 |
| C7 | 보고: 높음 · 중간 · 낮음, 고칠 곳 목록 | 메인 | `runs/<모듈>_check/report.md` |

워크플로 경로가 저장소 작업 트리로 고정된 옛 기록 도구는 경로만 사본으로 바꾼 사본을 돌립니다. 작업 트리 브랜치는 건드리지 않습니다(checkout · stash 를 하지 않음, `guides/process_pitfalls.md` §3-2 ⑤).

## C2 권별 점검 (권마다)

gates.md 의 게이트를 main 사본에서 돌립니다. 그 밖에:

- 실습: `helper_regress.py` 를 그냥 한 번, 한글 폰트 판으로 한 번(환경 변수 `HELPER_REGRESS_KO_TTF` 에 이 맥의 한글 ttf 경로, 폰트 파일을 읽기만). `apply_canon.py --check` 가 SAME.
- 대항전: `orchestration/lesson_build/tools/check_team.py <대항전> --answers <정답 사본>`(run_gates 의 battle_form — 정답 사본이 없는 옛 꼴은 SKIP), 수 확인 `battle_numbers.py` · 레퍼런스 `verify_l0_numbers*.py`(run_gates `--numbers`, final-day.md 「도구」). 이미 배포한 권의 수 확인 스크립트는 그 권을 만든 작업 폴더(모듈 설정 `old_workdir`)에 있습니다.
- 퀴즈 파서 함정 넷: 힌트 안 `- ` 줄, 두 줄 이하 힌트, `[x]` 개수, summary 의 「정답」, id 중복(`guides/quiz_format.md` §0-A · §0-B · §0-D).
- 권별 표 칸: validate(issues · 경고) · lint(FAIL · 경고) · 60자 초과(최대) · 모듈 낱말 · 그림 재굽기(확인 · 어긋남 · 오류) · 채점 정본 · helper_regress(그냥 · 한글 폰트) · 위젯.

## C3 모듈 단위 점검

- 제목 · 인용: `check_title_cites.py <모듈 폴더>`, `dup_section_heading.py`, `check_lesson_titles.py <yml> --min-module <NN>`.
- 날 사이: 같은 값의 이름이 날마다 같은가(모듈 설정의 날 사이 이름), 「어제」 회수 문장이 앞 날 실물과 맞는가(`guides/process_pitfalls.md` §9 ③).
- 실습이 이론보다 앞서는지: 실습 미션마다 쓰는 개념 → 정의된 날 · 구획(§9 ④). 기계 게이트가 잡지 못하므로 fact-reader 한 번.
- 원자료: 원 출처 파일의 SHA-256 · 행 수 · 월별 건수가 본문 수와 같은가.
- 위젯: 펜스가 부르는 파일이 모두 main 에 있는가, 원본으로 다시 지은 결과가 main 산출물과 같은가, `check_widget.py` 정적 · 런타임, 화면 상태 순회(widgets.md).
- 외부 자원: 이미지 · 링크 주소 응답. 위키미디어는 429 가 나므로 간격을 두고, 404 만 실제 깨짐으로 봅니다. 요청 User-Agent 에는 도구 이름만 넣습니다(사용자 이메일 · 이름을 넣지 않음, `guides/process_pitfalls.md` §1-1 ②).

## C5 학생 화면

`node orchestration/lms_walkthrough/shoot_lesson.mjs --lesson <레슨 slug> --out <폴더> --view student` 로 스테이징 화면을 찍습니다. 스테이징은 머지된 main 내용만 보여 줍니다(§8 ② 5). 로그인 정보는 값을 출력 · 보고에 옮기지 않습니다. 렌더 결함(별표 노출 · 수식 붉은 원문 · 표 폭 · 위젯 높이)이 보이면 파일 검사로 잡을 수 있는지 먼저 보고, 잡을 수 있으면 검사 후보로 보고합니다(§5 끝, §8 ⑤).

## 판정 기준

| 등급 | 뜻 | 예 |
|---|---|---|
| 높음 | 수업에서 학생이 막히거나 틀린 것을 배움, 채점이 틀림 | 실행 오류, 정답이 둘로 읽히는 대항전 문항, 본문 수와 원자료가 다름 |
| 중간 | 수업 전에 고치는 것이 맞지만 막히지는 않음 | 미검증 경로(GPU 분기 Colab 기록 없음), 날마다 다른 이름 |
| 낮음 | 다음 고침 때 함께 | 경고 · 오탐 확인 · 표기 |

보고는 결론(높음 · 중간 · 낮음 수) → 권별 표 → 모듈 단위 → 고칠 곳 목록 순입니다. 고칠 곳마다 권 · 셀 · 지금 글 · 고칠 방향을 적고, 높음 · 중간은 메인이 그 자리를 지금 파일과 대조해 확인한 뒤 올립니다(독자 결과는 양쪽으로 틀립니다, verify.md).

## 다음

- 높음 · 중간을 고치는 PR 은 날마다 하나씩, content-pr 로. 같은 권을 다른 작업이 고치고 있지 않은지 먼저 봅니다.
- 고친 뒤 C5 화면을 그 레슨만 다시 찍어 앞뒤를 보입니다.
