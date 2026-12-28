---
title: "(Docker) 5. Docker 이미지 — 레이어, manifest, 태그와 다이제스트, 레지스트리, 플랫폼"
description: "Docker 이미지가 무엇으로 이루어져 있고 이름을 적었을 때 어떤 이미지가 선택되는지 정리한다 — 이미지에 든 파일과 실행 설정, 레이어와 컨테이너의 쓰기 레이어, index·manifest·config 의 관계, 태그와 다이제스트의 차이, 레지스트리에서 받는 규칙과 횟수 제한, CPU 아키텍처, docker image ls 에 나오는 두 가지 크기, 그리고 이미지가 고정하는 것과 고정하지 않는 것까지."
date: 2025-02-28 10:00:00 +0900
slug: 'docker-guide-08-image-basics'
categories: [Dev, Docker]
series: docker
series_order: 5
tags: [docker, docker-theory, image, layer, overlayfs, manifest, digest, registry, multi-platform, containerd]
---

이번 장에서는 Docker 이미지가 무엇으로 이루어져 있는지, 그리고 이름과 태그를 적었을 때 어떤 이미지가 선택되는지 다루겠다. 이미지(image)는 컨테이너를 만드는 데 필요한 파일과 실행 설정을 묶어 둔 것이다. 파일 하나로 되어 있지 않고 여러 조각으로 나뉘어 저장된다.

같은 태그를 쓴 두 서버의 동작이 서로 다르거나, 다른 PC 에서 만든 이미지가 `exec format error` 로 뜨지 않을 때 이 구조를 알면 원인을 좁힐 수 있다. 명령은 bash 와 zsh 에 맞춰 적었고, JSON 에서 필요한 값만 고르는 데 `jq` 를 쓴다. Windows 에서는 WSL 의 셸에서 실행한다.

* * *

## 1. 이미지에 들어 있는 것

### 파일

`nginx:1.31-alpine` 이미지에는 Nginx 실행 파일과 그것이 쓰는 라이브러리, 기본 설정 파일, 그리고 Alpine Linux 의 셸과 기본 명령이 들어 있다. 모두 커널 바깥, 곧 사용자 공간(user space)에서 쓰는 파일이다. 커널은 들어 있지 않다. 어느 배포판의 이미지로 만들었든 컨테이너는 엔진이 도는 호스트의 커널을 쓰고, 그 원리는 [3장](/posts/docker-guide-05-container-vs-hypervisor/)에 있다.

배포판의 파일이 꼭 있어야 하는 것도 아니다. `hello-world` 이미지에는 `/hello` 라는 실행 파일 하나만 들어 있다. 이런 이미지에는 셸이 없어서 `sh` 를 실행하려고 하면 `"sh": executable file not found in $PATH` 라는 오류가 난다.

### 실행 설정

파일과 함께 컨테이너를 어떻게 시작할지 적은 설정이 들어 있다. 아래 명령은 받아 둔 이미지에서 읽으므로, 이미지가 없으면 `docker pull nginx:1.31-alpine` 을 먼저 실행한다.

{% raw %}
```bash
docker image inspect -f '{{json .Config}}' nginx:1.31-alpine \
  | jq -r 'to_entries[] | "\(.key): \(.value)"' | cut -c1-100
```
{% endraw %}

```text
ExposedPorts: {"80/tcp":{}}
Env: ["PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin","NGINX_VERSION=1.31.11","P
Entrypoint: ["/docker-entrypoint.sh"]
Cmd: ["nginx","-g","daemon off;"]
WorkingDir: /
Labels: {"maintainer":"NGINX Docker Maintainers <docker-maint@nginx.com>"}
StopSignal: SIGQUIT
```

`Entrypoint` 뒤에 `Cmd` 를 이어 붙인 것이 컨테이너가 시작할 때 실행하는 명령이다. 여기 적힌 값은 기본값이라 `docker run` 의 옵션으로 바꿀 수 있다. `ExposedPorts` 는 이 이미지가 80 포트를 쓴다고 적어 둔 정보이고, 이것만으로 호스트의 포트가 열리지는 않는다. 포트를 게시하는 원리는 [7장](/posts/docker-network/)에 있다.

### 호스트에 설치할 때와 다른 점

호스트에 `apt install nginx` 로 설치하면 Nginx 는 그 배포판의 라이브러리를 다른 프로그램과 함께 쓴다. 이미지로 띄우면 필요한 라이브러리가 이미지 안에 따로 있으므로 버전이 다른 Nginx 여러 개를 나란히 띄울 수 있고, 컨테이너와 이미지를 지우면 설치한 파일도 남지 않는다. 설정 파일을 준비해야 하는 것은 어느 쪽이나 같다.

* * *

## 2. 레이어와 쓰기 레이어

### 레이어

이미지의 파일은 레이어(layer)로 나뉘어 있다. 레이어 하나에는 그 아래 레이어들과 비교해 추가되거나 바뀌거나 지워진 파일이 들어 있고, 레이어를 아래부터 차례로 겹치면 전체 파일이 된다.

이미지는 Dockerfile 이라는 파일에 적어 둔 순서대로 만든다. 명령을 실행하는 `RUN`, 파일을 넣는 `COPY` 같은 단계를 차례로 적고, 파일을 바꾸는 단계마다 레이어가 하나 쌓인다. 쓰는 방법은 [실습 5장](/posts/docker-image-build/)에 있다. 이미지를 만들 때 실행한 명령과 명령마다 늘어난 크기는 `docker image history` 에 나온다. 맨 아래 줄이 처음 실행한 명령이다.

{% raw %}
```bash
docker image history --format 'table {{.Size}}\t{{.CreatedBy}}' nginx:1.31-alpine
```
{% endraw %}

```text
SIZE      CREATED BY
52.3MB    RUN /bin/sh -c set -x     && apkArch="$(cat …
0B        ENV ACME_VERSION=0.4.2
...
0B        CMD ["nginx" "-g" "daemon off;"]
...
16.4kB    COPY 30-tune-worker-processes.sh /docker-ent…
...
8.19kB    COPY docker-entrypoint.sh / # buildkit
11.9MB    RUN /bin/sh -c set -x     && addgroup -g 101…
...
0B        ENV NGINX_VERSION=1.31.11
...
9.09MB    ADD alpine-minirootfs-3.24.4-x86_64.tar.gz /…
```

전체 기록은 20줄이고 레이어는 8개다. 크기가 0B 인 12줄은 환경 변수나 실행 명령처럼 설정만 바꾼 것이라 레이어가 없다. `--format` 없이 실행하면 `IMAGE` 열이 맨 위 줄만 채워지고 나머지는 `<missing>` 으로 나온다. 오류가 아니라 중간 단계에는 따로 붙은 이미지 ID 가 없다는 뜻이다.

레이어는 한번 만들어지면 바뀌지 않으므로 여러 이미지가 함께 쓸 수 있다. `debian:13-slim` 과 `python:3.14-slim` 은 첫 레이어가 같다. 한쪽이 이미 있으면 다른 쪽을 받을 때 그 레이어는 내려받지 않고, 디스크에도 한 번만 저장한다.

### 쓰기 레이어

**컨테이너를 만들 때 이미지의 파일을 복사하지 않는다.** 이미지의 레이어는 읽기 전용으로 함께 쓰고, 컨테이너마다 쓰기 레이어(writable layer)를 하나씩 맨 위에 얹는다. 컨테이너가 만들거나 고친 파일은 모두 여기에 들어간다. 이렇게 겹친 레이어를 한 벌의 파일로 보여 주는 것은 Linux 커널의 overlayfs 다.

![이미지 레이어와 컨테이너의 쓰기 레이어](/assets/img/posts/docker-guide-08-image-basics/fig1-layers.svg){: width="860"}
_그림 1. 두 컨테이너가 아래의 이미지 레이어를 함께 쓴다. A 가 index.html 을 고치고 50x.html 을 지워도 바뀌는 것은 A 의 쓰기 레이어뿐이라, B 에서는 두 파일이 그대로 보인다. 이미지 레이어는 여덟 개 가운데 셋만 그렸다._

이미지에 있던 파일을 고치면 먼저 그 파일 전체를 쓰기 레이어로 복사하고, 복사본을 고친다. 이 방식을 copy-on-write 라 한다. 내용은 그대로 두고 권한만 바꿔도 파일 전체가 복사된다. 파일을 지우면 아래 레이어의 파일은 그대로 있고, 쓰기 레이어에 그 파일을 가리는 표시(whiteout)가 생긴다.

같은 이미지로 컨테이너 `a` 와 `b` 를 띄운 뒤, `a` 에서만 파일 하나를 고치고 하나를 지우고 30 MiB 짜리 파일을 만들면 이렇게 된다.

{% raw %}
```bash
docker run -d --name a nginx:1.31-alpine
docker run -d --name b nginx:1.31-alpine
docker exec a sh -c 'cd /usr/share/nginx/html; echo "<!-- test -->" >> index.html; rm 50x.html'
docker exec a dd if=/dev/zero of=/tmp/big bs=1M count=30

docker diff a | grep -E 'html|tmp'
docker ps -s --format 'table {{.Names}}\t{{.Size}}'
```
{% endraw %}

```text
C /tmp
A /tmp/big
C /usr/share/nginx/html
C /usr/share/nginx/html/index.html
D /usr/share/nginx/html/50x.html

NAMES     SIZE
b         81.9kB (virtual 73.5MB)
a         31.6MB (virtual 105MB)
```

`docker diff` 는 쓰기 레이어에 생긴 변화를 보여 준다. `A` 는 추가, `C` 는 변경, `D` 는 삭제다. `SIZE` 의 앞쪽 숫자가 그 컨테이너의 쓰기 레이어 크기이고, `virtual` 은 거기에 함께 쓰는 이미지의 파일까지 더한 값이다. 이미지의 파일은 73 MB 가 넘지만 컨테이너가 둘이라고 두 벌이 되지는 않는다. `b` 의 81.9 kB 는 Nginx 가 시작하면서 만들고 고친 파일이다.

`docker rm -f a b` 로 두 컨테이너를 지우면 쓰기 레이어도 함께 없어진다. 남겨야 할 데이터를 두는 곳은 [6장](/posts/docker-storage/)에 정리했다.

### 뒤 레이어에서 지운 파일

이미지를 만들 때도 같은 규칙이 적용된다. 앞 레이어에 들어간 파일을 뒤 레이어에서 지우면 가리는 표시만 더해지고, 파일은 앞 레이어에 그대로 남는다. `alpine:3.25` 위에서 압축되지 않는 50 MiB 짜리 파일을 `RUN` 으로 만들고 다음 `RUN` 에서 지우면, 컨테이너에서는 파일이 보이지 않는데 이미지는 디스크를 118 MB 차지한다. 엔진이 압축된 레이어와 풀어 둔 파일을 함께 보관하므로(7절) 50 MiB 가 두 번 들어간 크기다. 한 `RUN` 안에서 만들고 지우면 13 MB 로, 원래 `alpine:3.25` 의 13.1 MB 와 거의 같다.

그래서 내려받은 압축 파일이나 패키지 목록은 그것을 만든 `RUN` 안에서 지운다. 비밀번호나 키는 같은 `RUN` 에서 지우는 것만으로는 부족하다. `COPY` 로 넣으면 그 자체가 레이어가 되고, `ARG` 로 넘긴 값은 `docker image history` 에 남는다. **한 레이어에 들어간 비밀값은 뒤에서 지워도 이미지를 받은 사람이 꺼낼 수 있다.** 빌드할 때 비밀값을 넘기는 방법은 [실습 5장](/posts/docker-image-build/)에 있다.

* * *

## 3. index, manifest, config

이미지를 이루는 조각은 네 종류다. 형식은 OCI(Open Container Initiative)의 이미지 명세로 정해져 있어서 Docker 가 아닌 도구도 같은 이미지를 쓴다.

| 조각 | 들어 있는 것 | 보는 명령 |
| :--- | :--- | :--- |
| index | 플랫폼마다 어느 manifest 를 쓸지 적은 목록 | `docker buildx imagetools inspect <이미지>` |
| manifest | 한 플랫폼용 이미지를 이루는 config 와 레이어의 목록 | 아래의 `--raw` 명령 |
| config | 실행 설정, OS 와 CPU 종류, 만든 기록 | `docker image inspect <이미지>` |
| 레이어 | 추가되거나 바뀌거나 지워진 파일 | `docker image history <이미지>` |

![태그에서 레이어까지 이어지는 구조](/assets/img/posts/docker-guide-08-image-basics/fig2-image-objects.svg){: width="860"}
_그림 2. 태그는 index 를 가리키고, 호스트에 맞는 manifest 를 거쳐 config 와 레이어에 닿는다. 파란색이 amd64 호스트가 받는 조각이다. 화살표가 가리키는 조각은 모두 다이제스트로 적혀 있다._

조각의 이름은 내용으로 계산한 SHA-256 값이고, 이것을 다이제스트(digest)라 한다. index 는 manifest 를, manifest 는 config 와 레이어를 다이제스트로 적어 둔다. 레이어 하나가 바뀌면 그 다이제스트를 적은 manifest 의 내용이 달라지고, 그 manifest 를 적은 index 도 달라진다. 그래서 index 의 다이제스트가 같으면 그 아래의 조각도 모두 같다.

index 에서 amd64 용 manifest 를 찾아 그 안을 보면 다음과 같다. 이미지를 보관하고 나눠 주는 서버인 레지스트리(registry)에서 목록만 읽으므로, 이미지를 받지 않아도 된다.

```bash
D=$(docker buildx imagetools inspect --raw nginx:1.31-alpine \
  | jq -r '.manifests[] | select(.platform.architecture == "amd64") | .digest')
docker buildx imagetools inspect --raw nginx@$D \
  | jq -r '.config, .layers[] | "\(.digest[0:19])  \(.size)  \(.mediaType)"'
```

```text
sha256:1ee6c31b8203  12324  application/vnd.oci.image.config.v1+json
sha256:881fc932939e  3853673  application/vnd.oci.image.layer.v1.tar+gzip
sha256:430378e043df  4422386  application/vnd.oci.image.layer.v1.tar+gzip
sha256:a9c6fa43bf1a  629  application/vnd.oci.image.layer.v1.tar+gzip
...
sha256:2059805b74b5  20511227  application/vnd.oci.image.layer.v1.tar+gzip
```

줄인 부분까지 모두 아홉 줄이고, 첫 줄이 config, 나머지 여덟 줄이 레이어다. 가운데 숫자는 바이트 단위의 크기다. 레이어는 gzip 으로 압축된 상태라 `history` 에 나온 값보다 작다. 여덟 개를 더하면 28.8 MB 다.

`docker image inspect` 의 `RootFS.Layers` 에 나오는 값은 여기 적힌 다이제스트와 다르다. 그쪽은 압축을 푼 내용으로 계산한 값이다. 두 이미지가 레이어를 함께 쓰는지 볼 때는 같은 종류의 값끼리 비교한다.

index 를 열어 보면 플랫폼이 `unknown/unknown` 으로 적힌 항목이 섞여 있다. 어떤 소스와 도구로 빌드했는지 적은 증명 자료(attestation)이고, 실행하는 이미지가 아니다. containerd 이미지 저장소(7절)를 쓰는 엔진은 호스트의 플랫폼에 딸린 증명 자료를 이미지와 함께 받는다. 이 이미지에서는 0.9 MB 이고, 레이어의 28.8 MB 와 더하면 7절의 `CONTENT SIZE` 에 나오는 29.7 MB 가 된다.

* * *

## 4. 이름, 태그, 다이제스트

### 이름의 형식

`nginx` 는 줄여 쓴 이름이다. 줄이지 않고 적으면 `docker.io/library/nginx:latest` 가 된다.

| 부분 | `docker.io/library/nginx:1.31-alpine` 에서 | 적지 않으면 |
| :--- | :--- | :--- |
| 레지스트리 주소 | `docker.io` | Docker Hub 인 `docker.io` |
| 네임스페이스 | `library` | 공식 이미지가 있는 `library` |
| 저장소 | `nginx` | 반드시 적는다 |
| 태그 | `1.31-alpine` | `latest` |

Docker Hub 가 아닌 곳의 이미지는 `registry.example.com:5000/team/app:1.0` 처럼 주소부터 적는다. 여기서 말하는 네임스페이스는 올린 사람이나 조직의 이름이고, 커널의 네임스페이스와는 상관없다.

### 태그

태그(tag)는 저장소 안에서 이미지 하나를 가리키는 이름이다. 올리는 사람이 같은 태그를 다른 이미지에 다시 붙일 수 있다. 내용이 다른 이미지 두 개를 `localhost:5000/app:1.0` 이라는 같은 이름으로 차례로 올려 보면, 태그로 실행했을 때는 나중 것이 뜨고 첫 이미지의 다이제스트로 실행했을 때는 처음 것이 뜬다.

`nginx:1.31-alpine` 도 1.31 계열의 새 버전이 나오면 그쪽으로 옮겨 간다. `latest` 는 태그를 적지 않았을 때 쓰는 이름이고, 가장 새 버전이라는 보장은 없다.

### 다이제스트

다이제스트는 내용으로 계산한 값이라 옮겨 붙일 수 없다. 레지스트리에 있는 index 를 읽어 SHA-256 을 계산하면 로컬 이미지에 적힌 다이제스트와 같은 값이 나온다.

{% raw %}
```bash
docker buildx imagetools inspect --raw nginx:1.31-alpine | sha256sum
docker image inspect -f '{{index .RepoDigests 0}}' nginx:1.31-alpine
```
{% endraw %}

```text
25a0ee122bb000ec1286aa01f6dd34c8e01fb1a2c730e723398c513093cdc2c8  -
nginx@sha256:25a0ee122bb000ec1286aa01f6dd34c8e01fb1a2c730e723398c513093cdc2c8
```

두 값이 다르다면 이미지를 받은 뒤에 태그가 다른 이미지로 옮겨 간 것이다.

`nginx@sha256:25a0...` 처럼 다이제스트로 적으면 언제 어디서 받아도 같은 이미지가 온다. `nginx:1.31-alpine@sha256:25a0...` 처럼 태그와 함께 적으면 다이제스트가 기준이 되고, 태그는 사람이 알아보는 용도로만 남는다. 다만 보안 수정이 들어간 새 이미지도 저절로 들어오지 않으므로, 다이제스트로 고정했다면 주기를 정해 새 값으로 바꾼다.

**배포에는 `latest` 를 쓰지 않는다.** 버전이 든 태그를 쓰고, 똑같은 이미지를 다시 받아야 하는 곳은 다이제스트로 고정한다.

* * *

## 5. 레지스트리와 pull

레지스트리에서 이미지를 내려받는 명령이 `docker pull` 이다. 태그가 가리키는 index 를 받아 호스트의 플랫폼에 맞는 manifest 를 고르고, config 와 아직 없는 레이어만 내려받는다. 레이어는 기본으로 세 개씩 동시에 받는다.

### 이미 받아 둔 이미지

`docker run` 은 이미지가 호스트에 없을 때만 받는다. **같은 태그의 이미지가 이미 있으면 레지스트리에 새것이 있는지 확인하지 않는다.** 몇 달 전에 받아 둔 `nginx:1.31-alpine` 이 있으면 그것이 실행된다. 새로 받으려면 `docker pull` 을 실행하거나 `docker run` 에 `--pull always` 를 붙인다.

같은 태그를 쓰는 두 서버의 동작이 다르다면 받은 날이 달라서일 수 있다. 4절의 `docker image inspect` 명령을 양쪽에서 실행해 다이제스트가 같은지 먼저 비교한다.

### 공식 이미지

Docker Hub 에는 누구나 이미지를 올릴 수 있다. `library` 네임스페이스에 있는 것이 Docker Official Images 이고, `nginx`, `python`, `postgres` 처럼 이름만 적는 이미지가 여기에 속한다. 소프트웨어를 만든 회사가 직접 올리고 Docker 가 그 회사를 확인한 이미지에는 Verified Publisher 표시가 붙는다. 둘 다 아닌 이미지는 누가 어떤 Dockerfile 로 만들었는지 보고 쓴다.

### 받기 한도

Docker Hub 는 6시간 동안 받을 수 있는 횟수를 제한한다.

| 사용자 | 6시간 한도 |
| :--- | :--- |
| 로그인하지 않음 | 100회. IPv4 주소 하나(IPv6 는 /64 대역)마다 센다 |
| 무료 계정(Personal)으로 로그인 | 200회 |
| 유료 구독(Pro, Team, Business) | 제한 없음. 공정 사용 정책은 적용된다 |

공인 IP 하나로 나가는 사무실이나 CI 서버에서는 로그인하지 않은 사람들이 100회를 나눠 쓰게 된다. 한도를 넘으면 429 오류와 함께 `You have reached your pull rate limit` 라는 메시지가 나온다. 이미 받은 태그가 바뀌었는지 확인만 하는 요청은 횟수에 들어가지 않는다. 4절의 `docker buildx imagetools inspect --raw` 는 목록의 내용을 읽어 오므로 한 번으로 센다.

### 받지 못할 때

```text
Error response from daemon: failed to resolve reference "docker.io/library/nginx:9.99":
docker.io/library/nginx:9.99: not found

Error response from daemon: pull access denied for no-such-image-abcxyz, repository does not exist
or may require 'docker login'
```

위는 저장소는 있지만 그 태그가 없을 때, 아래는 저장소가 없거나 비공개일 때 나온다. Docker Hub 는 둘을 구분해 주지 않으므로, 이름이 맞다면 로그인했는지 확인한다.

* * *

## 6. 플랫폼

컨테이너 안의 프로그램은 호스트의 CPU 에서 그대로 실행된다. 그래서 이미지에 든 실행 파일이 그 CPU 용으로 만들어져 있어야 한다. OS 와 CPU 아키텍처를 묶어 플랫폼(platform)이라 하고 `linux/amd64` 처럼 적는다. Intel 과 AMD 의 64비트 CPU 가 amd64, Apple silicon Mac 이 arm64 다.

태그 하나에 여러 플랫폼용 이미지를 담을 수 있고, Docker 는 그중 호스트에 맞는 것을 고른다. 어떤 플랫폼이 있는지는 `--tree` 로 본다. 아직 실험 기능으로 표시된 옵션이라 출력 모양은 바뀔 수 있다.

```bash
docker image ls --tree nginx:1.31-alpine
```

```text
IMAGE                   ID             DISK USAGE   CONTENT SIZE   EXTRA
nginx:1.31-alpine       25a0ee122bb0        103MB         29.7MB   U
├─ linux/amd64          fce2b71d8490        102MB         28.8MB   U
├─ linux/arm/v6         05386f97eed3           0B             0B
├─ linux/arm/v7         507fcd96a3c3           0B             0B
├─ linux/arm64/v8       a8fb18930226           0B             0B
...
└─ linux/s390x          af45f481a274           0B             0B
```

이 이미지에는 플랫폼이 여덟 개 있고, 크기가 0B 인 줄은 이 호스트에 받지 않은 것이다.

플랫폼이 맞지 않으면 두 가지 오류 가운데 하나가 난다.

- `exec /bin/uname: exec format error` — 다른 CPU 용 실행 파일을 실행했다. 호스트의 플랫폼용 이미지로 바꾸거나 그 플랫폼용으로 다시 빌드한다
- `no matching manifest for linux/... in the manifest list entries` — 그 태그에 호스트의 플랫폼용 이미지가 없다. 그 플랫폼을 지원하는 태그나 다른 이미지를 찾는다. 직접 만든 이미지면 그 플랫폼용으로 다시 빌드한다

arm64 인 Mac 에서 만든 이미지를 amd64 서버로 옮기면 어떻게 옮겼는지에 따라 오류가 다르다. 지금의 `docker build` 는 플랫폼이 하나여도 증명 자료와 함께 index 로 묶는다. 그래서 레지스트리에 올린 것은 서버에서 받을 때 둘째 오류로 멈춘다. `docker save` 로 저장한 파일을 옮겨 `docker load` 로 넣은 것은 실행할 때 첫째 오류가 난다. 여러 플랫폼용으로 빌드하는 방법은 [실습 5장](/posts/docker-image-build/)에 있다.

다른 CPU 의 명령을 번역해 주는 에뮬레이터인 QEMU 를 등록해 두면 플랫폼이 다른 이미지도 실행된다. Docker Desktop 에는 들어 있고, Linux 에 설치한 엔진에는 따로 등록해야 한다. 등록하는 명령도 [실습 5장](/posts/docker-image-build/)에 있다. 원래 CPU 에서 돌릴 때보다 훨씬 느릴 수 있으므로 동작을 시험하는 데만 쓴다.

* * *

## 7. 로컬 이미지 저장소

### 두 가지 저장 방식

받은 이미지를 호스트에 보관하는 방식은 두 가지다. Engine 29 를 새로 설치하면 containerd 이미지 저장소를 쓰고, 그 전 버전에서 업그레이드한 서버는 예전 방식을 계속 쓴다.

| | containerd 이미지 저장소 | 예전 방식(overlay2) |
| :--- | :--- | :--- |
| `docker info` 의 `Storage Driver` | `overlayfs` | `overlay2` |
| 이미지가 쌓이는 폴더 | `/var/lib/containerd` | `/var/lib/docker` |
| 디스크에 두는 것 | 압축된 원본과 풀어 둔 파일 | 풀어 둔 파일 |
| 여러 플랫폼과 증명 자료 | 한 태그에 함께 보관한다 | 보관하지 못한다 |

새 방식은 받은 그대로의 압축된 레이어도 남겨 두므로 같은 이미지라도 디스크를 더 쓴다. 그 대신 다시 올릴 때 압축을 새로 하지 않아도 된다. 방식을 바꾸면 그동안 받은 이미지와 컨테이너가 목록에서 보이지 않게 된다. 지워진 것은 아니며, 바꾸는 순서와 폴더를 옮기는 방법은 [실습 3장](/posts/docker-engine-config/)에 있다.

### docker image ls 읽기

containerd 이미지 저장소를 쓰는 엔진에서는 이렇게 나온다.

```text
IMAGE               ID             DISK USAGE   CONTENT SIZE   EXTRA
debian:13-slim      faa19aad47c2        120MB         31.9MB
nginx:1.31-alpine   25a0ee122bb0        103MB         29.7MB   U
python:3.14-slim    6d1ef73b35eb        182MB           46MB
```

- **ID** — index 의 다이제스트 앞부분이다. 4절에서 계산한 값의 앞 12자리와 같다
- **CONTENT SIZE** — 압축된 원본의 크기다. 레지스트리에서 내려받는 양에 가깝다
- **DISK USAGE** — 압축된 원본에 풀어 둔 파일까지 더한 크기다. Nginx 는 29.7 MB 에 2절의 `virtual` 로 본 73.5 MB 를 더해 103 MB 가 된다
- **EXTRA** — `U` 는 이 이미지로 만든 컨테이너가 있다는 표시다

예전 방식을 쓰는 서버에서는 같은 이미지라도 값이 다르다. `ID` 는 config 의 다이제스트 앞부분이고, `CONTENT SIZE` 는 0B, `DISK USAGE` 는 풀어 둔 파일만의 크기다. 위의 Nginx 이미지라면 `ID` 가 `1ee6c31b8203`, `DISK USAGE` 가 69.1 MB 로 나온다. 2절에서 본 73.5 MB 는 파일마다 차지한 디스크 블록을 더한 값이고, 69.1 MB 는 파일의 길이를 더한 값이라 조금 작다. `--tree` 를 붙여도 플랫폼별 줄은 나오지 않는다.

여러 줄의 `DISK USAGE` 를 더해도 실제 사용량이 되지는 않는다. 함께 쓰는 레이어가 줄마다 들어 있기 때문이다. `debian:13-slim` 의 120 MB 가운데 118 MB 는 `python:3.14-slim` 과 겹친다. 겹치는 몫을 뺀 크기는 `docker system df -v` 의 `UNIQUE SIZE` 에 나온다.

`REPOSITORY`, `TAG`, `IMAGE ID`, `CREATED`, `SIZE` 열이 나오던 예전 표는 `--format table` 을 붙이면 볼 수 있다. 태그가 없는 이미지는 29 부터 목록에서 빠졌고, `-a` 를 붙여야 나온다.

* * *

## 8. 이미지가 고정하는 것과 고정하지 않는 것

이미지를 쓰면 개발한 PC 와 서버에서 같은 파일로 프로그램을 돌릴 수 있다. 그렇다고 실행 환경 전체가 같아지는 것은 아니다.

| 항목 | 고정되는가 | 내용 |
| :--- | :--- | :--- |
| 프로그램과 라이브러리 | 고정된다 | 다이제스트와 플랫폼이 같으면 파일이 모두 같다 |
| 실행 설정 | 기본값만 | 시작 명령, 환경 변수, 사용자는 `docker run` 에서 바꿀 수 있다 |
| 태그 | 아니다 | 같은 태그가 나중에 다른 이미지를 가리킬 수 있다 |
| CPU 아키텍처 | 아니다 | 같은 태그라도 amd64 와 arm64 에서 실행되는 파일은 다르다 |
| 커널 | 아니다 | 호스트의 커널을 쓴다. 커널 버전에 기대는 기능은 호스트마다 다르게 동작할 수 있다 |
| 메모리와 CPU 한도, 네트워크 | 아니다 | 컨테이너를 실행할 때 정한다 |
| 데이터 | 아니다 | 볼륨과 바인드 마운트에 있고 이미지에는 들어가지 않는다 |

같은 이미지인데 한 서버에서만 문제가 나면 이 표를 위에서부터 대조한다. 다이제스트와 플랫폼은 `docker image inspect`, 커널은 `uname -r`, 실행할 때 준 설정은 `docker inspect <컨테이너>` 로 본다.

* * *

## 9. 정리

| 질문 | 답 |
| :--- | :--- |
| 이미지에는 무엇이 들어 있는가 | 사용자 공간의 파일과 실행 설정이다. 커널은 없고 호스트의 것을 쓴다 |
| 컨테이너를 만들 때 파일을 복사하는가 | 하지 않는다. 이미지의 레이어를 함께 쓰고 컨테이너마다 쓰기 레이어를 하나 얹는다 |
| 뒤 레이어에서 파일을 지우면 작아지는가 | 작아지지 않는다. 가려질 뿐 앞 레이어에 남는다. 같은 `RUN` 안에서 지운다 |
| 태그와 다이제스트는 무엇이 다른가 | 태그는 다른 이미지로 옮겨 갈 수 있는 이름이고, 다이제스트는 내용으로 계산해 바뀌지 않는 값이다 |
| `latest` 는 최신 버전인가 | 태그를 적지 않았을 때 쓰는 이름일 뿐이다. 배포에는 버전이 든 태그나 다이제스트를 쓴다 |
| `docker run` 은 새 이미지를 확인하는가 | 같은 태그가 호스트에 있으면 확인하지 않는다. `docker pull` 이나 `--pull always` 를 쓴다 |
| `exec format error` 는 왜 나는가 | 호스트와 다른 CPU 용 실행 파일이 든 이미지이기 때문이다 |
| `DISK USAGE` 와 `CONTENT SIZE` 는 | containerd 이미지 저장소에서 앞은 압축된 원본과 풀어 둔 파일을 더한 크기, 뒤는 압축된 원본만의 크기다 |
| 이미지가 같으면 동작도 같은가 | 파일은 같다. 커널, CPU, 실행할 때 준 설정과 데이터는 따로 맞춰야 한다 |

## 참고 자료

- Open Containers, *OCI Image Format Specification*, [*Image Index*](https://github.com/opencontainers/image-spec/blob/main/image-index.md), [*Manifest*](https://github.com/opencontainers/image-spec/blob/main/manifest.md), [*Config*](https://github.com/opencontainers/image-spec/blob/main/config.md), [*Layer*](https://github.com/opencontainers/image-spec/blob/main/layer.md) — 네 조각의 내용, 다이제스트로 이어지는 관계, 지운 파일을 적는 방식
- Docker, [*Storage drivers*](https://docs.docker.com/engine/storage/drivers/), [*OverlayFS storage driver*](https://docs.docker.com/engine/storage/drivers/overlayfs-driver/) — 읽기 전용 레이어와 쓰기 레이어, copy-on-write, `docker ps -s` 의 크기
- Linux Kernel Documentation, [*Overlay Filesystem*](https://docs.kernel.org/filesystems/overlayfs.html) — 권한만 바꿔도 파일 전체를 복사하는 동작과 whiteout
- Docker, [*docker image tag*](https://docs.docker.com/reference/cli/docker/image/tag/), [*docker image pull*](https://docs.docker.com/reference/cli/docker/image/pull/) — 이름의 형식과 기본값, 다이제스트로 받기, 동시에 받는 레이어 수
- Docker, [*docker container run*](https://docs.docker.com/reference/cli/docker/container/run/) — `--pull` 의 기본값
- Docker, [*Trusted content*](https://docs.docker.com/docker-hub/image-library/trusted-content/), [*Docker Hub pull usage and limits*](https://docs.docker.com/docker-hub/usage/pulls/) — 공식 이미지와 Verified Publisher, 6시간 받기 한도와 세는 방법
- Docker, [*Multi-platform builds*](https://docs.docker.com/build/building/multi-platform/) — 플랫폼을 고르는 방식과 QEMU 의 속도
- BuildKit, [*Attestation storage*](https://github.com/moby/buildkit/blob/v0.35.2/docs/attestations/attestation-storage.md) — index 의 `unknown/unknown` 항목
- Docker, [*containerd image store with Docker Engine*](https://docs.docker.com/engine/storage/containerd/), [*Docker Engine version 29 release notes*](https://docs.docker.com/engine/release-notes/29/) — 새로 설치한 엔진의 기본 저장소, 디스크 사용량의 차이, `docker image ls` 의 바뀐 화면
