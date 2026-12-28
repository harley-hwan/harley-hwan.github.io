---
title: "(Docker 실습) 1. Windows 와 macOS 에 설치 — WSL 2, Docker Desktop, 프로젝트 폴더, 셸별 경로, 메모리와 디스크"
description: "Windows 와 macOS PC 에 Docker 를 설치하고 쓸 준비를 마치는 과정을 정리한다 — 설치 방법을 고르는 기준과 유료 조건, WSL 2 와 Docker Desktop, 엔진까지 도는지 보는 명령, 프로젝트 폴더의 위치와 줄바꿈 문자, PowerShell·cmd·WSL·Git Bash 의 경로 표기, 메모리와 가상 디스크, VS Code 확장, 그리고 갱신과 제거, 자주 만나는 오류까지."
date: 2024-10-24 10:00:00 +0900
slug: 'docker-guide-01-installation-setup'
categories: [Dev, Docker]
series: docker-practice
series_order: 1
tags: [docker, docker-practice, docker-desktop, windows, macos, wsl2, git-bash, vscode]
---

이번 장에서는 Windows 와 macOS PC 에 Docker 를 설치하고, 프로젝트 폴더와 셸, 메모리 설정까지 쓸 준비를 마치는 과정을 다루겠다. Docker 는 프로그램을 실행에 필요한 파일과 함께 이미지(image)로 묶고, 그 이미지를 격리된 프로세스인 컨테이너(container)로 띄우는 도구다. 버전은 2026년 12월 기준으로 Docker Engine 29.10.2, Compose v5.8.1, Docker Desktop 4.103 이다. Ubuntu 나 RHEL 같은 Linux 에 설치하는 명령은 [실습 2장](/posts/docker-engine-install/)에 있다.

* * *

## 1. 설치 방법 고르기

### 엔진이 실행되는 위치

Docker 는 두 부분으로 나뉜다. 터미널에 치는 `docker` 명령은 요청을 보내기만 하고, 컨테이너를 실제로 만들고 돌리는 것은 백그라운드에 계속 떠 있는 다른 프로그램이다. 이런 프로그램을 데몬(daemon)이라 한다. 데몬과 `docker` 명령을 묶은 제품이 Docker Engine 이고, 짧게 엔진이라고만 쓰면 컨테이너를 돌리는 데몬 쪽을 가리킨다.

Linux 컨테이너는 Linux 커널이 있어야 돈다. 그래서 Windows 와 macOS 에서는 엔진을 Linux 가상 머신 안에 둔다. 설치 방법은 엔진을 어디에 두는지에 따라 셋으로 나뉜다.

![엔진이 실행되는 위치와 docker 명령이 전달되는 경로](/assets/img/posts/docker-guide-01-installation-setup/fig1-where-engine-runs.svg){: width="860"}
_그림 1. 어느 방법이든 컨테이너는 Linux 커널 위에서 돈다. 다른 것은 가상 머신이 있는지, `docker` 명령을 그 안에서 치는지 밖에서 치는지다._

| 방법 | 고르는 경우 | `docker` 를 쓰는 곳 | 비용 | 설치 |
| :--- | :--- | :--- | :--- | :--- |
| Docker Desktop | Windows, macOS 개발 PC | PC 의 셸과 WSL 셸 모두 | 회사 규모에 따라 유료 | 2절, 3절 |
| WSL 배포판 안의 Docker Engine | 유료 조건에 걸리는 Windows PC | WSL 셸 | 무료 | [실습 2장](/posts/docker-engine-install/) |
| Linux 서버의 Docker Engine | Ubuntu, RHEL 같은 Linux 서버 | 그 서버의 셸 | 무료 | [실습 2장](/posts/docker-engine-install/) |

WSL(Windows Subsystem for Linux)은 Windows 안에서 Linux 를 돌리는 Microsoft 의 기능이고, 그 위에 설치한 Ubuntu 같은 Linux 하나를 배포판이라 한다. 지금 쓰는 WSL 2 는 작은 가상 머신에서 Linux 커널을 돌린다. 가상 머신이 Windows 의 어디에 놓이는지는 [이론 2장](/posts/docker-guide-04-server-operation-types/)에 있다.

**Docker Desktop 과 배포판 안의 엔진은 한 PC 에 함께 두지 않는다.** 둘이 부딪칠 수 있으므로, 배포판에 설치해 둔 엔진이 있으면 지우고 나서 Docker Desktop 을 설치한다. 지우는 명령은 [실습 2장](/posts/docker-engine-install/)에 있다.

### 유료 조건

업무용 PC 라면 설치하기 전에 회사가 무료 조건에 드는지 본다. **직원이 250명 미만이고 연 매출도 1천만 달러 미만인 회사만 Docker Desktop 을 무료로 쓴다.** 어느 한쪽이라도 넘으면 유료 구독이 필요하고, 정부 기관은 규모와 상관없이 구독해야 한다. 개인 용도와 교육, 비상업 오픈소스 프로젝트는 무료다.

Docker Engine 은 Apache 2.0 라이선스의 오픈소스라 표의 둘째와 셋째 방법에는 이런 조건이 없다. 대신 Docker 사의 기술 지원도 없다. 조건을 넘는 회사는 Docker Desktop 을 설치해 그 안의 엔진만 써도 유료 구독이 필요하다.

* * *

## 2. Windows

### 요구 조건

| 항목 | 조건 | 확인하는 곳 |
| :--- | :--- | :--- |
| Windows | 11 23H2(빌드 22631) 이상, 또는 10 22H2(빌드 19045) | `winver` |
| WSL | 2.1.5 이상 | `wsl --version` |
| 메모리 | 8 GB 이상 | 작업 관리자의 성능 탭 |
| CPU | 가상화(SLAT 포함)를 지원하는 64비트 CPU. BIOS 에서 가상화를 켜 두어야 한다 | 작업 관리자의 성능 탭에서 CPU |
| Windows 서비스 | Server(`LanmanServer`)의 시작 유형이 자동이다 | `services.msc` |

Docker 는 Microsoft 의 지원 기간이 남은 Windows 만 지원한다. Home 과 Pro 에디션에서 Windows 10 은 2025년 10월 14일, 11 의 23H2 는 2025년 11월 11일, 24H2 는 2026년 10월 13일에 지원이 끝났다. 새로 설치한다면 11 의 25H2 이상으로 올려 두고 시작한다. Windows Server 는 지원하지 않는다.

### WSL 2 설치

PowerShell 을 관리자 권한으로 열고 아래 명령을 실행한다.

```text
wsl --install
```

필요한 Windows 기능을 켜고 Ubuntu 배포판을 설치하는 명령이다. Docker Desktop 은 배포판이 없어도 돌지만, 소스를 배포판 안에 두면 빠르므로(5절) 함께 설치한다. 끝나면 PC 를 다시 시작하고 시작 메뉴에서 Ubuntu 를 연다. Linux 에서 쓸 사용자 이름과 비밀번호를 정하게 된다. Windows 계정과는 별개이고, 비밀번호는 Linux 에서 `sudo` 로 관리자 명령을 실행할 때 묻는다.

PowerShell 에서 WSL 을 최신으로 올리고 버전을 본다. `wsl -l -v` 에서 별표가 붙은 것이 기본 배포판이다.

```text
wsl --update         # WSL 을 최신으로 올린다
wsl --version        # 첫 줄의 WSL 버전이 2.1.5 이상이어야 한다
wsl -l -v            # 배포판의 VERSION 이 2 여야 한다
```

이대로 되지 않으면 아래에서 찾는다.

- `wsl --version` 이 버전을 보여 주지 않으면 Windows 에 처음부터 들어 있던 옛 WSL 이다. `wsl --update` 로 바꾼다
- `wsl --install` 이 도움말만 출력하면 WSL 은 이미 설치된 것이다. `wsl --list --online` 으로 이름을 보고 `wsl --install -d Ubuntu` 처럼 배포판을 따로 설치한다
- VERSION 이 1 인 배포판은 `wsl --set-version Ubuntu 2` 로 바꾼다
- 회사 PC 에서 Microsoft Store 가 막혀 있으면 WSL 의 [GitHub 릴리스 페이지](https://github.com/microsoft/WSL/releases)에서 최신 안정판의 `.msi` 를 받아 설치한다

### Docker Desktop 설치

설치 파일은 [Docker 문서의 Windows 설치 페이지](https://docs.docker.com/desktop/setup/install/windows-install/)에서 받는다.

1. `Docker Desktop Installer.exe` 를 실행하고 설치 방식을 고른다. 기본값인 사용자별(per-user) 설치는 관리자 권한 없이 `%LOCALAPPDATA%\Programs\DockerDesktop` 에 들어간다. 모든 사용자용(all users) 설치는 관리자 권한이 필요하고, Hyper-V 나 Windows 컨테이너를 쓸 때만 고른다
2. Configuration 화면에서 엔진을 돌릴 방식으로 WSL 2 를 고른다
3. 설치가 끝나면 Close 를 누르고 시작 메뉴에서 Docker Desktop 을 연다. 저절로 시작되지는 않는다
4. 구독 약관이 나오면 1절의 조건에 맞는지 보고 Accept 를 누른다. 누르지 않으면 실행되지 않는다

명령으로 설치하려면 설치 파일을 받은 폴더에서 PowerShell 을 열고 이렇게 실행한다.

```text
Start-Process 'Docker Desktop Installer.exe' -Wait -ArgumentList 'install', '--user'
```

`winget install -e --id Docker.DockerDesktop` 으로도 설치된다. 다만 모든 사용자용으로 들어가고, 약관 동의가 설치 옵션에 이미 들어 있어 묻지 않고 지나간다.

모든 사용자용으로 설치한 것을 사용자별로 바꿀 때는 제거하지 않는다. WSL 2 방식으로 쓰고 있으면 4.83.0 부터는 위의 `install --user` 명령이 컨테이너와 이미지, 볼륨(volume)을 남긴 채 옮겨 준다. 볼륨은 컨테이너의 데이터를 따로 저장해 두는 공간이다.

> 사용자별에서 모든 사용자용으로 바꾸려면 제거하고 다시 설치해야 한다. 제거하면 그 PC 의 컨테이너와 이미지, 볼륨이 모두 지워진다. 어느 쪽으로 바꾸든 볼륨을 먼저 백업한다([실습 7장](/posts/docker-volume-backup/)).
{: .prompt-warning }

### 첫 실행과 WSL 통합

엔진은 Docker Desktop 이 떠 있는 동안에만 돈다. 떠 있는지는 `docker desktop status` 로 본다. PC 에 로그인할 때 함께 켜지게 하려면 Settings 의 General 에서 `Start Docker Desktop when you sign in to your computer` 를 고른다. Docker 계정으로는 로그인하지 않아도 된다. 로그인하면 이미지를 받는 횟수의 한도가 늘어나는데, 그 숫자는 [이론 5장](/posts/docker-guide-08-image-basics/)에 있다.

Docker Desktop 은 WSL 배포판의 셸에서도 같은 엔진을 쓰게 해 준다. 이것을 WSL 통합(WSL integration)이라 한다. Settings 의 Resources(버전에 따라 VM resources) 안에 있는 WSL integration 에서 쓸 배포판을 켜고 Apply 를 누른다. 기본 배포판도 4.75.0 부터는 꺼져 있을 수 있으므로 여기서 확인한다.

엔진을 돌리는 방식은 Settings 의 General 에서 WSL 2 대신 Docker VMM 으로 바꿀 수도 있다. 쓰지 않는 메모리를 Windows 에 돌려주고 Windows 드라이브의 파일을 더 빨리 읽지만, WSL 배포판 안의 파일은 컨테이너에 붙일 수 없고 `Mount denied` 오류가 난다. 이미지와 컨테이너, 볼륨은 방식마다 따로 저장되므로 바꾸면 보이지 않고, 되돌리면 다시 보인다. 아래 내용은 모두 WSL 2 기준이다.

* * *

## 3. macOS

Docker Desktop 은 지금 나온 macOS 와 그 앞의 두 버전을 지원한다. 2026년 12월에는 27, 26, 15 가 해당한다. 메모리는 4 GB 이상이 필요하다.

[설치 페이지](https://docs.docker.com/desktop/setup/install/mac-install/)에 Apple silicon 용과 Intel 용 파일이 따로 있다. 터미널에서 `uname -m` 을 쳐서 `arm64` 가 나오면 Apple silicon 이다. VS Code 처럼 뒤에서 `docker` 를 부르는 프로그램을 먼저 끄고 설치한다. `Docker.dmg` 를 열어 Docker 아이콘을 Applications 폴더로 끌어다 놓고, 거기서 `Docker.app` 을 연다. 약관 화면에서 Accept 를 누르면 엔진이 시작된다.

Homebrew 를 쓰면 두 줄이다.

```bash
brew install --cask docker-desktop
open -a Docker
```

이름이 `docker` 인 Homebrew 패키지도 있지만 Docker Desktop 이 아니다.

Docker Desktop 을 설치한 뒤 알아 둘 것은 아래와 같다.

- `docker` 명령은 `$HOME/.docker/bin` 에 놓이고 이 폴더가 `PATH` 에 더해진다. 설치 전에 열어 둔 터미널은 새로 연다
- 엔진에 `/var/run/docker.sock` 파일로 접속하는 도구를 쓰려면 Settings 의 Advanced 에서 `Allow the default Docker socket to be used` 를 켠다. 기본으로는 이 파일을 만들지 않고, 켤 때 비밀번호를 묻는다
- Apple silicon 에서는 arm64 용 이미지가 그대로 돈다. amd64 용만 있는 이미지는 `docker run` 에 `--platform linux/amd64` 를 붙여 띄운다. 명령을 번역해 가며 실행하므로 느리다

* * *

## 4. 설치 확인

Docker Desktop 을 켜 두고 아래 세 줄을 차례로 실행한다. 명령은 어느 셸에서나 같다. `#` 뒤는 설명이므로 빼고 친다. cmd 와 macOS 의 zsh 는 설명까지 인자로 넘겨서 오류가 난다.

```bash
docker version                   # docker 명령과 엔진의 버전
docker compose version           # 컨테이너 여러 개를 파일 하나로 다루는 Compose
docker run --rm hello-world      # 시험용 이미지를 받아 한 번 실행하고 지운다
```

`docker version` 의 출력에는 `Client` 와 `Server` 가 둘 다 있어야 한다. `Client` 는 방금 친 명령이고 `Server` 는 엔진이다. 아래는 Linux 에 설치한 엔진의 출력을 줄인 것이다. Docker Desktop 에서는 `Server` 옆에 `Docker Desktop` 과 그 버전이 나온다.

```text
Client: Docker Engine - Community
 Version:           29.10.2
 ...
Server: Docker Engine - Community
 Engine:
  Version:          29.10.2
  API version:      1.57 (minimum version 1.40)
  ...
```

`Server` 자리에 `failed to connect to the docker API` 가 나오면 엔진이 꺼져 있는 것이다. Docker Desktop 을 켜고 다시 친다. `docker --version` 은 엔진이 꺼져 있어도 버전을 출력하므로 설치 확인에는 쓰지 않는다.

`hello-world` 는 아래 두 줄로 시작하는 메시지를 출력하고 끝난다. 이 메시지가 나오면 이미지를 받는 것부터 컨테이너를 만들어 실행하는 것까지 모두 된 것이다.

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

이미지를 받다가 실패하면 네트워크를 본다. 회사 프록시를 거쳐야 하는 망이면 Settings 의 Resources(버전에 따라 VM resources) 안에 있는 Proxies 에 프록시 주소를 적는다.

Compose 는 `docker compose` 로 띄어 쓴다. 하이픈을 넣은 `docker-compose` 는 1 버전에서 쓰던 명령이고, 1 버전은 지원이 끝났다.

* * *

## 5. 프로젝트 폴더

### 소스를 둘 폴더

**Windows 에서는 소스를 `C:` 나 `D:` 가 아니라 WSL 배포판 안의 폴더에 둔다.** 개발할 때는 호스트의 폴더를 컨테이너 안에 그대로 보이게 하는 바인드 마운트(bind mount)를 자주 쓴다. 이때 Windows 드라이브의 폴더를 붙이면 파일을 여는 요청이 하나하나 가상 머신 밖으로 나갔다 오느라 느리다. 파일이 바뀌었다는 알림도 컨테이너까지 오지 않아서, 저장하면 저절로 다시 시작되는 개발 서버가 반응하지 않는다. 이유와 측정값은 [이론 6장](/posts/docker-storage/)에 있다.

시작 메뉴에서 Ubuntu 를 열고 홈 폴더 아래에 프로젝트 폴더를 만든다.

```bash
mkdir -p ~/projects
cd ~/projects
git clone <저장소 주소>              # Git 저장소는 복사하지 말고 여기서 새로 받는다
cp -r /mnt/d/docker-workspace .      # Git 으로 관리하지 않는 폴더는 복사해 온다
```

`/mnt/d` 는 WSL 에서 본 `D:` 드라이브고, `docker-workspace` 는 옮길 폴더의 이름으로 바꿔 적는다. Windows 에서 받아 둔 Git 저장소는 줄바꿈 문자가 바뀌어 있을 수 있다. 그대로 복사해 오면 고친 적 없는 파일이 모두 수정된 것으로 나오므로 새로 받는다.

옮긴 뒤에도 편집은 Windows 의 프로그램으로 한다.

```bash
cd ~/projects/docker-workspace
code .                               # Windows 에 설치한 VS Code 로 연다
explorer.exe .                       # Windows 탐색기로 연다
```

탐색기의 주소창에 `\\wsl.localhost\Ubuntu\home\<사용자>\projects` 를 적어도 같은 폴더가 열린다. macOS 는 홈 폴더가 있는 `/Users` 아래를 처음부터 컨테이너에 붙일 수 있게 열어 두므로 위치를 따로 정하지 않아도 된다.

### 줄바꿈 문자

Windows 는 줄 끝을 CR 과 LF 두 글자로 적고 Linux 는 LF 한 글자로 적는다. Git for Windows 는 기본 설정에서 파일을 받을 때 줄 끝을 CRLF 로 바꾼다. 이렇게 바뀐 셸 스크립트를 컨테이너에서 실행하면 `#!/bin/sh` 뒤에 보이지 않는 글자가 하나 붙은 채로 셸을 찾게 되고, 파일이 있는데도 없다는 오류가 난다.

```text
exec /e.sh: no such file or directory
```

저장소의 맨 위 폴더에 `.gitattributes` 파일을 두면 누가 어디서 받든 스크립트는 LF 로 나온다.

```text
* text=auto
*.sh text eol=lf
```

이미 CRLF 로 커밋한 파일이 있으면 한 번 정리해 다시 커밋한다.

```bash
git add .gitattributes
git add --renormalize .
git commit -m "Normalize line endings"
```

커밋해도 현재 폴더에 있는 파일은 바뀌지 않으므로 저장소를 새로 받는다. 파일 하나만 고칠 때는 VS Code 상태 표시줄의 `CRLF` 를 눌러 `LF` 로 바꾸거나 WSL 셸에서 `sed -i 's/\r$//' run.sh` 를 실행한다.

* * *

## 6. 셸마다 다른 경로 표기

### 현재 폴더를 붙이는 명령

현재 폴더를 컨테이너의 `/app` 에 붙이고 파일 목록을 보는 명령이다. 하는 일은 같고 현재 폴더를 적는 방법만 셸마다 다르다.

```text
# PowerShell
docker run --rm -v "${PWD}:/app" -w /app alpine:3.25 ls

# cmd
docker run --rm -v "%cd%:/app" -w /app alpine:3.25 ls

# WSL, macOS, Linux
docker run --rm -v "$(pwd):/app" -w /app alpine:3.25 ls

# Git Bash
MSYS_NO_PATHCONV=1 docker run --rm -v "$(pwd):/app" -w /app alpine:3.25 ls
```

`-v` 는 콜론 왼쪽의 폴더를 오른쪽 경로에 붙이고, `-w` 는 컨테이너 안에서 시작할 폴더를 정한다.

- PowerShell 에서 중괄호를 빼고 `"$PWD:/app"` 으로 적으면 `$PWD:` 까지 변수 이름으로 읽어 문법 오류가 난다. 따옴표를 빼고 `$(pwd):/app` 으로 적으면 Windows 에 들어 있는 5.1 에서는 인자가 둘로 갈라진다
- `-v .:/app` 처럼 점으로 적는 방법은 PowerShell, cmd, Linux 셸에서 모두 같다
- Compose 파일 안에 적은 `./src:/app` 은 셸을 거치지 않으므로 어디서나 같다
- 명령을 여러 줄로 나눌 때 줄 끝에 붙이는 글자는 bash 가 `\`, PowerShell 이 `` ` ``, cmd 가 `^` 다
- PowerShell 5.1 은 프로그램의 출력을 글자로 읽었다가 다시 저장한다. 그래서 이미지 파일을 `>` 로 저장하면 내용이 망가진다. `docker image save -o image.tar <이미지>` 처럼 `-o` 로 저장한다

### Git Bash 의 경로 변환

Git Bash 는 Git for Windows 에 들어 있는 bash 다. Docker 를 쓰는 데 필요한 프로그램은 아니므로, Git Bash 를 쓰지 않으면 7절로 넘어가도 된다.

Git Bash 는 `/` 로 시작하는 인자를 Windows 경로로 바꿔서 프로그램에 넘긴다. Windows 프로그램에 파일을 넘길 때는 편하지만, `docker` 에 적은 컨테이너 안의 경로까지 바꿔 버린다. `/app` 은 `C:/Program Files/Git/app` 이 되고, `-v` 의 콜론은 세미콜론이 된다. 막는 방법은 두 가지다.

- 명령 앞에 `MSYS_NO_PATHCONV=1` 을 붙인다. 그 명령에서만 변환이 꺼진다
- 경로 앞에 `/` 를 하나 더 적는다. `docker exec -it web //bin/sh` 처럼 적으면 바꾸지 않고 넘긴다. Linux 는 `//` 를 `/` 와 같게 보므로 이렇게 적은 명령은 WSL 에서도 된다

### winpty 별칭 지우기

`~/.bashrc` 에 `alias docker='winpty docker'` 를 등록해 두었다면 지운다. 예전 Git Bash 는 키보드 입력을 받는 Windows 프로그램에 터미널을 이어 주지 못해서 winpty 라는 도구를 앞에 붙여야 했다. Git for Windows 2.47.0(2024년 10월)부터는 Windows 의 가상 콘솔(ConPTY)을 늘 쓰므로 `docker run -it` 를 그대로 친다.

남겨 두면 데이터를 잃을 수 있다. winpty 는 입력이나 출력이 터미널이 아니면 오류를 내고 끝난다. `docker exec db pg_dump ... > backup.sql` 을 치면 셸이 `backup.sql` 부터 비우고 명령을 시작하므로, **어제 만든 백업 파일까지 0바이트가 된다.**

```bash
unalias docker                                           # 지금 창에서 지운다
sed -i "/alias docker='winpty docker'/d" ~/.bashrc       # 다음에 여는 창에서도 없어진다
type docker                                              # aliased to 가 나오지 않으면 된다
```

별칭이 있는 동안 Git Bash 에서 `>` 로 만든 백업 파일이 있다면 크기부터 본다.

* * *

## 7. 메모리와 디스크

### 메모리와 CPU

컨테이너가 쓸 수 있는 메모리는 PC 전체가 아니라 가상 머신에 준 만큼이다. WSL 2 는 기본으로 Windows 메모리의 절반과 CPU 전부를 쓴다. 이 한도는 Docker Desktop 의 화면이 아니라 사용자 폴더의 `.wslconfig` 파일에서 바꾼다. PowerShell 에서 `notepad $env:USERPROFILE\.wslconfig` 로 열어 아래처럼 적거나, 시작 메뉴의 WSL Settings 앱에서 고친다. 메모리가 32 GB 인 PC 라면 기본값은 16 GB 이고, 아래는 그것을 8 GB 로 줄이는 예다.

```text
[wsl2]
memory=8GB
processors=4
```

가상 머신을 다시 띄워야 적용된다. `wsl --shutdown` 은 Docker 뿐 아니라 돌고 있는 배포판을 모두 끄므로 하던 일을 저장하고 실행한다.

```text
docker desktop stop
wsl --shutdown
docker desktop start
docker info                          # CPUs 와 Total Memory 가 바뀌었는지 본다
```

이 한도는 Docker 와 다른 배포판이 함께 쓴다. 배포판에서 큰 빌드를 돌리는 동안에는 컨테이너가 쓸 몫이 줄어든다.

macOS 는 Settings 의 Resources(버전에 따라 VM resources) 안에 있는 Advanced 화면에서 Memory limit 과 CPU limit 을 바꾼다. 메모리의 기본값은 Mac 메모리의 절반이다.

### 가상 디스크

이미지와 컨테이너, 볼륨은 가상 디스크 파일 하나에 들어간다. Windows 에서는 `%LOCALAPPDATA%\Docker\wsl\disk\docker_data.vhdx`, macOS 에서는 `~/Library/Containers/com.docker.docker/Data/vms/0/data/Docker.raw` 다.

C 드라이브가 넉넉하지 않으면 이미지를 받기 전에 위치를 옮겨 둔다. Settings 의 Resources(버전에 따라 VM resources) 안에 있는 Advanced 화면의 Disk image location 에서 다른 드라이브의 폴더를 고른다. 명령으로 설치할 때 `--wsl-default-data-root=D:\docker` 를 더하면 처음부터 그 폴더에 만든다. Windows 의 가상 디스크 파일은 이미지를 지워도 저절로 작아지지 않는다. 줄이는 방법은 [실습 8장](/posts/docker-guide-02-container-cleanup/)에 있다.

* * *

## 8. VS Code 확장

VS Code 를 쓴다면 아래 확장을 설치한다.

| 확장 | ID | 하는 일 |
| :--- | :--- | :--- |
| WSL | `ms-vscode-remote.remote-wsl` | WSL 안의 폴더를 연다. 터미널도 그 배포판의 셸로 열린다. 5절의 `code .` 에 필요하다 |
| Container Tools | `ms-azuretools.vscode-containers` | 컨테이너와 이미지, 볼륨을 목록으로 보고 로그와 셸을 연다 |
| Docker DX | `docker.docker` | Dockerfile 과 Compose 파일을 고칠 때 자동 완성과 검사를 해 준다 |
| Dev Containers | `ms-vscode-remote.remote-containers` | 컴파일러와 도구까지 든 컨테이너 안에서 프로젝트를 연다 |

```text
code --install-extension ms-vscode-remote.remote-wsl
code --install-extension ms-azuretools.vscode-containers
code --install-extension docker.docker
```

이름이 Docker 인 옛 확장(`ms-azuretools.vscode-docker`)은 Container Tools 를 설치해 주는 묶음으로만 남아 있다. 기본 터미널은 PowerShell 이나 WSL 셸로 둔다. Git Bash 로 바꾸면 6절의 경로 변환이 모든 `docker` 명령에 걸린다.

* * *

## 9. 갱신, 제거, 자주 만나는 오류

### 갱신과 제거

새 버전이 나오면 Docker Desktop 이 알려 준다. 화면에서 내려받아 설치하거나 `docker desktop update` 를 실행한다. **제거하지 않고 지금 버전 위에 설치한다.** 먼저 제거하면 컨테이너와 이미지, 볼륨이 모두 지워진다.

Windows 에서는 `wsl --update` 도 가끔 실행한다. Docker Desktop 4.98.0 에 들어간 보안 수정 하나는 WSL 이 3.0.3 이상이어야 적용된다.

Docker 를 더 쓰지 않을 때는 Windows 설정의 앱 목록에서 Docker Desktop 을 제거한다. 볼륨에 데이터베이스가 있다면 그 전에 백업한다. 방법은 [실습 7장](/posts/docker-volume-backup/)에 있다.

### 자주 만나는 오류

- `Unexpected WSL error` 와 `HCS_E_HYPERV_NOT_INSTALLED` — 가상화나 WSL 에 필요한 Windows 기능이 꺼져 있다. BIOS 의 가상화를 켠다. 켜져 있는데도 나오면 관리자 셸에서 `bcdedit /set hypervisorlaunchtype auto` 를 실행하고 다시 시작한다
- `Docker Desktop - Access Denied` — 모든 사용자용으로 설치했는데 계정이 `docker-users` 그룹에 없다. 그룹에 넣고 다시 로그인한다
- **WSL 셸에서만 `docker` 가 되지 않는다** — 그 배포판의 WSL 통합이 꺼져 있다. 2절의 WSL integration 에서 켠다
- **WSL integration 메뉴가 없다** — Windows 컨테이너로 바뀌어 있다. 작업 표시줄의 Docker 메뉴에서 `Switch to Linux containers` 를 고른다
- **갱신한 뒤 이미지와 컨테이너가 보이지 않는다** — 4.100 이 이미지를 저장하는 방식을 바꾸면서 숨겼다. 지워진 것은 아니므로 4.101 이상으로 올린다
- `mkdir C:Users...: Access is denied` 나 `mount destination ... not absolute` — Git Bash 가 경로를 바꿨다. 6절의 두 방법 가운데 하나를 쓴다
- `Docker.app is damaged and can't be opened` (macOS) — 복사하는 동안 다른 프로그램이 `docker` 를 불렀다. VS Code 와 터미널을 끄고, 앱을 휴지통에 버린 뒤 다시 설치한다
- **인터넷은 되는데 사내 장비에 닿지 않는다 (macOS)** — Docker 에 로컬 네트워크 권한이 없다. 시스템 설정의 개인정보 보호 및 보안에서 로컬 네트워크의 Docker 를 켠다

* * *

## 10. 정리

| 질문 | 답 |
| :--- | :--- |
| 어떤 방법으로 설치하는가 | 개발용 PC 는 Docker Desktop, 서버는 Docker Engine 이다. 유료 조건에 걸리는 Windows PC 는 WSL 배포판 안에 엔진을 설치한다 |
| 회사에서 무료로 쓰려면 | 직원 250명 미만과 연 매출 1천만 달러 미만을 모두 만족해야 한다 |
| 설치가 됐는지 보려면 | `docker version` 에 `Server` 가 나오고 `hello-world` 가 실행되면 된 것이다 |
| 소스는 어디에 두는가 | Windows 에서는 WSL 배포판의 홈 폴더 아래에 둔다 |
| Git Bash 에서 경로가 이상하게 바뀌면 | `MSYS_NO_PATHCONV=1` 을 붙이거나 `//` 로 적는다 |
| 메모리 한도를 바꾸려면 | Windows 는 `.wslconfig`, macOS 는 Docker Desktop 의 설정에서 바꾼다 |
| 새 버전으로 올릴 때는 | 제거하지 않고 위에 설치한다. 제거하면 볼륨까지 지워진다 |

## 참고 자료

- Docker, [*Install Docker Desktop on Windows*](https://docs.docker.com/desktop/setup/install/windows-install/), [*Install Docker Desktop on Mac*](https://docs.docker.com/desktop/setup/install/mac-install/) — 요구 조건, 설치 방식, 설치 옵션, 첫 실행
- Docker, [*Docker Subscription Service Agreement*](https://www.docker.com/legal/docker-subscription-service-agreement/), [*Install Docker Engine*](https://docs.docker.com/engine/install/) — 무료로 쓰는 조건, Docker Desktop 으로 얻은 엔진의 조건
- Docker, [*Docker Desktop WSL 2 backend*](https://docs.docker.com/desktop/features/wsl/), [*Virtual Machine Manager*](https://docs.docker.com/desktop/features/vmm/) — WSL 통합, 배포판 안의 엔진과 함께 두지 않는 이유, 방식마다 되는 것과 안 되는 것
- Docker, [*Change your Docker Desktop settings*](https://docs.docker.com/desktop/settings-and-maintenance/settings/), [*Docker Desktop release notes*](https://docs.docker.com/desktop/release-notes/) — 메뉴 이름과 기본값, 설치 방식을 바꾸는 `install --user`, WSL 통합의 기본값, 4.98.0 의 보안 수정, 4.100 에서 이미지가 숨는 문제
- Docker, [*Troubleshoot topics for Docker Desktop*](https://docs.docker.com/desktop/troubleshoot-and-support/troubleshoot/topics/), [*Uninstall Docker Desktop*](https://docs.docker.com/desktop/uninstall/) — 오류 문구와 조치, 제거할 때 지워지는 것
- Docker, [*docker version*](https://docs.docker.com/reference/cli/docker/version/) — `Client` 와 `Server` 의 뜻, Docker Desktop 에서의 출력
- Microsoft, [*Install WSL*](https://learn.microsoft.com/en-us/windows/wsl/install), [*Advanced settings configuration in WSL*](https://learn.microsoft.com/en-us/windows/wsl/wsl-config), [*Working across file systems*](https://learn.microsoft.com/en-us/windows/wsl/filesystems) — 설치 명령, `.wslconfig` 의 항목과 기본값, 탐색기로 여는 방법
- Microsoft, [*Windows 11 Home and Pro*](https://learn.microsoft.com/en-us/lifecycle/products/windows-11-home-and-pro), [*Windows 10 Home and Pro*](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-home-and-pro) — 버전별 지원 종료일
- MSYS2, [*Filesystem Paths*](https://www.msys2.org/docs/filesystem-paths/) — 인자를 Windows 경로로 바꾸는 규칙
- Git for Windows, [*Release Notes*](https://github.com/git-for-windows/build-extra/blob/main/ReleaseNotes.md), [*installer: stop treating Pseudo Console support as experimental*](https://github.com/git-for-windows/build-extra/commit/6ef512c7183f840150aa5fe44dbba9c7ce65ee04), winpty, [*unix-adapter/main.cc*](https://github.com/rprichard/winpty/blob/0.4.3/src/unix-adapter/main.cc) — `MSYS_NO_PATHCONV`, ConPTY 를 늘 쓰기 시작한 버전, 터미널이 아니면 끝나는 동작
- GitHub, [*Configuring Git to handle line endings*](https://docs.github.com/en/get-started/git-basics/configuring-git-to-handle-line-endings) — `.gitattributes` 와 `--renormalize`
- Microsoft, [*about_Redirection*](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_redirection) — PowerShell 버전에 따라 다른 `>` 의 동작
- Microsoft, [*Developing in WSL*](https://code.visualstudio.com/docs/remote/wsl), [*Container Tools*](https://code.visualstudio.com/docs/containers/overview) — VS Code 에서 WSL 폴더를 여는 방법, 컨테이너용 확장
- Homebrew, [*docker-desktop*](https://formulae.brew.sh/cask/docker-desktop) — cask 이름
- zsh, [*Options*](https://zsh.sourceforge.io/Doc/Release/Options.html) — 대화형 셸이 `#` 뒤를 설명으로 읽지 않는 기본값
