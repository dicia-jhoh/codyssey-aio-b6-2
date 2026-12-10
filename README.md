<div align="center">

# 📋 동네 게시판

### 글을 쓰고 · 보고 · 고치고 · 지우는 웹 게시판 — FastAPI + SQLAlchemy + Jinja2

![Mission](https://img.shields.io/badge/Mission-B6--2%20%C2%B7%20185013-222222)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.156-009688?logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.1%20%C2%B7%20SQLite-D71F00)
![Dependencies](https://img.shields.io/badge/Dependencies-5%20packages%20only-6A6A6A)
![Tests](https://img.shields.io/badge/Tests-28%20passed-2E7D32)
![Bonus](https://img.shields.io/badge/Bonus-3%2F3-FF385C)

경남 AI/SW 기초 · 데이터베이스와 백엔드

| 홈 | 글 상세 |
|:---:|:---:|
| <img src="docs/screenshots/home.png" alt="홈 화면 — 앱 소개와 목록·새 글 링크" width="400"> | <img src="docs/screenshots/detail.png" alt="상세 화면 — 전체 필드와 수정·삭제·목록 버튼" width="400"> |

</div>

---

## 🧒 쉽게 말하면

> 식당을 떠올리면 된다. 손님(브라우저)이 주문하면 **홀 직원**이 주문서를 받고, **주방장**이 「이 주문 받아도 되나」 판단하고,
> **창고 담당**이 냉장고(DB)에서 재료를 꺼내거나 넣는다. 완성된 음식은 **접시**에 담겨 손님에게 나간다.
> 이 게시판도 똑같이 일을 넷으로 나눴다. 한 사람이 다 하면 누가 뭘 틀렸는지 찾기 어렵기 때문이다.

| 식당 | 이 프로젝트 | 하는 일 |
|---|---|---|
| 🧑‍🍳 홀 직원 | `routers/` (라우터) | 주소(URL)를 보고 요청을 받아, 화면을 돌려주거나 다른 화면으로 보낸다 |
| 👩‍🍳 주방장 | `services/` (서비스) | 「제목이 비었네? 저장 안 함」 같은 규칙을 판단한다 |
| 📦 창고 담당 | `repositories/` (저장소) | DB 에 넣고, 꺼내고, 고치고, 지운다 |
| 🧊 냉장고 | `database.db` (SQLite) | 서버를 꺼도 글이 남아 있는 파일 |
| 🍽️ 접시 | `templates/` (Jinja2) | 데이터를 HTML 화면에 담아 낸다 |

> [!TIP]
> **처음이면 [준비물](#-준비물) → [따라 하기](#-따라-하기) 두 절만 보면 된다.** 그 아래 1~10절은 과제 채점용 기록(요구사항별 구현 위치와 실행 증거)이다.

## 📚 목차
- 처음 하는 사람: [쉽게 말하면](#-쉽게-말하면) · [준비물](#-준비물) · [따라 하기](#-따라-하기) · [용어 사전](#-용어-사전)
- 과제 기록: [1. 서버 실행](#1-서버-실행) · [2. 프로젝트 구조](#2-프로젝트-구조) · [3. SSR](#3-화면-렌더링ssr) · [4. 홈](#4-홈-화면) · [5. CRUD](#5-도메인-crud-기능단일-모델-1개) · [6. 폼](#6-폼-기반-입력수정-처리) · [7. Redirect](#7-redirect-적용--prg) · [8. 레이어](#8-레이어-분리) · [9. SQLite](#9-sqlite--sqlalchemy-기반-저장) · [10. 제출물](#10-제출물-구성)
- 더 보기: [보너스](#-보너스) · [설명](#-설명) · [테스트](#-테스트) · [이렇게 해석했다](#-이렇게-해석했다) · [코드 리뷰 기록](#-코드-리뷰ocr-기록)

## 🧰 준비물
아무것도 몰라도 된다. 아래만 있으면 된다.

| 필요한 것 | 어떻게 확인하나 | 없으면 |
|---|---|---|
| 💻 컴퓨터 1대 | Windows · macOS · Linux 아무거나 | — |
| ⌨️ 터미널(글자로 명령을 치는 창) | Windows: 시작 메뉴에서 `PowerShell` 검색 · macOS: `⌘ + Space` → `터미널` · Linux: `Ctrl + Alt + T` | 모든 컴퓨터에 이미 들어 있다 |
| 🐍 Python 3.10 이상 | 터미널에 `python3 --version`(Windows 는 `python --version`) → `Python 3.12.4` 처럼 3.10 이상이면 OK | [python.org](https://www.python.org/downloads/) 에서 받아 설치. Windows 는 설치 첫 화면의 **「Add python.exe to PATH」를 꼭 체크** |
| 🌐 웹 브라우저 | 크롬·엣지·사파리·파이어폭스 아무거나 | — |
| 📶 인터넷(설치할 때 한 번) | 4단계에서 패키지 5개를 내려받는다 | 설치가 끝나면 인터넷 없이도 돈다 |

- 설치할 라이브러리는 **딱 5개**다: `fastapi` · `uvicorn` · `sqlalchemy` · `jinja2` · `python-multipart` (`requirements.txt` 에 적혀 있다).
- 이 문서의 명령은 macOS·Linux 기준으로 `python3` 라고 썼다. **Windows 에서는 `python3` 대신 `python` 이라고 친다.**
- 이 저장소는 Python 3.14.8 · fastapi 0.156.8 · uvicorn 0.54.0 · sqlalchemy 2.1.5 · jinja2 3.1.6 · python-multipart 0.0.32 에서 만들고 확인했다.

## 🚶 따라 하기
천천히 해도 15분이면 끝난다. 각 단계마다 **칠 것 → 👀 나와야 하는 화면 → 💬 무슨 뜻 → 🆘 안 되면** 순서로 적었다.

1. **파일을 받는다.**
   GitHub 저장소 페이지에서 초록색 **[Code]** 버튼 → **[Download ZIP]** 을 누르고, 받은 ZIP 파일의 압축을 푼다.
   Git 을 쓸 줄 알면 `git clone <저장소 주소>` 도 된다. (지금은 GitHub 에 올리기 전 초안이라, 올린 뒤 이 자리에 주소가 들어간다.)

2. **터미널에서 그 폴더로 들어간다.** `cd ` 까지 치고(뒤에 빈칸 하나), 압축을 푼 폴더를 터미널 창으로 **끌어다 놓으면** 경로가 자동으로 써진다. 그다음 Enter.
   들어왔는지 확인하려고 파일 목록을 본다.
   ```bash
   # 파일 목록 보기 (Windows PowerShell 에서도 ls 가 된다)
   ls
   ```
   👀 아래 이름들이 보이면 성공이다(순서·모양은 운영체제마다 조금 다르다).
   ```text
   database.py  docs  main.py  models  README.md  repositories  requirements.txt
   routers  schemas  services  show_db.py  templates  templating.py  tests
   ```
   🆘 `main.py` 가 안 보이면 다른 폴더에 있는 것이다. 1단계에서 압축 푼 폴더를 다시 끌어다 놓는다.

3. **가상환경(이 프로젝트 전용 파이썬 방)을 만들고 켠다.** 두 줄을 차례로 친다.
   ```bash
   # 1) .venv 라는 폴더에 전용 방을 만든다 (Windows 는 python -m venv .venv)
   python3 -m venv .venv
   # 2) 그 방에 들어간다 — macOS·Linux
   source .venv/bin/activate
   ```
   Windows PowerShell 은 2번 줄 대신 아래를 친다.
   ```powershell
   # Windows PowerShell 에서 가상환경 켜기
   .venv\Scripts\Activate.ps1
   ```
   👀 줄 맨 앞에 `(.venv)` 가 붙으면 성공이다.
   ```text
   (.venv) $
   ```
   💬 무슨 뜻? 이 프로젝트에 필요한 라이브러리를 컴퓨터 전체가 아니라 **이 폴더 안에만** 설치하려는 것이다. 다른 프로젝트와 버전이 섞이지 않는다.
   🆘 Windows 에서 `스크립트를 실행할 수 없으므로` 오류가 나면 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` 를 한 번 치고 `Y` 를 누른 뒤 다시 켠다.

4. **필요한 패키지 5개를 설치한다.**
   ```bash
   # requirements.txt 에 적힌 패키지를 한 번에 설치
   pip install -r requirements.txt
   ```
   👀 마지막 줄에 `Successfully installed` 가 나오면 성공이다(5개가 스스로 필요로 하는 작은 패키지들도 같이 깔린다).
   ```text
   Successfully installed MarkupSafe-3.0.4 annotated-doc-0.0.5 annotated-types-0.8.0 anyio-4.15.1 click-8.5.0 fastapi-0.156.8 h11-0.16.0 idna-3.20 jinja2-3.1.6 opentelemetry-api-1.45.1 pydantic-2.14.1 pydantic-core-2.50.1 python-multipart-0.0.32 sqlalchemy-2.1.5 starlette-1.9.0 typing-extensions-4.16.0 typing-inspection-0.4.4 uvicorn-0.54.0
   ```
   🆘 `pip: command not found` 이면 3단계의 `(.venv)` 가 안 붙은 것이다. 가상환경을 다시 켠다.

5. **서버를 켠다.**
   ```bash
   # main.py 안의 app 을 8000 번 포트로 띄운다
   uvicorn main:app
   ```
   👀 아래처럼 `Application startup complete.` 와 `Uvicorn running on http://127.0.0.1:8000` 이 보이면 서버가 정상으로 켜진 것이다.
   ```text
   INFO:     Started server process [966487]
   INFO:     Waiting for application startup.
   INFO:     Application startup complete.
   INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
   ```
   💬 무슨 뜻? 이 터미널은 이제 「주문을 기다리는 식당」이다. 켜 둔 채로 다음 단계로 간다. 이때 폴더에 `database.db` 파일이 새로 생긴다(글이 저장될 냉장고).
   🆘 `address already in use` 가 나오면 8000 번을 다른 프로그램이 쓰고 있다. `uvicorn main:app --port 8001` 로 켜고 아래 주소의 8000 을 8001 로 바꿔 읽는다.

6. **브라우저로 홈에 들어간다.** 주소창에 `http://localhost:8000` 을 친다.
   👀 「📋 동네 게시판」 제목, 소개 문장, **[글 목록 보기] [새 글 쓰기]** 버튼이 보이면 성공이다(맨 위 첫 번째 그림).

7. **글을 하나 쓴다.** **[새 글 쓰기]** → 제목 `오늘 배운 것 정리`, 작성자 `지영`, 내용 아무거나 → **[저장]**.
   👀 주소가 `http://localhost:8000/posts/1?done=created` 로 바뀌고, 초록 상자 「✅ 새 글을 저장했습니다.」와 글의 모든 칸(번호·작성자·작성일시·수정일시·내용)이 보인다(맨 위 두 번째 그림).
   이제 **F5(새로고침)** 를 눌러 본다. 「양식 다시 제출」 경고 없이 같은 화면이 다시 나오고, 목록에 글이 **1개뿐**이면 성공이다.
   💬 무슨 뜻? 저장(POST)이 끝나자 서버가 「이 주소로 다시 가라」(303)고 보냈다. 그래서 F5 는 저장이 아니라 **보기(GET)** 를 다시 한다. 이게 [7절](#7-redirect-적용--prg)의 PRG 다.

8. **일부러 빈칸으로 저장해 본다.** **[새 글 쓰기]** → 내용만 쓰고 제목·작성자는 비운 채 **[저장]**.
   👀 빨간 상자 「⚠️ 저장하지 않았습니다」와 칸마다 「제목을 입력하세요.」「작성자를 입력하세요.」가 보이고, 쓴 내용은 그대로 남아 있다.

   <img src="docs/screenshots/validation.png" alt="빈칸으로 저장했을 때의 안내 문구" width="520">

9. **고치고, 지운다.** 7단계 글의 상세 화면에서 **[✏️ 수정]** → 제목 끝에 ` (수정)` 을 붙이고 **[저장]** → 「✅ 글을 수정했습니다.」가 보인다.
   새 글을 하나 더 쓰고 그 상세에서 **[🗑️ 삭제]** → 「삭제할까요?」 창에서 **[확인]** → 목록으로 돌아가 「✅ 글을 삭제했습니다.」가 보이고 그 글이 사라진다.

10. **없는 글을 열어 본다.** 주소창에 `http://localhost:8000/posts/999` 를 친다.
    👀 「🔍 해당 데이터를 찾을 수 없습니다 — 999번 글을 찾을 수 없습니다.」 화면과 [목록으로] 버튼이 보이면 성공이다.

11. **검색해 본다.** **[글 목록 보기]** 위쪽 칸에 `배운` 을 치고 **[검색]** → 제목이나 내용에 「배운」이 들어간 글만 남는다.

12. **DB 파일 안을 직접 본다.** 서버 터미널은 그대로 두고 **터미널을 하나 더** 열어, 같은 폴더로 들어가 3단계 2번 줄(가상환경 켜기)을 한 번 더 친 뒤 아래를 친다.
    ```bash
    # database.db 의 posts 테이블을 서버 없이 바로 읽는다 (Windows 는 python show_db.py)
    python3 show_db.py
    ```
    👀 브라우저에서 쓰고 남긴 글이 그대로 나오면 성공이다(아래는 7·9단계를 한 뒤의 실제 출력).
    ```text
    database.db · posts 테이블 1줄
      1 | 오늘 배운 것 정리 (수정) | 지영 | 2026-10-21 21:00:00
    ```
    💬 무슨 뜻? 글이 서버 메모리가 아니라 **파일(SQLite DB)** 에 저장됐다는 증거다. 서버를 껐다 켜도 남아 있다.

13. **자동 테스트를 돌린다.** 같은 두 번째 터미널에서 친다.
    ```bash
    # tests 폴더의 테스트 28개 실행 (Windows 는 python -m unittest discover -s tests)
    python3 -m unittest discover -s tests
    ```
    👀 마지막에 `OK` 가 나오면 전부 통과다(걸린 시간 숫자는 컴퓨터마다 다르다).
    ```text
    ............................
    ----------------------------------------------------------------------
    Ran 28 tests in 0.740s

    OK
    ```
    💬 테스트는 내 `database.db` 를 건드리지 않는다. 임시 DB 로 **8013 번 포트에 서버를 따로 하나 더** 켰다가 끝나면 끈다. 그래서 5단계 서버(8000)를 켜 둔 채로 돌려도 된다.

14. **끝낸다.** 서버 터미널에서 `Ctrl + C` 를 누르면 `Application shutdown complete.` 가 나오고 꺼진다. 가상환경에서 나오려면 `deactivate` 를 친다.

## 1. 서버 실행
> 🧒 가상환경 만들기 → 패키지 5개 설치 → `uvicorn main:app` 한 줄이면 `http://localhost:8000` 에서 게시판이 열린다.

- 가상환경·설치·실행 순서는 [따라 하기](#-따라-하기) 3~5단계 그대로다.
- `requirements.txt` 는 필수 패키지 5개만 하한 버전으로 적었다(`fastapi>=0.115` 등).
- `uvicorn main:app` 은 기본 주소 `127.0.0.1:8000` 을 쓴다. `python3 main.py` 로 켜도 같은 주소로 뜬다(`main.py` 맨 아래 `uvicorn.run`).
- **정상 기동 로그** — 실제로 켜고 7·9단계(쓰기 → F5 → 수정 → 삭제)를 브라우저로 한 동안 터미널에 찍힌 그대로다.

<details>
<summary><b>서버 터미널 로그 펼치기</b> — 기동 · 요청 한 줄씩 · 종료</summary>

로그 한 줄이 브라우저 요청 하나다. `POST` 다음에는 꼭 `303 See Other` 와 `GET` 이 짝으로 붙는다(7절).
```text
INFO:     Started server process [966487]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     127.0.0.1:50960 - "GET / HTTP/1.1" 200 OK
INFO:     127.0.0.1:50972 - "GET /favicon.ico HTTP/1.1" 404 Not Found
INFO:     127.0.0.1:50972 - "GET /posts/new HTTP/1.1" 200 OK
INFO:     127.0.0.1:50972 - "POST /posts HTTP/1.1" 303 See Other
INFO:     127.0.0.1:50972 - "GET /posts/1?done=created HTTP/1.1" 200 OK
INFO:     127.0.0.1:50972 - "GET /posts/1?done=created HTTP/1.1" 200 OK
INFO:     127.0.0.1:50972 - "GET /posts/1/edit HTTP/1.1" 200 OK
INFO:     127.0.0.1:50972 - "POST /posts/1/edit HTTP/1.1" 303 See Other
INFO:     127.0.0.1:50972 - "GET /posts/1?done=updated HTTP/1.1" 200 OK
INFO:     127.0.0.1:50972 - "GET /posts/new HTTP/1.1" 200 OK
INFO:     127.0.0.1:50972 - "POST /posts HTTP/1.1" 303 See Other
INFO:     127.0.0.1:50972 - "GET /posts/2?done=created HTTP/1.1" 200 OK
INFO:     127.0.0.1:50972 - "POST /posts/2/delete HTTP/1.1" 303 See Other
INFO:     127.0.0.1:50972 - "GET /posts?done=deleted HTTP/1.1" 200 OK
INFO:     Shutting down
INFO:     Waiting for application shutdown.
INFO:     Application shutdown complete.
INFO:     Finished server process [966487]
```
- `GET /posts/1?done=created` 가 **두 번** 연달아 찍힌 것은 F5 를 눌렀기 때문이다. `POST /posts` 는 한 번뿐이라 글도 하나다.
- `favicon.ico 404` 는 브라우저가 탭 아이콘을 찾는 자동 요청이다. 아이콘을 두지 않아서 404 이고, 동작과 무관하다.

</details>

## 2. 프로젝트 구조
> 🧒 폴더 이름만 봐도 「누가 무슨 일을 하는지」 알 수 있게 나눴다. 과제가 요구한 `routers/` `services/` `repositories/` `models/` `templates/` 가 전부 있다.

```text
.
├── main.py                  # 조립: 테이블 생성(lifespan) · 라우터 연결 · '찾을 수 없음' 처리기
├── database.py              # 엔진 · 세션 공장 · Base · get_db (Depends 로 세션 주입)
├── templating.py            # Jinja2Templates 한 곳
├── models/post.py           # ORM 모델 Post (posts 테이블)
├── schemas/post.py          # Pydantic: PostIn(입력 검증) · PostOut(화면용 DTO)
├── repositories/post_repository.py  # DB 접근만: list · get · add · update · delete
├── services/post_service.py # 규칙: 검증 · 없는 글 예외 · ORM → DTO 변환
├── routers/home.py          # GET /
├── routers/posts.py         # /posts 목록·상세·작성·수정·삭제 (PRG)
├── templates/               # base · home · not_found · posts/{list,detail,form}.html
├── show_db.py               # database.db 직접 들여다보기(sqlite3 표준 라이브러리)
├── tests/                   # 실서버 + urllib 테스트 28개
├── requirements.txt         # fastapi · uvicorn · sqlalchemy · jinja2 · python-multipart
└── docs/screenshots/        # README 그림
```

같은 구조를 「누가 누구를 부르나」로 그리면 이렇다. 화살표는 한 방향뿐이다 — 아래층은 위층을 모른다.
```mermaid
flowchart LR
    B["🌐 브라우저"] -->|"HTTP 요청"| R["routers/<br/>요청·응답·화면 전환"]
    R -->|"Depends(get_post_service)"| S["services/<br/>검증·규칙·DTO 변환"]
    S --> P["repositories/<br/>select · add · commit"]
    P --> M["models/Post"]
    M --> D[("database.db<br/>SQLite")]
    S -.->|"PostOut(DTO)"| R
    R -->|"TemplateResponse"| T["templates/*.html"]
    T -->|"HTML"| B
```

## 3. 화면 렌더링(SSR)
> 🧒 서버가 HTML 을 **완성해서** 보낸다. 브라우저는 받은 그대로 보여 주기만 한다.

- 화면 6개(홈·목록·상세·작성·수정·찾을 수 없음)가 전부 `templates.TemplateResponse(request, "<파일>.html", {...})` 로 나간다.
  위치: `routers/home.py` `home()`, `routers/posts.py` `list_posts()` · `post_detail()` · `_form_page()`(작성·수정 공용), `main.py` `_not_found_page()`.
- 공통 머리글·스타일은 `templates/base.html` 하나에 두고 나머지는 `{% extends "base.html" %}` 로 물려받는다.
- Jinja2 는 `{{ 값 }}` 을 자동으로 이스케이프한다. 제목에 `<script>` 를 넣어도 글자로만 보인다(테스트 `test_html_in_input_is_escaped`).

| 목록 | 수정 폼 |
|:---:|:---:|
| <img src="docs/screenshots/list.png" alt="글 목록 화면" width="400"> | <img src="docs/screenshots/edit.png" alt="수정 폼 화면" width="400"> |

## 4. 홈 화면
> 🧒 `http://localhost:8000` 첫 화면. 무슨 앱인지 한두 줄로 말하고, 목록·새 글로 가는 버튼을 준다.

- 경로 `GET /` → `routers/home.py` `home()` → `templates/home.html`.
- 소개 문장(2문장): 「동네 소식을 글로 남기는 게시판입니다. 글을 쓰고, 목록과 상세를 보고, 고치고, 지울 수 있습니다.」
- 링크: **[글 목록 보기]**(`/posts`) · **[새 글 쓰기]**(`/posts/new`) + 머리글 메뉴 2개 + 최근 글 3개의 [상세보기].
- 원문 결과 예시(「나의 메모 앱 / … / [메모 목록 보기] [새 메모 작성]」)와 같은 구성이다.

## 5. 도메인 CRUD 기능(단일 모델 1개)
> 🧒 관리 대상은 **게시글(Post) 하나**다. 칸은 6개 — 번호·제목·작성자·내용·작성일시·수정일시.

| 필드 | 타입 | 누가 채우나 |
|---|---|---|
| `id` | 정수, 기본키 | DB 가 1, 2, 3 … 자동 |
| `title` | 문자열(최대 100) | 사용자 |
| `author` | 문자열(최대 30) | 사용자 |
| `content` | 긴 글(Text) | 사용자 |
| `created_at` | 날짜시각 | 저장할 때 서버가 |
| `updated_at` | 날짜시각 | 저장·수정할 때 서버가 |

| 동작 | 메서드 · 경로 | 라우터 함수 | 결과 |
|---|---|---|---|
| 목록(+검색) | `GET /posts?q=` | `list_posts` | `posts/list.html` |
| 상세 | `GET /posts/{id}` | `post_detail` | `posts/detail.html` (전체 필드) |
| 작성 폼 | `GET /posts/new` | `new_post_form` | `posts/form.html` |
| 등록 | `POST /posts` | `create_post` | 303 → `/posts/{id}?done=created` |
| 수정 폼 | `GET /posts/{id}/edit` | `edit_post_form` | `posts/form.html`(값 채움) |
| 수정 | `POST /posts/{id}/edit` | `update_post` | 303 → `/posts/{id}?done=updated` |
| 삭제 | `POST /posts/{id}/delete` | `delete_post` | 303 → `/posts?done=deleted` |

- 상세 화면에는 [✏️ 수정] 링크, [🗑️ 삭제] 버튼(POST 폼), [← 목록으로] 링크가 있다(맨 위 두 번째 그림).
- **없는 번호**는 상세·수정 폼·수정 저장·삭제 네 경로 모두 404 「해당 데이터를 찾을 수 없습니다」 화면이다. 서비스가 `PostNotFoundError` 를 던지고
  `main.py` 의 `@app.exception_handler(PostNotFoundError)` 가 한 곳에서 화면으로 바꾼다. `/posts/abc` 처럼 주소 자체가 없을 때도 같은 화면이다.

<img src="docs/screenshots/not_found.png" alt="없는 글 번호로 들어갔을 때의 안내 화면" width="520">

## 6. 폼 기반 입력/수정 처리
> 🧒 글쓰기·고치기는 브라우저의 HTML 입력 칸(form)으로 하고, 보내기는 항상 POST 다. 서버는 `Form()` 으로 칸 값을 하나씩 받는다.

- 폼: `templates/posts/form.html` — `<form method="post">` 안에 `input`(제목·작성자) · `textarea`(내용) · **[저장]** 버튼 · **[취소]**(작성은 목록, 수정은 상세로) · **[목록으로]** 링크.
- 받는 쪽(`routers/posts.py`):
  ```python
  # 칸 이름(title·author·content)이 그대로 함수 인자가 된다. python-multipart 가 폼 본문을 풀어 준다.
  TitleForm = Annotated[str, Form()]

  @router.post("")
  def create_post(request: Request, service: Service,
                  title: TitleForm = "", author: AuthorForm = "", content: ContentForm = ""):
  ```
- 기본값을 `""` 로 둔 이유: 칸이 아예 빠진 요청도 FastAPI 의 422 JSON 대신 우리 안내 문구(「제목을 입력하세요.」)로 보여 주려고.
- 받은 값은 서비스가 Pydantic `PostIn` 으로 검증한다(앞뒤 공백 제거 → 필수값·길이 검사). 실패하면 폼을 **다시 그리고**(422) 친 값을 그대로 채워 둔다.

## 7. Redirect 적용 — PRG
> 🧒 「저장했어요」 화면을 바로 그려 주면, F5 를 누를 때 브라우저가 **저장을 한 번 더** 보낸다. 그래서 저장이 끝나면 「이 주소로 다시 와」(303)라고 돌려보낸다. F5 는 그 「보기」만 다시 한다.

```mermaid
sequenceDiagram
    participant B as 🌐 브라우저
    participant R as routers/posts.py
    participant S as services
    participant D as database.db
    B->>R: POST /posts (title, author, content)
    R->>S: create_post(...)
    S->>D: INSERT
    R-->>B: 303 See Other · Location: /posts/1?done=created
    B->>R: GET /posts/1?done=created
    R-->>B: 200 상세 화면(TemplateResponse)
    Note over B: F5 = 마지막 요청(GET)만 다시 → 중복 저장 없음
```

- 등록·수정·삭제 세 POST 가 전부 `_see_other(url)` = `RedirectResponse(url, status_code=303)` 로 끝난다(`routers/posts.py`).
- **삭제도 POST** 다. `GET /posts/{id}/delete` 는 405 로 거절한다 — 링크 미리보기·검색 로봇이 GET 을 눌러 글이 지워지는 일을 막는다(테스트 `test_delete_by_get_is_refused`).
- 303 을 고른 이유: 302 는 옛 브라우저가 POST 를 그대로 다시 보내기도 했다. 303 은 「다음 요청은 **GET** 으로」라고 못박는다.
- 리다이렉트 뒤 한 번 보여 줄 안내(「✅ 새 글을 저장했습니다.」)는 `?done=created` 키로 넘긴다. 정해진 키 3개(`NOTICES`)만 받아 사용자가 주소에 아무 글이나 넣어도 화면에 찍히지 않는다.
- 실행 증거: [1절 로그](#1-서버-실행)의 `POST … 303 See Other` → `GET … 200 OK` 짝, 그리고 F5 로 GET 만 두 번.

## 8. 레이어 분리
> 🧒 라우터는 「손님 응대」, 서비스는 「판단」, 저장소는 「창고 일」만 한다. 서로의 일을 하지 않는다는 걸 테스트가 매번 확인한다.

| 층 | 파일 | 하는 일 | 하지 않는 일(테스트로 강제) |
|---|---|---|---|
| 라우터 | `routers/posts.py` | 요청 값 받기 · 서비스 호출 · `TemplateResponse` / `RedirectResponse` | `sqlalchemy`·`repositories` import 금지 (`test_routers_never_touch_sqlalchemy`) |
| 서비스 | `services/post_service.py` | `PostIn` 검증 · 없는 글이면 `PostNotFoundError` · ORM → `PostOut` | 화면 응답 금지 (`test_services_do_not_render_html`), 쿼리 금지 (`test_only_repositories_build_queries`) |
| 저장소 | `repositories/post_repository.py` | `select` · `add` · `commit` · `delete` · 검색 `LIKE` | 검증·화면을 모른다 |
| 모델 | `models/post.py` | 테이블 모양(컬럼 6개) | — |

- 라우터는 ORM 객체(`Post`)를 만지지 않는다. 서비스가 돌려주는 **`PostOut`(Pydantic DTO)** 만 템플릿에 넘긴다 — 과제 권장 사항.
  덕분에 세션이 닫힌 뒤 ORM 속성을 읽다 터지는 일이 없고, 템플릿이 볼 수 있는 칸이 `PostOut` 에 적힌 6개로 고정된다.
- 서비스 조립은 `get_post_service(db = Depends(get_db))` — 요청마다 세션 → 저장소 → 서비스를 새로 만든다.

### 8-1. 레이어를 나누지 않으면 무엇이 불편한가

이 앱은 나눴기 때문에 아래 문제가 생기지 않는다. 나누지 않은 판(라우터 함수 안에 SQL·검증·화면이 전부 들어 있는 판)에서 어떤 일이 생기는지 표로 정리했다.

| 안 나눴을 때 생기는 일 | 이 앱에서 막는 것 | 근거 |
|---|---|---|
| **고칠 곳이 여러 개** — 글의 규칙(제목 100자)이 바뀌면 등록·수정 화면마다 검증을 따로 고쳐야 한다 | 규칙은 `PostService` 의 한곳에만 있다 | `services/post_service.py` 의 `PostValidationError` |
| **테스트가 어렵다** — 화면 응답과 SQL 이 한 함수에 섞여 있으면 DB 없이는 규칙만 시험할 수 없다 | 서비스는 저장소만 알므로 가짜 저장소로 규칙만 시험할 수 있다 | `test_services_do_not_render_html` |
| **저장 방식을 바꾸기 어렵다** — SQLite 를 다른 DB 로 바꾸려면 화면 코드까지 뒤져야 한다 | 쿼리는 `PostRepository` 에만 있다 | `test_only_repositories_build_queries` |
| **템플릿이 DB 객체를 본다** — 세션이 닫힌 뒤 속성을 읽다 터지고, 템플릿이 모든 열을 보여 준다 | 라우터는 `PostOut` 만 템플릿에 넘긴다 | `test_routers_never_touch_sqlalchemy` |
| **역할 파악** — 「이 코드가 요청 처리인지 DB 작업인지」를 파일만 보고 알 수 없다 | `routers/`·`services/`·`repositories/` 로 폴더가 역할이다 | `test_required_folders_exist` |

### 8-2. 모델에 관계(연관관계)를 추가하는 방법

이 미션의 모델(`models/post.py`)은 **다른 모델과의 관계를 두지 않는다**(과제 제약: 연관관계는 다음 미션 B6-3). 여기에 관계를 더하려면 아래 순서를 따른다. 다음 미션에서 할 일이다.

1. **부모 표를 먼저 만든다.** 예로 회원 `Member` 모델을 `models/member.py` 에 만들고 `Base` 를 상속받게 한다(지금의 `Post` 와 같은 방식).
2. **자식 표에 외래 키 열을 더한다.** `posts.member_id` 처럼 `ForeignKey("members.id")` 를 건 열을 `Post` 에 넣는다.
3. **양쪽에 `relationship` 을 건다.** `Post.member = relationship("Member")`, `Member.posts = relationship("Post", back_populates="member")` 처럼 서로를 가리킨다. 그래야 `post.member.name` 으로 읽힌다.
4. **마이그레이션** — 이미 있는 DB 에 열을 더하는 일이다. SQLAlchemy 의 `Base.metadata.create_all()` 은 **새 표는 만들지만 이미 있는 표에 열을 더하지 않는다**. 그래서 둘 중 하나를 한다.
   - 개발 중인 DB 면 `database.db` 를 지우고 서버를 다시 켠다(`main.py` 의 `Base.metadata.create_all(bind=engine)` 이 서버를 켤 때 표를 만든다).
   - 데이터를 지키려면 직접 SQL 을 쓴다: `ALTER TABLE posts ADD COLUMN member_id INTEGER REFERENCES members(id);`. SQLite 는 이미 만든 열에 제약을 붙이는 `ALTER` 가 안 되므로 외래 키는 `CREATE TABLE` 때 선언해야 한다.
5. **`PostOut`·`PostRepository`·서비스를 함께 고친다.** 관계를 읽는 쪽은 저장소(`selectinload(Post.member)` 로 N+1 을 피한다)고, 화면에 보일 칸은 `schemas/post.py` 의 `PostOut` 에 더한다.

### 8-3. SSR 에서 REST 로 바꾸면 무엇이 달라지나

지금은 서버가 HTML 을 만들어 준다(SSR). 브라우저가 JSON 을 받아 화면을 그리는 방식(REST API + 프런트엔드)으로 바꾸면 **바뀌는 쪽과 그대로인 쪽**이 갈린다.

| 층 | REST 로 바꿀 때 | 이유 |
|---|---|---|
| 라우터 `routers/posts.py` | **바뀐다.** `TemplateResponse`·`RedirectResponse` 대신 `JSONResponse` 를 돌려주고, `GET /posts/{id}` 는 `PostOut` 을 JSON 으로 응답한다. PRG 의 303 Redirect 는 쓰지 않는다(요청이 폼 제출이 아니라 API 호출이라 새로고침 중복 문제가 없다) | 요청·응답의 모양만 이 층이 정한다 |
| 템플릿 `templates/` | **없어진다.** 화면은 프런트엔드(React 등)가 그린다 | 서버가 HTML 을 만들지 않는다 |
| 서비스 `services/post_service.py` | **그대로다.** `PostIn` 검증과 `PostNotFoundError` 는 요청 방식과 무관하다 | 화면을 모르고 규칙만 안다 |
| 저장소 `repositories/post_repository.py` | **그대로다** | DB 접근은 요청 방식과 무관하다 |
| 스키마 `schemas/post.py` | 이름만 바뀐다. `PostOut` 은 그대로 JSON 응답이 된다 | 이미 JSON 이 될 수 있는 Pydantic 모델이다 |

바꾼 뒤에도 지금의 구조 테스트 셋(`test_services_do_not_render_html`·`test_only_repositories_build_queries`)은 그대로 통과해야 한다. 라우터만 고치기 때문이다.

## 9. SQLite + SQLAlchemy 기반 저장
> 🧒 글은 파이썬 리스트가 아니라 `database.db` 파일에 저장된다. 서버를 껐다 켜도 남고, [따라 하기](#-따라-하기) 12단계처럼 직접 열어 볼 수 있다.

- 연결: `database.py` — `create_engine("sqlite:///<프로젝트 폴더>/database.db")` · `sessionmaker` · `DeclarativeBase`.
  어느 폴더에서 서버를 켜도 같은 파일을 쓰도록 `BASE_DIR` 기준 절대경로를 만든다.
- 테이블 생성: `main.py` `lifespan` 에서 서버가 켜질 때 `Base.metadata.create_all()` — 없으면 만들고 있으면 둔다.
- **세션 주입(Depends)**: 요청 하나에 세션 하나.
  ```python
  # database.py — yield 앞에서 열고, 응답이 끝나면 finally 에서 반드시 닫는다
  def get_db() -> Iterator[Session]:
      db = SessionLocal()
      try:
          yield db
      finally:
          db.close()
  ```
- 확인 방법 둘: ① `python3 show_db.py`(표준 라이브러리 `sqlite3`, 12단계 출력) ② DB Browser for SQLite 로 `database.db` 를 열면 `posts` 테이블이 보인다.
- `database.db` 는 `.gitignore` 에 넣었다. 실행하면 저절로 생기는 **각자의 데이터**라서, 올리면 받는 사람마다 남의 글을 들고 시작하고 커밋마다 바이너리 차이가 쌓인다.

## 10. 제출물 구성
> 🧒 소스 전체 + 이 README(가상환경 → 설치 → 실행 순서) + 화면 캡처 7장.

- [x] 전체 소스코드 — 이 저장소
- [x] README — [따라 하기](#-따라-하기) 3단계(가상환경) → 4단계(설치) → 5단계(실행)
- [x] (선택) 주요 화면 스크린샷 — `docs/screenshots/` 7장: 홈·목록·상세·수정·검증 안내·검색·찾을 수 없음

## 🎁 보너스
> 🧒 세 가지 보너스를 전부 했다.

| 보너스 | 했나 | 어디서 | 증거 |
|---|:---:|---|---|
| 1. 검색 | ✅ | `GET /posts?q=` → `PostRepository.list(keyword)` 가 `title`·`content` 에 `contains(..., autoescape=True)`(= `LIKE '%검색어%'`) | 테스트 `SearchTest` 2개, 아래 그림 |
| 2. 필수값 검증 | ✅ | `schemas/post.py` `PostIn` 의 `field_validator` → `PostValidationError` → 폼 다시 그림(422) | 따라 하기 8단계 그림, 테스트 `ValidationTest` 4개 |
| 3. 수정/삭제 UX | ✅ | 상세 화면 아래에 [✏️ 수정] [🗑️ 삭제] [← 목록으로] 를 한 줄로, 삭제 전 확인 창, 처리 뒤 초록 안내 상자 | 맨 위 두 번째 그림 |

- 검색어의 `%` `_` 는 와일드카드가 아니라 글자 그대로 찾는다(`autoescape=True`). `100%` 로 찾으면 「100 완료」는 안 나온다(`test_percent_sign_is_literal_not_wildcard`).

<img src="docs/screenshots/search.png" alt="FastAPI 로 검색한 결과 1건" width="520">

## 📝 설명
과제 목표 5가지를 이 코드로 답한다.

| 설명할 것 | 답 (이 코드 기준) |
|---|---|
| 요청이 「라우터 → 서비스 → 저장소 → 템플릿」으로 흐르는 과정 | `GET /posts/1` 이 오면 ① `routers/posts.py` `post_detail()` 이 주소에서 `post_id=1` 을 꺼내고, FastAPI 가 `Depends(get_post_service)` 로 세션·저장소·서비스를 만들어 넣어 준다. ② `PostService.get_post(1)` 이 ③ `PostRepository.get(1)`(= `db.get(Post, 1)`, SQL `SELECT … WHERE id=1`)을 부르고, 없으면 `PostNotFoundError`, 있으면 `PostOut` 으로 바꿔 돌려준다. ④ 라우터가 `TemplateResponse(request, "posts/detail.html", {"post": …})` 로 HTML 을 완성해 응답한다. 응답이 끝나면 `get_db` 의 `finally` 가 세션을 닫는다. |
| `GET` 과 `POST` 의 차이·분리 이유 | GET 은 「보여 줘」 — 몇 번 해도 데이터가 안 바뀌어서 새로고침·즐겨찾기·링크 미리보기가 안전하다(목록·상세·폼). POST 는 「바꿔 줘」 — 본문에 폼 값을 싣고 DB 를 바꾼다(등록·수정·삭제). 섞으면 링크 한 번 눌렀다고 글이 지워질 수 있어서 삭제도 POST 폼 버튼만 받고 GET 은 405 로 막았다. |
| 폼 입력이 서버로 와서 Form/Pydantic 으로 다뤄지는 과정 | 브라우저가 `<form method="post">` 의 칸들을 `title=…&author=…&content=…` 본문으로 보낸다 → `python-multipart` 가 본문을 풀고 → 라우터의 `title: Annotated[str, Form()] = ""` 인자에 값이 들어간다 → 서비스가 `PostIn(**values)`(Pydantic)로 공백 제거·필수값·길이를 검사한다 → 통과하면 저장, 실패하면 `{필드: 문구}` 를 들고 폼을 다시 그린다. |
| PRG 를 적용해야 하는 이유 | POST 응답으로 화면을 바로 그리면 브라우저의 「마지막 요청」이 POST 로 남아, F5·뒤로가기 때 같은 글이 또 저장된다. 303 리다이렉트로 마지막 요청을 GET 으로 바꿔 두면 F5 는 보기만 반복한다. 1절 로그에서 `POST /posts` 1번 · `GET /posts/1` 2번(F5)으로 확인했다. |
| SQLAlchemy ORM 단일 모델 CRUD 원리 | `class Post(Base)` 의 `Mapped[...]` 칸이 `posts` 테이블 컬럼이 된다. 저장소에서 `db.add(Post(...))` + `commit()` = INSERT, `db.scalars(select(Post).order_by(...))` = SELECT, 객체 속성을 바꾸고 `commit()` = UPDATE(세션이 바뀐 칸을 추적), `db.delete(post)` + `commit()` = DELETE. SQL 을 직접 쓰지 않고 파이썬 객체를 다루면 세션이 SQL 로 바꿔 보낸다. |

## 🧪 테스트
> 🧒 사람이 브라우저로 하던 확인을 프로그램이 대신 28번 한다.

- 실행: `python3 -m unittest discover -s tests -v` (가상환경을 켠 상태로, 프로젝트 폴더에서) → **28개 통과**.
- `tests/helpers.py` 의 `LiveServer` 가 **진짜 uvicorn 서버**를 임시 DB·8013 포트로 띄우고, 표준 라이브러리 `urllib` 로 요청한다. 끝나면 서버를 끄고 임시 DB 를 지운다.
- **FastAPI 의 `TestClient` 를 안 쓴 이유**: `TestClient` 는 `httpx` 패키지가 있어야 돈다. 과제는 의존성을 5개로 제한하므로, 테스트를 위해서라도 6번째 패키지를 들이지 않았다. 대신 실제 서버 + `urllib` 이라 브라우저와 똑같이 HTTP 를 거친다.
- 303 을 따라가지 않는 opener(`_NoRedirect`)를 써서 **리다이렉트 응답 자체**(상태 코드·`Location`)를 단언한다.

| 묶음 | 개수 | 확인하는 것 |
|---|---:|---|
| `HomeTest` | 1 | 소개 문장 · 목록/새 글 링크 |
| `CrudTest` | 8 | 등록 303 · 상세 전체 필드와 버튼 · 목록 · F5 중복 없음 · 수정 · 삭제(POST만) · 폼 구성 |
| `NotFoundTest` | 2 | 없는 번호 4경로 · 없는 주소 → 같은 안내 화면(404) |
| `ValidationTest` | 4 | 빈칸·빠진 칸·너무 긴 제목 → 저장 안 됨 + 안내, 수정 실패 시 원래 값 유지 |
| `SearchTest` | 2 | 제목·내용 검색 · `%` 글자 그대로 |
| `StorageTest` | 2 | SQLite 파일에 실제 행 · HTML 이스케이프 |
| `ConnectArgsTest` | 2 | SQLite 전용 연결 옵션(OCR 지적 재현) |
| `StructureTest` | 6 | 필수 폴더 · 의존성 5개만 · import 화이트리스트 · 레이어 경계 |
| `LiveServerCleanupTest` | 1 | 테스트 서버 시작 실패 시 임시 폴더 정리(OCR 지적 재현) |

## 🤔 이렇게 해석했다
원문이 정하지 않은 부분은 이렇게 정했다.

- **포트**: 원문대로 `http://localhost:8000` 에서 돈다. 자동 테스트만 8013 번을 따로 쓴다 — 사람이 켜 둔 8000 서버와 부딪히지 않게(`TEST_PORT` 환경변수로 바꿀 수 있다).
- **주제**: 「게시판형」 원문 제목을 따라 게시글(제목·작성자·내용 + 작성/수정 일시) 하나로 했다. 필드 6개 = 권장 범위(3~6) 안.
- **pydantic·starlette**: 코드에서 `from pydantic import …` 를 쓰지만 fastapi 가 원래 깔고 오는 패키지라 `requirements.txt` 에 추가하지 않았다. 「그 외 외부 라이브러리를 추가하지 않는다」를 지킨 것으로 본다.
- **검증 실패는 PRG 예외**: 저장 실패는 데이터가 안 바뀌었으니 리다이렉트하지 않고 폼을 422 로 다시 그린다. 친 값을 잃지 않게 하려는 것이다. F5 를 눌러도 또 실패할 뿐 중복 저장은 없다.
- **없는 데이터**: 원문의 두 선택지(안내 화면 / 목록 이동) 중 안내 화면(404)을 골랐다. 사용자가 「왜 목록으로 튕겼지」 헷갈리지 않게.
- **HTML `required` 를 일부러 안 붙였다**: 붙이면 브라우저가 먼저 막아서 서버 검증(보너스 2)이 화면에서 안 보인다. 서버 검증은 브라우저를 거치지 않는 요청(curl 등)도 막는다.

## 🔎 코드 리뷰(OCR) 기록
> 🧒 다른 AI 에게 코드를 보여 주고 「문제 없나」 물었다. 지적은 그대로 믿지 않고 **재현해 본 뒤** 맞는 것만 고쳤다.

| 회차 | 범위 | 지적 | 처리 |
|---|---|---:|---|
| 1 | 뼈대 커밋 → 라우터·템플릿 커밋(핵심 CRUD 동작) | 1 | **반영** — `check_same_thread` 는 SQLite 전용 옵션인데 `DATABASE_URL` 을 다른 DB 로 바꾸면 드라이버 `connect()` 로 새서 연결이 실패한다. 모르는 인자를 거부하는 스텁 드라이버로 재현(`TypeError … check_same_thread`) → `connect_args_for(url)` 로 SQLite 일 때만 넘기게 고치고 `tests/test_database.py` 로 고정 |
| 2 | 1회 이후 → README 커밋(테스트·show_db·OCR 1 수정) | 1 | **반영** — 테스트 서버가 포트 충돌 등으로 시작에 실패하면 임시 폴더가 남는다(`setUpModule` 실패 시 `tearDownModule` 이 안 불린다). 빈 포트를 미리 차지해 재현(`tmpdir left behind: True`) → `start()` 가 실패하면 `stop()` 으로 정리하게 고치고 `tests/test_helpers.py` 로 고정 |

## 📖 용어 사전
쉬운 말 순서로 적었다. 모르는 말이 나오면 여기서 찾는다.

- **터미널**: 마우스 대신 글자로 컴퓨터에 일을 시키는 창.
- **명령**: 터미널에 치는 한 줄(`uvicorn main:app` 등). 「이 프로그램을 켜 줘」 같은 주문이다.
- **가상환경(venv)**: 이 프로젝트 전용 파이썬 방. 여기 설치한 라이브러리는 다른 프로젝트와 섞이지 않는다. `(.venv)` 가 보이면 방 안이다.
- **pip / 패키지**: 남이 만들어 둔 코드 묶음(패키지)을 내려받아 설치하는 도구.
- **requirements.txt**: 「이 프로젝트에 필요한 패키지 목록」 쪽지. `pip install -r` 이 이걸 읽고 한꺼번에 설치한다.
- **서버 / uvicorn**: 브라우저의 요청을 기다렸다가 답하는 프로그램. uvicorn 은 FastAPI 앱을 실제로 띄워 주는 엔진이다.
- **localhost:8000**: 「내 컴퓨터의 8000 번 문」. 서버가 그 문 앞에서 기다린다. 포트(8000)는 아파트 호수 같은 것.
- **FastAPI**: 파이썬으로 웹 서버를 만드는 도구. 주소와 함수를 이어 준다(`@router.get("/posts")`).
- **라우터(router)**: 주소별로 「이 요청은 이 함수가 받는다」를 정한 안내판. 식당의 홀 직원.
- **서비스(service)**: 규칙을 판단하는 층. 식당의 주방장.
- **저장소(repository)**: DB 에 넣고 꺼내는 일만 하는 층. 식당의 창고 담당.
- **레이어 분리**: 위 셋처럼 일을 층으로 나눠, 한 층을 고쳐도 다른 층이 덜 흔들리게 하는 것.
- **DB(데이터베이스) / SQLite**: 데이터를 표 모양으로 저장하는 파일. SQLite 는 서버 없이 파일 하나(`database.db`)로 도는 DB 다.
- **테이블 / 행 / 컬럼**: 엑셀의 시트 / 줄 / 칸.
- **SQLAlchemy / ORM**: 파이썬 객체(`Post`)를 DB 표의 한 줄로 바꿔 주는 통역사. SQL 을 직접 안 써도 된다.
- **세션(Session)**: DB 와의 대화 창구. 요청마다 하나 열고, 끝나면 닫는다.
- **의존성 주입(Depends)**: 함수가 「세션이 필요해」라고 적어 두면 FastAPI 가 알아서 만들어 넣어 주는 방식.
- **모델(model)**: 테이블 모양을 파이썬 클래스로 적은 것(`class Post`).
- **CRUD**: Create(쓰기) · Read(읽기) · Update(고치기) · Delete(지우기). 게시판이 하는 네 가지.
- **템플릿(Jinja2)**: 빈칸이 뚫린 HTML 서식. `{{ post.title }}` 자리에 실제 값이 채워진다.
- **SSR(서버 사이드 렌더링)**: 서버가 HTML 을 완성해서 보내는 방식.
- **GET / POST**: 브라우저 요청의 종류. GET = 「보여 줘」, POST = 「이 내용으로 바꿔 줘」.
- **폼(form)**: 입력 칸과 [저장] 버튼이 있는 HTML 상자. POST 로 칸 값을 보낸다.
- **리다이렉트 / 303**: 서버가 「저 주소로 다시 가」라고 답하는 것. 303 은 「다음엔 GET 으로 가」라는 뜻의 번호.
- **PRG(Post-Redirect-Get)**: 저장(POST) → 다른 주소로 보내기(Redirect) → 보기(GET). 새로고침해도 두 번 저장되지 않는다.
- **상태 코드**: 서버 답의 번호. 200 = 성공, 303 = 다른 곳으로, 404 = 없음, 405 = 이 방식으로는 안 됨, 422 = 입력이 잘못됨.
- **Pydantic / DTO / 스키마**: 데이터를 담는 규칙 있는 상자. `PostIn` 은 들어오는 값을 검사하고, `PostOut`(DTO) 은 화면에 내보낼 칸만 담는다.
- **검증(validation)**: 저장하기 전에 「빈칸은 없나, 너무 길지 않나」 확인하는 것.
- **이스케이프**: `<script>` 같은 글자를 HTML 명령이 아니라 그냥 글자로 보이게 바꾸는 것.
- **LIKE 검색**: 「이 글자가 들어간 것」을 찾는 SQL. `%` 는 「아무 글자나」라는 뜻이다.
- **테스트 / unittest**: 프로그램이 맞게 도는지 자동으로 확인하는 코드. unittest 는 파이썬에 들어 있는 테스트 도구.
- **Ctrl + C**: 터미널에서 돌고 있는 프로그램(서버)을 멈추는 단축키.
