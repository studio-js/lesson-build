# 모듈 설정 파일

모듈마다 다른 값은 `orchestration/lesson_build/modules/<모듈>.json` 하나에 둡니다. 워크플로 · 도구 코드는 한 벌이고, 이 파일만 모듈마다 다릅니다. **칸 이름 · 형식 · 필수 여부의 정본은 `orchestration/lesson_build/modules/schema.md`** 입니다. 아래 표는 각 칸이 무엇에 쓰이는지 요약한 것이라, 키 이름이 schema.md 와 다르면 schema.md 를 따릅니다.

## 왜 있나

예전 날 단위 스크립트에는 모듈 폴더 · 파일 꼴 · 수업일 · 작업 폴더 · 사용자 원문 · 낱말 바꿈표 · 자료 환경 변수 · 위젯 과목 · Colab 세션 같은 값 20여 가지가 코드에 박혀 있었고, 날짜 폴더마다 도구 사본이 생겼습니다(조사 `orchestration/authoring_skill_20261014/inventory.md` 2절). 설정 파일 하나로 모으면 새 모듈에서는 이 파일만 만들면 됩니다.

## 칸 요약

| 칸(뜻) | 무엇에 쓰나 | 어디서 값을 찾나 |
|---|---|---|
| 모듈 번호 · 폴더 | 저장소 경로 `<콘텐츠 저장소>/notebooks/<과정>/NN-<폴더>/`, 저장소 꼴 사본 경로 | `ls <콘텐츠 저장소>/notebooks/<과정>/` |
| 파일 이름 꼴 | 날 N 의 이론 · 실습 파일(`<슬러그>-N-l0.ipynb` · `-l1`) | 같은 폴더 |
| 레슨 표(lessons) | 날마다 레슨 슬러그 · 종류(이론 · 실습 · 레퍼런스 · 대항전) · yml 노드 | `<콘텐츠 저장소>/courses/<과정>.yml` |
| 노드 제목(`days.N.node_title`) | yml 노드 `title:` 과 같은 글. 새로 정할 때는 `guides/lms_lesson_title_rule.md` 「노드 제목」 절(짧은 주제 이름 하나, 대시 · 「·」 나열 · 물음 꼴 없음, 공백 뺀 16자 안팎, 2026-10-16) | yml · 같은 규칙 문서 |
| 수업일 | validate `--lesson-date`, 날 사이 「어제」 대조 | `guides/lesson_calendar_20260912.md`, `orchestration/schedule.json` |
| 마지막 날 | final 모드로 갈 날 번호 | 모듈 계획 · `SPEC.md` §2-P |
| 자료 환경 변수 | `--exec` · rebake · helper_regress 가 원자료를 찾는 변수(예: 자연어 `NLP_DATA_DIR`) | 모듈의 자료 준비 셀 |
| 위젯 과목 폴더 | `scripts/widget_src/build.py` 의 SUBJECT, 산출 `<콘텐츠 저장소>/widgets/<과목>/` | build.py SUBJECT 사전 |
| 용어집 모듈 절 | 낱말 바꿈표의 정본 자리(절 이름) | `guides/glossary_terms.md` 끝 모듈 절 |
| 모듈 낱말 | check_module_terms.py 가 적발할 옛 이름 · 바꿀 이름 | 모듈 계획의 낱말 표 → 용어집 절 |
| 날 사이 이름 | 다른 날이 이 날 구획 제목을 인용할 때의 이름 | 모듈 계획 |
| 함정 문서 | 역할 지시서에 붙일 모듈 함정 | `guides/pitfalls_<모듈>.md` |
| 실습 판 | 「보이는 글만 고침(v6 그대로)」 또는 「v7 새로」 | `guides/practice_v7_quiz_first.md` |
| Colab 레벨 · 장치 | CPU · T4, 실행할 권 목록 | colab.md |
| 본보기 권 | 「고친 뒤 모습」으로 먼저 읽게 할 권(기본: 가장 최근에 사용자 확인을 받은 권). 이론 본보기가 비면 redo 는 S3 에서 메인이 고르고, book 은 본보기 없이 띄움(근거 원문이 있는 권만 넣음 — stages.md 「book」 1). 마지막 날 본보기는 `{reference, battle}` 둘로 나누고(battle 에는 quiz_format §6-2 꼴 대항전만), 다른 모듈 것도 넣어 둠(다시 만드는 날 자기 자신만 남지 않게 — 비면 final_wf 가 §6-2 + before_l1 꼴 기준을 넣음) | 메인 판단 · final-day.md 「본보기」 |
| 모듈 계획(`module_plan`) | S2 진단 · 지시서 머리가 읽는 모듈 계획, 같은 폴더의 `decisions_user.md` | `orchestration/lesson_build/runs/<모듈>/` |
| 옛 작업 폴더(`old_workdir`) | 옛 결정 문서 · 날 폴더를 찾는 곳(SKILL 시작 차례 4), 점검 모드의 수 확인 스크립트 | `ls orchestration` |
| 옛 정답 · 해설판(`old_answers`) | 마지막 날을 다시 만들 때 보관할 것, 점검 모드의 대항전 꼴 검사 `--answers` | 작업 폴더의 `haeseol/` |

## 새 모듈 설정을 만들 때

1. 이미 있는 설정 하나를 복사해 시작하고, 칸마다 위 「어디서」 열로 값을 다시 확인합니다. 복사한 값이 남지 않게 모듈 이름 · 폴더 · 자료 변수 · 위젯 과목은 반드시 바꿉니다.
2. build 모드면 lesson-design 스킬의 마지막 산출물이 이 파일입니다(lesson-design 「산출물」 절).
3. 모듈 낱말 칸은 공용 lint 를 고치지 않고 이 칸 + `orchestration/lesson_build/tools/check_module_terms.py` 로 돌립니다. 공용 lint 로 올리는 일은 모듈 마무리 때 따로 합니다(`guides/glossary_terms.md` 모듈 절 끝의 메모).
4. 새 위젯이 생기는 모듈이면 build.py SUBJECT 등록이 필요합니다(widgets.md). build.py 는 공용 파일이라 고칠 때 한 사람만 맡습니다.
5. 다 쓰면 설정 검사로 확인합니다(필수 키 · 경로 존재). 명령은 schema.md 「검사」.

## 워크플로에 넘기는 법

워크플로는 파일을 읽지 못합니다. 메인이 이 JSON 을 읽어 `args.config` 로 통째로 넘기고, day_wf 머리의 assert 가 필수 키를 확인합니다(S1 통과 조건). 설정을 고쳤으면 다음 날 워크플로부터 새 값이 들어갑니다. 도는 중인 워크플로의 설정은 바뀌지 않습니다(`guides/process_pitfalls.md` §3-1 ④).

## 설정에 넣지 않는 것

- 규칙 문장(지양어 · 문체 · 그림 규격). 정본 문서를 가리킵니다.
- 사용자 원문. 요청마다 다르므로 `runs/<모듈>_dayNN/anchor.md` 와 `args.anchor` 로 넘깁니다.
- 개인 정보 · 비밀 값 · 로그인 정보.
