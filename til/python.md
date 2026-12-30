# 파이썬 실행 환경

같은 코드가 다른 컴퓨터에서도 똑같이 돌아가게 하는 방법이다. 명령은 맥 기준이다.

## 무엇이 무엇을 맡나

| 도구 | 맡는 것 | 필요한 때 |
|---|---|---|
| pyenv | 파이썬 버전 | 폴더마다 다른 버전을 써야 할 때 |
| venv | 패키지를 설치하는 공간 | 파이썬 프로젝트마다 |
| `requirements.txt` | 설치한 패키지 목록 | 다른 컴퓨터에서 같은 패키지를 설치할 때 |
| Docker | 리눅스 환경, 파이썬, MySQL 같은 프로그램까지 통째로 | 여러 프로그램을 묶거나 서버에 올릴 때 |

venv는 파이썬을 새로 설치하지 않는다. 가상환경을 만들 때 쓴 파이썬을 그대로 쓴다. 3.9로 만들면 3.9다.
버전을 바꾸려면 다른 버전의 파이썬을 먼저 설치하고, 그것으로 venv를 다시 만든다.

## venv 쓰는 순서

```bash
python3 -m venv .venv              # 만들기
source .venv/bin/activate          # 켜기 (윈도우 PowerShell: .venv\Scripts\Activate.ps1)
pip install -r requirements.txt    # 목록대로 설치
pip freeze > requirements.txt      # 새로 설치한 뒤 목록 갱신
deactivate                         # 끄기
```

- 켠 상태는 그 터미널에서만 유지된다. 새 터미널을 열면 다시 켠다.
- `.venv`는 Git에 올리지 않는다. 필요하면 `requirements.txt`로 다시 만든다.
- 폴더 이름이나 위치를 바꾸면 `pip` 같은 명령이 깨질 수 있다. 안에 원래 경로가 적혀 있어서다. 지우고 다시 만든다.

## 설치했는데 ModuleNotFoundError가 날 때
패키지를 설치한 파이썬과 코드를 실행한 파이썬이 다른 경우가 많다. 어느 파이썬인지부터 본다.

| 상태 | 명령 | 결과 |
|---|---|---|
| 켜기 전 | `which python3` | `/usr/bin/python3` |
| 켠 뒤 | `which python` | `~/venv-practice/.venv/bin/python` |

터미널은 `PATH`에 적힌 폴더를 앞에서부터 찾는다. 가상환경을 켜면 `.venv/bin`이 `PATH` 맨 앞에 들어가서 결과가 바뀐다.
Jupyter에서는 `import sys; print(sys.executable)`로 확인한다. 경로가 다르면 커널을 바꾼다.

## `-m`, `-r` 같은 옵션
같은 글자라도 프로그램마다 뜻이 다르다. 모르면 `pip install --help`처럼 `--help`를 붙인다.

| 명령 | 뜻 |
|---|---|
| `python3 -m venv .venv` | module: `venv` 모듈을 실행한다 |
| `git commit -m "메시지"` | message: 커밋 메시지 |
| `pip install -r requirements.txt` | requirement: 파일에 적힌 패키지를 설치한다 |
| `rm -r 폴더` | recursive: 폴더 안까지 지운다. 휴지통에 남지 않는다 |

## Jupyter와 서버
서버는 요청을 기다리다가 응답하는 프로그램이다. 요청하는 쪽은 클라이언트라고 한다. 서버를 돌리는 컴퓨터도 서버라고 부른다.

`jupyter notebook`을 실행하면 내 컴퓨터에서 서버가 켜진다.

```text
브라우저 (클라이언트) → Jupyter 서버 → 커널 (셀을 실행하는 파이썬)
```

- 터미널을 닫으면 서버도 꺼진다. 저장한 파일은 남지만 변수는 사라져서 첫 셀부터 다시 실행한다.
- 글은 Markdown 셀에 쓴다. 코드 셀에 글을 쓰면 전체 실행을 할 때 오류가 난다.

## 코드 스타일

| 대상 | 규칙 | 예 |
|---|---|---|
| 변수, 함수, 파일 | `snake_case` | `trip_count`, `load_trips()` |
| 클래스 | `PascalCase` | `TripLoader` |
| 상수 | `UPPER_SNAKE_CASE` | `MAX_RETRY` |

- `ruff format .`은 모양을 고치고, `ruff check .`는 안 쓰는 import 같은 문제를 알려 준다.
- 타입 힌트는 안내용이라 실행할 때 막아 주지 않는다. `def double(n: int) -> int: return n * 2`에 `"3"`을 넣으면 오류 없이 `"33"`이 나온다.

## 참고
[venv 공식 문서](https://docs.python.org/ko/3/library/venv.html), [pyenv](https://github.com/pyenv/pyenv)

---
[목차로](../README.md)
