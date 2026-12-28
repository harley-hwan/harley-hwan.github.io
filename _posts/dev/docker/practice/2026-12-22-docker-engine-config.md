---
title: "(Docker 실습) 3. 엔진 설정 — daemon.json, 로그, 저장 위치, 주소 대역, 재시작, 방화벽"
description: "Docker Engine 을 서버에 맞게 설정하는 방법을 정리한다 — daemon.json 을 고치고 적용하는 순서, 로그 크기 제한, 데이터 폴더를 옮기는 방법, 이미지 저장 방식과 storage-driver, 사내망과 겹치지 않는 주소 대역과 프록시, 컨테이너를 멈추지 않는 재시작, 권장 설정 한 벌, 게시한 포트를 막는 방화벽 규칙, SSH 로 다른 PC 에서 접속하기, 그리고 데몬이 시작되지 않을 때 보는 곳까지."
date: 2026-12-22 10:00:00 +0900
slug: 'docker-engine-config'
categories: [Dev, Docker]
series: docker-practice
series_order: 3
tags: [docker, docker-practice, docker-engine, daemon-json, logging, data-root, live-restore, iptables, docker-context]
---

이번 장에서는 Docker Engine 을 서버에 맞게 설정하는 방법을 다루겠다. 설정은 대부분 `daemon.json` 파일 하나에 적는다. 로그와 저장 위치, 주소 대역, 재시작할 때의 동작을 여기서 정하고, 바깥에 연 포트를 방화벽으로 제한하는 것까지 해 보겠다. 버전은 2026년 12월 기준으로 Docker Engine 29.10.2, Compose v5.8.1, Docker Desktop 4.103 이다. 엔진을 설치하는 방법은 [실습 2장](/posts/docker-engine-install/)에 있다.

* * *

## 1. 설정 파일과 적용 순서

### daemon.json

컨테이너(container)를 만들고 돌리는 일은 백그라운드에 떠 있는 데몬(daemon) `dockerd` 가 한다. 이 데몬이 시작할 때 읽는 파일이 `/etc/docker/daemon.json` 이다. 설치한 직후에는 없으므로 새로 만든다. 이미 있으면 있는 내용에 키를 더한다. 아래 절마다 나오는 조각도 바깥의 중괄호 하나 안에 모아 적는다.

Docker Desktop 에서는 Settings 의 Docker Engine 화면에서 같은 내용을 고치고 Apply 를 누른다. 프록시는 이 파일에 적어도 무시되므로 Proxies 화면에서 정한다.

### 적용 순서

고친 다음 검사하고, 다시 시작하고, 적용됐는지 본다.

> 데몬을 다시 시작하면 컨테이너가 모두 멈추고, 재시작 정책이 있는 것만 다시 뜬다. 설정이 잘못되어 데몬이 시작되지 않으면 컨테이너는 멈춘 채로 남는다. 검사를 통과한 파일로만 다시 시작한다. 컨테이너를 멈추지 않는 방법은 6절에 있다.
{: .prompt-warning }

```bash
sudo mkdir -p /etc/docker
sudo nano /etc/docker/daemon.json                                # 편집기는 쓰던 것을 쓴다
sudo dockerd --validate --config-file=/etc/docker/daemon.json    # configuration OK 가 나와야 한다
sudo systemctl restart docker
docker info
```

검사는 JSON 문법과 키의 이름, 값의 종류까지만 본다. 로그 방식에 `locals` 라고 잘못 적어도 `configuration OK` 가 나온다. 그래서 적용한 뒤에 `docker info` 로 값을 한 번 더 본다.

다시 시작하지 않아도 되는 키도 있다. `sudo systemctl reload docker` 는 데몬을 그대로 두고 파일만 다시 읽게 한다. `live-restore` 와 레지스트리(registry) 주소가 여기에 든다. 로그, 저장 위치, 주소 대역, 프록시는 다시 시작해야 적용된다. 키마다 어느 쪽인지는 7절의 표에 있다.

* * *

## 2. 로그

컨테이너가 화면에 출력한 것은 데몬이 파일로 모아 둔다. `docker logs` 가 보여 주는 것이 이 파일이다. 기본 방식인 `json-file` 은 줄마다 시각을 붙여 JSON 형식으로 쌓기만 하고 지우지 않는다. 80 MB 를 출력한 컨테이너의 로그 파일은 108 MB 가 된다.

새 서버에서는 `local` 로 바꾼다. 정한 크기가 차면 새 파일로 넘어가고, 지난 파일은 압축하고, 개수를 넘으면 오래된 것부터 지운다.

```text
{
  "log-driver": "local",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
```

컨테이너마다 10 MB 짜리 파일 세 개까지만 남긴다는 뜻이다. 지난 파일은 압축하므로 디스크에는 30 MB 보다 적게 남는다. 위와 같이 80 MB 를 출력하면 `docker logs` 에는 40만 줄 가운데 마지막 9만 4천여 줄이 나온다. 숫자도 따옴표로 감싸야 한다. `"max-file": 3` 으로 적으면 검사에서 걸린다.

로그 수집기가 로그 파일을 직접 읽는 서버라면 `local` 을 쓰지 않는다. 이 방식의 로그 파일은 데몬만 읽도록 만든 것이다. `"log-driver": "json-file"` 로 두고 `log-opts` 는 똑같이 적는다.

**이미 만든 컨테이너에는 적용되지 않는다.** 로그 방식은 컨테이너를 만들 때 정해지므로 지우고 다시 만들어야 한다. 지금 무엇을 쓰는지는 이렇게 본다.

{% raw %}
```bash
docker info -f '{{.LoggingDriver}}'                       # 앞으로 만드는 컨테이너의 기본값
docker inspect -f '{{.HostConfig.LogConfig.Type}}' web    # 이미 만든 컨테이너 web 의 방식
```
{% endraw %}

이미 커진 로그를 줄이는 방법은 [실습 8장](/posts/docker-guide-02-container-cleanup/)에 있다.

* * *

## 3. 저장 위치

### 두 폴더

Docker 의 데이터는 두 폴더에 나뉘어 있고, 위치를 정하는 설정도 따로다. 무엇이 어디에 있는지는 이미지(image)를 저장하는 방식에 따라 다르다. 29.0 이상을 새로 설치한 서버는 그림의 첫 줄, 28 이하에서 올린 서버는 둘째 줄이다.

![데이터가 저장되는 두 폴더와 위치를 정하는 설정](/assets/img/posts/docker-engine-config/fig1-data-folders.svg){: width="860"}
_그림 1. `data-root` 만 바꾸면 새로 설치한 서버의 이미지는 옮겨지지 않는다. containerd 의 `root` 도 함께 바꾼다._

쓰기 레이어(writable layer)는 컨테이너가 새로 만들거나 고친 파일이 저장되는 곳이고, 볼륨(volume)은 컨테이너를 지워도 남길 데이터를 두는 곳이다. 지금 서버가 어느 쪽인지는 아래 명령으로 본다.

{% raw %}
```bash
docker info -f '{{.Driver}}'                 # overlayfs 면 첫 줄, overlay2 면 둘째 줄
```
{% endraw %}

### 새 서버에서 정하기

이미지를 받기 전에 정하면 옮길 것이 없다. 데이터 디스크를 `/data` 에 붙여 두었다고 하자. containerd 의 설정 파일에는 `root` 줄이 주석으로 들어 있으므로 풀어서 고친다.

```bash
sudo mkdir -p /data/docker /data/containerd
sudo sed -i 's|^#root = .*|root = "/data/containerd"|' /etc/containerd/config.toml
grep '^root' /etc/containerd/config.toml     # root = "/data/containerd" 가 나와야 한다
```

Docker 문서의 예에는 `version = 2` 줄이 함께 있지만 이 파일에는 더하지 않는다. 패키지가 넣어 둔 `disabled_plugins = ["cri"]` 가 그 형식에서는 잘못된 이름이라 containerd 가 시작되지 않는다. `daemon.json` 에는 `data-root` 를 적는다.

```text
{
  "data-root": "/data/docker"
}
```

SELinux 를 켠 RHEL 계열이라면 새 폴더에 원래 폴더와 같은 라벨을 붙인다.

```bash
sudo dnf install policycoreutils-python-utils
sudo semanage fcontext -a -e /var/lib/docker /data/docker
sudo semanage fcontext -a -e /var/lib/containerd /data/containerd
sudo restorecon -R /data/docker /data/containerd
```

1절처럼 검사하고 둘 다 다시 시작한다.

{% raw %}
```bash
sudo systemctl restart containerd docker
docker info -f '{{.DockerRootDir}}'          # /data/docker
```
{% endraw %}

### 쓰던 서버에서 옮기기

이미 쓰던 서버에서 위치만 바꾸면 데몬은 빈 폴더로 시작하고, 컨테이너와 볼륨이 하나도 보이지 않는다. 데이터까지 옮기려면 모두 멈추고 복사한다.

> 볼륨을 먼저 백업한다([실습 7장](/posts/docker-volume-backup/)). 옮기는 동안 그 서버의 컨테이너는 모두 멈춘다. 며칠 써 보기 전에는 원본을 지우지 않는다.
{: .prompt-warning }

6절의 `live-restore` 를 켜 둔 서버는 먼저 `false` 로 바꾸고 `sudo systemctl reload docker` 를 실행한다. 켜 둔 채로 데몬을 멈추면 컨테이너가 계속 돌면서 옛 폴더에 쓴다.

```bash
# 1. 옮길 양과 빈 공간을 보고, 지금 있는 컨테이너와 이미지와 볼륨의 목록을 적어 둔다
sudo du -xsh /var/lib/docker /var/lib/containerd
df -h /data
{ docker ps -aq; docker image ls -q; docker volume ls -q; } | sort > ~/docker-before.txt

# 2. 멈춘다. docker.socket 을 함께 멈추지 않으면 docker 명령이 데몬을 다시 띄운다
sudo systemctl stop docker.socket docker.service
sudo systemctl stop containerd
mount | grep -E '/var/lib/(docker|containerd)'       # 아무것도 나오지 않아야 한다

# 3. 소유자와 권한, 확장 속성까지 그대로 복사한다
sudo mkdir -p /data/docker /data/containerd
sudo cp -a /var/lib/docker/. /data/docker/
sudo cp -a /var/lib/containerd/. /data/containerd/
```

이제 새 서버에서처럼 `config.toml` 과 `daemon.json` 을 고친다. SELinux 를 쓰면 라벨도 붙인다. 다시 시작하는 명령은 아직 치지 않는다. 원본의 이름을 먼저 바꿔 두어야 설정을 빠뜨렸을 때 옛 폴더를 계속 쓰는 일이 없다.

```bash
# 4. 원본은 이름만 바꾼다
sudo mv /var/lib/docker /var/lib/docker.old
sudo mv /var/lib/containerd /var/lib/containerd.old

# 5. 시작하고 목록을 비교한다
sudo systemctl start containerd docker
{ docker ps -aq; docker image ls -q; docker volume ls -q; } | sort > ~/docker-after.txt
diff ~/docker-before.txt ~/docker-after.txt && echo same      # same 이 나오면 빠진 것이 없다
```

재시작 정책이 없는 컨테이너는 멈춰 있으므로 직접 시작한다. 옮기기 전에 `live-restore` 를 껐다면 다시 `true` 로 적고 `sudo systemctl reload docker` 를 실행한다. `overlay2` 를 쓰는 서버라면 `/var/lib/docker` 만 옮기면 된다.

며칠 써 보고 문제가 없으면 `.old` 폴더 둘을 지운다.

그 전에 되돌리려면, `live-restore` 를 다시 켜 둔 서버는 이번에도 먼저 끈다. 그다음 2번처럼 모두 멈추고 `mount | grep -E '/data/(docker|containerd)'` 에 아무것도 나오지 않는지 본다. 폴더 이름과 설정을 원래대로 고친 뒤 시작한다. **이때 볼륨도 옮긴 날의 상태로 돌아간다.** 그 뒤에 쓴 데이터는 `/data/docker` 에만 있으므로, 되돌리기 전에 볼륨을 한 번 더 백업한다.

* * *

## 4. 이미지 저장 방식과 storage-driver

이미지를 저장하는 방식은 둘이고([이론 5장](/posts/docker-guide-08-image-basics/)), 바꾸면 그동안의 이미지와 컨테이너가 목록에서 사라진다. 여기서 조심할 것은 `"storage-driver": "overlay2"` 라는 줄이다. 29.0 이상을 새로 설치한 서버에 이 줄이 든 `daemon.json` 을 복사해 오면 예전 방식으로 바뀐다. 이미지와 컨테이너가 하나씩 있는 서버에서 설정을 차례로 바꾸면 이렇게 된다.

| `daemon.json` | 저장 방식 | 이미지 | 컨테이너 |
| :--- | :--- | ---: | ---: |
| 아무것도 적지 않음 | `overlayfs` | 1 | 1 |
| `"storage-driver": "overlay2"` | `overlay2` | 0 | 0 |
| 그 줄을 지움 | `overlay2` | 0 | 0 |
| `"features": { "containerd-snapshotter": true }` | `overlayfs` | 1 | 1 |

지워진 것은 아니고 다른 방식의 폴더에 남아 있다. 셋째 줄처럼 **설정을 지워도 돌아오지 않는다.** 데몬이 `/var/lib/docker/overlay2` 에 든 파일을 보고 예전 방식을 쓰던 서버로 판단하기 때문이다.

`storage-driver` 를 적어 두었다면 이 순서로 되돌린다. 28 이하에서 올린 서버를 새 방식으로 바꿀 때도 같다. 새 방식은 디스크를 더 쓰므로 여유가 있는지 먼저 본다.

1. 지금 보이는 이미지 가운데 필요한 것을 레지스트리에 올리거나 파일로 저장한다([실습 5장](/posts/docker-image-build/))
2. `storage-driver` 를 지우고 표의 넷째 줄에 있는 `features` 를 적는다. 둘을 함께 적으면 데몬이 시작되지 않는다
3. 다시 시작하고, 저장해 둔 이미지를 불러와 컨테이너를 다시 만든다. 볼륨은 어느 방식에서나 `/var/lib/docker/volumes` 에 있어서 그대로 남는다

`features` 는 그 뒤에도 남겨 둔다. 데몬의 로그에는 이제 기본값이라 적을 필요가 없다는 경고가 나오지만, 예전 방식의 폴더가 남아 있는 동안에 지우면 다시 `overlay2` 로 시작한다.

* * *

## 5. 주소 대역과 프록시

### 주소 대역

Docker 는 네트워크를 만들 때마다 172.17.0.0/16 같은 사설 주소 대역을 하나씩 떼어 쓴다. 사내망이 같은 대역을 쓰면 서버에서 그쪽 장비에 접속되지 않는다([이론 7장](/posts/docker-network/)). 네트워크 담당자에게 쓰지 않는 대역을 받아 적어 둔다.

```text
{
  "default-address-pools": [ { "base": "10.200.0.0/16", "size": 24 } ]
}
```

10.200.0.0/16 을 `/24` 크기로 잘라 쓰라는 뜻이고, 대역이 256개 나온다. 기본 목록에는 31개뿐이다. 이미 만든 네트워크는 바뀌지 않으므로 지우고 다시 만든다. Compose 프로젝트는 `docker compose down` 다음에 `docker compose up -d` 를 하면 네트워크를 새로 만들고, 이름 있는 볼륨은 남는다.

네트워크를 만드는 명령이나 `compose.yaml` 에 `172.18.0.0/16` 처럼 대역을 직접 적어 두었다면 뺀다. 다른 네트워크가 그 대역을 먼저 쓰고 있으면 이 오류가 나고 만들어지지 않는다.

```text
Error response from daemon: invalid pool request: Pool overlaps with other one on this address space
```

### 프록시

프록시를 거쳐야 하는 망에서는 두 곳에 따로 적는다. 이미지를 내려받는 것은 데몬이므로 `daemon.json` 에 적는다. 적용하려면 다시 시작해야 한다.

```text
{
  "proxies": {
    "http-proxy": "http://proxy.example.com:3128",
    "https-proxy": "http://proxy.example.com:3128",
    "no-proxy": "*.example.com,127.0.0.0/8"
  }
}
```

컨테이너와 빌드 안에서 쓸 프록시는 `docker` 를 치는 사용자의 `~/.docker/config.json` 에 적는다. 앞으로 만드는 컨테이너에 환경 변수로 들어간다. `docker inspect` 로 그대로 보이므로 비밀번호가 든 주소는 적지 않는다.

```text
{
  "proxies": {
    "default": {
      "httpProxy": "http://proxy.example.com:3128",
      "httpsProxy": "http://proxy.example.com:3128",
      "noProxy": "*.example.com,127.0.0.0/8"
    }
  }
}
```

* * *

## 6. 데몬 재시작과 live-restore, 파일 수 한도

### live-restore

`live-restore` 를 켜면 데몬이 멈추거나 다시 시작하는 동안에도 컨테이너가 계속 돈다. 그렇게 되는 이유와 지원하지 않는 경우는 [이론 4장](/posts/docker-guide-06-architecture/)에 있다.

```text
{
  "live-restore": true
}
```

이 키는 reload 로 켜진다. 돌고 있는 컨테이너를 한 번도 멈추지 않고 켤 수 있다.

{% raw %}
```bash
sudo systemctl reload docker
docker info -f '{{.LiveRestoreEnabled}}'      # true
```
{% endraw %}

서버 여러 대를 묶는 Swarm 을 쓰는 서버에서는 켜지 않는다. reload 할 때는 오류 없이 지나가고, 다음에 데몬이 시작될 때 실패한다.

### 파일 수 한도

29.0 부터 컨테이너가 한 번에 열 수 있는 파일 수의 기본값이 1048576 에서 1024 로 줄었다. 네트워크 접속도 하나씩 파일로 세므로, 한도를 스스로 올리지 않는 서버 프로그램은 접속이 몰릴 때 `Too many open files` 오류를 낸다. 필요한 컨테이너에만 `--ulimit` 으로 올린다.

```bash
docker run --rm alpine:3.25 sh -c 'ulimit -n'                                # 1024
docker run --rm --ulimit nofile=65536:65536 alpine:3.25 sh -c 'ulimit -n'    # 65536
```

서버 전체의 기본값은 `default-ulimits` 로 바꾼다. 이 한도를 보고 메모리를 잡는 프로그램이 있어서 기본값을 줄인 것이므로, 예전 값인 1048576 으로 되돌리기보다 필요한 만큼만 적는다.

```text
{
  "default-ulimits": {
    "nofile": { "Name": "nofile", "Soft": 65536, "Hard": 65536 }
  }
}
```

* * *

## 7. 권장 설정 한 벌

서버 한 대에서 컨테이너를 돌린다면 아래 설정으로 시작한다.

```text
{
  "log-driver": "local",
  "log-opts": { "max-size": "10m", "max-file": "3" },
  "default-address-pools": [ { "base": "10.200.0.0/16", "size": 24 } ],
  "live-restore": true
}
```

| 키 | 넣는 이유 | 바꾸거나 빼는 경우 |
| :--- | :--- | :--- |
| `log-driver`, `log-opts` | 로그가 디스크를 채우지 않는다 | 수집기가 로그 파일을 읽으면 `json-file` 로 적는다 |
| `default-address-pools` | 사내망과 겹치지 않는다 | 10.200.0.0/16 을 사내에서 쓰면 다른 대역을 적는다 |
| `live-restore` | 데몬을 다시 시작해도 컨테이너가 돈다 | Swarm 을 쓰면 뺀다 |

처음 적용할 때는 두 번에 나눈다. `live-restore` 가 켜진 채로 시작하면 이미 있던 기본 브리지(bridge) `docker0` 의 주소가 예전 대역에 남기 때문이다.

```bash
# live-restore 를 false 로 적고
sudo dockerd --validate --config-file=/etc/docker/daemon.json
sudo systemctl restart docker
ip -4 addr show docker0                       # 10.200 으로 시작해야 한다

# true 로 바꾸고
sudo systemctl reload docker
```

나머지는 필요할 때만 더한다. 기본값과 같은 값을 적어 두면 나중에 기본값이 바뀌어도 따라가지 못한다.

| 키 | 정하는 것 | 적용 |
| :--- | :--- | :--- |
| `data-root` | 볼륨과 컨테이너 설정, 로그의 위치 (3절) | 다시 시작 |
| `proxies` | 이미지를 받을 때 거치는 프록시 (5절) | 다시 시작 |
| `default-ulimits` | 열 수 있는 파일 수 같은 한도의 기본값 (6절) | 다시 시작 |
| `ip`, `default-network-opts` | 주소를 적지 않고 게시한 포트가 열리는 주소 (8절) | 다시 시작 |
| `bip` | `docker0` 의 주소 | 다시 시작 |
| `dns` | 컨테이너가 쓰는 DNS 서버 | 다시 시작 |
| `builder` | 남겨 둘 빌드 캐시의 크기 | 다시 시작 |
| `min-api-version` | 받아 줄 가장 낮은 API 버전. 기본은 1.40 | 다시 시작 |
| `selinux-enabled` | 컨테이너에 SELinux 를 적용할지. 기본은 꺼짐 | 다시 시작 |
| `insecure-registries` | 인증서를 확인하지 않고 접속할 사내 레지스트리 | reload |
| `registry-mirrors` | Docker Hub 의 이미지를 대신 내려줄 서버 | reload |
| `max-concurrent-downloads` | 동시에 내려받는 레이어의 수. 기본은 3 | reload |
| `max-concurrent-uploads` | 동시에 올리는 레이어의 수. 기본은 5 | reload |

RHEL 계열에서는 `selinux-enabled` 를 켠다. 이유는 [이론 3장](/posts/docker-guide-05-container-vs-hypervisor/)에 있다. 켠 뒤에는 호스트의 폴더를 컨테이너에 붙일 때 `-v` 의 끝에 `:z` 를 붙여야 하는 경우가 있다. 폴더의 SELinux 라벨을 컨테이너가 쓸 수 있는 것으로 바꾸는 옵션이다([이론 6장](/posts/docker-storage/)).

`insecure-registries` 를 적을 때는 서버 안의 레지스트리도 함께 적는다. 이 키가 없으면 `localhost:5000` 같은 자기 자신의 주소는 인증서 없이 접속하지만, 29.10.0 부터는 키를 적으면 그 예외가 없어진다.

* * *

## 8. 게시한 포트와 방화벽

컨테이너의 포트를 서버의 포트로 여는 것을 포트 게시(publish)라 한다. 이렇게 연 포트에 서버의 IPv4 주소로 온 접속은 ufw 나 firewalld 의 규칙에 걸리지 않고 컨테이너로 간다. 이유는 [이론 7장](/posts/docker-network/)에 있다. 여는 범위를 `-p` 에서 먼저 좁히고, 바깥에 열어야 하는 포트에만 방화벽 규칙을 넣는다.

### 서버 안에서만 열기

```bash
docker run -d --name web -p 127.0.0.1:8080:80 nginx:1.31-alpine
docker port web                               # 80/tcp -> 127.0.0.1:8080
docker rm -f web                              # 다 봤으면 지운다
```

`-p` 의 맨 앞에 `127.0.0.1` 을 적으면 그 서버 안에서만 열린다. 주소를 적지 않으면 서버의 모든 주소에서 열린다. 적는 것을 잊어도 바깥에 열리지 않게 하려면 기본값을 바꾼다. `ip` 는 기본 브리지에, `default-network-opts` 는 앞으로 만드는 네트워크에 적용되며 Compose 가 만드는 네트워크도 여기에 든다.

```text
{
  "ip": "127.0.0.1",
  "default-network-opts": {
    "bridge": { "com.docker.network.bridge.host_binding_ipv4": "127.0.0.1" }
  }
}
```

### 접속할 주소 제한

다른 장비가 접속해야 하는 포트는 `DOCKER-USER` 체인에 규칙을 넣어 제한한다. 체인(chain)은 방화벽 규칙을 순서대로 모아 둔 목록이고, 이 체인은 Docker 가 사용자의 규칙을 넣으라고 비워 둔 것이다. 데몬은 여기에 넣은 규칙을 고치거나 지우지 않는다. 아래는 `-p 8080:80` 으로 게시한 컨테이너에 10.0.20.0/24 에서만 접속하게 하는 규칙이다.

```bash
ip route show default                         # dev 뒤에 나오는 이름을 아래의 eth0 자리에 적는다
sudo iptables -I DOCKER-USER -i eth0 ! -s 10.0.20.0/24 -p tcp \
  -m conntrack --ctorigdstport 8080 --ctdir ORIGINAL -j DROP
sudo iptables -L DOCKER-USER -n -v --line-numbers
```

`eth0` 은 바깥과 이어진 인터페이스다. 그리로 들어온 접속 가운데 허용할 주소에서 오지 않은 것(`! -s`)을 버린다. **포트는 `--dport` 가 아니라 `--ctorigdstport` 로 적는다.** 이 체인에 올 때는 목적지가 이미 컨테이너의 80 포트로 바뀌어 있어서, `--dport 8080` 으로 적으면 아무것도 걸리지 않는다. 서버 안에서 하는 접속과 컨테이너가 바깥으로 나가는 접속은 이 규칙에 걸리지 않는다.

시험하려면 `docker run -d --name web -p 0.0.0.0:8080:80 nginx:1.31-alpine` 으로 컨테이너를 띄우고 다른 장비에서 접속해 본다. 허용하지 않은 주소에서는 답이 없고 위의 마지막 명령에서 `pkts` 가 늘어난다. 허용한 주소에서는 접속되고 `pkts` 는 그대로다. 다 봤으면 `docker rm -f web` 으로 지운다. 방화벽 규칙을 지울 때는 규칙을 넣은 `iptables` 명령에서 `-I` 를 `-D` 로 바꿔 실행한다.

### 서버를 다시 켜도 남기기

이 규칙은 데몬을 다시 시작해도 남지만 서버를 다시 켜면 사라진다. 규칙을 넣는 스크립트와 systemd 유닛을 하나씩 만들어, 데몬이 시작될 때마다 먼저 실행되게 한다. 스크립트의 `eth0` 과 주소, 포트도 위에서 넣은 규칙과 똑같이 바꾼다. 없는 인터페이스 이름을 적어도 오류가 나지 않고, 서버를 다시 켠 뒤에 포트가 모두에게 열린다.

```text
#!/bin/sh
# /usr/local/sbin/docker-user-rules.sh
# DOCKER-USER 에 같은 규칙이 없을 때만 넣는다
set -e
iptables -n -L DOCKER-USER >/dev/null 2>&1 || iptables -N DOCKER-USER
add() {
  iptables -C DOCKER-USER "$@" 2>/dev/null || iptables -I DOCKER-USER "$@"
}
# 게시한 8080 번으로 들어오는 접속은 10.0.20.0/24 에서 온 것만 받는다
add -i eth0 ! -s 10.0.20.0/24 -p tcp -m conntrack --ctorigdstport 8080 --ctdir ORIGINAL -j DROP
```

```text
# /etc/systemd/system/docker-user-rules.service
[Unit]
Description=DOCKER-USER firewall rules
After=firewalld.service
Before=docker.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/docker-user-rules.sh

[Install]
WantedBy=docker.service
```

```bash
sudo chmod 755 /usr/local/sbin/docker-user-rules.sh
sudo systemctl daemon-reload
sudo systemctl enable docker-user-rules
sudo /usr/local/sbin/docker-user-rules.sh     # 지금 한 번 넣는다
```

포트를 더 제한하려면 스크립트에 `add` 줄을 추가하고 다시 실행한다.

### 서버에 IPv6 주소가 있을 때

주소를 적지 않고 게시한 포트는 서버의 IPv6 주소에서도 열린다. Docker 네트워크에 IPv6 를 따로 켜지 않았다면 그쪽으로 온 접속은 `DOCKER-USER` 를 지나지 않고, `ip6tables` 의 `DOCKER-USER` 에 같은 규칙을 넣어도 막히지 않는다. IPv4 와 달리 ufw 나 firewalld 의 규칙에는 걸린다. 이유는 [이론 7장](/posts/docker-network/)에 있다. `-p 10.0.10.5:8080:80` 처럼 서버의 IPv4 주소를 적어 게시하면 IPv6 로는 열리지 않는다.

* * *

## 9. 다른 PC 에서 접속하기

내 PC 의 `docker` 명령으로 서버의 엔진을 다루려면 SSH 로 접속한다. 서버에 포트를 새로 열지 않아도 된다. 서버의 접속 계정은 `docker` 그룹에 들어 있어야 하고, 넣는 방법은 [실습 2장](/posts/docker-engine-install/)에 있다. 로그인은 비밀번호가 아니라 SSH 키로 되게 해 둔다. macOS 와 Linux 의 `docker` 는 `ssh` 를 터미널 없이 실행해서 비밀번호를 입력받지 못한다.

```bash
ssh docker-user@host1.example.com docker version
docker context create --docker host=ssh://docker-user@host1.example.com my-remote-engine
docker --context my-remote-engine ps
```

첫 명령에서 `Server` 까지 나오면 둘째 명령으로 서버를 등록한다. 셋째 명령에는 서버의 컨테이너가 나온다. 접속할 엔진을 이렇게 이름으로 등록해 둔 것을 context 라 한다.

명령마다 `--context` 를 적기 번거로우면 `docker context use my-remote-engine` 으로 바꿔 둔다. 바꾸기 전에 `docker context ls` 에서 별표가 붙은 이름을 봐 두었다가, 끝나면 그 이름으로 돌아온다. Linux 에 설치한 엔진은 `default`, macOS 의 Docker Desktop 은 `desktop-linux` 다. **바꿔 둔 동안에는 모든 `docker` 명령이 서버로 간다.** 지우는 명령을 치기 전에 `docker context ls` 에서 별표가 어디에 있는지 본다. `-v` 에 적은 폴더도 내 PC 가 아니라 서버의 폴더다.

명령마다 SSH 연결을 새로 맺어 느리면 `~/.ssh/config` 에 연결을 재사용하는 설정을 넣는다. Windows 에 들어 있는 `ssh` 는 이 기능을 지원하지 않으므로 macOS, Linux, WSL 에서만 쓴다.

```text
Host host1.example.com
  ControlMaster auto
  ControlPath ~/.ssh/control-%C
  ControlPersist yes
```

SSH 를 쓸 수 없어 데몬을 TCP 포트에 열 때는 서버와 클라이언트가 서로 인증서를 확인하는 TLS 를 반드시 쓴다. 인증 없이 열면 접속한 사람이 그 서버의 root 권한을 얻는다.

* * *

## 10. 데몬이 시작되지 않을 때

이유는 데몬의 로그에 나온다. 문법이나 키 이름이 틀렸다면 `--validate` 도 같은 문구를 보여 준다.

```bash
sudo systemctl status docker
sudo journalctl -xu docker.service -n 50
sudo dockerd --validate --config-file=/etc/docker/daemon.json
```

- `invalid character '}' looking for beginning of object key string` — 마지막 항목 뒤에 쉼표가 있다. 쉼표를 지운다
- `the following directives don't match any configuration option` — 없는 키를 적었다. 뒤에 나온 이름을 고친다
- `cannot unmarshal number into Go struct field Config.log-opts` — `log-opts` 의 숫자를 따옴표 없이 적었다. `"3"` 처럼 감싼다
- `specified both as a flag and in the configuration file: hosts` — systemd 유닛이 이미 `-H` 로 접속 주소를 준다. `hosts` 를 지우고 9절의 방법으로 접속한다
- `configured driver "overlay2" not available` — `storage-driver` 와 `containerd-snapshotter` 를 함께 적었다. `storage-driver` 를 지운다 (4절)
- `--live-restore daemon configuration is incompatible with swarm mode` — Swarm 을 쓰는 서버다. `live-restore` 를 지운다
- `Start request repeated too quickly` — 거듭 실패해서 systemd 가 더 시도하지 않는다. 원인을 고치고 아래 명령을 실행한다

```bash
sudo systemctl reset-failed docker
sudo systemctl start docker
```

원인을 바로 찾지 못하면 `daemon.json` 을 다른 이름으로 바꿔 두고 기본값으로 시작한다. 다만 `data-root`, `containerd-snapshotter`, `live-restore` 를 적어 둔 서버에서는 그 줄만 담은 파일로 시작한다. 앞의 둘을 빼면 이미지와 컨테이너가 보이지 않고, `live-restore` 를 빼면 그때까지 돌던 컨테이너가 멈춘다. `unless-stopped` 로 띄운 것도 다시 뜨지 않아서 직접 시작해야 한다.

데몬은 떠 있는데 `docker` 명령만 되지 않으면 다른 엔진을 가리키고 있는 것일 수 있다. `docker context ls` 와 `echo $DOCKER_HOST` 를 본다. `DOCKER_HOST` 환경 변수가 있으면 context 보다 먼저 쓰이므로 `unset DOCKER_HOST` 로 지운다.

* * *

## 11. 정리

| 질문 | 답 |
| :--- | :--- |
| 설정은 어디에 적는가 | `/etc/docker/daemon.json` 이다. `--validate` 로 검사하고 다시 시작한다 |
| 로그가 디스크를 채우지 않게 하려면 | `local` 방식과 `max-size`, `max-file` 을 적는다. 이미 만든 컨테이너는 다시 만든다 |
| 데이터를 다른 디스크로 옮기려면 | `data-root` 와 containerd 의 `root` 를 함께 바꾼다. 모두 멈추고 `cp -a` 로 복사한다 |
| 이미지가 갑자기 사라졌다면 | 저장 방식이나 저장 위치가 바뀌어 보이지 않는 것이다. `docker info` 의 `Storage Driver` 와 `Docker Root Dir` 를 보고 되돌린다 (3절, 4절) |
| 데몬을 다시 시작해도 컨테이너를 살려 두려면 | `live-restore` 를 켜고 reload 한다 |
| 게시한 포트를 막으려면 | `127.0.0.1` 로 게시하거나, 서버의 IPv4 주소를 적어 게시하고 `DOCKER-USER` 에 규칙을 넣는다. IPv4 접속은 ufw 로 막히지 않는다 |
| 내 PC 에서 서버의 엔진을 다루려면 | SSH 주소로 context 를 만든다 |

## 참고 자료

- Docker, [*Docker daemon configuration overview*](https://docs.docker.com/engine/daemon/), [*dockerd*](https://docs.docker.com/reference/cli/dockerd/) — 파일의 위치, 데이터 폴더, reload 로 적용되는 키, `--validate`
- Docker, [*Configure logging drivers*](https://docs.docker.com/engine/logging/configure/), [*Local file logging driver*](https://docs.docker.com/engine/logging/drivers/local/), [*JSON File logging driver*](https://docs.docker.com/engine/logging/drivers/json-file/) — 로그 방식별 기본값과 크기 제한, 이미 만든 컨테이너에 적용되지 않는다는 설명
- Docker, [*containerd image store with Docker Engine*](https://docs.docker.com/engine/storage/containerd/), Moby, [*image_store_choice.go*](https://github.com/moby/moby/blob/docker-v29.10.2/daemon/image_store_choice.go) — 저장 방식을 켜는 방법, 데몬이 방식을 고르는 기준
- Docker, [*containerd-packaging/containerd.toml*](https://github.com/docker/containerd-packaging/blob/main/common/containerd.toml), containerd, [*server/config/config.go*](https://github.com/containerd/containerd/blob/v2.4.3/cmd/containerd/server/config/config.go) — 패키지에 든 설정 파일, `version` 에 따라 읽는 방식
- containers, [*container-selinux/container.fc*](https://github.com/containers/container-selinux/blob/main/container.fc) — `/var/lib/docker` 와 `/var/lib/containerd` 에 정해진 SELinux 라벨
- Docker, [*Docker Engine version 29 release notes*](https://docs.docker.com/engine/release-notes/29/) — 저장 방식과 파일 수 한도의 기본값이 바뀐 버전, `insecure-registries` 를 적었을 때의 `localhost`
- Docker, [*Daemon proxy configuration*](https://docs.docker.com/engine/daemon/proxy/), [*Use a proxy server with the Docker CLI*](https://docs.docker.com/engine/cli/proxy/) — 데몬과 컨테이너의 프록시
- Docker, [*Live restore*](https://docs.docker.com/engine/daemon/live-restore/), Moby, [*daemon_unix.go*](https://github.com/moby/moby/blob/docker-v29.10.2/daemon/daemon_unix.go) — reload 로 켜는 방법, `docker0` 의 주소가 남는 조건
- Docker, [*Port publishing and mapping*](https://docs.docker.com/engine/network/port-publishing/), [*Docker with iptables*](https://docs.docker.com/engine/network/firewall-iptables/) — 게시하는 주소의 기본값과 IPv6 주소에서도 열리는 조건, `DOCKER-USER` 와 `--ctorigdstport`
- Moby, [*firewall_linux.go*](https://github.com/moby/moby/blob/docker-v29.10.2/daemon/libnetwork/firewall_linux.go) — `DOCKER-USER` 에 이미 있는 규칙을 건드리지 않는다는 것
- systemd, [*systemd.unit(5)*](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html) — 유닛을 시작하는 순서와 `WantedBy`, 시작 횟수의 한도
- Docker, [*Docker contexts*](https://docs.docker.com/engine/manage-resources/contexts/), [*Protect the Docker daemon socket*](https://docs.docker.com/engine/security/protect-access/) — context 와 SSH, TLS
- Docker CLI, [*commandconn/session_unix.go*](https://github.com/docker/cli/blob/v29.10.2/cli/connhelper/commandconn/session_unix.go), Win32-OpenSSH, [*Project Scope*](https://github.com/PowerShell/Win32-OpenSSH/wiki/Project-Scope) — `ssh` 를 터미널 없이 실행한다는 것, Windows 의 `ssh` 가 지원하지 않는 기능
- Docker, [*Troubleshooting the Docker daemon*](https://docs.docker.com/engine/daemon/troubleshoot/) — `hosts` 가 유닛과 겹치는 문제, `DOCKER_HOST`
