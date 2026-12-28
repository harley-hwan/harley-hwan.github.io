---
title: "(Docker 실습) 5. 이미지 만들기 — Dockerfile, 빌드 캐시, 멀티 스테이지, 비밀값, 레지스트리"
description: "Python 웹 앱과 C++ 프로그램을 이미지로 만들어 옮기는 과정을 정리한다 — Dockerfile 의 줄마다 하는 일, .dockerignore, 다시 실행되는 단계를 줄이는 순서, 멀티 스테이지 빌드, 이미지에 남지 않게 비밀값을 넘기는 법, 레지스트리와 파일로 옮기기, 그리고 다른 CPU 용 빌드까지."
date: 2026-12-23 10:00:00 +0900
slug: 'docker-image-build'
categories: [Dev, Docker]
series: docker-practice
series_order: 5
tags: [docker, docker-practice, dockerfile, buildkit, build-cache, multi-stage, build-secret, registry]
---

이번 장에서는 직접 만든 프로그램을 이미지로 묶고, 빌드 시간과 이미지 크기를 줄이고, 다른 서버로 옮기는 과정을 다루겠다. 예제는 둘이다. Python 웹 앱으로 Dockerfile 과 빌드 캐시를 보고, C++ 프로그램으로 멀티 스테이지 빌드를 본다. 버전은 2026년 12월 기준으로 Docker Engine 29.10.2, Compose v5.8.1, Docker Desktop 4.103 이다.

명령은 bash 와 zsh 에 맞춰 적었다. zsh 에서는 먼저 `setopt interactive_comments` 를 실행한다. 이 설정이 꺼져 있으면 `#` 뒤의 설명까지 인자로 읽는다. PowerShell 에서는 줄 끝의 `\` 를 `` ` `` 로 바꾸고, Windows PowerShell 5.1 에서는 `curl` 을 `curl.exe` 로 적는다. `grep`, `printf`, `sha256sum` 은 PowerShell 에 없으므로 이 명령이 나오는 곳은 WSL 의 셸에서 실행한다.

* * *

## 1. 예제 프로젝트

웹 앱은 파일 네 개로 되어 있다. `memo-v1` 폴더를 만들고 아래 내용을 같은 이름으로 저장한다.

```text
memo-v1/
├── app.py
├── requirements.txt
├── Dockerfile
└── .dockerignore
```

`app.py` 는 두 주소에 답한다. `/` 에는 앱이 돌고 있는 컨테이너의 호스트 이름을, `/healthz` 에는 `ok` 를 돌려준다.

```python
import socket

from flask import Flask

app = Flask(__name__)


@app.get("/")
def index():
    return f"hello from {socket.gethostname()}\n"


@app.get("/healthz")
def healthz():
    return "ok\n"
```

`requirements.txt` 에는 필요한 Python 패키지를 적는다. Flask 는 웹 프레임워크고, gunicorn 은 그 앱을 띄워 요청을 받는 서버 프로그램이다.

```text
flask==3.1.*
gunicorn==23.*
```

`3.1.*` 은 3.1 로 시작하는 버전 가운데 가장 새 것을 받으라는 뜻이다. 같은 파일로 빌드해도 언제 빌드했는지에 따라 설치되는 버전이 다를 수 있다. 지금은 Flask 3.1.3 과 gunicorn 23.0.0 이 설치된다. 늘 같은 버전이 필요하면 끝자리까지 적는다.

* * *

## 2. Dockerfile 과 .dockerignore

### Dockerfile

이미지(image)는 프로그램과 그 실행에 필요한 파일을 묶어 둔 것이고, Dockerfile 은 이미지를 만드는 순서를 적은 파일이다. 위에서 아래로 한 단계씩 실행하고, 파일을 바꾸는 단계마다 이미지에 층이 하나 쌓인다. 이 층을 레이어(layer)라 하고, 구조는 [이론 5장](/posts/docker-guide-08-image-basics/)에 있다.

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

| 명령 | 하는 일 |
| :--- | :--- |
| `# syntax=` | 이 파일을 해석할 문법의 버전을 정한다 |
| `FROM` | 바탕이 되는 이미지를 정한다. `slim` 은 Debian 에 Python 실행에 필요한 것만 남긴 이미지라 `curl` 이나 `ps` 가 없다 |
| `RUN` | 빌드하는 동안 명령을 실행하고 바뀐 파일을 이미지에 남긴다 |
| `WORKDIR` | 이후의 명령과 컨테이너가 쓸 폴더를 정한다. 없으면 만든다 |
| `COPY` | 내 PC 의 파일을 이미지로 복사한다 |
| `USER` | 이후의 명령과 컨테이너를 이 사용자로 실행한다 |
| `EXPOSE` | 앱이 쓰는 포트를 적어 둔다. 기록일 뿐이고, 포트를 여는 것은 `docker run -p` 다 |
| `HEALTHCHECK` | 앱이 응답하는지 확인할 명령을 정한다 |
| `CMD` | 컨테이너가 시작할 때 실행할 명령을 정한다 |

`# syntax=` 줄이 있으면 빌드할 때마다 Docker Hub 에 문법의 새 버전을 물어본다. 인터넷이 없는 분리망에서는 이 줄을 빼서 엔진에 들어 있는 것을 쓴다.

그대로 베껴 쓰기 전에 아래 네 가지는 이유를 알아 두는 편이 좋다.

- **`USER app`** — 이 줄이 없으면 앱이 root 로 돈다. 복사한 파일의 주인은 root 이므로 앱은 자기 코드를 읽을 수만 있고 고치지 못한다. UID 를 10001 로 정해 두면 볼륨에 만든 파일의 주인도 늘 같다. UID 가 맞지 않을 때 생기는 문제는 [이론 6장](/posts/docker-storage/)에 있다
- **`--bind 0.0.0.0:8000`** — 컨테이너 안의 `127.0.0.1` 은 그 컨테이너 자신만 가리킨다. `127.0.0.1:8000` 으로 열어 두면 `-p` 로 호스트에 게시(publish)해도 호스트에서 접속할 때 `Connection reset by peer` 가 난다
- **대괄호로 적은 `CMD`** — `CMD gunicorn …` 처럼 적으면 셸이 먼저 뜨고 그 아래에서 gunicorn 이 돈다. 종료 신호를 셸이 받고 넘겨주지 않아 `docker stop` 이 10초씩 걸린다. 자세한 내용은 [실습 4장](/posts/docker-guide-07-container-practice/)에 있다
- **`HEALTHCHECK` 의 시간** — 평소에는 30초마다 한 번 확인한다. 시작한 뒤 30초 동안은 처음 성공할 때까지 1초마다 확인하고 실패해도 세지 않으므로, 앱이 뜨는 대로 정상으로 바뀐다. `slim` 에는 `curl` 이 없어 Python 으로 요청한다

### .dockerignore

`docker build` 에 넘기는 폴더를 빌드 컨텍스트(build context)라 한다. `COPY` 는 이 폴더 안의 파일만 복사할 수 있다. `.dockerignore` 에 적은 이름은 컨텍스트에서 빠진다. 이름은 컨텍스트의 맨 위에서만 찾으므로, 하위 폴더에 있는 것까지 빼려면 `**/.env` 처럼 `**/` 를 앞에 붙인다.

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

`.git` 과 `.venv` 는 크기만 늘리고, `.env` 와 `secrets` 는 이미지에 들어가면 안 되는 값이다. 위의 Dockerfile 은 복사할 파일을 하나씩 적었으므로 지금은 차이가 없지만, `COPY . .` 로 폴더를 통째로 복사하면 차이가 난다. 80 MB 짜리 `.git` 이 있는 폴더를 그렇게 빌드하면 83.91 MB 를 보내 373 MB 짜리 이미지가 된다. `.dockerignore` 를 두면 보내는 양은 329 B, 이미지는 205 MB 다.

* * *

## 3. 검사, 빌드, 실행

### 검사와 빌드

`memo-v1` 폴더에서 실행한다.

```bash
docker build --check .             # 빌드하지 않고 Dockerfile 만 검사한다
docker build -t memo-app:0.1 .     # -t 에 이미지의 이름과 태그를 적는다
docker image ls memo-app
```

```text
Check complete, no warnings found.

IMAGE          ID             DISK USAGE   CONTENT SIZE   EXTRA
memo-app:0.1   29aebf973f6f        205MB           50MB
```

맨 뒤의 점은 현재 폴더를 빌드 컨텍스트로 쓴다는 뜻이다. 빠뜨리면 `requires 1 argument` 라는 오류가 난다. `CONTENT SIZE` 는 레지스트리로 오가는 압축된 크기에 가깝고, `DISK USAGE` 는 압축을 푼 것까지 더한 크기다.

`--check` 는 자주 하는 실수를 잡아 준다. `CMD` 를 대괄호 없이 적으면 아래 경고가 나온다. 검사 없이 빌드해도 출력의 끝에 같은 경고가 붙으므로 마지막 몇 줄은 읽고 넘어간다.

```text
WARNING: JSONArgsRecommended - https://docs.docker.com/go/dockerfile/rule/json-args-recommended/
JSON arguments recommended for CMD to prevent unintended behavior related to OS signals
```

### 실행

{% raw %}
```bash
docker run -d --name memo -p 127.0.0.1:8000:8000 memo-app:0.1
sleep 2                            # 앱이 뜨고 첫 헬스체크가 끝나기를 기다린다
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
curl http://127.0.0.1:8000/
docker exec memo id
docker exec memo touch /app/x
```
{% endraw %}

```text
NAMES     STATUS                   PORTS
memo      Up 2 seconds (healthy)   127.0.0.1:8000->8000/tcp

hello from 2aac22cbca54

uid=10001(app) gid=10001(app) groups=10001(app)

touch: cannot touch '/app/x': Permission denied
```

`(healthy)` 는 헬스체크(healthcheck)를 통과했다는 표시다. 뜨는 중에는 `(health: starting)` 이고, 실패가 이어지면 `(unhealthy)` 로 바뀐다. `unhealthy` 가 되어도 Docker 가 컨테이너를 다시 시작하지는 않는다. 재시작 정책은 프로세스가 끝났을 때만 적용된다.

다 봤으면 멈추고 지운다. gunicorn 이 종료 신호를 바로 받으므로 1초 안에 멈춘다.

```bash
docker stop memo
docker rm memo
```

* * *

## 4. 빌드 캐시

### 다시 실행되는 단계

빌더는 단계마다 결과를 저장해 두고, 다음에 빌드할 때 달라진 것이 없으면 저장한 결과를 그대로 쓴다. 이것을 빌드 캐시라 한다. 한 단계가 달라지면 그 단계부터 아래는 모두 다시 실행한다.

달라졌는지 판단하는 기준은 명령마다 다르다.

- `COPY` 와 `ADD` 는 복사할 파일의 내용과 권한을 본다. 수정 시각만 바뀐 파일은 같은 것으로 친다
- `RUN` 은 적힌 명령만 본다. `pip install` 줄이 그대로면 새 버전이 나왔어도 전에 설치한 결과를 쓴다

소스는 자주 바뀌고 패키지 목록은 가끔 바뀐다. 그래서 `requirements.txt` 를 먼저 복사해 패키지를 설치하고, `app.py` 는 그 아래에서 복사한다.

![소스만 고쳤을 때 다시 실행되는 단계](/assets/img/posts/docker-image-build/fig1-build-cache.svg){: width="860"}
_그림 1. 두 Dockerfile 은 소스를 복사하는 순서가 다르다. 왼쪽은 소스가 설치보다 위에 있어 소스만 고쳐도 패키지를 다시 설치하고, 오른쪽은 소스를 복사하는 단계만 다시 실행한다._

### 소스만 고치고 빌드하기

`app.py` 의 `hello from` 을 `hi from` 으로 고치고, 이미지 이름 뒤에 붙는 태그(tag)를 0.2 로 올려 빌드한다.

```bash
docker build -t memo-app:0.2 .
```

```text
 => CACHED [2/6] RUN useradd --uid 10001 --no-create-home app                          0.0s
 => CACHED [3/6] WORKDIR /app                                                          0.0s
 => CACHED [4/6] COPY requirements.txt .                                               0.0s
 => CACHED [5/6] RUN pip install --no-cache-dir -r requirements.txt                    0.0s
 => [6/6] COPY app.py .                                                                0.1s
```

`CACHED` 가 붙은 단계는 실행하지 않은 것이다. WSL 2 에 설치한 Docker 29.10.2 에서 바탕 이미지를 미리 받아 두고 재면 첫 빌드는 13.8초, 소스만 고친 빌드는 2.1초 걸린다. 패키지가 더 많은 앱에서 그림 1 의 두 순서를 비교하면, 소스만 고쳤을 때 왼쪽은 9.1초, 오른쪽은 1.3초다. PC 와 네트워크에 따라 시간은 달라지지만, 설치할 패키지가 많을수록 차이가 커진다.

### 캐시를 쓰지 않는 빌드

캐시가 남아 있으면 패키지에 보안 수정이 나와도 다시 받지 않는다. 바탕 이미지도 `docker pull` 이나 `docker run` 으로 받아 둔 것이 있으면 새 것이 나왔는지 묻지 않고 그것을 쓴다. 배포할 이미지는 가끔 캐시 없이 새로 빌드한다.

```bash
docker build --pull --no-cache -t memo-app:0.2 .
```

`--no-cache` 는 모든 단계를 다시 실행하고, `--pull` 은 바탕 이미지에 새 것이 있는지 레지스트리에 물어본다. `--no-cache` 만 적으면 바탕 이미지는 전에 받아 둔 것을 쓴다. 쌓인 캐시를 지우는 방법은 [실습 8장](/posts/docker-guide-02-container-cleanup/)에 있다.

### 지운 파일이 이미지에 남는 경우

앞 단계에서 만든 파일을 다음 `RUN` 에서 지우면 컨테이너에서는 보이지 않지만 앞 레이어에 그대로 남아 이미지가 작아지지 않는다. 크기를 비교한 값은 [이론 5장](/posts/docker-guide-08-image-basics/)에 있다. 설치하고 나면 필요 없는 파일은 같은 `RUN` 안에서 지운다. 그래서 Debian 계열 이미지에 패키지를 더할 때 아래처럼 적는다.

```text
RUN apt-get update \
  && apt-get install -y --no-install-recommends curl \
  && rm -rf /var/lib/apt/lists/*
```

* * *

## 5. 멀티 스테이지 빌드

컴파일하는 언어는 빌드할 때 컴파일러가 있어야 하지만 실행할 때는 필요 없다. Dockerfile 하나에 빌드용 단계와 실행용 단계를 따로 두고, 실행에 필요한 파일만 넘기는 것을 멀티 스테이지 빌드라 한다. `memo-v1` 옆에 `hello-cpp` 폴더를 만들고 `main.cpp` 와 `Dockerfile` 을 저장한다.

```cpp
#include <iostream>

int main() {
    std::cout << "hello from a static binary\n";
}
```

```text
FROM alpine:3.25 AS build
RUN apk add --no-cache g++
WORKDIR /src
COPY main.cpp .
RUN g++ -O2 -static -s -o /hello main.cpp

FROM scratch
COPY --from=build /hello /hello
ENTRYPOINT ["/hello"]
```

`FROM` 이 두 번 나온다. 첫 단계에는 `build` 라는 이름을 붙였고, Alpine 에 `g++` 를 설치해 컴파일한다. 둘째 단계는 파일이 하나도 없는 `scratch` 에서 시작해 실행 파일만 가져온다. `-static` 은 필요한 라이브러리를 실행 파일 안에 넣는 옵션이라, 라이브러리가 없는 `scratch` 에서도 실행된다.

![멀티 스테이지 빌드에서 최종 이미지에 들어가는 것](/assets/img/posts/docker-image-build/fig2-multi-stage.svg){: width="860"}
_그림 2. 태그가 붙는 이미지는 마지막 단계다. 컴파일러와 소스는 빌드 단계에 남고, `COPY --from=build` 로 적은 파일만 넘어간다._

```bash
cd ../hello-cpp
docker build -t hello-cpp:1.0 .
docker run --rm hello-cpp:1.0                       # hello from a static binary
docker build --target build -t hello-cpp:build .    # 첫 단계까지만 만든다
docker image ls hello-cpp
```

```text
IMAGE             ID             DISK USAGE   CONTENT SIZE   EXTRA
hello-cpp:1.0     78701ea36f02        1.6MB          439kB
hello-cpp:build   b7550671a1eb        387MB          102MB
```

이미지가 작으면 옮기는 시간이 짧고, 들어 있는 프로그램이 적어 챙길 보안 수정도 적다. 프로그램이 빨라지지는 않는다.

`scratch` 로 만든 이미지에는 셸도 없어서 `docker run --entrypoint sh` 로 셸을 열려고 하면 `executable file not found in $PATH` 가 나온다. 안을 봐야 하면 `docker run --rm -it hello-cpp:build sh` 로 빌드 단계를 연다. 공유 라이브러리를 쓰는 프로그램이면 마지막 단계를 `scratch` 대신 작은 배포판 이미지로 두고 라이브러리를 함께 설치한다. 이때 빌드 단계와 같은 배포판을 쓴다. Alpine 과 Debian 은 C 라이브러리가 달라서, Alpine 에서 동적으로 링크한 실행 파일을 Debian 이미지에 넣으면 파일이 있는데도 `no such file or directory` 로 끝난다.

C# 프로그램도 같은 방법으로 만든다. 빌드 단계는 `mcr.microsoft.com/dotnet/sdk:10.0` 에서 `dotnet publish` 를 실행하고, 실행 단계는 콘솔 프로그램이면 `mcr.microsoft.com/dotnet/runtime:10.0`, ASP.NET Core 웹 앱이면 `mcr.microsoft.com/dotnet/aspnet:10.0` 을 바탕으로 한다. 웹 앱은 기본으로 8080 포트를 연다. Windows 에서 쓰던 프로그램 가운데 Linux 컨테이너에 넣을 수 있는 것은 [이론 2장](/posts/docker-guide-04-server-operation-types/)에 있다.

* * *

## 6. 빌드에 쓰는 비밀값

### ARG 로 넘기면 남는 것

사내 패키지 저장소의 토큰처럼 빌드할 때만 쓰는 비밀값(secret)이 있다. 이런 값을 `ARG` 나 `ENV` 로 넘기면 이미지에 그대로 남는다. `memo-v1` 폴더로 돌아와 아래 내용을 `Dockerfile.arg` 로 저장하고 빌드한다.

```text
FROM alpine:3.25
ARG TOKEN
RUN echo "use $TOKEN" > /dev/null
```

{% raw %}
```bash
cd ../memo-v1
docker build -f Dockerfile.arg --build-arg TOKEN=s3cr3t -t arg-test:1 .
docker history --no-trunc --format '{{.CreatedBy}}' arg-test:1 | grep TOKEN
```
{% endraw %}

```text
RUN |1 TOKEN=s3cr3t /bin/sh -c echo "use $TOKEN" > /dev/null # buildkit
ARG TOKEN=s3cr3t
```

이미지를 받은 사람은 누구나 이 명령으로 값을 읽는다. 빌드할 때 나온 `SecretsUsedInArgOrEnv` 경고가 이 위험을 알려 준다. 토큰 파일을 `COPY` 로 넣었다가 다음 `RUN` 에서 지우는 방법도 앞 레이어에 파일이 남으므로 마찬가지다.

### 비밀값 마운트

**빌드에 쓰는 비밀값은 `--secret` 으로 넘긴다.** 그 값이 필요한 `RUN` 한 단계에서만 파일로 보이고 이미지에는 들어가지 않는다. 아래 내용을 `Dockerfile.secret` 으로 저장한다.

```text
FROM alpine:3.25
RUN --mount=type=secret,id=token,required=true wc -c < /run/secrets/token
RUN ls /run/secrets || true
```

```bash
mkdir secrets
printf 's3cr3t' > secrets/token.txt
docker build --no-cache --progress plain -f Dockerfile.secret \
  --secret id=token,src=secrets/token.txt -t secret-test:1 .
```

```text
#5 [stage-0 2/3] RUN --mount=type=secret,id=token,required=true wc -c < /run/secrets/token
#5 0.274 6
...
#6 [stage-0 3/3] RUN ls /run/secrets || true
#6 0.273 ls: /run/secrets: No such file or directory
```

첫 `RUN` 은 여섯 글자짜리 파일을 읽었고, 다음 `RUN` 에서는 파일이 없다. `docker history` 에도 명령만 남는다. `required=true` 를 빼면 `--secret` 을 빠뜨렸을 때 빌더가 알려 주지 않고 값이 없는 채로 명령을 실행하므로 붙여 둔다. 명령이 비밀값을 화면에 찍거나 다른 파일로 옮겨 적으면 그것까지 막아 주지는 않는다.

환경 변수로 값을 받는 프로그램에는 `env=` 로 넘긴다. pip 은 `PIP_INDEX_URL` 에 적힌 주소에서 패키지를 받으므로, 토큰이 든 사내 저장소 주소를 이렇게 넣는다.

```text
RUN --mount=type=secret,id=pip_index,env=PIP_INDEX_URL,required=true \
  pip install --no-cache-dir -r requirements.txt
```

사내 저장소를 쓴다면 `memo-v1/Dockerfile` 의 설치 줄을 위와 같이 바꾸고, 셸의 환경 변수 `PIP_INDEX_URL` 에 주소를 넣은 다음 빌드한다.

```bash
docker build --secret id=pip_index,env=PIP_INDEX_URL -t memo-app:0.3 .
```

비밀값의 내용은 캐시를 판단할 때 보지 않는다. 값을 바꾼 뒤 다시 받아야 하면 `--no-cache` 를 붙인다.

시험이 끝나면 만든 파일과 이미지를 지운다.

```bash
rm -r Dockerfile.arg Dockerfile.secret secrets
docker image rm arg-test:1 secret-test:1
```

* * *

## 7. 태그와 레지스트리

### 시험용 레지스트리

레지스트리(registry)는 이미지를 보관하고 내주는 서버다. 레지스트리 프로그램도 이미지로 나와 있어서 내 PC 에 하나 띄워 연습할 수 있다.

```bash
docker run -d --name registry -p 127.0.0.1:5000:5000 \
  -v registry-data:/var/lib/registry registry:3
docker image tag memo-app:0.2 localhost:5000/memo-app:0.2
docker push localhost:5000/memo-app:0.2
curl http://127.0.0.1:5000/v2/_catalog              # {"repositories":["memo-app"]}
```

`docker push` 는 이미지 이름의 앞부분을 보고 보낼 곳을 정한다. `localhost:5000/` 으로 시작하면 그 주소로 보내고, 주소가 없으면 Docker Hub 로 보낸다. `docker image tag` 는 이미지를 복사하지 않고 같은 이미지에 이름을 하나 더 붙인다.

레지스트리에 이미 있는 레이어는 다시 보내지 않는다. 0.1 을 이어서 올리면 달라진 것만 올라간다.

```bash
docker image tag memo-app:0.1 localhost:5000/memo-app:0.1
docker push localhost:5000/memo-app:0.1
```

```text
a3b198952726: Layer already exists
...
dc31bc545da1: Pushed
28a9ddd54bb8: Pushed
0.1: digest: sha256:29aebf973f6fa4754a069dc13a3b70199173258d67b5a2bb600a75c1a4867432 size: 856
```

### 태그와 다이제스트

태그는 다른 이미지로 옮겨 갈 수 있다. 같은 `0.1` 로 내용이 다른 이미지를 올리면, 그 뒤에 `0.1` 을 받는 서버는 새 내용을 받는다. **배포에 쓴 버전 태그에는 다른 내용을 다시 올리지 않는다.** 고친 것은 번호를 올려 새 태그로 올린다.

정확히 어떤 이미지인지 정해 두려면 다이제스트(digest)로 적는다. 이미지의 내용으로 계산한 값이라 내용이 바뀌면 값도 바뀐다. 이미지를 올릴 때 `docker push` 의 마지막 줄에 나온 값을 태그 자리에 넣는다.

```bash
docker pull localhost:5000/memo-app@sha256:29aebf973f6fa4754a069dc13a3b70199173258d67b5a2bb600a75c1a4867432
```

### 로그인과 push

사내 레지스트리와 Docker Hub 에는 로그인한 뒤에 올린다. 아래의 `registry.example.com/team` 은 쓰는 레지스트리의 주소로 바꾼다.

```bash
docker login registry.example.com
docker image tag memo-app:0.2 registry.example.com/team/memo-app:0.2
docker push registry.example.com/team/memo-app:0.2
```

로그인하지 않고 올리면 `push access denied` 로 시작하는 오류가 나온다. 주소 없이 `docker login` 만 치면 Docker Hub 에 로그인하는데, 화면에 나온 코드를 브라우저에 입력하는 방식이다. 스크립트에서는 비밀번호를 명령줄에 적지 않고 표준 입력으로 넘긴다.

```bash
printf '%s' "$REGISTRY_TOKEN" | docker login registry.example.com -u deploy --password-stdin
```

- **로그인 정보가 저장되는 곳** — Docker Desktop 은 운영체제의 자격 증명 저장소에 넣는다. Linux 서버에서 따로 설정하지 않으면 `~/.docker/config.json` 에 base64 로 적힌다. base64 는 암호화가 아니라서 파일을 읽을 수 있으면 비밀번호도 알 수 있다. 함께 쓰는 서버에서는 작업이 끝나면 `docker logout registry.example.com` 으로 지운다
- **사내 인증서** — 레지스트리의 HTTPS 인증서를 사내 CA 로 서명했다면, Linux 서버에서는 CA 인증서를 `/etc/docker/certs.d/registry.example.com/ca.crt` 에 둔다. 주소에 포트가 있으면 폴더 이름도 `registry.example.com:5000` 처럼 적는다. 시험용 레지스트리가 HTTP 로 되는 것은 Docker 가 `localhost` 를 예외로 두기 때문이다. 엔진 설정에 `insecure-registries` 를 적어 두었다면 29.10.0 부터는 이 예외가 없어지므로 `localhost:5000` 도 함께 적는다. 이 설정은 [실습 3장](/posts/docker-engine-config/)에 있다

### 파일로 옮기기

레지스트리에 접속할 수 없는 분리망 서버에는 이미지를 파일로 옮긴다.

```bash
docker image save -o memo-app-0.2.tar memo-app:0.2
sha256sum memo-app-0.2.tar > memo-app-0.2.tar.sha256
```

두 파일을 서버로 옮긴 뒤, 파일이 깨지지 않았는지 보고 불러온다.

```bash
sha256sum -c memo-app-0.2.tar.sha256        # memo-app-0.2.tar: OK
docker image load -i memo-app-0.2.tar       # Loaded image: memo-app:0.2
```

파일에는 바탕 이미지의 레이어까지 들어 있으므로 서버에 `python:3.14-slim` 이 없어도 된다. 이 예제의 파일은 50 MB 로 `CONTENT SIZE` 와 같다. 레이어가 이미 압축되어 있어 gzip 으로 한 번 더 묶어도 거의 줄지 않는다. 이전 버전에서 업그레이드한 엔진은 레이어를 압축하지 않은 채로 저장하므로 gzip 으로 묶어 옮긴다. 분리망 안에 레지스트리가 있으면 불러온 이미지에 그 주소로 태그를 붙여 올린다. Windows PowerShell 5.1 에서 `>` 로 저장하면 파일이 깨지므로 `-o` 를 쓴다.

* * *

## 8. 다른 CPU 용 이미지

이미지에는 특정 CPU 용 실행 파일이 들어 있다. 따로 정하지 않으면 빌드한 컴퓨터와 같은 종류로 만들어진다. Apple silicon Mac 에서 그대로 빌드하면 arm64 이미지가 된다. 이것을 레지스트리에 올려 amd64 서버에서 받으면 `no matching manifest` 로 멈추고, 파일로 옮겨 실행하면 `exec format error` 로 끝난다. 서버의 CPU 를 보고 그에 맞춰 빌드한다.

{% raw %}
```bash
docker version -f '{{.Server.Os}}/{{.Server.Arch}}'     # 서버에서 실행한다. linux/amd64
docker build --platform linux/amd64 -t memo-app:0.4 .
```
{% endraw %}

다른 CPU 용으로 빌드할 때도 `RUN` 단계는 그 CPU 의 명령을 실행해야 한다. 이때 다른 CPU 의 명령을 빌드하는 컴퓨터의 CPU 에 맞게 바꿔 실행해 주는 프로그램이 QEMU 다. Docker Desktop 에는 들어 있다. Linux 에 설치한 엔진에는 없을 수 있고, 그러면 첫 `RUN` 에서 `exec /bin/sh: exec format error` 로 멈춘다. 빌더가 지원하는 종류는 `Platforms` 줄에 나온다.

```bash
docker buildx inspect | grep Platforms      # 대상 CPU 가 있는지 본다
docker run --privileged --rm tonistiigi/binfmt --install all    # 없을 때만. 호스트 커널에 QEMU 를 등록한다
```

이 등록은 호스트를 재부팅하면 없어지므로 그때 다시 실행한다.

두 종류를 함께 빌드해 올리면 태그 하나에 묶이고, 받는 쪽은 자기 CPU 에 맞는 것을 받는다. 29 버전을 새로 설치해 containerd 이미지 저장소를 쓰는 엔진에서는 아래 명령이 그대로 된다.

```bash
docker build --platform linux/amd64,linux/arm64 \
  -t registry.example.com/team/memo-app:0.4 --push .
```

이전 버전에서 업그레이드한 엔진은 예전 저장소를 써서 이 명령이 되지 않는다. `docker buildx create --driver docker-container --bootstrap --use` 로 빌더를 따로 만들고, 위의 `docker build` 를 `docker buildx build` 로 바꿔 실행한다. `docker build` 는 새로 만든 빌더가 아니라 엔진에 든 빌더를 쓰기 때문이다.

QEMU 로 실행하는 단계는 원래 속도보다 느리고, 컴파일처럼 CPU 를 많이 쓰는 단계에서 특히 느리다. Go 처럼 다른 CPU 용으로 컴파일하기 쉬운 언어는 빌드 단계를 `FROM --platform=$BUILDPLATFORM` 으로 적어 내 PC 의 CPU 로 컴파일하고, `TARGETARCH` 변수로 결과물의 종류를 정한다. 여러 종류가 태그 하나에 묶이는 구조는 [이론 5장](/posts/docker-guide-08-image-basics/)에 있다.

연습이 끝나면 시험용 레지스트리를 지운다. 볼륨까지 지우면 올려 둔 이미지도 없어진다.

```bash
docker rm -f registry
docker volume rm registry-data
```

* * *

## 9. 정리

| 질문 | 답 |
| :--- | :--- |
| 소스만 고쳤는데 패키지를 다시 설치하는 이유는 | 소스를 복사하는 줄이 설치보다 위에 있다. 패키지 목록을 먼저 복사해 설치하고 소스는 그 아래에서 복사한다 |
| 이미지를 작게 만들려면 | 다음 `RUN` 에서 지운 파일은 앞 레이어에 남는다. 한 `RUN` 안에서 지우고, 컴파일러는 멀티 스테이지로 떼어 낸다 |
| 빌드에 토큰이 필요하면 | `ARG` 대신 `RUN --mount=type=secret` 과 `--secret` 으로 넘긴다 |
| 포트를 게시했는데 접속이 끊기면 | 앱이 컨테이너 안의 `127.0.0.1` 로 온 접속만 받고 있는 것이다. 여는 주소를 `0.0.0.0` 으로 바꾼다 |
| 보안 수정을 받으려면 | `docker build --pull --no-cache` 로 가끔 새로 빌드한다 |
| 정확히 같은 이미지를 배포하려면 | 태그 대신 다이제스트를 적는다 |
| 인터넷이 없는 서버로 옮기려면 | `docker image save -o` 로 저장하고 `docker image load -i` 로 불러온다 |
| 서버에서 `no matching manifest` 나 `exec format error` 가 나면 | 이미지와 서버의 CPU 가 다른 것이다. `--platform linux/amd64` 처럼 서버에 맞춰 빌드한다 |

## 참고 자료

- Docker, [*Dockerfile reference*](https://docs.docker.com/reference/dockerfile/) — 명령별 뜻, 헬스체크 옵션과 기본값, 비밀값 마운트
- Docker, [*Building best practices*](https://docs.docker.com/build/building/best-practices/) — `--pull` 과 `--no-cache`, `apt-get` 을 한 `RUN` 에 적는 이유
- Docker, [*Build context*](https://docs.docker.com/build/concepts/context/), [*Checking your build configuration*](https://docs.docker.com/build/checks/) — `.dockerignore`, 빌드 검사
- Docker, [*Build cache invalidation*](https://docs.docker.com/build/cache/invalidation/) — 단계마다 캐시를 판단하는 기준
- Docker, [*Multi-stage builds*](https://docs.docker.com/build/building/multi-stage/), [*Multi-platform builds*](https://docs.docker.com/build/building/multi-platform/), [*Builders*](https://docs.docker.com/build/builders/) — 단계 나누기, QEMU 와 교차 컴파일, 빌더를 따로 만들 때
- Docker, [*containerd image store with Docker Engine*](https://docs.docker.com/engine/storage/containerd/) — 새로 설치한 엔진과 이전 버전에서 올린 엔진의 이미지 저장소
- .NET, [*dotnet-docker/README.sdk.md*](https://github.com/dotnet/dotnet-docker/blob/main/README.sdk.md), [*README.runtime.md*](https://github.com/dotnet/dotnet-docker/blob/main/README.runtime.md), [*README.aspnet.md*](https://github.com/dotnet/dotnet-docker/blob/main/README.aspnet.md) — C# 프로그램의 빌드와 실행에 쓰는 이미지, 웹 앱의 기본 포트
- Docker, [*Build secrets*](https://docs.docker.com/build/building/secrets/) — 빌드에 비밀값을 넘기는 방법
- Docker, [*docker login*](https://docs.docker.com/reference/cli/docker/login/), [*docker image save*](https://docs.docker.com/reference/cli/docker/image/save/) — 로그인 정보가 저장되는 곳, 이미지를 파일로 옮기기
- CNCF Distribution, [*Deploying a registry server*](https://distribution.github.io/distribution/about/deploying/) — 레지스트리 운영과 인증서
