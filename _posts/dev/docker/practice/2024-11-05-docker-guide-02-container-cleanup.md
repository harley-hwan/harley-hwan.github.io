---
title: "(Docker 실습) 8. 정리와 디스크 — prune 의 범위, 볼륨, 빌드 캐시, 로그, 가상 디스크"
description: "Docker 가 차지한 크기를 확인하고 디스크 공간을 확보하는 방법을 정리한다 — 컨테이너와 Compose 프로젝트 지우기, 이미지와 빌드 캐시, 네트워크와 볼륨, prune 명령마다 지우는 범위, 커진 로그 파일, 그리고 Docker Desktop 의 가상 디스크까지."
date: 2024-11-05 10:00:00 +0900
slug: 'docker-guide-02-container-cleanup'
categories: [Dev, Docker]
series: docker-practice
series_order: 8
tags: [docker, docker-practice, docker-prune, docker-volume, build-cache, disk-usage, logging, docker-desktop]
---

이번 장에서는 다 쓴 컨테이너와 이미지, 볼륨, 빌드 캐시를 지우고 디스크 공간을 확보하는 방법을 다루겠다. 지우는 명령이 대부분이라, 명령마다 무엇이 지워지고 무엇이 남는지를 먼저 적었다. 버전은 2026년 12월 기준으로 Docker Engine 29.10.2, Compose v5.8.1, Docker Desktop 4.103 이다.

명령은 bash 와 zsh 에 맞춰 적었다. zsh 에서는 먼저 `setopt interactive_comments` 를 실행한다. 이 설정이 꺼져 있으면 `#` 뒤의 설명까지 인자로 읽는다. PowerShell 에서는 줄 끝의 `\` 를 `` ` `` 로 바꾼다.

* * *

## 1. 사용량 확인

지우기 전에 무엇이 얼마나 쓰고 있는지 본다.

```bash
docker system df          # 종류별 합계
docker system df -v       # 이미지, 컨테이너, 볼륨, 캐시를 하나씩
docker ps -a -s           # 컨테이너마다 안에서 만들고 고친 파일의 크기
```

```text
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          4         1         183.4MB   166MB (90%)
Containers      4         1         24.58kB   20.48kB (83%)
Local Volumes   2         2         8MB       0B (0%)
Build Cache     5         0         108.8MB   41.97MB
```

`ACTIVE` 는 지금 쓰고 있는 것의 수고, `RECLAIMABLE` 은 지우면 확보되는 크기다. 위 출력에서는 컨테이너 네 개 가운데 하나만 실행 중이고, 컨테이너가 쓰는 이미지도 네 개 가운데 하나뿐이다. 볼륨 두 개는 멈춘 컨테이너의 것인데도 쓰는 것으로 세어 `RECLAIMABLE` 이 0 이다.

멈춘 컨테이너도 지우기 전까지는 이미지와 볼륨을 쓰고 있는 것으로 친다. 그래서 정리는 컨테이너부터 시작한다.

![컨테이너가 쓰고 있는 이미지와 볼륨](/assets/img/posts/docker-guide-02-container-cleanup/fig1-in-use.svg){: width="860"}
_그림 1. 화살표는 쓰고 있다는 뜻이다. 멈춘 컨테이너에서도 화살표가 나가므로 그 이미지와 볼륨은 지워지지 않는다. 화살표가 하나도 닿지 않는 것만 정리 대상이 된다._

`docker system df` 에는 컨테이너의 로그 파일이 나오지 않는다. 34 MB 짜리 로그를 쌓은 컨테이너도 크기는 12.3 kB 로 나온다. 디스크의 빈 공간이 줄었는데 여기서 원인이 보이지 않으면 6절의 방법으로 로그를 확인한다.

* * *

## 2. 컨테이너

아래의 `web` 은 컨테이너 이름, `memo` 는 Compose 프로젝트 이름이다. 지울 것의 이름으로 바꿔 쓴다.

### 하나만 지울 때

컨테이너와 그 안에서 고친 파일, 로그가 지워진다. 이미지, 볼륨, 마운트한 호스트의 폴더는 남는다.

```bash
docker stop web
docker rm web
```

`docker rm -f web` 은 실행 중인 컨테이너를 강제 종료하고 지운다. 프로그램이 쓰던 파일을 정리할 틈이 없으므로 데이터베이스에는 쓰지 않는다.

이름 없이 만들어진 익명 볼륨은 컨테이너를 지워도 남아서 쌓인다. 함께 지우려면 `docker rm -v web` 으로 지우거나 처음부터 `docker run --rm` 으로 띄운다. 이름 있는 볼륨은 두 방법에서 모두 남는다.

### Compose 프로젝트 하나를 지울 때

프로젝트의 컨테이너와 네트워크가 지워지고 이미지와 볼륨은 남는다. 이름 있는 볼륨에 둔 데이터는 `docker compose up -d` 로 다시 띄우면 그대로 있다. 익명 볼륨은 남아 있어도 다시 붙지 않고, 컨테이너 안에만 둔 파일은 없어진다.

```bash
docker compose ls -a               # 프로젝트의 이름과 상태
docker compose -p memo down
```

`-p` 로 이름을 적으면 `compose.yaml` 이 없는 폴더에서도 된다.

> `docker compose down -v` 는 이름 있는 볼륨까지 지운다. 데이터베이스의 내용이 모두 없어지고 되돌릴 수 없다.
{: .prompt-warning }

### 멈춘 컨테이너를 모두 지울 때

실행 중인 컨테이너는 남고, 멈춘 컨테이너는 모두 지워진다. 다시 켜려고 멈춰 둔 것도 지워지므로 목록을 먼저 본다.

```bash
docker ps -a --filter status=exited --filter status=created     # 지워질 것
docker container prune
docker container prune --filter "until=24h"                     # 만든 지 24시간이 지난 것만
```

```text
WARNING! This will remove all stopped containers.
Are you sure you want to continue? [y/N] y
Deleted Containers:
aa561b5cd0e96e54e57fe5316f3aec777e35c543aba7f716336506f43885b1a3
883e1f2e37f40136476c9571f8240066402db0f65c7f2cc2fb86669e67cbf4c8
e07af68b16c30973e4b0b799f49a4a49ba07fe3739725e4b4d379bfd79936e1c

Total reclaimed space: 20.48kB
```

### 멈추는 데 10초 걸릴 때

컨테이너의 주 프로세스가 종료 신호를 처리하지 않으면 `docker stop` 은 10초를 기다린 뒤 강제 종료한다. 원인과 고치는 방법은 [실습 4장](/posts/docker-guide-07-container-practice/)에 있다. 잃을 데이터가 없는 컨테이너라면 `docker stop -t 2 web` 처럼 기다리는 시간을 줄인다.

### 모든 컨테이너를 지우는 별칭

`docker rm -f $(docker ps -aq)` 를 `docker-clean` 같은 이름으로 등록해 두었다면 지운다. 실행 중인 것까지 모두 강제 종료하고 지우는 명령이라, 서버에서 잘못 치면 서비스가 전부 내려간다. bash 와 zsh 에서는 이렇게 지운다.

```bash
grep -n docker-clean ~/.bashrc ~/.zshrc 2>/dev/null     # 적어 둔 파일을 찾는다
sed -i.bak '/docker-clean/d' ~/.bashrc                  # 찾은 파일에서 그 줄을 지운다. 원본은 .bak 으로 남는다
unalias docker-clean                                    # 지금 열린 셸에서도 없앤다
```

PowerShell 은 프로필 파일에서 해당 줄을 지운다.

```text
notepad $PROFILE                       # docker-clean 이 적힌 줄을 지우고 저장한다
Remove-Item Function:\docker-clean     # 지금 열린 창에서도 없앤다
```

* * *

## 3. 이미지와 빌드 캐시

### 이미지

컨테이너가 쓰는 이미지는 그 컨테이너가 멈춰 있어도 남는다. `docker image prune` 은 태그(tag, 이미지 이름 뒤에 붙는 버전 표시)가 없는 이미지만 지우고, `-a` 를 붙이면 태그가 있는 이미지까지 지운다.

```bash
docker image ls                           # EXTRA 의 U 는 컨테이너가 쓰고 있다는 표시다
docker image ls --filter dangling=true    # 태그가 없는 이미지
docker image rm hello-world               # 하나를 지운다
docker image prune                        # 태그가 없는 이미지를 모두 지운다
docker image prune -a                     # 컨테이너가 쓰지 않는 이미지를 모두 지운다
```

태그가 없는 이미지를 dangling 이미지라 부른다. 29 부터는 `docker image ls` 에 나오지 않고, 필터나 `-a` 를 붙여야 보인다. 같은 태그의 새 이미지를 `docker pull` 로 받으면 태그가 새 이미지로 옮겨 가고 예전 것이 태그 없이 남는다. 태그를 적지 않고 빌드해도 생긴다. 새로 설치한 Engine 29 에서는 같은 태그로 다시 빌드해도 예전 이미지가 이렇게 남지 않는다.

`-a` 로 지운 이미지가 레지스트리에 있으면 다시 받으면 되지만, 빌드만 하고 올리지 않은 이미지는 다시 빌드해야 한다. **인터넷이 없는 분리망 서버에서는 `docker image prune -a` 를 쓰지 않는다.** 지운 이미지를 다시 받을 곳이 없다.

컨테이너가 쓰는 이미지를 `docker image rm` 으로 지우려 하면 오류가 난다.

```text
Error response from daemon: conflict: unable to delete alpine:3.25 (must be forced)
- container c9c81459bf66 is using its referenced image deacde40308b
```

어느 컨테이너인지는 `docker ps -a --filter ancestor=alpine:3.25` 로 찾는다.

### 빌드 캐시

빌드 캐시는 `docker build` 가 단계마다 저장해 둔 결과다. 지워도 이미지와 데이터는 그대로고, 다음 빌드가 처음부터 돌아 오래 걸린다.

```bash
docker builder prune                        # 이미지와 함께 쓰지 않는 캐시를 지운다
docker builder prune -a                     # 캐시를 모두 지운다
docker builder prune --filter until=168h    # 최근 7일 안에 쓴 것은 남긴다
```

이미지는 레이어(layer)라는 파일 묶음을 쌓아 만든 것이고, 빌드 캐시도 같은 레이어를 함께 쓴다. 이미지를 지워도 캐시가 그 레이어를 갖고 있으면 그만큼은 디스크가 비지 않는다. 1절의 상태에서 쓰지 않는 이미지를 모두 지우면, 빌드 캐시의 `RECLAIMABLE` 이 41.97 MB 에서 104.9 MB 로 늘어난다. 직접 빌드한 이미지를 지웠다면 캐시까지 지워야 디스크 공간이 빈다.

캐시는 두어도 한없이 늘지 않는다. 빌더가 60일 넘게 쓰지 않은 것과 크기 한도를 넘는 것을 알아서 지운다. 디스크가 모자랄 때만 직접 지우면 된다.

* * *

## 4. 네트워크와 볼륨

### 네트워크

실행 중인 컨테이너가 붙어 있지 않은 네트워크가 지워진다. 기본으로 있는 `bridge`, `host`, `none` 은 남는다.

```bash
docker network ls
docker network prune
```

네트워크는 디스크를 거의 쓰지 않지만 하나마다 주소 대역을 차지한다. 대역이 모자랄 때 생기는 문제는 [이론 7장](/posts/docker-network/)에 있다.

이미지나 볼륨과 달리, 멈춘 컨테이너만 쓰던 네트워크도 지워진다. 그 컨테이너는 `network … not found` 오류로 다시 시작되지 않으므로 지우고 새로 만들어야 한다. 멈춰 둔 컨테이너를 다시 켤 생각이면 `docker network prune` 을 쓰지 않는다.

### 볼륨

볼륨(volume)은 컨테이너를 지워도 남도록 데이터를 따로 두는 공간이다. 이름을 정해 만든 것이 이름 있는 볼륨이고, 이름 없이 만들어져 64자리 값이 붙은 것이 익명 볼륨이다. 둘의 차이는 [이론 6장](/posts/docker-storage/)에 있다.

`docker volume prune` 은 쓰는 컨테이너가 없는 익명 볼륨만 지운다. 이름 있는 볼륨은 쓰는 컨테이너가 없어도 남는다. `-a` 를 붙이면 이름 있는 볼륨까지 지운다.

익명 볼륨에도 지우면 안 되는 데이터가 있을 수 있다. 볼륨을 적지 않고 띄운 PostgreSQL 의 데이터가 그렇다. 그런 컨테이너를 지운 적이 있으면 `docker volume prune` 을 실행하기 전에 안을 먼저 본다. 방법은 아래의 이름 있는 볼륨과 같고, 볼륨 이름 자리에 64자리 값을 넣는다.

```bash
docker volume ls --filter dangling=true     # 어느 컨테이너도 쓰지 않는 볼륨
docker volume prune                         # 그 가운데 익명 볼륨만 지운다
```

> `docker compose down` 으로 내려 둔 프로젝트의 볼륨은 쓰는 컨테이너가 없는 볼륨이다. 이때 `docker volume prune -a` 를 실행하면 데이터베이스의 내용까지 지워지고 되돌릴 수 없다.
{: .prompt-warning }

이름 있는 볼륨은 한꺼번에 지우지 않고 하나씩 안을 보고 지운다. 아래의 `old-data` 는 지울 볼륨의 이름이다.

```bash
docker volume inspect old-data                               # 만든 날짜와 Compose 프로젝트 이름
docker run --rm -v old-data:/v:ro alpine:3.25 ls -la /v      # 안에 든 파일
```

남겨야 할 데이터가 있으면 [실습 7장](/posts/docker-volume-backup/)의 방법으로 먼저 백업한다. 지워도 되는 것이면 `docker volume rm old-data` 로 지운다. 멈춘 컨테이너라도 쓰고 있으면 `volume is in use` 오류가 난다.

* * *

## 5. prune 이 지우는 범위

표의 명령은 앞에 `docker` 를 붙여 쓴다. `안 쓰는 것` 은 쓰는 컨테이너가 없다는 뜻이다. 이미지와 볼륨은 멈춘 컨테이너도 세고, 네트워크는 실행 중인 컨테이너만 센다.

| 명령 | 컨테이너 | 네트워크 | 이미지 | 빌드 캐시 | 볼륨 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `container prune` | 멈춘 것 | | | | |
| `network prune` | | 안 쓰는 것 | | | |
| `image prune` | | | 태그 없는 것 | | |
| `image prune -a` | | | 안 쓰는 것 | | |
| `builder prune` | | | | 이미지와 함께 쓰지 않는 것 | |
| `builder prune -a` | | | | 모두 | |
| `volume prune` | | | | | 안 쓰는 익명 볼륨 |
| `volume prune -a` | | | | | 안 쓰는 볼륨 모두 |
| `system prune` | 멈춘 것 | 안 쓰는 것 | 태그 없는 것 | 이미지와 함께 쓰지 않는 것 | 남긴다 |
| `system prune -a` | 멈춘 것 | 안 쓰는 것 | 안 쓰는 것 | 모두 | 남긴다 |
| `system prune -a --volumes` | 멈춘 것 | 안 쓰는 것 | 안 쓰는 것 | 모두 | 안 쓰는 익명 볼륨 |

실행 중인 컨테이너와 그 컨테이너가 쓰는 이미지, 볼륨, 네트워크는 표의 어느 명령으로도 지워지지 않는다. `--volumes` 를 붙인 `docker system prune` 도 이름 있는 볼륨은 남긴다.

`docker system prune` 은 컨테이너, 네트워크, 볼륨, 이미지, 빌드 캐시 순서로 지운다. 멈춘 컨테이너가 먼저 없어지므로, 그 컨테이너만 쓰던 이미지와 익명 볼륨도 이어서 안 쓰는 것이 된다. `-a` 와 `--volumes` 를 함께 붙이면 멈춰 둔 컨테이너 하나 때문에 남아 있던 것까지 모두 지워진다. 지울 범위는 실행 전에 화면에 나온다.

```text
WARNING! This will remove:
  - all stopped containers
  - all networks not used by at least one container
  - all anonymous volumes not used by at least one container
  - all images without at least one container associated to them
  - all build cache

Are you sure you want to continue? [y/N]
```

지운 이미지를 다시 받을 수 있는 서버에서 정해진 시각에 자동으로 정리한다면 이미지와 빌드 캐시만 기간을 정해 지운다. `-f` 는 묻지 않고 지우라는 옵션이다.

```bash
docker image prune -af --filter "until=720h"      # 30일이 지났고 쓰지 않는 이미지
docker builder prune -f --filter until=168h
```

이미지의 `until` 이 어느 날부터 세는지는 이미지를 저장하는 방식에 따라 다르다. 지금 방식은 `docker info` 의 `Storage Driver` 에 나온다([이론 5장](/posts/docker-guide-08-image-basics/)). `overlayfs` 면 29 를 새로 설치했을 때의 방식이고, 그 이름의 이미지를 이 서버에서 처음 받거나 빌드한 날부터 센다. 같은 태그를 새로 받거나 다시 빌드해도 날짜는 그대로라서, 어제 새로 받은 이미지도 처음 받은 지 30일이 넘었고 쓰는 컨테이너가 없으면 지워진다. `overlay2` 면 예전 방식이고, 이미지가 만들어진 날부터 센다.

* * *

## 6. 로그 파일

### 큰 로그 찾기

Docker Engine 이 기본으로 쓰는 `json-file` 방식은 로그 크기에 제한이 없다. 로그를 많이 찍는 컨테이너 하나가 디스크를 다 채울 수 있다. Docker Desktop 은 4.94 부터 크기가 제한된 `local` 방식이 기본이라 이 문제가 거의 없다. Linux 서버에서는 이렇게 찾는다.

{% raw %}
```bash
sudo sh -c 'du -h /var/lib/docker/containers/*/*-json.log | sort -h | tail -5'
docker ps -a --filter id=e07af68b16c3 --format '{{.Names}}'    # 폴더 이름의 앞 12자리를 넣는다
```
{% endraw %}

### 이미 커진 로그 줄이기

로그 설정은 컨테이너를 만들 때 정해진다. 크기를 제한해서 컨테이너를 다시 만들면 예전 로그 파일은 예전 컨테이너와 함께 지워진다. 필요한 로그는 먼저 다른 파일로 저장한다. 컨테이너 안에서 고친 파일도 함께 없어진다. 아래처럼 `docker rm` 으로 지우고 다시 띄우면 익명 볼륨도 새로 생겨 예전 데이터가 보이지 않으므로, 남길 데이터는 지우기 전에 꺼내 둔다.

```bash
docker logs web > web.log 2>&1
docker stop web
docker rm web
docker run -d --name web -p 127.0.0.1:8080:80 \
  --log-driver local --log-opt max-size=10m --log-opt max-file=3 \
  nginx:1.31-alpine
```

포트, 마운트, 환경 변수처럼 처음에 준 옵션은 그대로 다시 적는다. 잊었으면 지우기 전에 `docker inspect web` 에서 확인한다. Compose 로 띄운 서비스는 `compose.yaml` 에 같은 설정을 적고 `docker compose up -d` 를 다시 실행하면 그 컨테이너만 새로 만든다.

```text
services:
  web:
    logging:
      driver: local
      options:
        max-size: "10m"
        max-file: "3"
```

서버 전체의 기본값을 바꾸는 방법은 [실습 3장](/posts/docker-engine-config/)에 있다. 기본값을 바꿔도 이미 만든 컨테이너는 예전 설정을 그대로 쓰므로 다시 만들어야 한다. Compose 에서는 `docker compose up -d --force-recreate` 로 만든다.

**실행 중인 컨테이너의 로그 파일을 `rm` 이나 `truncate` 로 건드리지 않는다.** Docker 는 이 파일을 엔진만 쓰는 것으로 정해 두었다. 파일을 지워도 엔진이 열어 둔 채라 디스크 공간이 비지 않고, `docker logs` 는 `no such file or directory` 오류를 낸다.

* * *

## 7. Docker Desktop 의 가상 디스크

### Windows

WSL 2 방식을 쓰는 Docker Desktop 은 이미지, 컨테이너, 볼륨을 가상 디스크 파일 하나에 담는다. 안에서 데이터가 늘면 파일이 커지지만, 안에서 지웠다고 파일이 바로 작아지지는 않는다. `docker system df` 의 숫자는 줄었는데 C 드라이브의 빈 공간이 그대로면 이 파일을 본다. 아래는 PowerShell 명령이다.

```text
Get-Item "$env:LOCALAPPDATA\Docker\wsl\disk\docker_data.vhdx" | Select-Object Length, LastWriteTime
```

지운 만큼 파일을 자동으로 줄이는 기능이 4.34 에 들어왔지만, 4.59 에서 안정성을 이유로 잠시 꺼 두었다. 4.103 까지의 릴리스 노트에는 다시 켰다는 내용이 없다. 지금 할 수 있는 것은 네 가지다.

- **그대로 두기** — 안에 생긴 빈 공간은 새로 받는 이미지가 다시 쓴다. 드라이브에 여유가 있으면 손대지 않아도 된다
- **다른 드라이브로 옮기기** — Settings 의 Resources(버전에 따라 VM resources) 안에 있는 Advanced 화면에서 Disk image location 을 바꾼다
- **파일만 줄이기** — 데이터를 둔 채 Windows 의 `diskpart` 로 압축한다. 순서는 아래에 있다
- **처음 상태로 비우기** — Troubleshoot 화면의 Clean up data 를 누른다. 컨테이너와 이미지가 모두 지워지고, 볼륨도 같은 파일에 들어 있으므로 남길 데이터는 먼저 백업한다

`diskpart` 로 압축하는 순서는 Docker 문서에는 없고 Docker 포럼에 올라온 것이다. 볼륨을 먼저 백업한다([실습 7장](/posts/docker-volume-backup/)). WSL 배포판도 모두 꺼지므로 하던 일을 저장하고, 관리자 권한으로 연 PowerShell 에서 실행한다.

```text
docker run --rm --privileged --pid=host alpine:3.25 nsenter -t 1 -m -- fstrim -v /var/lib/docker
docker desktop stop
wsl --shutdown
diskpart
```

첫 줄은 지운 영역을 비었다고 표시하는 명령이다. 이 표시가 있어야 압축할 때 그 영역이 빠진다. `diskpart` 가 뜨면 아래를 한 줄씩 친다. `<사용자>` 는 Windows 의 사용자 이름으로 바꾼다. 압축하는 동안에는 PC 를 끄지 않는다.

```text
select vdisk file="C:\Users\<사용자>\AppData\Local\Docker\wsl\disk\docker_data.vhdx"
attach vdisk readonly
compact vdisk
detach vdisk
exit
```

얼마나 줄어드는지는 PC 마다 다르다. 같은 포럼에는 113 GB 에서 94 GB 로 줄었다는 글도 있고, 그대로였다는 글도 있다.

### macOS

macOS 의 디스크 파일은 `Docker.raw` 다. 이미지를 지우면 몇 분 안에 디스크 공간이 빈다. 바로 비우려면 아래의 마지막 명령을 실행한다.

```bash
cd ~/Library/Containers/com.docker.docker/Data/vms/0/data
ls -klsh Docker.raw                                              # 맨 앞이 실제 크기, 뒤의 64G 는 최대 크기다
docker run --privileged --pid=host docker/desktop-reclaim-space
```

Finder 에 보이는 크기는 최대 크기일 수 있으니 `ls` 의 맨 앞 숫자로 판단한다. 설정에서 디스크의 최대 크기를 줄이면 파일을 새로 만들면서 컨테이너와 이미지, 볼륨이 모두 지워진다. 남길 데이터는 먼저 백업한다.

* * *

## 8. 정리

| 질문 | 답 |
| :--- | :--- |
| 무엇이 디스크를 쓰는지 보려면 | `docker system df` 와 `docker system df -v` 를 본다. 컨테이너의 로그는 나오지 않으므로 따로 본다 |
| 무엇부터 지우는가 | 멈춘 컨테이너부터 지운다. 남아 있으면 그 이미지와 볼륨도 지워지지 않는다 |
| 이름 있는 볼륨을 지우는 명령은 | `docker volume rm`, `docker volume prune -a`, `docker compose down -v` 다. 실행하기 전에 백업한다 |
| 이미지를 지웠는데 디스크 공간이 비지 않으면 | 빌드 캐시가 같은 레이어를 갖고 있는 것이다. `docker builder prune` 까지 실행한다 |
| 멈춰 둔 컨테이너가 다시 시작되지 않으면 | `docker network prune` 이 네트워크를 지웠을 수 있다. 컨테이너를 새로 만든다 |
| 로그 파일이 커졌으면 | 크기 제한을 붙여 컨테이너를 다시 만든다. 파일을 직접 지우지 않는다 |
| Windows 에서 지워도 C 드라이브가 비지 않으면 | 가상 디스크 파일은 저절로 줄지 않는다. 다른 드라이브로 옮기거나, 백업한 뒤 `diskpart` 로 압축한다 |

## 참고 자료

- Docker, [*Prune unused Docker objects*](https://docs.docker.com/engine/manage-resources/pruning/), [*docker system prune*](https://docs.docker.com/reference/cli/docker/system/prune/) — 명령마다 지우는 범위와 `until` 필터
- Docker, [*docker system df*](https://docs.docker.com/reference/cli/docker/system/df/) — 사용량 표를 읽는 법
- Docker, [*docker volume prune*](https://docs.docker.com/reference/cli/docker/volume/prune/), [*docker buildx prune*](https://docs.docker.com/reference/cli/docker/buildx/prune/) — 익명 볼륨과 이름 있는 볼륨, 캐시의 `until`
- Moby, [*daemon/prune.go*](https://github.com/moby/moby/blob/docker-v29.10.2/daemon/prune.go) — 네트워크를 쓰는 중으로 보는 기준
- Docker, [*Build garbage collection*](https://docs.docker.com/build/cache/garbage-collection/) — 빌더가 스스로 지우는 캐시
- Docker, [*JSON File logging driver*](https://docs.docker.com/engine/logging/drivers/json-file/), [*Local file logging driver*](https://docs.docker.com/engine/logging/drivers/local/) — 로그 크기 제한, 로그 파일을 직접 다루지 말라는 주의
- Docker, [*Docker Desktop release notes*](https://docs.docker.com/desktop/release-notes/) — 4.34 의 자동 정리, 4.59 의 일시 중지, 4.94 의 로그 기본값
- Docker, [*Docker Desktop WSL 2 backend*](https://docs.docker.com/desktop/features/wsl/), [*Back up and restore data*](https://docs.docker.com/desktop/settings-and-maintenance/backup-and-restore/) — 가상 디스크의 위치와 옮기기
- Docker, [*FAQs for Mac*](https://docs.docker.com/desktop/troubleshoot-and-support/faqs/macfaqs/), [*Troubleshoot Docker Desktop*](https://docs.docker.com/desktop/troubleshoot-and-support/troubleshoot/) — `Docker.raw` 의 크기, Clean up data
- Microsoft, [*compact vdisk*](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/compact-vdisk), Docker Community Forums, [*One-click script to shrink docker_data.vhdx on Windows*](https://forums.docker.com/t/one-click-script-to-shrink-docker-data-vhdx-on-windows-prune-fstrim-diskpart-compact/152616), [*VHDX grows by ~1.5GB after every update*](https://forums.docker.com/t/docker-desktop-wsl2-vhdx-grows-by-1-5gb-after-every-update-no-way-to-reclaim-space/151729) — 가상 디스크를 압축하는 명령과 순서, 줄어든 경우와 그대로인 경우
