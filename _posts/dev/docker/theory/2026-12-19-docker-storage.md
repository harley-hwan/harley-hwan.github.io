---
title: "(Docker) 6. 데이터 저장 — 쓰기 레이어, 볼륨, 바인드 마운트, tmpfs, 파일 소유자"
description: "컨테이너가 만든 데이터가 어디에 남고 언제 사라지는지 정리한다 — 컨테이너와 함께 지워지는 쓰기 레이어, 볼륨과 바인드 마운트와 tmpfs 의 차이, 이름 없이 생기는 익명 볼륨, 마운트에 가려지는 이미지의 파일, -v 와 --mount 가 다르게 동작하는 곳, 숫자로 기록되는 파일 소유자와 SELinux 라벨, 그리고 Docker Desktop 에서 파일 공유가 느린 이유까지."
date: 2026-12-19 10:00:00 +0900
slug: 'docker-storage'
categories: [Dev, Docker]
series: docker
series_order: 6
tags: [docker, docker-theory, storage, volume, bind-mount, tmpfs, writable-layer, uid, selinux, docker-desktop, wsl2]
---

이번 장에서는 컨테이너가 만든 데이터가 어디에 남고 언제 사라지는지를 다루겠다. 컨테이너는 이미지나 설정을 바꿀 때마다 지우고 새로 만든다. 데이터베이스 파일이나 사용자가 올린 문서를 안에 그냥 두면 그때 함께 지워진다.

남겨야 할 데이터는 컨테이너 밖에 두고 컨테이너의 경로에 붙여 쓴다. 붙이는 방법인 볼륨, 바인드 마운트, tmpfs 를 비교하고, 붙인 자리에서 이미지의 파일이 가려지는 일과 파일 소유자가 맞지 않아 쓰지 못하는 일을 설명하겠다. Windows 와 macOS 에서 파일이 느려지는 이유와 피하는 방법도 적어 두겠다. 명령은 bash 와 zsh 에 맞춰 적었고, Windows 에서는 WSL 의 셸에서 실행한다. zsh 에서는 먼저 `setopt interactive_comments` 를 실행한다. 이 설정이 꺼져 있으면 `#` 뒤의 설명까지 인자로 읽는다.

* * *

## 1. 쓰기 레이어에 둔 데이터

이미지는 읽기 전용이다. 컨테이너를 만들면 Docker 는 이미지 위에 그 컨테이너만 쓰는 쓰기 레이어(writable layer)를 하나 얹는다. 따로 정하지 않으면 컨테이너 안에서 새로 만들거나 고친 파일은 모두 여기에 저장된다. 레이어가 겹쳐 보이는 원리는 [5장](/posts/docker-guide-08-image-basics/)에 있다.

Nginx 컨테이너에서 첫 화면 파일을 고친 다음, 멈췄다 켰을 때와 지우고 다시 만들었을 때를 비교하면 이렇다.

```bash
docker run -d --name web nginx:1.31-alpine
docker exec web sh -c 'echo "<h1>edited</h1>" > /usr/share/nginx/html/index.html'

docker stop web && docker start web
docker exec web cat /usr/share/nginx/html/index.html        # <h1>edited</h1>

docker rm -f web
docker run -d --name web nginx:1.31-alpine
docker exec web grep h1 /usr/share/nginx/html/index.html    # <h1>Welcome to nginx!</h1>
```

쓰기 레이어는 컨테이너가 멈춰도 그대로 있다가 컨테이너를 지울 때 함께 없어진다. 새로 만든 컨테이너는 이미지에 든 원래 파일로 시작한다. 어떤 파일이 바뀌었는지는 `docker diff web` 으로, 쓰기 레이어에 쌓인 양은 `docker ps -s` 로 본다.

지워지는 것 말고도 불편한 점이 있다. 쓰기 레이어는 그 컨테이너에 묶여 있어 다른 컨테이너와 함께 쓰지 못하고, 호스트에서는 `docker cp` 로 골라 꺼내야 한다. 이미지 레이어와 쓰기 레이어를 겹쳐 한 벌로 보여 주는 스토리지 드라이버(storage driver)를 거치므로, 호스트의 파일 시스템에 바로 쓰는 볼륨보다 느리다. **남겨야 하는 데이터와 쓰기가 많은 데이터는 쓰기 레이어에 두지 않는다.**

* * *

## 2. 볼륨, 바인드 마운트, tmpfs

마운트(mount)는 컨테이너의 경로 하나에 쓰기 레이어 대신 다른 저장 공간을 붙이는 일이다. 그 경로 아래의 파일은 붙인 곳에서 바로 읽고 쓴다. 주로 쓰는 것은 세 가지다.

- **볼륨(volume)** — Docker 가 만들고 관리하는 폴더를 붙인다. 이름으로 부르므로 실제 위치를 몰라도 된다
- **바인드 마운트(bind mount)** — 호스트에 있는 폴더나 파일을 경로로 골라 붙인다. 호스트와 컨테이너가 같은 파일을 본다
- **tmpfs** — 호스트의 메모리에 만든 임시 파일 시스템을 붙인다

![컨테이너의 경로와 실제 저장 위치](/assets/img/posts/docker-storage/fig1-storage-places.svg){: width="860"}
_그림 1. 같은 컨테이너 안의 경로라도 무엇을 붙였는지에 따라 저장되는 자리와 수명이 다르다. 컨테이너를 지워도 남는 것은 가운데 두 줄이다._

| | 볼륨 | 바인드 마운트 | tmpfs |
| :--- | :--- | :--- | :--- |
| 저장되는 자리 | Docker 의 데이터 폴더 안 | 직접 정한 호스트 경로 | 메모리 |
| 컨테이너를 지우면 | 남는다 | 남는다 | 멈추기만 해도 없어진다 |
| 여러 컨테이너가 함께 쓰기 | 된다 | 된다 | 안 된다 |
| 호스트의 경로 | 몰라도 된다 | 호스트마다 맞춰 적는다 | 없다 |
| 쓰는 모양 | `-v db-data:/var/lib/postgresql` | `-v ./site:/usr/share/nginx/html:ro` | `--tmpfs /tmp` |

Linux 호스트에서 저장 위치를 바꾸지 않았다면 볼륨의 파일은 `/var/lib/docker/volumes/<이름>/_data` 에 있다. 그래도 호스트에서 이 폴더를 직접 고치지는 않는다. 볼륨의 데이터를 직접 만지는 것은 지원하지 않는 방법이고 데이터가 망가질 수 있다고 Docker 문서에 적혀 있다. 파일을 넣고 꺼낼 때는 볼륨을 붙인 컨테이너를 거친다.

바인드 마운트는 기본으로 쓰기까지 허용한다. 컨테이너가 호스트의 파일을 고치고 지울 수 있으므로, 읽기만 할 파일에는 `:ro` 를 붙인다. 경로는 `docker` 명령을 친 PC 가 아니라 엔진이 도는 호스트의 것이다. 원격 서버의 엔진에 명령을 보내면서 내 PC 의 폴더를 붙일 수는 없다.

tmpfs 에 쓴 파일은 컨테이너를 다시 시작하기만 해도 없어진다. 쓴 양은 컨테이너의 메모리 사용량에 들어가므로, 메모리 한도를 정한 컨테이너가 tmpfs 를 많이 채우면 메모리 부족으로 종료될 수 있다. 메모리에 둔 내용이 스왑을 거쳐 디스크에 적힐 수도 있다.

이 밖에 다른 이미지의 내용을 읽기 전용으로 붙이는 이미지 마운트가 있다. containerd 이미지 저장소를 쓰는 엔진에서만 되고, 셸도 없는 컨테이너를 살피려고 도구가 든 이미지를 붙일 때 쓴다.

* * *

## 3. 이름 있는 볼륨과 익명 볼륨

볼륨을 붙인 적이 없는데 볼륨이 생기는 일이 있다. 이미지를 만드는 쪽에서 Dockerfile 의 `VOLUME` 으로 이 경로에는 볼륨을 쓰라고 선언해 둔 경우다. 그 경로에 아무것도 붙이지 않고 컨테이너를 띄우면 Docker 가 볼륨을 새로 만들어 붙인다. 이름 자리에 긴 16진수가 들어가는 이런 볼륨을 익명 볼륨(anonymous volume)이라 한다. 이미지에 선언이 있는지는 이렇게 본다.

{% raw %}
```bash
docker pull postgres:18-alpine
docker pull redis:8-alpine
docker image inspect postgres:18-alpine -f '{{json .Config.Volumes}}'    # {"/var/lib/postgresql":{}}
docker image inspect redis:8-alpine -f '{{json .Config.Volumes}}'        # null
```
{% endraw %}

PostgreSQL 이미지는 선언했고 Redis 8 이미지는 하지 않았다. 선언이 없는 이미지에 볼륨을 붙이지 않으면 데이터는 쓰기 레이어로 간다.

익명 볼륨은 컨테이너마다 새로 생긴다. 볼륨 옵션 없이 PostgreSQL 을 띄워 표를 하나 만들고, 컨테이너를 지운 뒤 같은 명령으로 다시 띄워 본다.

```bash
docker run -d --name db -e POSTGRES_PASSWORD=pw postgres:18-alpine
sleep 10    # 첫 초기화가 끝나기를 기다린다
docker exec db psql -U postgres -c "CREATE TABLE memo(body text)"
docker exec db psql -U postgres -c "INSERT INTO memo VALUES ('first')"

docker stop db && docker rm db
docker run -d --name db -e POSTGRES_PASSWORD=pw postgres:18-alpine
sleep 10
docker exec db psql -U postgres -c "SELECT body FROM memo"
docker volume ls
```

```text
ERROR:  relation "memo" does not exist
...
DRIVER    VOLUME NAME
local     7391e25e1b55b6909067e936ca4e543d91696d3914eb8ea1983bcaabd8f75e02
local     bb61d67a9c0670ac996d52dcbe9768f790ddcaf8940fdc4a88a3ef8571ded8df
```

표가 없어졌지만 데이터가 지워진 것은 아니다. 새 컨테이너가 새 익명 볼륨을 받아 빈 데이터베이스로 시작했고, 옛 볼륨은 아무 컨테이너에도 붙지 않은 채 남아 있다. 목록에 나온 옛 볼륨의 이름을 줄이지 않고 `-v <긴 이름>:/var/lib/postgresql` 로 붙여 띄우면 `first` 가 다시 나온다. 어느 쪽이 옛것인지는 `docker volume inspect` 의 `CreatedAt` 으로 가린다. 이렇게 붙여도 익명 볼륨이라는 표시는 그대로라서, 컨테이너를 지운 뒤 `docker volume prune` 을 실행하면 지워진다. 계속 쓸 데이터면 이름 있는 볼륨으로 옮긴다.

처음부터 이름을 정해 두면 이런 일이 없다. 이름 있는 볼륨(named volume)은 컨테이너를 지우고 다시 만들 때 같은 이름을 적으면 데이터가 든 채로 다시 붙는다.

```bash
docker stop db && docker rm db
docker run -d --name db -e POSTGRES_PASSWORD=pw -v db-data:/var/lib/postgresql postgres:18-alpine
```

붙이는 경로는 이미지가 선언한 경로와 같아야 한다. 다른 경로에 붙이면 이름 있는 볼륨은 비어 있고 데이터는 익명 볼륨으로 간다. PostgreSQL 이미지는 18 부터 이 경로가 `/var/lib/postgresql/data` 에서 `/var/lib/postgresql` 로 바뀌었다. 옛 경로에 붙이면 컨테이너가 로그에 이유를 남기고 바로 종료된다. 옛 버전에서 쓰던 볼륨을 옮기는 방법은 [실습 7장](/posts/docker-volume-backup/)에 있다.

컨테이너를 지울 때 볼륨이 어떻게 되는지는 지우는 방법에 따라 다르다.

| 컨테이너를 지우는 방법 | 익명 볼륨 | 이름 있는 볼륨 |
| :--- | :--- | :--- |
| `docker rm` | 남는다 | 남는다 |
| `docker rm -v` | 지워진다 | 남는다 |
| `docker run --rm` 으로 띄운 컨테이너가 끝남 | 지워진다 | 남는다 |

`-v` 없이 `docker rm` 만 쓰면 익명 볼륨이 계속 쌓인다. 쓰지 않는 볼륨을 찾아 지우는 명령과 그때 조심할 점은 [실습 8장](/posts/docker-guide-02-container-cleanup/)에 있다.

* * *

## 4. 마운트한 자리에 이미지의 파일이 있을 때

이미지에 이미 파일이 있는 폴더에 다른 저장 공간을 붙이면 양쪽 파일이 합쳐지지 않고, 컨테이너에는 붙인 쪽의 내용만 보인다. 이미지의 파일은 지워진 것이 아니라 가려진 것이고, 마운트 없이 컨테이너를 다시 만들면 보인다.

빈 볼륨만 다르게 동작한다. Docker 는 비어 있는 볼륨을 붙이기 전에 그 자리에 있던 이미지의 파일을 볼륨으로 복사한다.

![빈 볼륨과 바인드 마운트의 차이](/assets/img/posts/docker-storage/fig2-mount-over-files.svg){: width="860"}
_그림 2. 왼쪽은 이미지의 파일이 볼륨으로 넘어와 보인다. 오른쪽은 붙인 쪽의 파일만 보인다. 폴더가 비어 있어도 바인드 마운트에서는 복사가 일어나지 않는다._

```bash
# 빈 볼륨: 50x.html 과 index.html 이 나온다
docker run --rm -v html:/usr/share/nginx/html nginx:1.31-alpine ls /usr/share/nginx/html

# 빈 폴더: 나오는 것이 없다
mkdir empty
docker run --rm -v ./empty:/usr/share/nginx/html nginx:1.31-alpine ls /usr/share/nginx/html
```

빈 폴더를 바인드 마운트한 Nginx 에 접속하면 첫 화면 대신 403 이 나온다. 보여 줄 `index.html` 이 가려졌기 때문이다.

복사는 볼륨이 비어 있을 때 한 번만 일어난다. 이미지를 새 버전으로 바꿔도 볼륨에는 처음 복사한 파일이 그대로 있고, 새 이미지에 든 파일은 볼륨에 가려진다. 정적 파일을 이미지에 담아 배포하면서 같은 경로에 볼륨을 붙여 두면 아무리 배포해도 옛 화면이 나온다. **배포할 때마다 바뀌는 파일이 든 경로에는 볼륨을 붙이지 않는다.** 복사 자체를 끄려면 `--mount` 에 `volume-nocopy` 를 더한다.

개발할 때는 바인드 마운트에 가려지는 일이 잦다. 이미지를 빌드하면서 `/app` 안에 실행 파일이나 라이브러리를 만들어 두었는데, 소스 폴더를 `/app` 에 바인드 마운트하면 그 결과물이 보이지 않는다. 빌드 결과는 소스와 다른 폴더에 둔다.

* * *

## 5. `-v` 와 `--mount`

볼륨과 바인드 마운트는 두 가지 옵션으로 붙일 수 있다. `-v` 는 콜론으로 나눈 짧은 표기이고, `--mount` 는 항목마다 이름을 붙여 적는다. 아래의 두 명령은 같은 일을 한다.

```bash
mkdir site && echo '<h1>hello</h1>' > site/index.html

docker run --rm -v ./site:/app:ro alpine:3.25 ls /app                                 # index.html
docker run --rm --mount type=bind,src=./site,dst=/app,readonly alpine:3.25 ls /app    # index.html
```

`-v` 는 콜론 앞의 모양으로 종류를 정한다. `/` 나 `.`, 또는 `C:\` 같은 Windows 드라이브로 시작하면 호스트의 경로로 보고, 그렇지 않으면 볼륨의 이름으로 본다. 그래서 `./` 를 빠뜨리면 오류 없이 빈 볼륨이 붙는다.

```bash
docker run --rm -v site:/app alpine:3.25 ls /app    # 나오는 것이 없다
docker volume ls --filter name=site                 # site 라는 볼륨이 생겼다
```

경로를 잘못 적었을 때는 두 옵션이 다르게 동작한다. `-v` 는 없는 경로를 root 소유의 빈 폴더로 만들어서 붙인다. 설정 파일 하나를 붙이려다 이름을 틀리면 호스트에 그 이름의 폴더가 생기고, 컨테이너에는 파일 대신 빈 폴더가 붙는다. 그 자리에 이미지의 파일이 있으면 `not a directory` 오류가 나며 컨테이너가 뜨지 않는다. `--mount` 는 폴더를 만들지 않고 멈춘다.

```text
docker: Error response from daemon: invalid mount config for type "bind":
        bind source path does not exist: /home/me/sight
```

| | `-v` | `--mount` |
| :--- | :--- | :--- |
| 종류를 정하는 방법 | 콜론 앞의 모양 | `type=` 으로 직접 적는다 |
| 호스트에 없는 경로 | 폴더를 만든다 | 오류를 낸다. 만들게 하려면 `bind-create-src` 를 더한다 |
| 한쪽에만 있는 옵션 | SELinux 라벨 `z`, `Z` | 볼륨의 하위 폴더, 볼륨 드라이버 옵션 |

손으로 한 번 띄울 때는 `-v` 가 짧아서 편하다. 스크립트에 남길 명령에는 오타가 바로 드러나는 `--mount` 를 쓴다.

* * *

## 6. 파일 소유자와 권한

### 숫자로 기록되는 소유자

Linux 는 파일의 소유자를 이름이 아니라 숫자인 UID 와 GID 로 기록한다. `ls -l` 에 나오는 이름은 명령을 돌린 쪽의 `/etc/passwd` 에서 그 숫자를 찾아 바꿔 보여 주는 것이다. 이미지마다 `/etc/passwd` 가 따로 들어 있으므로 같은 파일이 호스트와 컨테이너에서 다른 이름으로 보이기도 한다. 접근을 허락할지 정할 때 커널이 비교하는 것은 숫자다. 권한 비트를 읽는 법은 [chmod 를 정리한 글](/posts/linux-chmod/)에 있다.

이미지가 사용자를 따로 정하지 않으면 컨테이너의 프로세스는 root, 곧 UID 0 으로 돈다. Linux 호스트의 폴더를 바인드 마운트하고 이 프로세스가 파일을 만들면 호스트에서도 root 의 파일이 되고, 일반 사용자는 고치지 못한다. `-u` 로 내 UID 와 GID 를 넘기면 내 소유로 남는다.

```bash
mkdir out
docker run --rm -v ./out:/out alpine:3.25 touch /out/by-root
docker run --rm -u "$(id -u):$(id -g)" -v ./out:/out alpine:3.25 touch /out/by-me
ls -ln out
```

```text
-rw-r--r-- 1 1000 1000 0 Dec 25 14:48 by-me
-rw-r--r-- 1    0    0 0 Dec 25 14:48 by-root
```

이미지의 `/etc/passwd` 에 없는 UID 여도 실행은 된다. 컨테이너 안에서 빌드하거나 문서를 만들어 결과물을 호스트에 남기는 명령에는 이 옵션을 붙여 둔다.

기본 설정에서는 컨테이너의 UID 와 호스트의 UID 가 같은 숫자다. 둘을 다른 숫자로 잇는 기능이 user 네임스페이스(namespace)다([3장](/posts/docker-guide-05-container-vs-hypervisor/)).

### 새 볼륨의 소유자

새 볼륨의 소유자는 붙이는 경로가 이미지에 있는지에 따라 정해진다. 이미지에 있는 폴더면 그 폴더의 소유자를 물려받는다. 없는 경로면 root 의 폴더가 되고, 일반 사용자로 도는 앱은 첫 쓰기에서 막힌다.

```bash
docker run --rm -u 1000:1000 -v app-data:/data alpine:3.25 touch /data/x    # Permission denied
docker run --rm -v app-data:/data alpine:3.25 chown 1000:1000 /data         # root 로 소유자를 바꾼다
docker run --rm -u 1000:1000 -v app-data:/data alpine:3.25 touch /data/x    # 된다
```

직접 만드는 이미지라면 Dockerfile 의 `USER` 줄 위에 `RUN mkdir /data && chown app:app /data` 처럼 적어 그 폴더를 앱 사용자 소유로 만들어 둔다. 그러면 새 볼륨이 처음부터 맞는 소유자로 생긴다. `app` 사용자를 만드는 Dockerfile 은 [실습 5장](/posts/docker-image-build/)에 있다.

이름이 같아도 숫자는 이미지마다 다를 수 있다. `postgres` 사용자는 `postgres:18-alpine` 에서 UID 70 이고, Debian 을 바탕으로 한 `postgres:18` 에서는 999 다. 볼륨을 다른 이미지에 붙이거나 바탕 이미지를 바꿀 때는 숫자를 먼저 본다.

여기까지 만든 컨테이너와 볼륨, 폴더는 이렇게 지운다. 3절에서 생긴 익명 볼륨 둘은 `docker volume ls` 에 나온 긴 이름을 적어 지운다.

```bash
docker rm -f web db
docker volume rm db-data html site app-data
rm -rf empty site out    # 예제를 실행한 폴더에 만든 것
```

### SELinux 라벨

RHEL 계열에서는 UID 와 권한 비트가 맞는데도 `Permission denied` 가 나올 수 있다. SELinux 는 파일에 붙은 라벨을 따로 검사하고, 컨테이너에 허용한 라벨이 아니면 접근을 막는다. Docker Engine 의 SELinux 지원은 기본으로 꺼져 있다. 엔진의 설정 파일인 `daemon.json` 에서 `selinux-enabled` 를 켠 호스트에서만 이 검사가 걸린다. 파일을 고치고 적용하는 방법은 [실습 3장](/posts/docker-engine-config/)에 있다.

이 검사에 막힐 때 바인드 마운트 끝에 `:z` 를 붙이면 Docker 가 호스트 쪽 파일의 라벨을 여러 컨테이너가 함께 쓰는 라벨로 바꾸고, `:Z` 를 붙이면 그 컨테이너만 쓰는 라벨로 바꾼다.

> `:z` 와 `:Z` 는 호스트의 파일을 고치는 옵션이다. `/home` 이나 `/usr` 같은 폴더에 `:Z` 를 붙이면 호스트가 제대로 돌지 않게 되고 라벨을 손으로 되돌려야 한다. 컨테이너에 줄 폴더를 따로 만들어 거기에만 쓴다.
{: .prompt-warning }

* * *

## 7. Docker Desktop 의 파일 공유

### 느린 이유

Docker Desktop 은 Windows 와 macOS 에 Linux 가상 머신(virtual machine, VM)을 하나 띄우고 그 안에서 엔진을 돌린다. 볼륨은 VM 의 가상 디스크 안에 있으므로 컨테이너가 바로 읽고 쓴다. Windows 나 macOS 의 폴더를 바인드 마운트하면 사정이 다르다. 컨테이너가 파일을 열고 읽을 때마다 요청이 VM 밖으로 나갔다가 돌아온다.

![Windows 드라이브와 WSL 안의 폴더](/assets/img/posts/docker-storage/fig3-desktop-file-path.svg){: width="860"}
_그림 3. 같은 바인드 마운트라도 파일이 어디 있는지에 따라 지나는 길이 다르다. WSL 배포판 안의 폴더는 VM 안에 있으므로 볼륨과 같은 길이다._

WSL 2 는 Windows 드라이브를 9P 라는 원격 파일 시스템 프로토콜로 `/mnt/c` 에 붙인다. 아래는 이 길이 얼마나 느린지 WSL 2 배포판(커널 6.18) 안에서 컨테이너 없이 잰 것이다. 세 번 재서 가운데 값을 적었다. 값 자체는 PC 와 그때의 부하에 따라 달라지므로 두 열의 차이만 본다.

| 작업 | Linux 파일 시스템 (ext4) | Windows 드라이브 (`/mnt/c`) |
| :--- | ---: | ---: |
| 1 KB 파일 2,000개 만들기 | 0.09초 | 9.3초 |
| 그 파일 2,000개 읽기 | 0.03초 | 6.3초 |
| 100 MB 파일 하나 쓰기 | 0.16초 | 0.86초 |

큰 파일 하나를 쓸 때보다 작은 파일을 많이 다룰 때 차이가 훨씬 크다. 파일마다 요청이 오가기 때문이다. 소스 파일이 많은 프로젝트의 빌드, 패키지 설치, Git 명령이 그런 작업이다.

### WSL 2 방식에서 피하는 법

Windows 용 Docker Desktop 의 기본 방식인 WSL 2 에서는 두 가지를 지키면 된다.

- 바인드 마운트할 소스는 `/mnt/c` 가 아니라 WSL 배포판 안의 폴더(`~/project` 같은 곳)에 둔다. 폴더를 옮기고 Windows 의 편집기로 여는 방법은 [실습 1장](/posts/docker-guide-01-installation-setup/)에 있다
- 데이터베이스 파일이나 패키지 캐시처럼 컨테이너만 쓰는 데이터는 볼륨에 둔다

파일을 고치면 서버가 저절로 다시 읽는 개발 도구는 파일이 바뀌었다는 커널의 알림(inotify)을 받아 동작한다. 이 알림도 파일이 Linux 파일 시스템에 있을 때만 컨테이너까지 온다. `/mnt/c` 에 둔 소스에서 자동 새로 고침이 되지 않는다면 위치부터 옮긴다.

권한도 다르게 보인다. Docker Desktop 은 Windows 에서 공유한 파일의 권한을 0777 로 보여 주고, 이 값은 바꿀 수 없다. 권한이 느슨하면 실행을 거부하는 프로그램에는 볼륨을 쓴다.

### Docker VMM 과 macOS

Docker Desktop 의 설정에서 WSL 2 대신 Docker VMM 을 골랐다면 소스를 둘 곳이 반대로 바뀐다. 컨테이너가 WSL 과 다른 VM 에서 돌기 때문에 **WSL 배포판 안의 파일은 바인드 마운트할 수 없고**, 설정의 File sharing 목록에 넣은 Windows 폴더만 붙는다. Docker 문서에 따르면 Windows 드라이브의 파일은 WSL 2 방식보다 빠르게 읽는다.

macOS 에서는 VirtioFS 라는 방식으로 폴더를 공유하는 것이 기본이다. macOS 의 기본 파일 시스템은 대소문자를 구분하지 않지만, Docker Desktop 의 컨테이너에서는 공유한 파일의 이름을 대소문자까지 똑같이 적어야 열린다. 파일 이름이 `Config.h` 인데 코드에서 `config.h` 로 부르면 macOS 에서 바로 빌드할 때는 되고 컨테이너 안에서는 `No such file or directory` 가 난다.

* * *

## 8. 고르는 기준

| 데이터 | 방법 | 이유 |
| :--- | :--- | :--- |
| 데이터베이스 파일 | 이름 있는 볼륨 | 컨테이너를 바꿔도 남고 호스트의 폴더 구조에 매이지 않는다 |
| 사용자가 올린 파일 | 이름 있는 볼륨 | 컨테이너를 바꿔도 남는다. 호스트의 다른 프로그램도 읽어야 하면 바인드 마운트로 바꾼다 |
| 개발 중인 소스 | 바인드 마운트 | 편집기로 고친 것이 컨테이너에서 바로 보인다 |
| 호스트에서 관리하는 설정 파일 | 읽기 전용 바인드 마운트 | 컨테이너가 고치지 못하고, 파일을 Git 으로 관리할 수 있다 |
| 임시 파일 | tmpfs | 쓰기 레이어에 쌓이지 않고, 컨테이너가 멈추면 없어진다 |
| 실행 파일, 라이브러리, 정적 파일 | 이미지에 담는다 | 이미지 버전과 함께 바뀌어야 한다 |

설정 파일 하나만 붙이면 편집기로 저장한 내용이 컨테이너에 보이지 않는 일이 있다([실습 4장](/posts/docker-guide-07-container-practice/)).

**볼륨은 백업이 아니다.** 볼륨은 호스트의 디스크에 있는 폴더라서, 디스크가 고장 나거나 볼륨을 실수로 지우면 되돌릴 사본이 없다. 데이터베이스를 백업하고 되돌리는 방법은 [실습 7장](/posts/docker-volume-backup/)에 있다.

* * *

## 9. 정리

| 질문 | 답 |
| :--- | :--- |
| 컨테이너 안에서 고친 파일은 언제 사라지는가 | 컨테이너를 지울 때다. 멈췄다 켜는 것으로는 사라지지 않는다 |
| 데이터를 남기려면 | 이름 있는 볼륨이나 바인드 마운트를 붙인다. tmpfs 는 멈추기만 해도 비워진다 |
| 이름을 준 적 없는 볼륨은 왜 생기는가 | 이미지가 `VOLUME` 으로 선언한 경로에 아무것도 붙이지 않았기 때문이다. 컨테이너마다 새로 생긴다 |
| 붙인 자리에 있던 이미지의 파일은 | 가려진다. 빈 볼륨일 때만 볼륨으로 한 번 복사된다 |
| `./` 를 빠뜨린 `-v site:/app` 은 | 폴더가 아니라 이름이 `site` 인 빈 볼륨을 붙인다 |
| 호스트에 root 소유의 파일을 남기지 않으려면 | `-u` 로 내 UID 를 넘긴다. 이미지가 사용자를 정하지 않았으면 컨테이너는 UID 0 으로 돈다 |
| 일반 사용자로 도는 앱이 새 볼륨에 쓰게 하려면 | 이미지에서 폴더와 소유자를 만들어 두거나 한 번 `chown` 한다. 이미지에 없는 경로는 root 의 폴더로 생긴다 |
| Docker Desktop 에서 파일이 느린 것은 | 파일마다 요청이 VM 밖으로 오가기 때문이다. WSL 2 방식이면 소스를 WSL 안에, 데이터는 볼륨에 둔다 |

## 참고 자료

- Docker, [*Storage*](https://docs.docker.com/engine/storage/) — 쓰기 레이어의 수명, 마운트의 종류, 볼륨 폴더를 직접 만지지 말라는 설명
- Docker, [*Volumes*](https://docs.docker.com/engine/storage/volumes/) — 빈 볼륨에 이미지의 파일을 복사하는 동작, 익명 볼륨이 지워지는 경우, `volume-nocopy`
- Docker, [*Bind mounts*](https://docs.docker.com/engine/storage/bind-mounts/) — 없는 경로를 다루는 방식, 엔진이 도는 호스트의 경로라는 점, SELinux 라벨
- Docker, [*tmpfs mounts*](https://docs.docker.com/engine/storage/tmpfs/), [*Image mounts*](https://docs.docker.com/engine/storage/image-mounts/) — 메모리 한도와 스왑, 이미지 마운트의 조건
- Docker, [*Docker Engine version 29 release notes*](https://docs.docker.com/engine/release-notes/29/) — `selinux-enabled` 의 기본값, `bind-create-src`
- Docker Official Images, [*docker-library/postgres*](https://github.com/docker-library/postgres) — 18 에서 바뀐 볼륨 경로, Alpine 과 Debian 이미지의 UID
- Docker, [*WSL 2 best practices for Docker Desktop on Windows*](https://docs.docker.com/desktop/features/wsl/best-practices/), [*Networking on Docker Desktop*](https://docs.docker.com/desktop/features/networking/) — 소스를 Linux 파일 시스템에 두라는 권고, inotify, 파일 공유를 맡는 구성 요소
- Docker, [*Virtual Machine Manager*](https://docs.docker.com/desktop/features/vmm/), [*Change your Docker Desktop settings*](https://docs.docker.com/desktop/settings-and-maintenance/settings/) — Docker VMM 의 바인드 마운트 제한, VirtioFS 기본값, macOS 의 대소문자
- Docker, [*Troubleshoot topics for Docker Desktop*](https://docs.docker.com/desktop/troubleshoot-and-support/troubleshoot/topics/) — Windows 에서 공유한 파일의 권한 0777
- Microsoft, [*Working across file systems*](https://learn.microsoft.com/en-us/windows/wsl/filesystems) — 파일을 두는 위치에 따른 성능 차이
- Linux Kernel Documentation, [*v9fs: Plan 9 Resource Sharing for Linux*](https://docs.kernel.org/filesystems/9p.html) — 9P 프로토콜
