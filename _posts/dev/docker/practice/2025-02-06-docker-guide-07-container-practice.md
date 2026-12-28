---
title: "(Docker 실습) 4. Nginx 컨테이너 — 실행, 접속, 로그, 설정 교체, 자원 제한, 종료"
description: "Nginx 컨테이너 하나를 띄워서 지울 때까지 쓰는 명령을 순서대로 정리한다 — 포트와 주소 지정, 상태와 로그 확인, 컨테이너 안에서 명령 실행, 폴더 마운트와 설정 교체, 메모리·CPU 제한과 재시작 정책, 종료 신호와 10초, 그리고 뜨지 않을 때 보는 종료 코드와 오류 메시지까지."
date: 2025-02-06 10:00:00 +0900
slug: 'docker-guide-07-container-practice'
categories: [Dev, Docker]
series: docker-practice
series_order: 4
tags: [docker, docker-practice, nginx, container, docker-run, bind-mount, restart-policy, exit-code]
---

이번 장에서는 Nginx 컨테이너 하나를 띄우고, 접속하고, 로그를 읽고, 설정을 바꾸고, 자원을 제한하고, 멈추고 지우는 과정을 다루겠다. 이름은 `web`, 주소는 `127.0.0.1:8080` 으로 처음부터 끝까지 같은 것을 쓴다. 컨테이너가 뜨지 않을 때 확인하는 순서와 종료 코드, 자주 나오는 오류는 7절에 모아 두었다. 버전은 2026년 12월 기준으로 Docker Engine 29.10.2, Compose v5.8.1, Docker Desktop 4.103 이다.

명령은 bash 와 zsh 에 맞춰 적었다. zsh 에서는 먼저 `setopt interactive_comments` 를 실행한다. 이 설정이 꺼져 있으면 `#` 뒤의 설명까지 인자로 읽는다. PowerShell 에서는 줄 끝의 `\` 를 `` ` `` 로 바꾼다. Windows PowerShell 5.1 에서는 `curl` 을 `curl.exe` 로 적고, `>` 로 만든 파일이 UTF-16 으로 저장되므로 파일은 편집기로 만든다. 셸마다 다른 경로 표기는 [실습 1장](/posts/docker-guide-01-installation-setup/)에 있다.

* * *

## 1. 실행

### 포그라운드로 실행

이미지(image)는 프로그램과 그 실행에 필요한 파일을 묶어 둔 것이고, 컨테이너(container)는 그 파일로 띄운 격리된 프로세스다. `docker run` 은 이미지로 컨테이너를 만들고 바로 시작한다. 이미지가 PC 에 없으면 레지스트리(registry)에서 먼저 받아 온다. 레지스트리는 이미지를 보관하고 내주는 서버다.

```bash
docker run --rm --name web -p 127.0.0.1:8080:80 nginx:1.31-alpine
```

이대로 치면 컨테이너가 터미널을 차지하고 Nginx 의 로그가 화면에 이어진다. 이것을 포그라운드 실행이라 한다. 브라우저에서 `http://127.0.0.1:8080` 을 열면 Nginx 의 첫 페이지가 나오고 터미널에는 접속 기록이 찍힌다. `Ctrl+C` 를 누르면 Nginx 가 종료 신호(signal)를 받아 끝난다. 컨테이너는 안에서 돌던 주 프로세스가 끝나면 함께 멈춘다. 여기서는 `--rm` 을 붙였으므로 멈춘 다음 바로 지워진다.

### 백그라운드로 실행

서버는 `-d` 를 붙여 백그라운드로 띄운다. 컨테이너 ID 만 찍고 바로 프롬프트로 돌아온다. 아래에서는 이 `web` 을 계속 쓴다.

```bash
docker run -d --name web -p 127.0.0.1:8080:80 nginx:1.31-alpine
```

이미지 이름에는 `1.31-alpine` 처럼 버전이 드러나는 태그(tag)를 붙인다. 뒤의 `alpine` 은 크기가 작은 배포판인 Alpine Linux 로 만든 이미지라는 표시다. 태그를 빼면 `latest` 로 읽어서, 이미지를 언제 받았는지에 따라 다른 버전이 뜬다. 태그가 어떻게 다른 이미지로 옮겨 가는지는 [이론 5장](/posts/docker-guide-08-image-basics/)에 있다.

자주 쓰는 옵션을 모으면 아래와 같다. 옵션은 모두 이미지 이름보다 앞에 적는다. 이미지 이름 뒤에 적은 것은 컨테이너 안에서 실행할 명령으로 읽힌다.

| 옵션 | 하는 일 |
| :--- | :--- |
| `-d` | 백그라운드로 실행한다 |
| `--name web` | 이름을 정한다. 적지 않으면 임의의 이름이 붙는다 |
| `-p 주소:호스트포트:컨테이너포트` | 컨테이너의 포트를 호스트에 연다 |
| `--rm` | 끝나면 컨테이너를 지운다. 한 번 쓰고 버릴 때 붙인다 |
| `-it` | 키보드 입력과 터미널을 이어 준다. 셸을 열 때 쓴다 |
| `-e 이름=값` | 환경 변수를 넘긴다 (4절) |
| `--mount` | 호스트의 폴더나 볼륨을 붙인다 (4절) |
| `--memory`, `--cpus` | 메모리와 CPU 를 제한한다 (5절) |
| `--restart` | 끝났을 때 다시 시작할지 정한다 (5절) |

### 포트 게시

컨테이너는 자기 네트워크를 따로 쓴다. Nginx 가 연 80번은 컨테이너 안의 포트라서, 호스트의 주소로 접속하려면 호스트의 포트와 이어 주어야 한다. 이것을 포트 게시(publish)라 하고 `-p` 로 적는다. 왼쪽이 호스트, 오른쪽이 컨테이너다.

![포트 표기와 접속할 수 있는 범위](/assets/img/posts/docker-guide-07-container-practice/fig1-port-publish.svg){: width="860"}
_그림 1. `-p` 의 앞 두 칸은 호스트의 주소와 포트, 마지막 칸은 컨테이너의 포트다. 주소를 127.0.0.1 로 적으면 같은 PC 에서만 닿고, 주소를 빼면 다른 PC 에서도 닿는다._

주소를 빼고 `-p 8080:80` 으로 적으면 호스트의 모든 주소에서 열려, 같은 망의 다른 PC 도 접속할 수 있다. Linux 서버에서 ufw 로 막아 둔 포트도 이렇게 게시하면 열린다. 이유는 [이론 7장](/posts/docker-network/)에 있다. **다른 PC 에 공개할 서비스가 아니면 `127.0.0.1` 을 앞에 적는다.** 호스트의 80번은 이미 다른 웹 서버가 쓰고 있을 수 있어 8080 으로 잡았다. 8080 도 쓰고 있으면 가운데 숫자만 바꾼다.

* * *

## 2. 상태와 로그

### 목록과 접속

```bash
docker ps                        # 실행 중인 컨테이너
docker ps -a                     # 멈춘 컨테이너까지
curl -I http://127.0.0.1:8080    # 응답의 첫 줄과 헤더만 본다
```

`curl -I` 의 첫 줄이 `HTTP/1.1 200 OK` 면 접속된 것이다. `docker run -d` 는 Nginx 가 포트를 열기 전에 끝나므로, 곧바로 요청하면 `Connection reset by peer` 가 나올 수 있다. 1초쯤 뒤에 다시 치면 된다. 아래에서 `docker run` 과 `curl` 사이에 `sleep 1` 을 넣은 것은 이 때문이다.

`docker ps` 는 열이 많아 좁은 창에서는 줄이 접힌다. 필요한 열만 고르려면 `--format` 을 쓴다.

{% raw %}
```bash
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
```
{% endraw %}

```text
NAMES     IMAGE               STATUS        PORTS
web       nginx:1.31-alpine   Up 1 second   127.0.0.1:8080->80/tcp
```

STATUS 의 `Up` 은 실행 중이라는 뜻이고, 끝난 컨테이너는 `Exited (0)` 처럼 괄호 안에 종료 코드가 나온다. PORTS 에 `0.0.0.0:8080->80/tcp` 가 보이면 모든 주소에 열려 있는 것이다.

### 로그

```bash
docker logs web                  # 처음부터 전부
docker logs --tail 20 web        # 마지막 20줄
docker logs --since 10m web      # 최근 10분
docker logs -f web               # 새로 찍히는 줄을 따라간다
```

`-f` 로 따라가다가 `Ctrl+C` 를 누르면 로그 보기만 끝나고 컨테이너는 계속 돈다.

`docker logs` 는 컨테이너의 주 프로세스가 표준 출력과 표준 에러로 내보낸 내용을 보여 준다. 컨테이너 안의 로그 파일은 읽지 않는다. 공식 Nginx 이미지는 `access.log` 와 `error.log` 를 표준 출력과 표준 에러에 연결해 두었기 때문에 접속 기록이 여기에 보인다. 직접 만든 프로그램도 로그를 파일 대신 표준 출력으로 내보내면 같은 명령으로 볼 수 있다. Python 은 터미널이 아닌 곳에 쓸 때 출력을 모아 두었다가 늦게 내보내므로, `-e PYTHONUNBUFFERED=1` 을 주어야 바로 보인다. Nginx 의 오류 로그는 표준 에러로 나오므로 `grep` 으로 거를 때는 `docker logs web 2>&1 | grep error` 처럼 두 출력을 합친다.

로그가 쌓이는 크기를 제한하는 설정은 [실습 3장](/posts/docker-engine-config/)에 있다.

### 프로세스와 사용량

{% raw %}
```bash
docker top web                   # 컨테이너 안의 프로세스
docker stats --no-stream web     # CPU 와 메모리 사용량을 한 번만
docker port web                  # 게시한 포트
docker inspect web               # 설정과 상태 전부 (JSON)
docker inspect -f '{{.State.Status}} {{.RestartCount}}' web    # 필요한 값만
```
{% endraw %}

`docker stats` 에서는 `MEM USAGE / LIMIT` 를 본다. 한도를 정하지 않은 컨테이너는 LIMIT 자리에 호스트의 메모리 전체가 나온다. Docker Desktop 이면 엔진이 도는 Linux 가상 머신의 메모리다.

* * *

## 3. 컨테이너 안에서 명령 실행

`docker exec` 는 실행 중인 컨테이너 안에서 명령을 하나 더 실행한다. `-it` 를 붙여 셸을 열면 안을 돌아다니며 볼 수 있고, `exit` 로 나와도 컨테이너는 그대로 돈다. Alpine 이미지에는 `bash` 가 없으므로 `sh` 를 쓴다.

```bash
docker exec web nginx -v                               # nginx version: nginx/1.31.11
docker exec web cat /etc/nginx/conf.d/default.conf     # 서버 설정을 본다
docker exec -it web sh                                 # 셸을 연다. 나올 때는 exit
```

### 고친 파일이 남는 범위

안에서 첫 페이지를 고치면 바로 반영된다.

```bash
docker exec web sh -c "echo edited > /usr/share/nginx/html/index.html"
curl http://127.0.0.1:8080       # edited
docker diff web                  # 이미지와 달라진 파일
```

```text
C /usr/share/nginx/html
C /usr/share/nginx/html/index.html
```

`docker diff` 의 출력에서 방금 고친 파일과 그 폴더만 옮겼다. 앞의 `C` 는 바뀐 것, `A` 는 새로 생긴 것이고, Nginx 가 시작하면서 만든 파일도 함께 나온다.

고친 파일은 이미지가 아니라 쓰기 레이어(writable layer)에 들어간다. 컨테이너마다 이미지 위에 하나씩 얹는 저장 공간이다. `docker stop` 과 `docker start` 를 거쳐도 남지만, 컨테이너를 지우면 함께 없어진다. 지우고 다시 만들면 원래 페이지가 나온다.

```bash
docker rm -f web                 # 실행 중이어도 지운다
docker run -d --name web -p 127.0.0.1:8080:80 nginx:1.31-alpine
sleep 1
curl http://127.0.0.1:8080       # 다시 Welcome to nginx! 페이지다
```

안에서 고치는 것은 잠깐 시험할 때만 쓴다. 남겨야 할 내용은 이미지에 넣거나 호스트의 폴더를 붙인다. 이미지에 넣는 방법은 [실습 5장](/posts/docker-image-build/)에 있다.

* * *

## 4. 내용과 설정 바꾸기

### 호스트의 폴더 붙이기

호스트의 폴더를 컨테이너 안의 정해진 경로에 그대로 보이게 하는 것을 바인드 마운트(bind mount)라 한다. 처음부터 새로 쓰지 않고, 이미지에 든 파일을 `docker cp` 로 꺼내 고친다.

```bash
mkdir web-demo
cd web-demo
docker cp web:/usr/share/nginx/html ./html       # 이미지에 든 페이지
docker cp web:/etc/nginx/conf.d ./conf.d         # 이미지에 든 서버 설정
echo '<h1>from host</h1>' > html/index.html      # 편집기로 고쳐도 된다
```

이미 만든 컨테이너의 설정 가운데 `docker update` 로 바꿀 수 있는 것은 자원 한도와 재시작 정책이다. **포트, 마운트, 환경 변수는 컨테이너를 만들 때 정해지므로 바꾸려면 지우고 다시 만든다.**

```bash
docker rm -f web
docker run -d --name web -p 127.0.0.1:8080:80 \
  -e TZ=Asia/Seoul \
  --mount "type=bind,src=$PWD/html,dst=/usr/share/nginx/html,readonly" \
  --mount "type=bind,src=$PWD/conf.d,dst=/etc/nginx/conf.d,readonly" \
  nginx:1.31-alpine
sleep 1
curl http://127.0.0.1:8080       # <h1>from host</h1>
```

- `src` 는 호스트의 폴더, `dst` 는 컨테이너 안의 경로다. `$PWD` 는 현재 폴더의 전체 경로로 바뀐다
- `readonly` 를 붙이면 컨테이너 안에서 이 폴더를 고칠 수 없다. 읽기만 하는 파일에는 붙여 둔다. 시작할 때 `can not modify /etc/nginx/conf.d/default.conf` 라는 줄이 로그에 찍히는데, 시작 스크립트가 IPv6 설정을 넣으려다 그만둔 것이라 그대로 두어도 된다
- `-e TZ=Asia/Seoul` 은 로그의 시각을 UTC 에서 한국 시간으로 바꾼다. 시간대 자료가 든 이미지에서만 통하고, 이 이미지에는 들어 있다
- 같은 내용을 `-v "$PWD/html:/usr/share/nginx/html:ro"` 로도 적는다. 호스트 경로를 잘못 적었을 때 `-v` 는 그 자리에 빈 폴더를 만들고 넘어가지만 `--mount` 는 오류를 낸다. 오타를 바로 알 수 있어 `--mount` 로 적었다

이제 호스트에서 `html/index.html` 을 고치고 새로 고침을 하면 바뀐 내용이 보인다. 컨테이너를 다시 띄우지 않아도 된다.

### 설정을 고치고 적용하기

페이지와 달리 서버 설정은 Nginx 가 시작할 때 읽는다. 파일을 고친 뒤 다시 읽으라고 알려야 한다. `conf.d/default.conf` 를 아래 내용으로 바꾼다. 서버가 살아 있는지 확인하는 `/healthz` 주소를 더한 것이다.

```text
server {
    listen       80;
    server_name  localhost;

    location / {
        root   /usr/share/nginx/html;
        index  index.html;
    }

    location = /healthz {
        default_type text/plain;
        return 200 "ok\n";
    }
}
```

```bash
docker exec web nginx -t                 # 설정 파일의 문법을 검사한다
docker exec web nginx -s reload          # 처리 중인 요청을 끊지 않고 설정을 다시 읽는다
sleep 1
curl http://127.0.0.1:8080/healthz       # ok
```

`nginx -s reload` 는 다시 읽으라는 신호만 보내고 끝난다. 곧바로 요청하면 아직 이전 설정으로 답해서 404 가 나올 수 있다.

문법이 틀리면 `nginx -t` 가 파일 이름과 줄 번호를 알려 준다.

```text
nginx: [emerg] unexpected "}" in /etc/nginx/conf.d/default.conf:13
nginx: configuration file /etc/nginx/nginx.conf test failed
```

이 상태에서 `reload` 를 해도 Nginx 는 같은 오류를 내고 이전 설정으로 계속 돈다. 하지만 컨테이너를 다시 시작하면 그때는 뜨지 못한다. 서버가 돌고 있어도 설정 파일은 잘못되어 있을 수 있으므로, 고칠 때마다 `nginx -t` 를 먼저 돌린다.

### 파일 하나만 마운트할 때

폴더 대신 설정 파일 하나만 마운트할 수도 있다. 이때는 호스트에서 파일을 고쳐도 컨테이너에 옛 내용이 그대로 보일 수 있다. 바인드 마운트가 이름이 아니라 파일 자체를 가리키기 때문이다. `sed -i` 와 일부 편집기는 새 파일을 만들어 원래 이름을 붙이는 방식으로 저장하는데, 그러면 컨테이너는 옛 파일을 계속 본다. 폴더를 마운트하면 이런 일이 없다. 파일 하나를 마운트했다면 고친 뒤 `docker restart` 로 다시 연결한다.

* * *

## 5. 자원 제한과 재시작 정책

### 메모리와 CPU

제한을 적지 않은 컨테이너는 호스트의 메모리와 CPU 를 다 쓸 수 있다. 실행 중인 컨테이너에는 `docker update` 로 한도를 건다. 같은 옵션을 `docker run` 에 적으면 처음부터 걸린다.

```bash
docker update --memory 128m --memory-swap 128m --cpus 0.5 web
docker stats --no-stream web
```

```text
CONTAINER ID   NAME   CPU %   MEM USAGE / LIMIT   MEM %   NET I/O       BLOCK I/O   PIDS
a99a6b34f9c6   web    0.00%   8.355MiB / 128MiB   6.53%   426B / 126B   0B / 0B     9
```

`--memory` 는 쓸 수 있는 메모리고, `--memory-swap` 은 메모리와 스왑을 더한 값이다. 스왑은 메모리가 모자랄 때 디스크를 메모리처럼 쓰는 공간이다. 두 값을 같게 적으면 스왑을 쓰지 않는다. `docker run` 에 `--memory` 만 적으면, 스왑이 있는 호스트에서는 같은 크기의 스왑이 더 붙는다. 한도가 없던 컨테이너에 `docker update --memory` 만 적으면 스왑 한도도 함께 바꾸라는 오류가 나므로 둘을 같이 적는다.

메모리 한도와 CPU 한도는 넘었을 때의 동작이 다르다. 메모리 한도를 넘으면 커널이 프로세스를 강제로 끝낸다. 그것이 주 프로세스면 컨테이너가 종료 코드 137 로 멈추고 `docker inspect` 의 `OOMKilled` 가 `true` 로 남는다. CPU 한도는 프로세스를 끝내지 않고 기다리게 한다. `--cpus 0.5` 를 걸고 CPU 를 쉬지 않고 쓰는 프로그램을 4초 돌리면 실제로 CPU 를 쓴 시간은 2초다. 커널이 한도를 거는 원리는 [이론 3장](/posts/docker-guide-05-container-vs-hypervisor/)에 있다.

### 재시작 정책

재시작 정책은 컨테이너의 주 프로세스가 끝났을 때 Docker 가 다시 시작할지 정하는 규칙이다.

| 값 | 다시 시작하는 때 |
| :--- | :--- |
| `no` | 다시 시작하지 않는다. 기본값이다 |
| `on-failure:3` | 종료 코드가 0 이 아닐 때만 다시 시작한다. 숫자를 붙이면 그 횟수까지만 시도한다 |
| `always` | 어떻게 끝났든 다시 시작한다. 손으로 멈춘 컨테이너도 Docker 를 재시작하면 다시 뜬다 |
| `unless-stopped` | `always` 와 같지만, 손으로 멈춘 컨테이너는 Docker 를 재시작해도 멈춘 채로 둔다 |

Docker 문서에는 Docker 를 재시작할 때는 `on-failure` 가 적용되지 않는다고 적혀 있지만, 29.10.2 에서 해 보면 마지막 종료 코드에 따라 다르다. 0 이 아닌 코드로 끝난 것은 다시 뜨고, 정해 둔 횟수를 다 쓴 것은 뜨지 않는다. `docker stop` 으로 멈췄어도 10초를 넘겨 137 로 끝났으면 뜬다. 서버에 계속 띄워 둘 서비스에는 `unless-stopped` 를 쓴다.

{% raw %}
```bash
docker update --restart unless-stopped web
docker inspect -f '{{.HostConfig.Memory}} {{.HostConfig.RestartPolicy.Name}}' web    # 134217728 unless-stopped
```
{% endraw %}

`docker stop` 이나 `docker kill` 로 멈춘 컨테이너는 어느 정책이든 바로 다시 시작되지 않는다. 뜨자마자 죽는 컨테이너는 기다리는 시간을 0.1초에서 시작해 두 배씩 늘려 가며 다시 시작한다. 최대 1분까지 늘고, 10초 이상 떠 있으면 처음 값으로 돌아간다. `docker ps` 에 `Restarting (1)` 이 보이면 이 상태이므로 `docker logs` 로 원인을 찾는다.

* * *

## 6. 중지, 시작, 삭제

### 상태와 명령

`docker run` 은 만들기(`docker create`)와 시작(`docker start`)을 이어서 하는 명령이다. 만들어진 컨테이너는 지울 때까지 실행 중(running)과 종료됨(exited) 사이를 오간다.

![컨테이너의 상태와 상태를 바꾸는 명령](/assets/img/posts/docker-guide-07-container-practice/fig2-container-states.svg){: width="860"}
_그림 2. 멈춘 컨테이너에는 고친 파일과 로그가 남아 있고, 지우면 함께 없어진다. `docker run` 은 새 컨테이너를 만들고 `docker start` 는 남아 있는 것을 다시 시작한다._

```bash
docker stop web                  # 종료 신호를 보내고 끝날 때까지 기다린다
docker start web                 # 같은 컨테이너를 다시 시작한다
docker restart web               # stop 과 start 를 이어서 한다
```

멈춘 `web` 을 다시 띄우려고 `docker run` 을 또 치면 새 컨테이너를 만들려다 이름이 겹쳐 실패한다. 남아 있는 컨테이너는 `docker start` 로 시작한다. 포트와 마운트, 5절에서 건 한도와 정책이 그대로 유지된다.

### 종료 신호와 10초

`docker stop` 은 주 프로세스에 종료 신호를 보내고, 10초 안에 끝나지 않으면 `SIGKILL` 로 강제 종료한다. `SIGKILL` 은 프로그램이 받아서 처리할 수 없는 신호라 쓰던 파일을 정리할 틈이 없다. 먼저 보내는 신호는 이미지가 정한 것이고, 정하지 않았으면 `SIGTERM` 이다. Nginx 이미지는 처리 중인 요청을 마치고 끝나는 `SIGQUIT` 로 정해 두었다. `Ctrl+C` 는 이 설정과 상관없이 `SIGINT` 를 보낸다.

WSL 2 에 설치한 Docker 29.10.2 에서 `docker stop` 이 끝나기까지 걸린 시간을 재 보면 아래와 같다.

| 주 프로세스 | 걸린 시간 | 종료 코드 |
| :--- | ---: | ---: |
| `nginx` | 0.3초 | 0 |
| `sleep 1000` | 10초 | 137 |
| `sleep 1000` 에 `--init` 을 붙였을 때 | 0.2초 | 143 |
| `/bin/sh -c "gunicorn …"` 으로 띄운 웹 서버 | 10초 | 137 |

멈출 때마다 10초가 걸리는 원인은 대개 둘 중 하나다.

- **신호를 처리하는 코드가 없다** — 컨테이너의 첫 프로세스(PID 1)는 처리하는 코드를 따로 두지 않은 신호를 무시한다. `sleep` 이 그렇다. `docker run --init` 을 붙이면 작은 초기화 프로세스가 첫 프로세스가 되어 신호를 넘겨준다
- **셸이 첫 프로세스가 됐다** — 셸을 거쳐 띄우면 신호를 셸이 받고 그 아래의 프로그램에는 넘겨주지 않는다. Dockerfile 의 `CMD` 를 대괄호 형식으로 적거나, 시작 스크립트의 마지막 줄을 `exec 프로그램` 으로 적어 셸 자리를 프로그램이 이어받게 한다

끝내는 데 시간이 걸리는 프로그램이면 `docker stop -t 60 web` 처럼 기다리는 시간을 늘린다.

### 삭제

```bash
docker stop web
docker rm web
```

지워지는 것은 컨테이너와 쓰기 레이어, 로그다. 이미지와 호스트의 `web-demo` 폴더는 남는다. 실행 중인 컨테이너에 `docker rm` 을 쓰면 먼저 멈추라는 오류가 나온다. `docker rm -f web` 은 `SIGKILL` 을 보내고 바로 지우므로, 잃을 데이터가 없는 컨테이너에만 쓴다. 여러 컨테이너와 이미지를 한꺼번에 정리하는 방법은 [실습 8장](/posts/docker-guide-02-container-cleanup/)에 있다.

* * *

## 7. 실행되지 않을 때

### 확인 순서

떴다가 바로 꺼진 컨테이너는 `docker ps` 에 보이지 않는다. 여기서는 그런 컨테이너를 일부러 하나 만들어 원인을 찾아보겠다. `conf.d/default.conf` 의 `return 200 "ok\n";` 에서 세미콜론을 지우고, 4절의 `docker run` 을 `web-demo` 폴더에서 다시 실행한다. 컨테이너 ID 가 나오므로 뜬 것처럼 보이지만 접속은 되지 않는다.

{% raw %}
```bash
docker ps -a                     # 1. 멈춘 것까지 보고 종료 코드를 읽는다
docker logs --tail 5 web         # 2. 끝나기 직전에 남긴 글을 읽는다
docker inspect -f '{{.State.ExitCode}} {{.State.OOMKilled}} {{.State.Error}}' web    # 3. 자세한 상태
```
{% endraw %}

```text
NAMES     STATUS
web       Exited (1) 2 seconds ago

nginx: [emerg] unexpected "}" in /etc/nginx/conf.d/default.conf:13

1 false
```

세 명령의 출력에서 필요한 줄과 열만 옮긴 것이다. 종료 코드는 1 이고 메모리 문제는 아니며, 로그가 13번째 줄을 가리킨다. 세미콜론을 되돌리고 `docker start web` 을 치면 같은 컨테이너가 뜬다. 다 봤으면 `docker rm -f web` 으로 지운다.

### 종료 코드

종료 코드(exit code)는 프로세스가 끝나면서 남기는 숫자다. 0 은 정상이고 나머지는 무엇이 잘못됐는지 알려 준다.

| 코드 | 뜻 | 자주 나오는 원인 |
| ---: | :--- | :--- |
| 0 | 할 일을 마치고 정상으로 끝났다 | 서버가 아니라 한 번 실행하고 끝나는 명령을 띄웠다. 셸만 든 이미지를 `-it` 없이 띄웠다 |
| 1 | 프로그램이 오류로 끝났다 | 설정 파일의 오류, 빠진 환경 변수나 파일 |
| 125 | `docker run` 이 컨테이너를 띄우지 못했다 | 없는 옵션, 겹치는 이름, 이미 쓰는 포트 |
| 126 | 명령은 있는데 실행할 수 없다 | 실행 권한이 없는 파일 |
| 127 | 명령을 찾지 못했다 | 오타, 이미지에 없는 프로그램 |
| 137 | `SIGKILL` 로 끝났다 (128 + 9) | 메모리 한도 초과, `docker stop` 의 10초 초과, `docker kill` |
| 139 | `SIGSEGV` 로 끝났다 (128 + 11) | 프로그램이 잘못된 메모리에 접근했다 |
| 143 | `SIGTERM` 으로 끝났다 (128 + 15) | `docker stop` 의 신호대로 끝났다 |
| 255 | 첫 명령이 실행할 수 없는 형식이거나, 엔진이 컨테이너와 함께 죽었다 | 다른 CPU 용 이미지, `#!` 줄이 없거나 CRLF 로 저장한 스크립트, 서버의 정전 |

126 과 127 은 첫 명령을 실행하지 못했을 때도, 안에서 돌던 셸이나 시작 스크립트가 다른 명령을 실행하지 못했을 때도 나온다. `docker ps -a` 에 `Created` 로 남아 있으면 첫 명령이 문제고, `Exited (127)` 처럼 남아 있으면 `docker logs` 에 이유가 있다. 표에 없는 숫자는 대개 프로그램이 정한 것이라 그 프로그램의 문서를 본다. 137 이 나오면 `OOMKilled` 를 함께 봐서 메모리 때문인지 가린다.

### 자주 나오는 오류

- `Bind for 127.0.0.1:8080 failed: port is already allocated` — 다른 컨테이너가 이 포트를 쓰고 있다. `docker ps --filter publish=8080` 으로 찾아 멈추거나, 호스트 포트를 바꾼다
- `failed to bind host port …: address already in use`, Docker Desktop 에서는 `ports are not available: exposing port TCP …` — 컨테이너가 아닌 프로그램이 이 포트를 쓰고 있다. Linux 는 `sudo ss -ltnp`, Windows 는 `netstat -aon` 으로 찾는다
- `The container name "/web" is already in use` — 같은 이름의 컨테이너가 있다. 멈춘 것도 센다. 그대로 쓰려면 `docker start web`, 새로 만들려면 `docker rm web` 을 먼저 실행한다
- `Connection reset by peer` — 컨테이너는 떴지만 안의 프로그램이 아직 포트를 열지 않았거나, 컨테이너 안의 `127.0.0.1` 로 온 접속만 받고 있다. 잠시 뒤 다시 친다. 계속 나오면 `docker logs` 에서 프로그램이 연 주소를 보고 `0.0.0.0` 으로 바꾼다
- `bind source path does not exist` — `--mount` 에 적은 호스트 경로가 없다. 경로를 고치거나 폴더를 먼저 만든다
- `exec: "bash": executable file not found in $PATH` — 이미지에 그 명령이 없다. 이름을 고친다. Alpine 이면 `bash` 대신 `sh` 를 쓴다
- `exec format error` — 다른 CPU 용으로 만든 이미지거나, 첫 줄에 `#!/bin/sh` 같은 줄이 없는 스크립트를 첫 명령으로 실행했다. 호스트의 CPU 에 맞는 이미지를 받거나 첫 줄을 적는다
- `exec /start.sh: no such file or directory` 인데 파일은 있다 — 스크립트의 줄바꿈이 CRLF 이거나 첫 줄에 적은 셸이 없다. 줄바꿈을 LF 로 바꾼다. 바꾸는 방법은 [실습 1장](/posts/docker-guide-01-installation-setup/)에 있다
- `cannot attach stdin to a TTY-enabled container` — 파이프나 스크립트 안에서 `-it` 를 썼다. `-i` 만 쓴다
- `Cannot connect to the Docker daemon` 이나 `failed to connect to the docker API` — 엔진이 꺼져 있다. Docker Desktop 을 켜거나 `sudo systemctl start docker` 를 실행한다

포트가 겹쳐서 실패한 `docker run` 은 컨테이너를 `Created` 상태로 남긴다. 포트를 비우고 같은 명령을 다시 치면 이번에는 이름이 겹친다는 오류가 나오므로, `docker rm web` 으로 먼저 지운다. Windows 에서 포트를 쓰는 프로그램이 보이지 않는데도 실패하면 `netsh interface ipv4 show excludedportrange protocol=tcp` 로 Windows 가 예약해 둔 구간인지 본다.

* * *

## 8. 정리

| 질문 | 답 |
| :--- | :--- |
| 다른 PC 에서 접속하지 못하게 하려면 | `-p 127.0.0.1:8080:80` 처럼 호스트 주소를 적는다 |
| `docker logs` 에 아무것도 나오지 않는 이유는 | 프로그램이 로그를 파일에 쓰고 있거나, 출력을 모아 두고 아직 내보내지 않았다 |
| 컨테이너 안에서 고친 파일은 | 컨테이너를 지울 때까지만 남는다. 남길 것은 폴더를 마운트하거나 이미지에 넣는다 |
| 다시 만들지 않고 바꿀 수 있는 것은 | 자원 한도와 재시작 정책이다. 포트, 마운트, 환경 변수는 지우고 다시 만든다 |
| 재부팅 뒤에도 떠 있게 하려면 | `--restart unless-stopped` 를 건다 |
| `docker stop` 이 10초씩 걸리면 | 주 프로세스가 종료 신호를 처리하지 않는 것이다. `--init` 을 붙이거나 셸을 거치지 않고 띄운다 |
| 떴다가 바로 꺼지면 | `docker ps -a`, `docker logs`, `docker inspect` 순서로 보고 종료 코드로 원인을 좁힌다 |

## 참고 자료

- Docker, [*docker container run*](https://docs.docker.com/reference/cli/docker/container/run/), [*Running containers*](https://docs.docker.com/engine/containers/run/) — 옵션, 포그라운드와 백그라운드, 재시작 간격, 종료 코드 125 와 126, 127
- Docker, [*docker container stop*](https://docs.docker.com/reference/cli/docker/container/stop/), [*Dockerfile reference: STOPSIGNAL*](https://docs.docker.com/reference/dockerfile/#stopsignal) — 보내는 신호와 기다리는 시간, `Ctrl+C` 와의 차이
- Docker, [*docker container update*](https://docs.docker.com/reference/cli/docker/container/update/) — 실행 중에 바꿀 수 있는 항목
- Docker, [*Start containers automatically*](https://docs.docker.com/engine/containers/start-containers-automatically/) — 재시작 정책의 종류
- Docker, [*Resource constraints*](https://docs.docker.com/engine/containers/resource_constraints/) — 메모리와 스왑, CPU 한도
- Docker, [*Bind mounts*](https://docs.docker.com/engine/storage/bind-mounts/) — `--mount` 와 `-v` 의 차이, 읽기 전용 마운트
- Nginx, [*Controlling nginx*](https://nginx.org/en/docs/control.html) — 신호의 종류와 설정을 다시 읽는 과정
- Docker Official Images, [*nginx*](https://hub.docker.com/_/nginx) — 이미지의 태그와 설정 파일 위치
- zsh, [*Options*](https://zsh.sourceforge.io/Doc/Release/Options.html) — `#` 뒤를 설명으로 읽게 하는 설정
