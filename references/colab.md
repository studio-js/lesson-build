# S11 Colab 실행

S10 에서 저장소 경로로 반영한 그 날의 이론 · 실습 권을 Colab VM 에서 처음부터 끝까지 실행해, 학생 환경(Colab, GPU 모듈은 T4)에서 오류가 없는지 확인하는 단계입니다. 이 맥(Apple 실리콘)과 Colab(x86 · CUDA)은 결과가 다를 수 있어 로컬 `--exec` 통과만으로는 끝나지 않습니다.

## 명령

공용 도구(인자 꼴과 결과 파일 이름은 그 스크립트 머리 주석이 정본):

```
zsh "orchestration/lesson_build/tools/colab_run.sh" <모듈 설정.json> <날> [이론|실습|둘다] [작업 폴더] [--dry-run] [--cpu]
# 예: zsh "…/colab_run.sh" "…/orchestration/lesson_build/modules/<모듈>.json" 4 둘다
```

- 첫 인자는 모듈 설정 파일 경로입니다(모듈 이름이 아님). 세션 이름 `colab.session` · 장치 `colab.gpu`(T4 · null = CPU) · 그 날 레슨 표를 설정에서 읽습니다. `colab.session` 이 null 인 모듈은 `COLAB_SESSION=<이름>` 환경 변수로 줍니다.
- 범위 기본값은 둘다. 이론 = 이론 · 레퍼런스 권, 실습 = 실습 · 프로젝트 · 대항전 권.
- 작업 폴더를 빼면 `orchestration/lesson_build/runs/<모듈>_dayNN/colab` 을 씁니다(스크래치는 재시작 때 지워지므로 이 자리). 먼저 `--dry-run` 으로 파일 목록 · 세션 · 꾸러미만 확인합니다.
- 종료 코드: 0 = 끝까지 돌고 결과를 받음(오류 수는 `results.json` 을 읽어 판단), 1 = 세션 문제, 2 = 인자 · 설정 문제, 3 = 시간 초과. 끝나면 권마다 OK · 실행 초(`results.json` 의 `sec`)를 한 줄씩 찍습니다.
- `--cpu`: GPU 모듈(설정 `colab.gpu` T4)이어도 CPU 세션(`<세션>cpu`, 작업 폴더 기본 `…/colab_cpu`)으로 돌립니다. **마지막 날 레퍼런스의 「Colab CPU 에서 3분 이하」**(final-day.md 「레퍼런스」)는 GPU 모듈에서도 `colab_run.sh <설정> <마지막 날> 이론 --cpu` 로 그 권만 한 번 돌려, 찍힌 실행 초가 180 이하인지 봅니다. 학생 환경 확인(T4)은 따로 기본 명령으로 합니다.
- 실행할 권은 **저장소 작업 트리의 파일**(S10 반영본)입니다. 날 폴더 사본이 아닙니다.
- 실행기(`start.py` · `peek.py` · `runner.py`)는 `orchestration/theory_intuition/tools/colab/` 에서 실행마다 복사하고, 채점 회귀 하네스(`orchestration/timeseries_v6/helper_regress.py` 와 `wrong/`)도 실행마다 현재 판을 복사합니다(옛 판이 지운 함수를 시험해 FAIL 한 일).
- 옛 도구 `orchestration/theory_intuition/tools/colab_theory9.sh <폴더> <ts|dl|nlp> <레벨>` 은 파일 목록이 레벨마다 박혀 있는 기록 판입니다. colab_run.sh 가 없을 때만 본으로 읽고, 새 레벨을 그 파일에 더하지 않습니다.

## 하는 일

1. 세션 만들기: GPU 모듈은 `--gpu T4`. Colab CLI 는 `~/.lms-colab/venv/bin/colab`.
2. 묶음 올리기 → 시작(시간 제한을 둠, 시작 명령이 오래 멈춘 일이 있음).
3. 90초 간격으로 진행을 보고(명령마다 시간 제한), 끝나면 `results.json` 을 받고 세션을 멈춥니다.
4. 이론은 nbconvert 로 끝까지 실행, 실습은 helper_regress(정답판 · 오답판)까지.

## 통과

- 이론 · 레퍼런스 · 대항전: 실행 오류 0. 대항전 l1 은 `metadata.lms.readingModel: reference` 라서 runner 가 실습이 아니라 이론처럼 nbconvert 로 끝까지 실행합니다(`theory_intuition/tools/colab/runner.py` 49행: `-l0` 이거나 readingModel 이 reference 인 권). 대항전에는 helper_regress 를 걸지 않습니다.
- 실습: helper_regress PASS(빈 PROMPT · 함정 · 완성본 · 오답 사례).
- **로컬 validate 통과 ≠ Colab 통과.** 정렬 차례(같은 값의 순서)나 라이브러리 판에 기대는 assert 는 Colab 에서 깨집니다. 같은 크기의 차례에 기대지 말고 번호로 고정한 뒤 크기 조건과 합으로 확인합니다.
- 결과 JSON 경로와 요약 한 줄을 PR 본문에 넣습니다(content-pr 에 넘김).

## 멈추는 자리 · 함정

- **인증**: Colab 로그인이 끊겨 세션을 만들지 못하면 멈추고 사용자에게 알립니다. 사용자가 터미널에서 직접 로그인하고, 계정 정보는 대화 · 도구 인자에 옮기지 않습니다.
- `SESSION_PROBLEM`(세션을 잃음)이면 세션을 새로 만들어 한 번 다시 돌리고, 또 나면 보고합니다.
- 결과가 플랫폼에 따라 달라지는 계산(형태소 분석기의 결과 수, 시계열 라이브러리의 소수 자리)은 채점 범위에 Colab 실측을 넣고 `==` 비교로 고정하지 않습니다. 모듈별 사례는 `guides/pitfalls_nlp.md` · `guides/pitfalls_time_series.md` · `guides/pitfalls_deep_time_series.md`.
- 셀 시간 초과가 나면 Colab 쪽 부하나 첫 다운로드를 먼저 의심하고 그 권만 다시 실행합니다.
- GPU 세션은 쓰고 나면 멈춥니다(남겨 두면 할당량이 줄어듭니다).
- 학생용 GPU 안내(런타임 바꾸기 등)는 교안 준비 셀의 일이고 이 단계에서 고치지 않습니다. 실패가 안내 문제면 S10 으로 돌아갑니다.

## check 모드에서

모듈 전체를 한 번에 돌립니다(레벨 = 모듈 전 권). 실행 대상은 origin/main 판이어야 하므로 작업 트리가 main 과 다르면 main 사본(check.md C1)의 파일을 올립니다.
