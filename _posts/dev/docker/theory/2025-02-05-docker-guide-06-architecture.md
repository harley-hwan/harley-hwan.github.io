---
title: "(Docker) 4. Docker 아키텍처 — CLI, dockerd, containerd, shim, runc, Engine API"
description: "docker 명령을 입력한 뒤 컨테이너가 시작되기까지 거치는 프로그램을 정리한다 — CLI 와 dockerd, containerd, shim, runc 가 맡는 일, 실행 중에 남는 프로세스, Engine API 의 경로와 버전, docker run 이 보내는 요청의 순서, dockerd 가 멈췄을 때의 컨테이너, 소켓에 접근하는 권한이 root 와 같은 이유, 그리고 Docker Desktop·쿠버네티스·Podman 과 다른 점까지."
date: 2025-02-05 10:00:00 +0900
slug: 'docker-guide-06-architecture'
categories: [Dev, Docker]
series: docker
series_order: 4
tags: [docker, docker-theory, architecture, dockerd, containerd, runc, engine-api, docker-socket, live-restore]
---

이번 장에서는 `docker run` 을 입력한 뒤 컨테이너가 시작되기까지 어떤 프로그램들이 일을 나눠 맡는지 다루겠다. Docker 는 명령을 받는 CLI, 요청을 처리하는 데몬, 컨테이너를 실제로 시작하는 런타임으로 나뉘어 있다.

데몬을 재시작하면 컨테이너도 멈추는지, 소켓 파일을 컨테이너에 넘기는 것이 왜 위험한지, 쿠버네티스 서버에 왜 Docker 가 없어도 되는지도 함께 정리해 두었다. 명령과 출력은 Linux 에 설치한 Docker Engine 의 것이고, Windows 에서는 WSL 의 셸에서 실행한다.

* * *

## 1. 구성 요소

Docker Engine 은 클라이언트와 서버로 나뉘어 있다. 터미널에 입력하는 `docker` 명령(CLI)은 클라이언트라서, 명령을 요청으로 바꿔 보내고 돌아온 결과를 출력하는 일만 한다. 요청을 받아 처리하는 서버는 `dockerd` 다. 계속 떠서 요청을 기다리는 프로그램을 데몬(daemon)이라 하고, `dockerd` 를 흔히 Docker 데몬이라 부른다.

`dockerd` 도 컨테이너를 직접 시작하지는 않는다. 컨테이너에 들어갈 파일이 든 이미지(image), 네트워크, 데이터를 두는 볼륨(volume)을 준비한 뒤 실행은 `containerd` 에 맡긴다. `containerd` 는 컨테이너마다 shim 이라는 작은 프로그램을 띄우고, shim 이 `runc` 를 부른다. `runc` 는 격리된 환경을 만들어 그 안에서 프로그램을 시작한 뒤 끝나고, shim 은 컨테이너가 끝날 때까지 남는다.

![Docker Engine 의 구성 요소](/assets/img/posts/docker-guide-06-architecture/fig1-engine-components.svg){: width="860"}
_그림 1. 보라색이 계속 떠 있는 프로세스다. 주황색 점선인 runc 는 컨테이너를 시작하고 나면 없어지고, 컨테이너의 부모로 남는 것은 shim 이다. 이미지를 받으러 레지스트리에 접속하는 것은 CLI 가 아니라 dockerd 다._

| 이름 | 하는 일 | 떠 있는 동안 |
| :--- | :--- | :--- |
| `docker` | 명령을 API 요청으로 바꿔 보내고 결과를 출력한다 | 명령이 끝날 때까지 |
| `dockerd` | API 를 열어 두고 이미지, 컨테이너, 네트워크, 볼륨을 관리한다 | 계속 |
| `containerd` | 이미지와 컨테이너의 파일을 보관하고, 컨테이너의 시작과 종료를 관리한다 | 계속 |
| `containerd-shim-runc-v2` | 컨테이너 프로세스의 부모가 된다. 표준 입출력을 이어 주고 종료 코드(exit code, 프로세스가 끝나면서 남기는 숫자)를 받는다 | 컨테이너가 끝날 때까지 |
| `runc` | 네임스페이스와 cgroup 을 만들고 그 안에서 프로그램을 시작한다 | 부를 때마다 잠깐 |

shim 은 컨테이너마다 하나씩 뜬다. 이미지를 빌드하는 BuildKit 은 dockerd 안에 들어 있고, `docker build` 와 `docker compose` 명령은 buildx 와 compose 라는 CLI 플러그인이 처리한다.

네임스페이스(namespace)는 프로세스에게 보이는 것을 나누고 cgroup 은 쓸 수 있는 자원의 양을 정하는 커널 기능이다([3장](/posts/docker-guide-05-container-vs-hypervisor/)). 이미지를 containerd 가 보관하는 것은 Engine 29 를 새로 설치했을 때의 기본값이다. 그 전부터 쓰던 서버에서는 dockerd 가 직접 보관하고 있을 수 있으며, 두 방식의 차이는 [5장](/posts/docker-guide-08-image-basics/)에 있다.

### 런타임이라는 말

containerd 와 runc 는 둘 다 컨테이너 런타임(container runtime)이라 불린다. 맡는 범위가 다르므로, 구분해야 할 때는 이렇게 나눈다.

- **고수준 런타임** — 이미지를 받아 풀고 컨테이너의 시작과 종료를 관리한다. containerd 와 CRI-O 가 여기에 속한다
- **저수준 런타임** — 준비된 파일과 설정을 받아 격리된 프로세스를 시작한다. runc 와 crun 이 여기에 속한다

저수준 런타임이 받는 파일과 설정의 형식은 OCI(Open Container Initiative)의 런타임 명세로 정해져 있다. 그래서 runc 자리에 같은 명세를 따르는 다른 프로그램을 넣을 수 있다.

* * *

## 2. 실행 중에 남는 프로세스

Nginx 컨테이너를 하나 띄우고, 그 안에서 `sleep` 을 하나 더 실행한 다음 호스트에서 프로세스 목록을 본다.

```bash
docker run -d --name web nginx:1.31-alpine
docker exec -d web sleep 300

# 대괄호는 grep 자신이 목록에 끼지 않게 하려고 넣었다
ps -eo pid,ppid,args | grep -E '[c]ontainerd-shim|[n]ginx:|[s]leep 300'
```

```text
123639      1 containerd-shim-runc-v2 -namespace moby -id 552c3ec05b15... -address ...
123662 123639 nginx: master process nginx -g daemon off;
123724 123639 sleep 300
123731 123662 nginx: worker process
...
```

첫째 열이 프로세스 번호(PID), 둘째 열이 부모의 PID 다. 컨테이너의 주 프로세스인 `nginx: master process` 와 `docker exec` 로 실행한 `sleep` 은 부모가 같고, 그 부모가 shim 이다. shim 의 부모는 dockerd 도 containerd 도 아닌 PID 1 이다. runc 는 목록에 없다. 패키지로 설치한 서버라면 이 밖에 `dockerd` 와 `containerd` 가 systemd 서비스로 하나씩 떠 있다. systemd 는 Linux 서버가 켜질 때 서비스를 시작하고 그 뒤로 관리하는 프로그램이고, `systemctl` 은 systemd 에 시작이나 중지를 시키는 명령이다. Docker Desktop 에서는 컨테이너가 가상 머신 안에서 돌기 때문에 PC 의 프로세스 목록에 나오지 않는다.

### shim 이 하는 일

shim 은 컨테이너의 표준 입출력에 연결되어 있으면서 출력을 dockerd 쪽으로 넘긴다. 컨테이너의 주 프로세스가 끝나면 종료 코드를 받아 containerd 에 알리는 것도 shim 이다.

이 일을 dockerd 가 직접 맡는다면 dockerd 를 재시작할 때마다 컨테이너의 부모와 입출력 연결이 함께 사라진다. shim 이 따로 있어서 dockerd 가 없는 동안에도 컨테이너를 살려 두도록 설정할 수 있다(5절).

### 구성 요소의 버전

CLI 와 엔진, containerd, runc 는 버전이 따로 있다. `docker version` 이 한꺼번에 보여 준다.

```text
Client: Docker Engine - Community
 Version:           29.10.2
 API version:       1.57
 ...
Server: Docker Engine - Community
 Engine:
  Version:          29.10.2
  API version:      1.57 (minimum version 1.40)
  ...
 containerd:
  Version:          v2.4.2
 runc:
  Version:          1.5.3
  ...
```

Client 와 Server 가 나뉘어 나오는 것은 둘이 서로 다른 호스트에 있을 수도 있기 때문이다. 보안 공지는 containerd 나 runc 같은 구성 요소의 이름으로 나오기도 하므로, 내 서버가 해당하는지 볼 때 이 목록을 쓴다.

* * *

## 3. Engine API

CLI 와 dockerd 는 Engine API 로 통신한다. HTTP 로 요청을 보내고 JSON 으로 답을 받는 API 다. Linux 에 설치한 dockerd 는 기본 설정에서 네트워크 포트를 열지 않고, `/var/run/docker.sock` 이라는 유닉스 소켓(Unix socket)으로 요청을 받는다. 유닉스 소켓은 같은 호스트의 프로세스끼리 통신할 때 쓰는 통로다. 파일처럼 경로가 있고, 소유자와 권한으로 접근을 제한한다.

### curl 로 부르기

HTTP 이므로 `docker` 명령이 없어도 부를 수 있다. `curl` 에 소켓의 경로를 주면 된다. `jq` 는 JSON 에서 필요한 항목만 골라 보여 주는 도구다.

```bash
curl -s --unix-socket /var/run/docker.sock http://localhost/v1.57/containers/json \
  | jq -c '.[] | {Names, Image, State, Status}'
```

```text
{"Names":["/web"],"Image":"nginx:1.31-alpine","State":"running","Status":"Up 1 second"}
```

`docker ps` 도 같은 요청을 보내고, 돌아온 JSON 에서 몇 항목을 골라 표로 출력한다. 자주 쓰는 명령은 이런 요청으로 바뀐다. 경로 앞의 `/v1.57` 은 뺐다.

| 명령 | 보내는 요청 |
| :--- | :--- |
| `docker ps` | `GET /containers/json` |
| `docker ps -a` | `GET /containers/json?all=1` |
| `docker image ls` | `GET /images/json?manifests=1` |
| `docker volume ls` | `GET /volumes` |
| `docker stop web` | `POST /containers/web/stop` |
| `docker rm web` | `DELETE /containers/web` |
| `docker rm -f web` | `DELETE /containers/web?force=1` |

실행 중인 컨테이너에 `DELETE` 만 보내면 dockerd 가 409 오류로 거절한다. `docker rm` 이 실행 중인 컨테이너를 지우지 않는 것도 이 응답 때문이다. `force=1` 을 붙이면 강제로 종료하고 지운다. 2절에서 띄운 `web` 은 `docker rm -f web` 으로 지운다.

### API 버전

경로에 들어 있는 `v1.57` 이 API 버전이다. 엔진 버전과는 따로 올라가며, Engine 29.10 의 API 가 1.57 이다. 버전을 뺀 경로도 아직 동작하지만 없어질 예정이므로 스크립트에는 버전을 적는다.

CLI 는 명령마다 `/_ping` 을 먼저 보내 엔진이 지원하는 버전을 알아낸 뒤, 양쪽이 모두 지원하는 가장 높은 버전으로 요청한다. 이 버전 협상 덕분에 CLI 와 엔진의 버전이 조금 달라도 함께 쓸 수 있다. 요청에 적힌 버전이 엔진이 받아 주는 범위보다 낮으면 이런 오류가 난다.

```text
Error response from daemon: client version 1.24 is too old. Minimum supported API version is 1.40,
please upgrade your client to a newer version
```

직접 만든 스크립트나 오래된 관리 도구처럼 API 버전을 고정해 둔 쪽에서 나는 오류다. Engine 28 까지는 1.24 부터 받았는데 29.0 에서 1.44 로 올라갔고, 29.3 에서 1.40 으로 다시 내려왔다. 엔진을 29 로 올린 뒤 이 오류가 나기 시작했다면 그 도구를 새 버전으로 바꾼다.

반대로 엔진이 지원하는 것보다 높은 버전을 적으면 `client version 1.57 is too new` 라는 오류가 돌아온다. 엔진이 29.10 보다 낮으면 이 글의 `curl` 명령에 적은 `v1.57` 을 `docker version` 의 Server 쪽 `API version` 으로 바꾼다.

* * *

## 4. docker run 의 처리 순서

`docker ps` 는 요청 하나로 끝나지만 `docker run` 은 여러 요청을 차례로 보낸다. 이미지가 호스트에 없을 때 `docker run --rm alpine:3.25 echo hi` 가 보내는 요청은 다음과 같다.

```text
HEAD /_ping                                        # 두 번 보낸다
POST /v1.57/containers/create                      # 이미지가 없다는 오류가 돌아온다
POST /v1.57/images/create?fromImage=docker.io%2Flibrary%2Falpine&tag=3.25
POST /v1.57/containers/create
POST /v1.57/containers/<ID>/attach?stderr=1&stdout=1&stream=1
POST /v1.57/containers/<ID>/wait?condition=removed
POST /v1.57/containers/<ID>/start
```

![docker run 이 보내는 요청의 순서](/assets/img/posts/docker-guide-06-architecture/fig2-docker-run-sequence.svg){: width="860"}
_그림 2. 위에서 아래로 시간이 흐른다. 주황색 구간은 이미지가 호스트에 없을 때만 거친다. 출력과 종료 코드를 받을 준비를 끝낸 다음에 시작 요청을 보낸다._

요청마다 하는 일은 다음과 같다.

1. `create` 는 컨테이너를 만들기만 하고 실행하지는 않는다. 이미지가 없으면 실패하고, 그러면 CLI 가 `images/create` 로 이미지를 받게 한 뒤 `create` 를 다시 보낸다
2. `attach` 로 출력을 받을 연결을 열고, `wait` 로 종료 코드를 기다린다. 둘 다 `start` 보다 먼저 보내므로 시작하자마자 끝나는 프로그램이라도 출력과 종료 코드를 놓치지 않는다
3. `start` 를 받은 dockerd 가 containerd 에 실행을 맡긴다. containerd 가 shim 을 띄우고, shim 이 runc 를 불러 프로그램을 시작한다
4. 프로그램이 끝나면 shim 이 받은 종료 코드가 containerd 와 dockerd 를 거쳐 `wait` 의 응답으로 돌아온다. `docker run` 은 이 값을 자기 종료 코드로 쓴다

`-d` 를 붙이면 `attach` 를 보내지 않는다. 만든 컨테이너의 ID 를 출력하고, `start` 의 응답이 오면 바로 끝난다. ID 는 `start` 가 실패해도 나오므로 떴는지는 종료 코드나 `docker ps` 로 본다.

CLI 는 이미지를 받아 달라고 요청할 뿐이고, **이미지를 보관하는 서버인 레지스트리(registry)에 접속해 내려받는 것은 dockerd 다.** 프록시를 거쳐야 하는 망이라면 명령을 입력하는 셸이 아니라 dockerd 에 프록시를 설정해야 한다([실습 3장](/posts/docker-engine-config/)). 다만 `docker buildx imagetools inspect` 처럼 CLI 플러그인이 레지스트리에 바로 접속하는 명령은 셸의 `HTTPS_PROXY` 환경 변수를 쓴다.

### API 로 직접 띄우기

create, start, wait 는 `curl` 로도 하나씩 보내 볼 수 있다. `create` 는 이미지를 받아 주지 않으므로 이미지가 없으면 `docker pull alpine:3.25` 를 먼저 실행한다.

```bash
S=/var/run/docker.sock
A=http://localhost/v1.57

curl -s --unix-socket $S -X POST "$A/containers/create?name=viaapi" \
  -H 'Content-Type: application/json' \
  -d '{"Image": "alpine:3.25", "Cmd": ["echo", "hello from the API"]}'
curl -s --unix-socket $S -X POST -w 'start %{http_code}\n' $A/containers/viaapi/start
curl -s --unix-socket $S -X POST $A/containers/viaapi/wait
docker logs viaapi
docker rm viaapi
```

```text
{"Id":"45241e8f60b5...","Warnings":[]}
start 204
{"StatusCode":0}
hello from the API
viaapi
```

첫 요청 뒤에 `docker ps -a` 를 보면 상태가 `Created` 다. 이 상태로 두고 나중에 시작해도 된다. CLI 에도 두 단계를 나눈 `docker create` 와 `docker start` 가 있다.

* * *

## 5. dockerd 가 멈췄을 때

dockerd 는 종료될 때 실행 중인 컨테이너를 함께 멈춘다. **기본 설정에서는 `systemctl restart docker` 를 실행하면 그 서버의 컨테이너가 모두 멈추고, 재시작 정책이 있는 것만 다시 뜬다.** 설정 하나를 바꾸려고 재시작할 때도 마찬가지다.

### live-restore

`live-restore` 설정을 켜 두면 dockerd 가 내려가도 컨테이너는 계속 돌고, 다시 뜬 dockerd 가 그 컨테이너들을 이어서 관리한다. 컨테이너의 부모가 dockerd 가 아니라 shim 이라서 가능한 일이다. 이 설정을 켜고 `sleep 600` 을 실행하는 컨테이너를 띄운 뒤 dockerd 를 강제로 종료하면, `sleep` 프로세스는 그대로 돌고 dockerd 를 다시 띄운 뒤에도 PID 가 바뀌지 않는다. 설정을 켜지 않고 dockerd 를 정상 종료하면 같은 컨테이너가 강제로 종료되어 `Exited (137)` 로 남는다.

systemd 는 서비스를 멈출 때 그 서비스에 속한 프로세스를 모두 종료하는 것이 기본이다. 패키지에 든 `docker.service` 와 `containerd.service` 에는 `KillMode=process` 가 적혀 있어서 데몬 프로세스만 종료한다. 그래서 컨테이너가 함께 멈추는지는 systemd 가 아니라 dockerd 의 설정에 달려 있다.

`live-restore` 에는 이런 제한이 있다.

- 엔진 업그레이드에서는 29.10.1 에서 29.10.2 로 가는 것 같은 패치 버전 사이만 지원한다
- 브리지 주소나 저장 방식처럼 바탕이 되는 설정을 바꾸고 다시 띄우면 컨테이너를 이어받지 못할 수 있다
- dockerd 가 오래 내려가 있으면 컨테이너의 출력을 담아 두는 버퍼(기본 64 KiB)가 차고, 그때부터 컨테이너는 로그를 쓰다가 막힌다
- 여러 서버를 묶는 Swarm 모드와 함께 켤 수 없다

`live-restore` 를 켜는 방법은 [실습 3장](/posts/docker-engine-config/)에 있다. 끝난 컨테이너를 다시 띄우는 재시작 정책은 `live-restore` 와 별개의 설정이다([실습 4장](/posts/docker-guide-07-container-practice/)).

### dockerd 에 연결되지 않을 때

dockerd 가 떠 있지 않으면 컨테이너가 돌고 있어도 `docker` 명령은 다음 두 오류 가운데 하나를 낸다. 첫째는 소켓 파일이 남아 있는데 요청을 받는 프로세스가 없을 때, 둘째는 소켓 파일이 없을 때 나온다.

```text
Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?

failed to connect to the docker API at unix:///var/run/docker.sock; check if the path is correct
and if the daemon is running: dial unix /var/run/docker.sock: connect: no such file or directory
```

패키지로 설치한 서버에서는 이 오류가 나는 대신 dockerd 가 다시 뜨기도 한다. systemd 의 `docker.socket` 유닛이 소켓을 열어 두고 있어서, `systemctl stop docker` 로 dockerd 만 멈추면 그다음에 실행한 `docker` 명령이 dockerd 를 다시 띄운다. 내려 둔 채로 작업하려면 `docker.socket` 도 함께 멈춘다.

다시 띄워도 데몬이 뜨지 않으면 로그에서 이유를 찾는다. 로그를 보는 명령과 자주 나오는 오류는 [실습 3장](/posts/docker-engine-config/)에 있다.

* * *

## 6. API 접근 권한

3절의 `curl` 요청에는 사용자 이름도 비밀번호도 없었다. 기본 설정의 dockerd 는 소켓으로 들어온 요청이 누구의 것인지 따지지 않고, 접근은 소켓 파일의 권한으로만 막는다. 그런데 dockerd 는 root 로 돌고, 호스트의 어떤 폴더든 컨테이너에 붙여 달라는 요청을 들어준다.

```bash
docker run --rm -v /:/host alpine:3.25 sh -c 'id -u; head -1 /host/etc/shadow | cut -c1-12'
```

```text
0
root:*::0:::
```

`/etc/shadow` 는 일반 사용자가 읽을 수 없는 파일이고, 위 명령은 그 첫 줄의 앞부분만 출력한다. 컨테이너 안의 프로그램이 UID 0 으로 돌고 호스트의 `/` 전체가 `/host` 에 붙어 있으므로, 읽는 것도 고치는 것도 막히지 않는다. **Engine API 에 접근할 수 있으면 그 호스트의 root 권한을 가진 것과 같다.**

이 권한을 넘겨주게 되는 경우는 보통 셋이다.

- **`docker` 그룹** — 소켓 파일은 root 와 `docker` 그룹만 읽고 쓸 수 있다(`srw-rw---- root docker`). 사용자를 이 그룹에 넣으면 `sudo` 없이 `docker` 명령을 쓸 수 있지만, root 권한을 준 것과 같아진다. 넣는 명령은 [실습 2장](/posts/docker-engine-install/)에 있다
- **소켓 마운트** — CI 도구나 관리 화면 가운데는 `-v /var/run/docker.sock:/var/run/docker.sock` 을 요구하는 것이 있다. 그 컨테이너가 침해되면 호스트의 root 권한까지 넘어간다. **뒤에 `:ro` 를 붙여도 막지 못한다.** 읽기 전용은 소켓 파일을 지우거나 바꾸지 못하게 할 뿐이고, 소켓으로 보내는 요청은 그대로 처리된다
- **원격 접속** — 다른 PC 에서 엔진을 다루려고 API 를 네트워크에 여는 경우다

> 인증이 없는 TCP 포트(`tcp://0.0.0.0:2375`)로 API 를 열지 않는다. 그 포트에 접속할 수 있는 사람은 누구든 호스트의 root 권한을 얻는다.
{: .prompt-warning }

원격에서는 SSH 를 쓴다. CLI 가 SSH 로 서버에 접속해 그 서버의 소켓에 요청을 전하므로 포트를 새로 열지 않아도 된다. SSH 를 쓸 수 없으면 서버와 클라이언트가 서로의 인증서를 확인하는 TLS 를 쓰고, 클라이언트의 키는 root 비밀번호처럼 보관한다. SSH 로 접속하는 명령은 [실습 3장](/posts/docker-engine-config/)에 있다.

dockerd 와 컨테이너를 root 가 아닌 사용자의 권한으로 돌리는 rootless 모드도 있다. 한 서버를 여럿이 쓰면서 `docker` 그룹을 나눠 주기 어려울 때 검토한다.

* * *

## 7. Docker Desktop, 쿠버네티스, 다른 런타임

### Docker Desktop

지금까지의 구조는 Linux 에 설치한 엔진을 기준으로 한 것이다. Windows 와 macOS 의 Docker Desktop 은 Linux 가상 머신을 하나 띄우고 그 안에서 엔진을 돌린다. `docker` 명령은 Windows 나 macOS 에서 실행되고, 요청이 가상 머신 안의 dockerd 로 전달된다. 컨테이너가 쓰는 커널도 이 가상 머신의 것이다. 이 구조가 성능과 파일 공유에 주는 영향은 [2장](/posts/docker-guide-04-server-operation-types/)과 [6장](/posts/docker-storage/)에 있다.

CLI 가 지금 어느 엔진에 요청을 보내는지는 `docker context ls` 에 나온다. 별표가 붙은 줄이 지금 쓰는 엔진이고, `DOCKER ENDPOINT` 가 그 주소다.

```text
NAME        DESCRIPTION                               DOCKER ENDPOINT               ERROR
default *   Current DOCKER_HOST based configuration   unix:///var/run/docker.sock
```

한 PC 에 Docker Desktop 과 따로 설치한 엔진이 함께 있으면 이미지와 컨테이너도 엔진마다 따로 있다. 방금 만든 이미지가 목록에 없다면 이 명령부터 확인한다.

Docker Engine 은 Apache 2.0 라이선스의 오픈소스이고, Docker Desktop 은 별도의 약관을 따르는 제품이다. 유료 구독이 필요한 조건은 [실습 1장](/posts/docker-guide-01-installation-setup/)에 있다.

### 쿠버네티스

쿠버네티스(Kubernetes)는 여러 서버에 컨테이너를 나눠 띄우고 관리하는 시스템이다. 서버마다 도는 kubelet 이 CRI(Container Runtime Interface)라는 API 로 런타임에 컨테이너를 띄워 달라고 요청한다. containerd 와 CRI-O 는 CRI 를 지원하지만 dockerd 는 지원하지 않는다. 예전에는 둘 사이를 이어 주는 dockershim 이 쿠버네티스에 들어 있었는데 1.24 에서 빠졌다. 이제 쿠버네티스 서버에는 dockerd 없이 containerd 나 CRI-O 만 설치하면 된다. Docker Engine 을 계속 쓰려면 cri-dockerd 라는 어댑터를 따로 설치해야 한다.

`docker build` 로 만든 이미지는 OCI 규격이라 쿠버네티스에서도 그대로 실행된다. 다만 kubelet 이 띄운 컨테이너는 `docker ps` 에 나오지 않는다. 그 서버에서 `docker build` 로 만든 이미지도 kubelet 에는 보이지 않으므로 레지스트리에 올려서 쓴다.

### Podman

Podman 은 관리용 데몬을 두지 않는 컨테이너 엔진이다. 명령 체계가 Docker 와 거의 같고, 같은 OCI 이미지를 쓰며, crun 이나 runc 로 컨테이너를 시작한다. RHEL 의 기본 컨테이너 도구가 Podman 이고, 이것으로 서비스를 등록한 예가 [AI 실습 2장](/posts/llm-server-build/)에 있다.

### runc 를 대신하는 런타임

runc 자리에 다른 프로그램을 넣는 방법은 두 가지다. crun 과 youki 는 runc 와 쓰는 법이 같은 실행 파일이라, 엔진 설정에 경로를 등록하면 runc 용 shim 이 이들을 부른다. gVisor 와 Kata Containers 는 자기 shim 을 따로 갖고 있다. gVisor 는 컨테이너의 시스템 콜(system call, 프로그램이 커널에 보내는 요청)을 사용자 공간의 별도 커널이 받아 처리하고, Kata Containers 는 컨테이너를 작은 가상 머신 안에서 돌린다. 둘 다 호스트 커널을 바로 쓰지 않게 해서 격리를 강하게 하려는 것이다. 등록해 둔 런타임은 `docker run --runtime <이름>` 으로 컨테이너마다 고른다.

* * *

## 8. 정리

| 질문 | 답 |
| :--- | :--- |
| `docker` 명령은 무엇을 하는가 | 명령을 Engine API 요청으로 바꿔 dockerd 에 보내고 결과를 출력한다 |
| 컨테이너를 실제로 시작하는 것은 무엇인가 | runc 다. dockerd 가 containerd 에 맡기고, containerd 가 띄운 shim 이 runc 를 부른다 |
| 실행 중인 컨테이너의 부모는 무엇인가 | `containerd-shim-runc-v2` 다. runc 는 시작을 마치면 끝난다 |
| API 는 어떻게 부르는가 | `/var/run/docker.sock` 에 HTTP 로 요청한다. 경로 앞에 `/v1.57` 같은 버전을 붙인다 |
| `docker run` 은 어떤 요청을 보내는가 | create, attach, wait, start 를 차례로 보낸다. 이미지가 없으면 create 가 한 번 실패하고, 이미지를 받은 뒤 다시 보낸다 |
| 이미지는 누가 내려받는가 | dockerd 다. 프록시도 dockerd 에 설정한다 |
| dockerd 를 재시작하면 컨테이너도 멈추는가 | 기본 설정에서는 멈추고, 재시작 정책이 있는 것만 다시 뜬다. `live-restore` 를 켜면 계속 돈다 |
| `docker` 그룹에 넣는 것은 어떤 의미인가 | 그 사용자에게 호스트의 root 권한을 주는 것과 같다. 소켓을 컨테이너에 마운트하는 것도 마찬가지다 |
| 다른 PC 에서 엔진을 쓰려면 | SSH 로 접속한다. 인증 없는 TCP 포트는 열지 않는다 |
| 쿠버네티스 서버에 Docker 가 필요한가 | 필요 없다. kubelet 이 containerd 나 CRI-O 를 바로 부른다. Docker 로 만든 이미지는 그대로 쓴다 |

## 참고 자료

- Docker, [*Docker Engine overview*](https://docs.docker.com/engine/) — 클라이언트와 서버 구조, dockerd 가 관리하는 대상, Apache 2.0 라이선스
- Docker, [*Docker Engine API*](https://docs.docker.com/reference/api/engine/), [*v1.57*](https://docs.docker.com/reference/api/engine/version/v1.57/) — API 버전표, 버전 협상, 버전을 뺀 경로의 지원 중단, 요청마다의 의미
- Docker CLI, [*container/run.go*](https://github.com/docker/cli/blob/v29.10.2/cli/command/container/run.go) — attach, wait, start 를 보내는 순서와 `-d` 일 때의 차이
- containerd, [*Runtime v2*](https://github.com/containerd/containerd/blob/v2.4.3/docs/runtime-v2.md) — shim 이 맡는 일, 표준 입출력과 종료 코드의 전달
- Open Containers, [*runc: Terminals and Standard IO*](https://github.com/opencontainers/runc/blob/v1.5.3/docs/terminals.md) — 컨테이너를 시작한 뒤 runc 프로세스가 남지 않는 detached 방식
- Open Containers, [*OCI Runtime Specification*](https://github.com/opencontainers/runtime-spec/blob/main/runtime.md) — 저수준 런타임이 따르는 명세
- Moby, [*docker.service*](https://github.com/moby/moby/blob/docker-v29.10.2/contrib/init/systemd/docker.service), [*docker.socket*](https://github.com/moby/moby/blob/docker-v29.10.2/contrib/init/systemd/docker.socket), containerd, [*containerd.service*](https://github.com/containerd/containerd/blob/v2.4.3/containerd.service) — 패키지로 설치했을 때의 서비스 구성, `KillMode=process`, 소켓을 여는 유닛
- systemd, [*systemd.kill(5)*](https://www.freedesktop.org/software/systemd/man/latest/systemd.kill.html), [*systemd.socket(5)*](https://www.freedesktop.org/software/systemd/man/latest/systemd.socket.html) — 서비스를 멈출 때 종료하는 프로세스의 범위, 접속이 들어오면 서비스를 띄우는 소켓 유닛
- Docker, [*Live restore*](https://docs.docker.com/engine/daemon/live-restore/) — dockerd 종료 때의 기본 동작과 `live-restore` 의 제한
- Docker, [*Daemon proxy configuration*](https://docs.docker.com/engine/daemon/proxy/) — 레지스트리에 접속할 때 dockerd 의 프록시 설정을 쓰는 것
- Docker, [*Docker Engine security*](https://docs.docker.com/engine/security/), [*Protect the Docker daemon socket*](https://docs.docker.com/engine/security/protect-access/), [*Rootless mode*](https://docs.docker.com/engine/security/rootless/) — 데몬을 다룰 수 있는 사람의 권한, SSH 와 TLS 접속, rootless 모드
- Docker, [*Docker contexts*](https://docs.docker.com/engine/manage-resources/contexts/) — CLI 가 요청을 보낼 엔진을 고르는 방법
- Docker, [*Alternative container runtimes*](https://docs.docker.com/engine/daemon/alternative-runtimes/) — runc 를 대신하는 런타임을 등록하는 두 방법
- Kubernetes, [*Container Runtimes*](https://kubernetes.io/docs/setup/production-environment/container-runtimes/), [*Check whether dockershim removal affects you*](https://kubernetes.io/docs/tasks/administer-cluster/migrating-from-dockershim/check-if-dockershim-removal-affects-you/) — CRI 런타임, dockershim 제거, `docker ps` 에 보이지 않는 컨테이너
- Podman, [*README*](https://github.com/containers/podman/blob/main/README.md) — 관리용 데몬이 없는 구조와 쓰는 런타임
