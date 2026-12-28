---
title: "(Docker 실습) 2. Linux 서버에 설치 — Ubuntu, RHEL 계열, WSL 배포판, 분리망, 업그레이드"
description: "Linux 서버에 Docker Engine 을 설치하고 유지하는 절차를 정리한다 — 지원하는 배포판과 설치되는 패키지의 역할, Ubuntu 와 RHEL 계열의 저장소 등록, Podman 이 지워지는 문제, WSL 배포판 안에 설치할 때 다른 점, sudo 없이 쓰게 하는 docker 그룹, 인터넷이 없는 분리망 서버에 파일을 옮겨 설치하는 방법, 버전 고정과 업그레이드, 그리고 제거까지."
date: 2026-12-21 10:00:00 +0900
slug: 'docker-engine-install'
categories: [Dev, Docker]
series: docker-practice
series_order: 2
tags: [docker, docker-practice, docker-engine, ubuntu, rhel, rocky-linux, almalinux, wsl2, air-gapped]
---

이번 장에서는 Linux 서버에 Docker Engine 을 설치하고, `docker` 명령을 쓸 사용자를 정하고, 버전을 고정하거나 올리는 방법을 다루겠다. Docker Engine 은 컨테이너(container)를 만들고 돌리는 데몬(daemon)과 `docker` 명령을 묶은 것이다. 데몬은 백그라운드에 계속 떠 있는 프로그램을 말한다. 버전은 2026년 12월 기준으로 Docker Engine 29.10.2, Compose v5.8.1 이다. Windows 와 macOS PC 에 Docker Desktop 을 설치하는 방법은 [실습 1장](/posts/docker-guide-01-installation-setup/)에 있다.

* * *

## 1. 설치 전 확인

### 지원하는 배포판

서버의 배포판과 버전, CPU 를 먼저 본다.

```bash
cat /etc/os-release
uname -m                  # x86_64 나 aarch64
```

| 배포판 | 버전 | CPU | 설치 |
| :--- | :--- | :--- | :--- |
| Ubuntu | 22.04, 24.04, 26.04, 26.10 | amd64, arm64, armhf, s390x, ppc64el | 2절 |
| RHEL | 8, 9, 10 | x86_64, aarch64, s390x | 3절 |
| Rocky Linux, AlmaLinux | 8, 9, 10 | x86_64, aarch64 | 3절 |

amd64 와 x86_64, arm64 와 aarch64 는 배포판마다 이름을 다르게 부를 뿐 같은 CPU 다. Debian, Fedora, CentOS Stream 도 지원한다. 저장소 주소가 다를 뿐 순서는 거의 같고, 주소는 [Docker 문서](https://docs.docker.com/engine/install/)에 있다.

지원이 끝난 배포판에서도 설치는 오류 없이 끝난다. 저장소가 지워지지 않고 남아 있기 때문인데, 설치되는 것은 지원이 끝날 때의 버전이다. Ubuntu 20.04 에서는 28.1.1 이 마지막이다. 표에 없는 버전이면 서버의 배포판부터 올린다.

### 설치되는 패키지

| 패키지 | 들어 있는 것 |
| :--- | :--- |
| `docker-ce` | 데몬 `dockerd` 와 systemd 서비스 |
| `docker-ce-cli` | `docker` 명령 |
| `containerd.io` | 컨테이너를 실행하고 지켜보는 containerd 와 runc |
| `docker-buildx-plugin` | `docker build` 를 처리하는 플러그인. 이미지(image)를 빌드하는 일은 데몬에 든 BuildKit 이 한다 |
| `docker-compose-plugin` | 컨테이너 여러 개를 파일 하나로 다루는 `docker compose` |

containerd 와 runc 는 배포판도 따로 패키지로 제공한다. `containerd.io` 에 같은 프로그램이 들어 있어서 둘이 충돌하므로, 설치하기 전에 배포판의 것을 지운다. 배포판이 만든 Docker 패키지(`docker.io` 등)도 마찬가지다. 이런 패키지는 버전도 늦다. Ubuntu 26.04 의 `docker.io` 는 29.1.3 이다. dockerd 와 containerd 가 일을 나누는 방식은 [이론 4장](/posts/docker-guide-06-architecture/)에 있다.

### 설치 방법

Docker 의 저장소를 등록해 두고 apt 나 dnf 로 설치한다. 보안 수정이 나왔을 때 같은 명령으로 올릴 수 있다. 저장소에 닿지 않는 서버에는 패키지 파일을 옮겨 설치한다(6절). `get.docker.com` 의 설치 스크립트는 시험과 개발용이라 서버에는 쓰지 않는다.

> 컨테이너의 포트를 서버의 포트로 여는 것을 포트 게시(publish)라 한다. 게시한 포트는 ufw 나 firewalld 로 막아 두어도 바깥에 열린다. 외부에서 닿는 서버라면 컨테이너를 띄우기 전에 [실습 3장](/posts/docker-engine-config/)의 방화벽 설정부터 한다.
{: .prompt-warning }

* * *

## 2. Ubuntu

### 저장소 등록

충돌하는 패키지부터 지운다.

```bash
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc \
  docker-buildx podman-docker containerd runc | cut -f1)
```

설치된 것이 없으면 `no packages found matching` 이 여러 줄 나온다. 그대로 넘어가면 된다. `docker.io` 로 컨테이너를 돌리고 있던 서버라면 이때 컨테이너가 모두 멈춘다. `/var/lib/docker` 에 있는 이미지와 볼륨(volume)은 지워지지 않는다.

이제 Docker 의 서명 키를 받고 저장소를 등록한다. apt 는 이 키로 패키지가 정말 Docker 가 만든 것인지 검사한다.

```bash
# Docker 의 서명 키를 받는다
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 저장소를 등록한다
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

`Suites` 에는 배포판 버전의 이름이 들어간다. 24.04 면 `noble`, 26.04 면 `resolute` 다. `EOF` 를 따옴표로 감싸면 `$(...)` 가 실행되지 않고 글자 그대로 파일에 들어가므로 위와 똑같이 적는다. 마지막 `sudo apt update` 의 출력에 `https://download.docker.com/linux/ubuntu` 가 보이면 등록된 것이다.

### 설치

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

설치가 끝나면 데몬이 시작되고, 서버를 다시 켤 때도 함께 시작된다. 동작 확인은 5절에서 한다.

### docker.list 를 등록해 두었다면

저장소를 `docker.list` 파일에, 서명 키를 `/usr/share/keyrings` 폴더에 등록해 두었다면 위의 `docker.sources` 를 더하는 순간 apt 가 멈춘다. 같은 저장소를 두 파일이 서로 다른 키로 가리키기 때문이다.

```text
Error: Conflicting values set for option Signed-By regarding source
  https://download.docker.com/linux/ubuntu/ resolute: ...
Error: The list of sources could not be read.
```

이 상태에서는 Docker 뿐 아니라 다른 패키지도 갱신되지 않는다. 옛 파일과 옛 키를 지우면 풀린다.

```bash
sudo rm -f /etc/apt/sources.list.d/docker.list /usr/share/keyrings/docker-archive-keyring.gpg
sudo apt update
```

* * *

## 3. RHEL 계열

> 아래 첫 명령은 Podman 과 runc 를 지운다. RHEL 의 기본 컨테이너 도구는 Podman 이고, Docker Engine 은 Red Hat 의 지원 범위 밖이다. Podman 으로 돌리는 서비스가 있는 서버에서는 실행하지 않는다. 있는지는 `sudo podman ps -a` 와, 서비스를 돌리는 계정에서 친 `podman ps -a` 로 본다. 일반 사용자가 띄운 컨테이너는 root 로 쳐도 나오지 않는다. 새 서비스를 만드는 것이라면 Podman 을 그대로 쓸 수 있는지부터 본다.
{: .prompt-warning }

RHEL 서버에서 Podman 으로 서비스를 돌리는 예는 [AI 실습 2장](/posts/llm-server-build/)에 있다. Docker Engine 을 쓰기로 했으면 충돌하는 패키지부터 지운다.

```bash
sudo dnf remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-engine \
                  podman \
                  runc
```

설치되어 있지 않은 패키지마다 `No match for argument` 가 나온다. 그대로 넘어가면 된다.

저장소 주소는 배포판마다 다르다. AlmaLinux 의 주소가 `almalinux` 가 아니라 `alma` 인 것에 주의한다. 잘못 적으면 404 오류가 난다.

| 배포판 | 저장소 파일 |
| :--- | :--- |
| RHEL | `https://download.docker.com/linux/rhel/docker-ce.repo` |
| Rocky Linux | `https://download.docker.com/linux/rocky/docker-ce.repo` |
| AlmaLinux | `https://download.docker.com/linux/alma/docker-ce.repo` |

```bash
# RHEL. 다른 배포판이면 둘째 줄의 주소를 표에서 골라 바꾼다
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

설치하는 동안 서명 키를 받아들일지 묻는다. 지문이 아래와 같은지 보고 `y` 를 누른다.

```text
060A 61C5 1B55 8A7F 742B 77AA C52F EB6B 621E 9F35
```

Ubuntu 와 달리 설치만으로는 데몬이 시작되지 않는다. 지금 시작하고, 서버를 다시 켤 때도 함께 시작하게 한다.

```bash
sudo systemctl enable --now docker
```

* * *

## 4. WSL 배포판 안에 설치

Windows 에서 Docker Desktop 없이 쓰려면 WSL 2 에 설치한 Ubuntu 안에 엔진을 넣는다. Docker Desktop 과 함께 두면 부딪칠 수 있다. 이미 쓰고 있었다면 먼저 볼륨을 백업하고([실습 7장](/posts/docker-volume-backup/)), Docker Desktop 을 제거한 다음 엔진을 설치한다.

엔진을 서비스로 띄우려면 배포판에서 systemd 가 돌아야 한다. 지금 `wsl --install` 로 설치되는 Ubuntu 는 처음부터 켜져 있다.

```bash
ps -p 1 -o comm=          # systemd 가 나오면 된다
```

다른 것이 나오면 배포판 안의 `/etc/wsl.conf` 에 아래를 넣고, PowerShell 에서 `wsl --shutdown` 을 실행한 뒤 배포판을 다시 연다. `wsl --shutdown` 은 돌고 있는 배포판을 모두 끈다.

```text
[boot]
systemd=true
```

그다음은 2절의 명령을 배포판의 셸에서 그대로 실행한다. 서버와 다른 점은 셋이다.

- `docker` 명령은 그 배포판의 셸에서 친다. PowerShell 에서는 `wsl docker ps` 처럼 앞에 `wsl` 을 붙인다
- 셸을 모두 닫고 잠시 지나면 WSL 이 배포판을 끄고, 컨테이너도 함께 멈춘다. systemd 서비스가 떠 있어도 마찬가지다. 계속 띄워 두려면 Windows 사용자 폴더의 `.wslconfig` 에 `[general]` 을 적고 그 아래에 `instanceIdleTimeout=-1` 을 넣은 뒤, PowerShell 에서 `wsl --shutdown` 으로 배포판을 모두 끄고 다시 연다. 파일을 여는 방법은 [실습 1장](/posts/docker-guide-01-installation-setup/)에 있다
- 게시한 포트는 그 PC 에서만 `localhost` 로 열린다. 다른 PC 에서 접속하게 하려면 WSL 의 네트워크를 mirrored 방식으로 바꾸고(Windows 11 22H2 이상) Hyper-V 방화벽에서 포트를 연다. 명령은 [Microsoft 문서](https://learn.microsoft.com/en-us/windows/wsl/networking)에 있다

* * *

## 5. 동작 확인과 docker 그룹

### 동작 확인

```bash
sudo systemctl status docker          # active (running) 이어야 한다. q 를 누르면 나온다
sudo docker run --rm hello-world      # 시험용 이미지를 받아 한 번 실행하고 지운다
sudo docker compose version
```

`Hello from Docker!` 로 시작하는 메시지가 나오면 이미지를 받는 것부터 컨테이너를 실행하는 것까지 모두 된 것이다. `active` 가 아니면 `sudo systemctl start docker` 로 시작한다. 이미지를 받다가 실패하면 프록시를 거쳐야 하는 망인지 본다. 이미지는 데몬이 내려받으므로 셸에 적은 프록시 설정은 쓰이지 않는다. 데몬에 적는 방법은 [실습 3장](/posts/docker-engine-config/)에 있다.

### sudo 없이 쓰기

`docker` 명령은 소켓 파일을 통해 데몬에 요청을 보낸다. 이 파일은 root 와 `docker` 그룹만 쓸 수 있어서, 일반 사용자가 `sudo` 없이 치면 권한 오류가 난다.

```text
permission denied while trying to connect to the docker API at unix:///var/run/docker.sock
```

사용자를 `docker` 그룹에 넣으면 풀린다.

> `docker` 그룹에 넣는 것은 root 권한을 주는 것과 같다. 이 그룹의 사용자는 호스트의 모든 파일을 컨테이너에 붙여 읽고 고칠 수 있다. 서버를 관리하는 사람만 넣는다. 이유는 [이론 4장](/posts/docker-guide-06-architecture/)에 있다.
{: .prompt-warning }

```bash
sudo groupadd docker              # 설치할 때 이미 만들어졌으면 있다고 나온다. 그대로 둔다
sudo usermod -aG docker $USER
```

**`-a` 를 빠뜨리지 않는다.** `-G docker` 만 적으면 `sudo` 를 비롯한 다른 그룹에서 빠진다. 바뀐 그룹은 다시 로그인해야 적용된다. SSH 라면 접속을 끊었다가 다시 들어오고, 가상 머신에서는 재시작해야 할 때도 있다.

```bash
id -nG                            # docker 가 보이면 적용된 것이다
docker run --rm hello-world
```

이 뒤로는 `docker` 명령에 `sudo` 를 붙이지 않는다. `sudo` 로 쓰는 동안 설정 폴더가 root 소유로 만들어졌으면 `Error loading config file` 경고가 난다. 소유자를 되돌린다.

```bash
sudo chown "$USER":"$USER" /home/"$USER"/.docker -R
sudo chmod g+rwx "$HOME/.docker" -R
```

데몬까지 일반 사용자 권한으로 돌리는 [rootless 모드](https://docs.docker.com/engine/security/rootless/)도 있다. root 권한을 나눠 줄 수 없는 서버라면 이쪽을 검토한다.

* * *

## 6. 분리망 서버

인터넷이 없는 서버에는 패키지 파일을 옮겨 설치한다. Docker 패키지 다섯 개만으로는 모자란다. iptables 나 nftables 같은 의존 패키지가 서버에 없으면 함께 옮겨야 한다. 최소 구성의 컨테이너 이미지에서 세어 보면 Ubuntu 26.04 는 모두 18개, AlmaLinux 9 는 21개다. 서버에 이미 깔린 것이 있으면 이보다 적다.

![분리망 서버에 설치하는 순서](/assets/img/posts/docker-engine-install/fig1-offline-install.svg){: width="860"}
_그림 1. 의존 패키지까지 받는 일은 인터넷이 되는 장비에서 끝낸다. 분리망 서버에서는 옮겨 온 파일만으로 설치한다._

**패키지를 내려받는 장비는 서버와 배포판, 버전, CPU 가 같아야 한다.** 이미 깔린 의존 패키지는 받지 않으므로, 서버와 같은 설치 이미지로 막 설치한 가상 머신이 알맞다. Docker 를 이미 설치한 장비에서 받으면 필요한 파일이 빠진다.

### Ubuntu

인터넷이 되는 장비에서 2절의 저장소 등록까지 마치고 실행한다.

```bash
sudo apt-get clean                    # 전에 받아 둔 파일을 비운다
sudo apt-get install --download-only --no-install-recommends \
  docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
mkdir docker-debs
cp /var/cache/apt/archives/*.deb docker-debs/
cd docker-debs && sha256sum *.deb > SHA256SUMS
```

`docker-debs` 폴더를 서버로 옮기고, 2절의 첫 명령으로 충돌하는 패키지를 지운 다음 설치한다.

```bash
cd docker-debs
sha256sum --quiet -c SHA256SUMS       # 아무것도 나오지 않으면 모두 맞는 것이다
sudo dpkg -i ./*.deb
```

`dependency problems prevent configuration` 이 나오면 바로 아래 줄에 빠진 패키지의 이름이 있다. 인터넷이 되는 장비에서 `apt-get download <이름>` 으로 받아 같은 폴더에 옮겨 넣고 `dpkg -i` 를 다시 실행한다.

### RHEL 계열

인터넷이 되는 장비에서 3절의 저장소 등록까지 마치고 실행한다. `--resolve` 는 그 장비에 없는 의존 패키지까지 받는 옵션이다.

```bash
mkdir docker-rpms
sudo dnf download --resolve --destdir docker-rpms \
  docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
cd docker-rpms && sha256sum *.rpm > SHA256SUMS
```

서버에서도 3절의 첫 명령부터 실행한다. Podman 이 지워지는 것은 분리망에서도 같다.

```bash
cd docker-rpms
sha256sum --quiet -c SHA256SUMS
sudo dnf install --disablerepo='*' ./*.rpm
sudo systemctl enable --now docker
```

`--disablerepo='*'` 를 빼면 dnf 가 등록된 저장소에 접속하려다 `Couldn't resolve host name` 오류로 멈춘다.

### 확인

이미지도 인터넷에서 받지 못하므로 `hello-world` 로는 확인할 수 없다. 5절처럼 `docker` 그룹을 정한 다음 `docker version` 을 쳐서 `Server` 가 나오면 데몬까지 도는 것이다. 이미지를 파일로 옮기는 방법은 [실습 5장](/posts/docker-image-build/)에 있다.

* * *

## 7. 버전 고정, 업그레이드, 제거

### 특정 버전 설치

서버 여러 대의 버전을 맞추려면 버전을 적어 설치한다. Ubuntu 에서는 목록의 둘째 칸이 버전이다.

```bash
apt list --all-versions docker-ce
VERSION_STRING=5:29.10.1-1~ubuntu.24.04~noble
sudo apt install docker-ce=$VERSION_STRING docker-ce-cli=$VERSION_STRING containerd.io \
  docker-buildx-plugin docker-compose-plugin
```

RHEL 계열에서는 목록에 `3:29.10.1-1.el9` 처럼 나온다. 콜론 앞의 3 은 버전 번호보다 먼저 비교하는 epoch 라는 번호다. `docker-ce` 는 3, `docker-ce-cli` 는 1 로 서로 다르므로, 목록의 값을 그대로 붙이면 `docker-ce-cli` 를 찾지 못한다. **epoch 는 빼고 적는다.**

```bash
dnf list docker-ce --showduplicates | sort -r
sudo dnf install docker-ce-29.10.1-1.el9 docker-ce-cli-29.10.1-1.el9 containerd.io \
  docker-buildx-plugin docker-compose-plugin
```

### 저절로 올라가지 않게 고정

**`docker-ce` 패키지가 올라가면 데몬이 다시 시작되고, 따로 설정하지 않은 서버에서는 그때 컨테이너가 모두 멈춘다.** 서버 전체를 갱신하는 `apt upgrade` 나 `dnf upgrade` 에 섞여 올라가지 않게 고정해 두고, 점검 시간에 풀어서 올린다.

```bash
# Ubuntu
sudo apt-mark hold docker-ce docker-ce-cli containerd.io
apt-mark showhold                                                    # 고정된 패키지를 본다
sudo apt-mark unhold docker-ce docker-ce-cli containerd.io           # 올릴 때 푼다

# RHEL 계열
sudo dnf install python3-dnf-plugin-versionlock
sudo dnf versionlock add docker-ce docker-ce-cli containerd.io
sudo dnf versionlock list
sudo dnf versionlock delete docker-ce docker-ce-cli containerd.io    # 올릴 때 푼다
```

고정해 두면 보안 수정도 들어오지 않는다. 새 버전이 나왔는지는 [릴리스 노트](https://docs.docker.com/engine/release-notes/29/)에서 주기적으로 본다. Docker 사가 배포하는 버전 가운데 지금 수정이 나오는 것은 29 뿐이고, 28 이하는 지원이 끝났다.

### 업그레이드

먼저 볼륨을 백업한다([실습 7장](/posts/docker-volume-backup/)). Ubuntu 는 `sudo apt update` 로 목록을 새로 받은 다음 2절의 설치 명령을, RHEL 계열은 3절의 `dnf install` 명령을 다시 실행한다. 이미 설치되어 있으면 새 버전으로 바뀐다. 분리망에서는 새 파일을 받아 옮긴 뒤 Ubuntu 는 같은 `dpkg -i`, RHEL 계열은 `dnf install` 을 `dnf upgrade` 로 바꿔 실행한다.

```bash
docker version
docker ps -a                          # Exited 로 남은 컨테이너가 있는지 본다
```

- 데몬이 다시 시작되면 재시작 정책이 있는 컨테이너만 다시 뜬다. 재시작 정책은 [실습 4장](/posts/docker-guide-07-container-practice/)에 있다
- 데몬만 다시 시작하고 컨테이너는 그대로 두는 설정은 [실습 3장](/posts/docker-engine-config/)에 있다. 29.10.1 에서 29.10.2 처럼 끝자리만 바뀌는 갱신에서만 지원한다
- 28 이하에서 29 로 올리면 컨테이너가 열 수 있는 파일 수의 기본값이 1048576 에서 1024 로 줄어든다. 데이터베이스나 접속이 많은 서버를 돌린다면 [실습 3장](/posts/docker-engine-config/)의 `default-ulimits` 를 먼저 정한다

### 제거

패키지를 지워도 이미지와 컨테이너, 볼륨은 남는다. WSL 배포판에서 엔진을 지우고 Docker Desktop 으로 옮길 때도 이 명령을 쓴다.

```bash
# Ubuntu
sudo apt purge docker-ce docker-ce-cli containerd.io docker-buildx-plugin \
  docker-compose-plugin docker-ce-rootless-extras
sudo rm /etc/apt/sources.list.d/docker.sources
sudo rm /etc/apt/keyrings/docker.asc

# RHEL 계열
sudo dnf remove docker-ce docker-ce-cli containerd.io docker-buildx-plugin \
  docker-compose-plugin docker-ce-rootless-extras
```

`docker-ce-rootless-extras` 는 rootless 모드에 쓰는 도구이고, 설치할 때 적지 않아도 함께 들어온다. 6절의 방법으로 설치한 Ubuntu 에는 없으므로 빼고 적는다.

> 아래 두 줄은 볼륨에 든 데이터베이스까지 모두 지운다. 되돌릴 수 없으므로 백업한 파일이 열리는지 보고 실행한다.
{: .prompt-warning }

```bash
sudo rm -rf /var/lib/docker
sudo rm -rf /var/lib/containerd
```

* * *

## 8. 정리

| 질문 | 답 |
| :--- | :--- |
| 무엇을 설치하는가 | Docker 의 저장소를 등록하고 `docker-ce`, `docker-ce-cli`, `containerd.io`, buildx, compose 다섯 패키지를 설치한다 |
| RHEL 서버에 Podman 이 있으면 | 설치 절차가 Podman 을 지운다. 돌고 있는 서비스가 있으면 설치하지 않는다 |
| Windows 에서 엔진만 쓰려면 | WSL 2 의 Ubuntu 안에 같은 방법으로 설치한다. 배포판이 꺼지면 컨테이너도 멈춘다 |
| `sudo` 없이 쓰려면 | `docker` 그룹에 넣는다. root 권한을 주는 것이므로 관리자만 넣는다 |
| 인터넷이 없는 서버는 | 배포판과 버전이 같은 장비에서 의존 패키지까지 받아 옮긴다 |
| 갱신에 섞여 올라가지 않게 하려면 | `apt-mark hold` 나 `dnf versionlock` 으로 고정하고 점검 시간에 올린다 |
| 엔진을 제거하면 데이터는 | `/var/lib/docker` 와 `/var/lib/containerd` 에 남는다. 이 폴더를 지우면 되돌릴 수 없다 |

## 참고 자료

- Docker, [*Install Docker Engine*](https://docs.docker.com/engine/install/), [*Install Docker Engine on Ubuntu*](https://docs.docker.com/engine/install/ubuntu/) — 지원하는 배포판, 저장소 등록과 설치 명령, 제거
- Docker, [*Install Docker Engine on RHEL*](https://docs.docker.com/engine/install/rhel/), [*Rocky Linux*](https://docs.docker.com/engine/install/rockylinux/), [*AlmaLinux*](https://docs.docker.com/engine/install/almalinux/) — 배포판별 저장소 주소, 서명 키의 지문, 패키지 파일로 설치하기
- Docker, [*Linux post-installation steps*](https://docs.docker.com/engine/install/linux-postinstall/), [*Rootless mode*](https://docs.docker.com/engine/security/rootless/) — `docker` 그룹과 그 위험, 설정 폴더의 권한 오류
- Docker, [*Docker Engine version 29 release notes*](https://docs.docker.com/engine/release-notes/29/), Moby, [*Branches and tags*](https://github.com/moby/moby/blob/master/project/BRANCHES-AND-TAGS.md) — 버전별로 바뀐 기본값, 유지하는 버전
- Docker, [*Live restore*](https://docs.docker.com/engine/daemon/live-restore/) — 끝자리만 바뀌는 갱신에서 지원한다는 조건
- Ubuntu, [*apt-get(8)*](https://manpages.ubuntu.com/manpages/noble/en/man8/apt-get.8.html), Debian, [*sources.list(5)*](https://manpages.debian.org/trixie/apt/sources.list.5.en.html) — `--download-only` 와 받은 파일의 위치, `.sources` 파일의 형식
- Podman, [*podman*](https://docs.podman.io/en/latest/markdown/podman.1.html) — 일반 사용자가 만든 컨테이너가 root 로 실행한 Podman 에 보이지 않는 것
- DNF, [*download 플러그인*](https://dnf-plugins-core.readthedocs.io/en/latest/download.html), [*versionlock 플러그인*](https://dnf-plugins-core.readthedocs.io/en/latest/versionlock.html) — `--resolve` 가 받는 범위, 버전 고정
- Microsoft, [*Use systemd to manage Linux services with WSL*](https://learn.microsoft.com/en-us/windows/wsl/systemd), [*Advanced settings configuration in WSL*](https://learn.microsoft.com/en-us/windows/wsl/wsl-config) — `systemd=true`, 배포판이 꺼지는 조건, 네트워크 방식
