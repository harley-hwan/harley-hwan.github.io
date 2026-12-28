---
title: "(Docker 실습) 6. Compose — 웹, 앱, 데이터베이스, 캐시를 한 파일로 띄우기"
description: "컨테이너 네 개를 파일 하나로 띄우고 고치고 내리는 방법을 정리한다 — 폴더 구성과 비밀값 파일, compose.yaml 의 네트워크와 헬스체크와 볼륨, 시작 순서를 지키는 조건, 앱의 주소가 바뀌어도 이어지는 Nginx 설정, 갱신과 개수 늘리기, down 과 down -v 의 차이, 그리고 자주 만나는 오류까지."
date: 2026-12-24 10:00:00 +0900
slug: 'docker-compose-stack'
categories: [Dev, Docker]
series: docker-practice
series_order: 6
tags: [docker, docker-practice, docker-compose, nginx, postgresql, redis, healthcheck, secrets]
---

이번 장에서는 웹 서버, 앱, 데이터베이스, 캐시를 컨테이너 네 개로 나누고 Compose 파일 하나로 띄우는 방법을 다루겠다. Compose 는 컨테이너 여러 개의 설정을 파일에 적어 두고 명령 하나로 적용하는 Docker 의 도구다. 이 구성을 `docker run` 으로 띄우려면 네트워크와 볼륨을 먼저 만들고, 옵션이 긴 명령을 네 번 치고, 데이터베이스가 준비되기를 기다렸다가 앱을 띄워야 한다. 파일에 적어 두면 순서까지 Compose 가 맡고, 다른 서버에서도 같은 파일로 똑같이 뜬다.

빈 폴더에서 시작해 메모를 저장하는 작은 앱을 만들고, 띄우고, 고치고, 내리는 데까지 적어 두겠다. 버전은 2026년 12월 기준으로 Docker Engine 29.10.2, Compose v5.8.1, Docker Desktop 4.103 이다. 명령은 bash 와 zsh 에 맞춰 적었고, PowerShell 에서 달라지는 것은 그 자리에 따로 적었다. zsh 에서는 먼저 `setopt interactive_comments` 를 실행한다. 이 설정이 꺼져 있으면 `#` 뒤의 설명까지 인자로 읽는다. Windows PowerShell 5.1 에서는 `curl` 을 `curl.exe` 로 바꿔 친다.

* * *

## 1. 구성과 폴더

### 서비스 네 개

Compose 파일은 서비스(service) 단위로 적는다. 서비스 하나에 컨테이너 하나가 뜨고, 필요하면 같은 설정으로 여러 개를 띄울 수도 있다. 여기서는 서비스 넷을 둔다.

![요청이 지나는 길과 두 개의 네트워크](/assets/img/posts/docker-compose-stack/fig1-stack.svg){: width="860"}
_그림 1. 요청은 web 과 app 을 거쳐 db 와 cache 로 간다. 두 네트워크에 모두 붙은 것은 app 뿐이라 web 에서 db 로는 바로 갈 수 없고, 호스트에 포트를 연 서비스는 web 하나다._

| 서비스 | 이미지 | 하는 일 |
| :--- | :--- | :--- |
| `web` | `nginx:1.31-alpine` | 호스트의 8080번 포트로 들어온 요청을 `app` 으로 넘긴다 |
| `app` | 직접 만드는 `memo-app:1.0` | 메모를 저장하고 보여 주는 Flask 앱이다 |
| `db` | `postgres:18-alpine` | 메모를 저장하는 PostgreSQL 이다 |
| `cache` | `redis:8-alpine` | 조회 수를 세는 Redis 다. 없어져도 되는 값만 둔다 |

### 폴더 만들기

```bash
mkdir -p memo/app memo/db memo/secrets memo/web
cd memo
```

PowerShell 이면 `mkdir memo\app, memo\db, memo\secrets, memo\web` 을 친다. WSL 에서 작업한다면 `/mnt/c` 아래가 아니라 WSL 의 홈 폴더에 만든다. 이유는 [실습 1장](/posts/docker-guide-01-installation-setup/)에 있다. 4절까지 파일을 하나씩 채우고 나면 폴더는 이렇게 된다.

```text
memo/
├── compose.yaml
├── app/
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
├── db/
│   └── init.sql
├── secrets/
│   └── db_password.txt
└── web/
    └── default.conf
```

### 비밀값 파일

비밀번호처럼 남에게 보이면 안 되는 값을 비밀값(secret)이라 한다. `compose.yaml` 에 적으면 그 파일을 공유하거나 Git 에 올릴 때 함께 나가므로 따로 파일로 둔다. 사람이 외워서 칠 일이 없으니 임의의 64글자로 만든다.

```bash
openssl rand -hex 32 > secrets/db_password.txt
chmod 700 secrets
chmod 644 secrets/db_password.txt
```

PowerShell 에서는 이렇게 만든다. `chmod` 에 해당하는 일은 하지 않아도 된다.

```text
$b = New-Object byte[] 32
[Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b)
$pw = -join ($b | ForEach-Object { $_.ToString('x2') })
Set-Content -NoNewline -Encoding ascii secrets\db_password.txt $pw
```

**비밀번호 파일의 권한을 600 으로 두면 앱이 뜨지 않는다.** Compose 는 이 파일을 컨테이너의 `/run/secrets/db_password` 에 바인드 마운트(bind mount)로 붙인다. 호스트의 파일을 컨테이너 안에 그대로 보여 주는 방식이라 소유자와 권한도 호스트의 것이 그대로 보인다. 이 장의 앱은 root 가 아니라 UID 10001 로 돌기 때문에, 파일을 만든 사람만 읽을 수 있는 600 이면 시작하자마자 `PermissionError` 로 죽는다. 그래서 파일은 644 로 두고, 호스트의 다른 사용자는 `secrets` 폴더의 700 으로 막는다. 컨테이너에는 폴더를 거치지 않고 파일이 바로 붙으므로 700 의 영향을 받지 않는다. `compose.yaml` 에 비밀값의 `uid` 나 `mode` 를 적는 문법도 있지만, 호스트의 파일을 붙일 때는 무시한다는 경고만 나오고 적용되지 않는다.

Docker Desktop 에서 Windows 폴더를 붙이면 권한이 모두 0777 로 보여 이 문제가 생기지 않는다. Windows PowerShell 5.1 의 `>` 로 이 파일을 만드는 것은 피한다. UTF-16 으로 저장되어 PostgreSQL 이 비밀번호로 받아들이지 못하고 재시작만 되풀이한다.

Git 으로 관리한다면 `.gitignore` 에 `secrets/` 를 적어 둔다.

* * *

## 2. 앱과 이미지

`app/app.py` 다. `/` 를 열면 조회 수와 메모 목록을 돌려주고, 같은 주소에 POST 로 보낸 글은 메모로 저장한다.

```python
from pathlib import Path

import psycopg
import redis
from flask import Flask, request

app = Flask(__name__)
cache = redis.Redis(host="cache", decode_responses=True)
password = Path("/run/secrets/db_password").read_text().strip()

def connect():
    return psycopg.connect(host="db", dbname="memo", user="memo", password=password)

@app.get("/")
def index():
    hits = cache.incr("hits")
    with connect() as conn:
        rows = conn.execute("SELECT id, body FROM memo ORDER BY id").fetchall()
    return "".join([f"hits {hits}\n"] + [f"{i} {body}\n" for i, body in rows])

@app.post("/")
def add():
    with connect() as conn:
        conn.execute("INSERT INTO memo (body) VALUES (%s)", (request.get_data(as_text=True),))
    return "saved\n", 201

@app.get("/healthz")
def healthz():
    return "ok\n"
```

- 접속할 주소로 `cache` 와 `db` 를 적었다. 같은 네트워크에 있는 컨테이너끼리는 서비스 이름이 주소가 된다. 이름을 주소로 바꿔 주는 것은 Docker 의 내장 DNS 서버다. 원리는 [이론 7장](/posts/docker-network/)에 있다
- 비밀번호는 `/run/secrets/db_password` 파일에서 읽는다
- `/healthz` 는 앱이 요청에 답할 수 있는지만 알려 준다. 데이터베이스가 멀쩡한지는 보지 않는다
- 예제를 짧게 두려고 요청마다 데이터베이스에 새로 접속한다. 요청이 많은 서비스에는 연결을 모아 두고 돌려 쓰는 연결 풀(connection pool)을 둔다

앱이 쓰는 패키지는 `app/requirements.txt` 에 적는다.

```text
flask==3.1.*
gunicorn==23.*
psycopg[binary]==3.*
redis==6.*
```

`app/Dockerfile` 은 이 앱을 이미지로 만드는 순서다.

```text
# syntax=docker/dockerfile:1
FROM python:3.14-slim

RUN useradd --uid 10001 --no-create-home app
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

USER app
EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s --start-period=30s --start-interval=1s \
  CMD ["python3", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz')"]

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
```

줄마다의 뜻과 빌드 캐시는 [실습 5장](/posts/docker-image-build/)에 있다. 여기서는 두 가지만 보면 된다. `USER app` 은 앱을 UID 10001 로 실행하게 한다. 그래서 1절에서 비밀값 파일을 644 로 두었다. `HEALTHCHECK` 는 앱이 준비됐는지 묻는 명령을 이미지에 넣어 둔 것이고, 3절의 시작 순서가 이 결과를 쓴다.

`app/.dockerignore` 에는 이미지를 만들 때 넘기지 않을 파일을 적는다.

```text
.git
.venv
__pycache__
*.pyc
.env
secrets
Dockerfile
.dockerignore
```

`db/init.sql` 은 데이터베이스가 처음 만들어질 때 표를 만든다.

```text
CREATE TABLE memo (
    id   serial PRIMARY KEY,
    body text NOT NULL
);
```

* * *

## 3. compose.yaml

`memo` 폴더 바로 아래에 둔다.

```text
name: memo

services:
  web:
    image: nginx:1.31-alpine
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./web/default.conf:/etc/nginx/conf.d/default.conf:ro
    networks: [front]
    depends_on:
      app:
        condition: service_healthy
    restart: unless-stopped

  app:
    build: ./app
    image: memo-app:1.0
    secrets: [db_password]
    networks: [front, back]
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:18-alpine
    environment:
      POSTGRES_USER: memo
      POSTGRES_DB: memo
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    volumes:
      - db-data:/var/lib/postgresql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks: [back]
    healthcheck:
      test: ["CMD", "pg_isready", "-h", "127.0.0.1", "-U", "memo", "-d", "memo"]
      interval: 30s
      timeout: 3s
      start_period: 60s
      start_interval: 1s
    restart: unless-stopped

  cache:
    image: redis:8-alpine
    networks: [back]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 30s
      timeout: 3s
      start_period: 60s
      start_interval: 1s
    restart: unless-stopped

networks:
  front:
  back:
    internal: true

volumes:
  db-data:

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

맨 위의 `name` 은 프로젝트 이름이다. Compose 는 이 이름을 앞에 붙여 컨테이너는 `memo-db-1`, 네트워크는 `memo_back`, 볼륨은 `memo_db-data` 로 만든다. 적지 않으면 폴더 이름을 쓴다. `app` 처럼 `build` 와 `image` 를 함께 적으면 `./app` 의 Dockerfile 로 이미지를 만들고 `memo-app:1.0` 이라는 이름을 붙인다. `restart: unless-stopped` 는 프로그램이 죽거나 서버를 재부팅했을 때 다시 띄우는 재시작 정책이다. 종류는 [실습 4장](/posts/docker-guide-07-container-practice/)에 있다.

### 네트워크와 포트

서비스는 같은 네트워크에 붙은 상대에게만 접속할 수 있다. `web` 은 `front` 에만, `db` 와 `cache` 는 `back` 에만 붙이고 `app` 을 양쪽에 붙였다. Nginx 컨테이너가 침입을 당해도 거기서 데이터베이스로 바로 접속하지는 못한다. `back` 에 적은 `internal: true` 는 이 네트워크에서 바깥으로 나가는 경로를 없앤다. 데이터베이스와 캐시가 먼저 인터넷에 접속할 일은 없으므로 막아 둔다.

호스트에 게시하는(publish) 포트는 `web` 의 8080번 하나다. 앞에 `127.0.0.1` 을 적었으므로 Compose 를 실행한 컴퓨터 안에서만 접속된다. 서버에 띄우고 다른 PC 에서 접속하려면 `127.0.0.1` 을 서버의 IPv4 주소로 바꾸고, 접속할 주소를 방화벽 규칙으로 제한한다. 규칙을 넣는 방법은 [실습 3장](/posts/docker-engine-config/)에 있다.

컨테이너끼리 접속하는 데에는 게시가 필요 없다. `internal` 네트워크에만 붙은 서비스는 `ports` 를 적어도 그 포트가 열리지 않는데, 오류가 나오지 않아 원인을 찾기 어렵다. 데이터베이스를 들여다볼 때는 5절처럼 컨테이너 안의 `psql` 을 쓴다. `internal` 이 아닌 네트워크에 Redis 를 둘 때는 포트를 게시하지 않도록 주의한다. 공식 이미지는 비밀번호 없이 접속을 받으므로, 모든 주소에 열면 그 PC 에 접속할 수 있는 사람은 누구나 들어온다.

### 비밀값

비밀값은 두 곳에 적는다. 파일 맨 아래의 `secrets` 는 이름을 정하고 호스트의 어느 파일인지 가리킨다. 서비스 안의 `secrets: [db_password]` 는 그 서비스에 파일을 붙인다. 적지 않은 `web` 과 `cache` 에는 이 파일이 보이지 않는다.

`POSTGRES_PASSWORD_FILE` 은 비밀번호 대신 비밀번호가 든 파일의 경로를 받는 환경 변수다. 비밀번호를 `POSTGRES_PASSWORD` 에 바로 적으면 `docker inspect` 를 칠 수 있는 사람에게 그대로 보이지만, 이렇게 하면 경로만 보인다. PostgreSQL 이미지의 시작 스크립트가 파일을 읽어 주기 때문에 되는 것이라, 이름 끝에 `_FILE` 을 붙인다고 모든 이미지에서 통하지는 않는다. 쓰려는 이미지의 설명에서 지원하는지 본다.

### 헬스체크와 시작 순서

컨테이너가 떴다고 안의 프로그램까지 준비된 것은 아니다. PostgreSQL 은 처음 뜰 때 데이터 폴더와 사용자와 표를 만드느라 몇 초가 걸리고, 그동안 앱이 접속하면 거절당한다. 준비됐는지 엔진이 주기적으로 묻게 하는 것이 헬스체크(healthcheck)다. 정해 둔 명령을 컨테이너 안에서 실행해 종료 코드가 0 이면 healthy, 세 번 이어서 실패하면 unhealthy 로 표시한다.

`depends_on` 에 `condition: service_healthy` 를 적으면 Compose 는 거기 적은 서비스가 healthy 가 된 뒤에 다음 컨테이너를 시작한다. 그래서 `db` 와 `cache` 가 먼저 뜨고, 그다음 `app`, `web` 순서로 뜬다. **`depends_on: [db, cache]` 처럼 이름만 적으면 준비될 때까지 기다리지 않고, 컨테이너가 시작되기만 하면 넘어간다.** 이 스택을 그렇게 띄우면 `docker compose up -d` 는 1.5초 만에 끝나지만, 그 뒤 3초 남짓은 요청이 500 오류로 실패한다. 이 장의 시간은 모두 WSL 2 에 설치한 Docker 29.10.2 에서 잰 값이다.

| 항목 | 값 | 뜻 |
| :--- | ---: | :--- |
| `interval` | 30s | 평소에 확인하는 간격 |
| `timeout` | 3s | 이 안에 답이 없으면 실패로 본다 |
| `start_period` | 60s | 시작한 뒤 이 시간 동안은 처음 성공할 때까지의 실패를 횟수에 넣지 않는다 |
| `start_interval` | 1s | `start_period` 동안 처음 성공할 때까지 확인하는 간격 |

`start_period` 와 `start_interval` 을 빼면 첫 확인을 30초 뒤에 한다. 데이터베이스가 몇 초 만에 준비돼도 `app` 은 30초를 기다리고, `web` 은 `app` 의 첫 확인까지 30초를 더 기다린다. Dockerfile 의 헬스체크에서도 두 값을 빼면 다 뜨는 데 63초가 걸리고, 넣으면 10초가 걸린다.

`pg_isready` 는 PostgreSQL 이 접속을 받는지 묻는 명령이다. 여기에 `-h 127.0.0.1` 을 붙인 것은 처음 뜰 때 서버가 두 번 뜨기 때문이다. 이미지의 시작 스크립트는 임시 서버를 띄워 사용자와 표를 만들고, 그것을 끈 다음 진짜 서버를 띄운다. 임시 서버는 컨테이너 안의 소켓 파일로만 접속을 받는다. 주소를 적지 않은 `pg_isready` 도 이 소켓으로 묻기 때문에 임시 서버를 보고 정상이라고 답한다.

![데이터베이스가 처음 뜰 때 헬스체크가 받는 답](/assets/img/posts/docker-compose-stack/fig2-db-ready.svg){: width="860"}
_그림 2. 주소 없이 물으면 임시 서버가 떠 있는 동안에도 정상이 나온다. `-h 127.0.0.1` 을 붙이면 네트워크로 묻기 때문에 진짜 서버가 뜬 뒤에야 정상이 된다._

초기화 SQL 이 길수록 두 답이 어긋나는 시간도 길어진다. SQL 에 6초를 기다리는 문장을 넣으면 소켓으로 물은 쪽이 6초 남짓 먼저 정상이 된다. 그 사이에 뜬 앱은 데이터베이스에 접속하지 못한다.

헬스체크와 `depends_on` 이 해 주지 않는 일도 있다.

- unhealthy 가 되어도 엔진은 컨테이너를 다시 시작하지 않는다. 재시작 정책은 프로그램이 끝났을 때만 적용된다
- `depends_on` 은 Compose 명령이 지키는 순서다. 서버를 재부팅한 뒤에 컨테이너를 다시 띄우는 것은 재시작 정책을 보는 엔진이고, 엔진은 `depends_on` 을 모르므로 순서가 달라질 수 있다. 앱은 접속에 실패해도 죽지 않고 다시 시도하게 만든다. 이 장의 앱은 요청이 올 때마다 접속하므로 데이터베이스가 늦게 떠도 잠시 500 을 내다가 풀린다

### 볼륨과 초기화 SQL

`db-data` 는 이름 있는 볼륨(volume)이다. 컨테이너 바깥에 있는 저장 공간이라 컨테이너를 지워도 메모가 남는다. PostgreSQL 18 이미지부터는 이 볼륨을 `/var/lib/postgresql` 에 붙인다. 17 이하에서 쓰던 `/var/lib/postgresql/data` 로 적으면 뜨지 않는다. `cache` 에는 볼륨을 두지 않았으므로 컨테이너를 지우면 조회 수가 처음으로 돌아간다.

**`init.sql` 과 `POSTGRES_` 로 시작하는 환경 변수는 볼륨이 비어 있을 때 한 번만 쓰인다.** 데이터베이스가 만들어진 뒤에는 이 파일이나 비밀번호 파일을 고쳐도 반영되지 않는다. 표의 모양을 바꾸려면 데이터베이스에 접속해 `ALTER TABLE` 을 실행한다.

* * *

## 4. Nginx 설정

`web/default.conf` 다. 들어온 요청을 모두 `app` 의 8000번 포트로 넘긴다.

```text
resolver 127.0.0.11 valid=10s;

upstream app {
    zone app 64k;
    server app:8000 resolve;
}

server {
    listen 80;

    location / {
        proxy_pass http://app;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

`proxy_pass http://app:8000;` 한 줄만 적어도 앱에 연결된다. 하지만 그렇게 적으면 Nginx 는 `app` 이라는 이름을 시작할 때 한 번만 주소로 바꾼다. 앱을 갱신하면 컨테이너가 새로 만들어지면서 주소가 바뀔 수 있고, 그때부터 Nginx 는 없어진 옛 주소로 요청을 보낸다.

![앱 컨테이너의 주소가 바뀌었을 때의 두 설정](/assets/img/posts/docker-compose-stack/fig3-resolve.svg){: width="860"}
_그림 3. 왼쪽은 지워진 컨테이너의 주소로 계속 보내서, Nginx 에 설정을 다시 읽힐 때까지 실패한다. 오른쪽은 Docker 의 내장 DNS 에 다시 물어 새 주소로 옮겨 간다._

이름을 다시 찾게 하려면 세 줄이 함께 있어야 한다.

- `resolver 127.0.0.11 valid=10s` — 이름을 물어볼 DNS 서버다. `127.0.0.11` 은 컨테이너 안에서 보이는 Docker 의 내장 DNS 서버이고, 받은 답은 10초 동안만 쓴다
- `server app:8000 resolve` — 시간이 지나면 이름을 다시 찾아 바뀐 주소를 반영한다. 무료로 배포하는 Nginx 에서는 1.27.3 부터 쓸 수 있다
- `zone app 64k` — 찾은 주소를 Nginx 의 작업 프로세스들이 함께 보는 메모리다. `resolve` 를 쓰려면 있어야 한다

앱 컨테이너를 다른 주소로 다시 만들고 0.5초마다 요청을 보내면, 이 설정에서는 502 오류가 6초쯤 이어지다가 200 으로 돌아온다. `proxy_pass http://app:8000;` 만 적은 설정에서는 `nginx -s reload` 를 할 때까지 502 가 계속되고, 로그에 없어진 주소가 찍힌다.

```text
connect() failed (111: Connection refused) while connecting to upstream, ...
upstream: "http://172.20.0.2:8000/"
```

이 결과는 옛 주소를 이어받은 다른 컨테이너가 접속을 바로 거절했을 때 나온 것이다. 옛 주소를 아무도 쓰지 않으면 거절할 상대가 없으므로, 그동안 보낸 요청은 10초에서 1분까지 답 없이 멈췄다가 502 나 504 로 끝난다.

* * *

## 5. 실행과 확인

### 띄우기

```bash
docker compose config --quiet            # 맞으면 아무것도 나오지 않는다
docker compose up -d --build --wait
```

`config` 는 `compose.yaml` 의 문법과 이름이 맞는지 본다. 비밀값 파일이 실제로 있는지까지는 보지 않는다. `up` 의 `-d` 는 백그라운드로 띄우고, `--build` 는 앱 이미지를 먼저 만들고, `--wait` 는 모두 준비될 때까지 기다린다. 처음 띄울 때 `--build` 를 빼면 Compose 가 `memo-app:1.0` 을 Docker Hub 에서 받으려다 실패한 다음에야 만든다.

출력에서 시작 순서만 추리면 이렇다.

```text
 Container memo-cache-1 Started
 Container memo-db-1 Started
 Container memo-cache-1 Healthy
 Container memo-db-1 Healthy
 Container memo-app-1 Started
 Container memo-app-1 Healthy
 Container memo-web-1 Started
```

이미지가 모두 있으면 10초쯤 걸린다. 처음에는 이미지를 받고 만드는 시간이 더해진다.

{% raw %}
```bash
docker compose ps --format 'table {{.Name}}\t{{.Service}}\t{{.Status}}\t{{.Ports}}'
```
{% endraw %}

```text
NAME           SERVICE   STATUS                   PORTS
memo-app-1     app       Up 2 seconds (healthy)   8000/tcp
memo-cache-1   cache     Up 6 seconds (healthy)   6379/tcp
memo-db-1      db        Up 6 seconds (healthy)   5432/tcp
memo-web-1     web       Up 1 second              127.0.0.1:8080->80/tcp
```

PORTS 에 화살표가 있는 `web` 만 호스트의 포트가 열려 있다. 나머지의 `8000/tcp` 같은 표시는 이미지에 적힌 정보다. 다만 Linux 서버에 로그인한 사용자는 게시하지 않은 포트에도 컨테이너의 주소로 바로 접속할 수 있다. `internal` 네트워크에 둔 `cache` 도 마찬가지다.

### 요청 보내기

```bash
curl http://127.0.0.1:8080/                          # hits 1
curl --data "first memo" http://127.0.0.1:8080/      # saved
curl http://127.0.0.1:8080/
```

```text
hits 2
1 first memo
```

### 네트워크, 로그, 데이터베이스

`docker compose exec` 는 서비스 이름을 받아 그 컨테이너 안에서 명령을 실행한다.

```bash
docker compose exec web nslookup app                    # Address: 172.18.0.2
docker compose exec web nslookup db                     # ** server can't find db: NXDOMAIN
docker compose exec cache wget -O- http://example.com   # wget: bad address 'example.com'
```

`web` 에서 `app` 은 보이지만 `db` 는 이름조차 찾지 못한다. `back` 에만 붙은 `cache` 는 바깥으로 나가지 못한다. `app` 은 `front` 에도 붙어 있어 바깥에 접속할 수 있다.

```bash
docker compose logs --tail 20 app        # 서비스 하나의 마지막 20줄
docker compose logs -f                   # 넷을 함께 따라간다. 그만 볼 때는 Ctrl+C
docker compose exec db psql -U memo -d memo -c 'SELECT * FROM memo'
```

* * *

## 6. 앱 갱신과 내리기

### 앱을 고쳤을 때

`app/app.py` 를 고치고 처음과 같은 명령을 다시 친다.

```bash
docker compose up -d --build --wait
```

Compose 는 `compose.yaml` 과 이미지를 떠 있는 컨테이너와 비교해 달라진 서비스만 다시 만든다. 이때는 `app` 만 `Recreated` 로 나오고 나머지는 `Running` 으로 남는다. 옛 컨테이너를 멈추고 새 컨테이너가 응답할 때까지는 요청이 502 로 실패한다. 0.2초마다 요청을 보내면 한두 번 실패한다. Nginx 가 이름을 다시 찾는 때와 겹치면 10초까지 길어질 수 있다. 이 정도 중단도 허용할 수 없는 서비스라면 새 컨테이너를 나란히 띄운 뒤 요청을 옮기는 절차를 따로 둬야 한다.

같은 태그로 다시 빌드하면 태그가 새 이미지로 옮겨 가서, 문제가 생겨도 고치기 전의 이미지로 되돌리기 어렵다. 운영하는 서버에서는 고칠 때마다 `compose.yaml` 의 태그를 `memo-app:1.1` 처럼 올리고 위의 명령을 친다. 새 버전에 문제가 있으면 태그를 되돌리고 `--build` 를 뺀 `docker compose up -d --wait` 를 친다. 그러면 Compose 가 남아 있는 예전 이미지로 `app` 만 다시 만든다. 다른 곳에서 만들어 레지스트리에 올린 이미지를 쓸 때는 `build` 줄을 지우고 `image` 에 그 주소를 적는다([실습 5장](/posts/docker-image-build/)).

### Nginx 설정을 고쳤을 때

`web/default.conf` 만 고치면 `compose.yaml` 은 그대로라서 `up` 은 아무 일도 하지 않는다. 새 파일을 임시 컨테이너로 검사한 다음 `web` 을 다시 시작한다. 검사하는 동안 떠 있는 `web` 은 그대로 돈다.

```bash
docker compose run --rm --no-deps web nginx -t      # 끝줄에 test is successful 이 나와야 한다
docker compose restart web
```

`web` 안에서 `nginx -s reload` 를 하지 않는 것은 파일 하나만 마운트했기 때문이다. 편집기가 새 파일을 만들어 바꿔 넣으면 컨테이너는 옛 파일을 계속 본다. 자세한 것은 [실습 4장](/posts/docker-guide-07-container-practice/)에 있다.

### 개수 늘리기

요청이 많으면 `app` 을 여러 개 띄워 나눠 받게 한다.

```bash
docker compose up -d --scale app=3 --wait
docker compose exec web nslookup app                # 주소가 셋 나온다
docker compose up -d --wait                         # 다시 하나로 돌아온다
```

`app` 이라는 이름에 컨테이너 셋의 주소가 모두 붙고, Nginx 는 4절의 설정대로 이름을 다시 찾아 셋에 요청을 나눠 보낸다. 서비스에 `container_name` 을 적으면 이름이 하나로 고정되어 이렇게 늘리지 못한다.

### 내리기

| 명령 | 컨테이너와 네트워크 | 메모가 든 볼륨 |
| :--- | :--- | :--- |
| `docker compose stop` | 멈춘 채로 남는다. `docker compose start` 로 다시 시작한다 | 남는다 |
| `docker compose down` | 지운다 | 남는다 |
| `docker compose down -v` | 지운다 | 지운다 |

세 명령 모두 이미지는 남긴다. `down` 한 뒤 다시 `up` 을 하면 메모는 그대로 있고 조회 수만 1 부터 다시 센다.

> `docker compose down -v` 는 `memo_db-data` 볼륨을 지운다. 저장한 메모가 모두 없어지고 되돌릴 수 없다. 시험용 데이터를 비우고 처음부터 다시 만들 때만 쓴다. 데이터를 따로 남기는 방법은 [실습 7장](/posts/docker-volume-backup/)에 있다.
{: .prompt-warning }

* * *

## 7. 옛 형식과 자주 만나는 오류

### 옛 형식으로 적은 파일

- `version: "3.8"` 같은 줄은 지운다. 지금의 Compose 는 이 값을 쓰지 않고, 남아 있으면 `version` 이 obsolete 라는 경고를 낸다
- 하이픈이 든 `docker-compose` 는 1 버전에서 쓰던 명령이고, 1 버전은 지원이 끝났다. 지금은 `docker compose` 로 띄어 쓴다
- 파일 이름이 `docker-compose.yml` 이어도 읽는다. 같은 폴더에 `compose.yaml` 이 있으면 그쪽을 쓴다

### 자주 만나는 오류

뜨지 않으면 아래 순서로 본다. 헬스체크 명령의 출력은 컨테이너의 로그에 섞이지 않고 따로 남으므로 `docker inspect` 로 읽는다.

{% raw %}
```bash
docker compose ps -a                                         # 1. 어느 서비스에서 막혔는지 본다
docker compose logs --tail 20 app                            # 2. 그 서비스가 마지막에 남긴 글을 읽는다
docker inspect -f '{{json .State.Health.Log}}' memo-app-1    # 3. unhealthy 면 헬스체크의 출력을 읽는다
```
{% endraw %}

- `PermissionError: ... '/run/secrets/db_password'` — 비밀값 파일을 앱의 사용자가 읽지 못한다. `chmod 644 secrets/db_password.txt` 뒤에 다시 `up` 한다
- `bind source path does not exist: ... db_password.txt` — 비밀값 파일을 만들지 않았다. 1절의 명령으로 만든다
- `/run/secrets/db_password: No such file or directory` — `db` 에 `secrets: [db_password]` 가 없다. 3절처럼 정의와 서비스 양쪽에 적는다
- `Error: in 18+, these Docker images are configured to store database data in a format ...` — 볼륨을 `/var/lib/postgresql/data` 에 붙였거나, 17 이하에서 쓰던 볼륨이다. 자리를 `/var/lib/postgresql` 로 고친다. 옛 데이터가 들어 있으면 지우지 말고 [실습 7장](/posts/docker-volume-backup/)의 방법으로 옮긴다
- `relation "memo" does not exist` — 처음 뜰 때 `init.sql` 을 읽지 못해 표가 없다. 모두 healthy 인데 요청은 500 이다. 파일 권한을 644 로 고치고 아래 명령으로 표를 만든다
- `password authentication failed for user "memo"` — 데이터베이스가 만들어진 뒤에 비밀번호 파일을 바꿨다. 아래 명령으로 데이터베이스의 비밀번호도 바꾼다
- `not a directory: Are you trying to mount a directory onto a file` — 마운트할 파일이 없어 Docker 가 그 이름의 빈 폴더를 만들었다. 빈 폴더를 지우고 파일을 만든다
- `Bind for 127.0.0.1:8080 failed: port is already allocated` — 다른 컨테이너가 8080 을 쓰고 있다. 그 컨테이너를 멈추거나 `ports` 의 8080 을 다른 숫자로 바꾼다

```bash
# init.sql 을 손으로 한 번 실행한다
docker compose exec db psql -U memo -d memo -f /docker-entrypoint-initdb.d/init.sql

# 데이터베이스에 저장된 비밀번호를 파일의 값으로 바꾼다
docker compose exec db psql -U memo -d memo -c "ALTER ROLE memo PASSWORD '$(cat secrets/db_password.txt)'"
```

두 명령에서 비밀번호를 묻지 않는 것은, 이 이미지가 컨테이너 안에서 오는 접속은 비밀번호 없이 받도록 설정하기 때문이다.

* * *

## 8. 정리

| 질문 | 답 |
| :--- | :--- |
| 앱이 데이터베이스보다 먼저 뜨면 | 헬스체크를 두고 `depends_on` 에 `condition: service_healthy` 를 적는다. 이름만 적으면 준비될 때까지 기다리지 않는다 |
| 헬스체크를 넣은 뒤 뜨는 데 오래 걸리면 | `start_period` 와 `start_interval` 을 함께 적어 시작 직후에는 자주 확인하게 한다 |
| 비밀번호는 어디에 두는가 | 파일로 두고 `secrets` 로 필요한 서비스에만 붙인다. 파일은 644, 폴더는 700 으로 한다 |
| 데이터베이스를 바깥에서 숨기려면 | `ports` 를 적지 않고 `internal` 네트워크에 둔다 |
| 앱을 갱신한 뒤 502 가 계속되면 | Nginx 가 옛 주소로 보내고 있는 것이다. `resolver`, `zone`, `resolve` 를 함께 적는다 |
| `init.sql` 을 고쳐도 그대로인 이유는 | 볼륨이 비어 있을 때 한 번만 실행된다. 이미 만든 데이터베이스에는 SQL 을 직접 실행한다 |
| 내려도 데이터가 남는가 | `down` 은 볼륨을 남기고 `down -v` 는 지운다 |

## 참고 자료

- Docker, [*Compose file reference*](https://docs.docker.com/reference/compose-file/), [*Services*](https://docs.docker.com/reference/compose-file/services/), [*Workload specification*](https://docs.docker.com/reference/compose-file/workload-spec/), [*Networks*](https://docs.docker.com/reference/compose-file/networks/) — `container_name`, `depends_on` 의 조건과 헬스체크, `internal` 네트워크
- Docker, [*Control startup and shutdown order in Compose*](https://docs.docker.com/compose/how-tos/startup-order/) — 짧은 형식과 `service_healthy` 의 차이
- Docker, [*Manage secrets securely in Docker Compose*](https://docs.docker.com/compose/how-tos/use-secrets/), [*Container specification*](https://docs.docker.com/reference/compose-file/container-spec/) — 비밀값의 정의와 서비스에 붙이는 방법, 파일로 둔 비밀값에 `uid` 와 `mode` 가 적용되지 않는 이유, `_FILE` 환경 변수
- Docker, [*Dockerfile reference: HEALTHCHECK*](https://docs.docker.com/reference/dockerfile/#healthcheck) — 확인 간격과 시작 구간의 기본값
- Docker, [*docker compose up*](https://docs.docker.com/reference/cli/docker/compose/up/), [*docker compose down*](https://docs.docker.com/reference/cli/docker/compose/down/) — 다시 만드는 조건, 지우는 범위
- Docker, [*History and development of Docker Compose*](https://docs.docker.com/compose/intro/history/), [*Version and name top-level elements*](https://docs.docker.com/reference/compose-file/version-and-name/) — 버전마다의 명령과 파일 형식, `version` 줄
- Nginx, [*Module ngx_http_upstream_module*](https://nginx.org/en/docs/http/ngx_http_upstream_module.html) — `resolve` 와 `zone`, 지원하는 버전
- Docker Official Images, [*postgres*](https://hub.docker.com/_/postgres), [*redis*](https://hub.docker.com/_/redis) — 초기화 스크립트와 `_FILE` 변수, 볼륨 자리, 비밀번호 없는 접속
- Docker, [*Troubleshoot topics for Docker Desktop*](https://docs.docker.com/desktop/troubleshoot-and-support/troubleshoot/topics/) — Windows 폴더를 붙였을 때 보이는 권한
