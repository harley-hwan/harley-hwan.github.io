---
title: "(Docker) 2. 서버 운영 방식 — 베어메탈, 가상 머신, 컨테이너의 구조와 성능, 고르는 기준"
description: "서버 프로그램을 돌리는 세 가지 방식을 비교한다 — 베어메탈, 가상 머신, 컨테이너의 구조와 커널의 수, Type 1 과 Type 2 하이퍼바이저, KVM·Hyper-V·WSL 2 의 자리, 공유하는 것과 나뉘는 것, 작업별 성능과 시작 시간의 측정값, 커널과 CPU 아키텍처의 제약, 가상 머신 안에서 컨테이너를 돌리는 구성, 그리고 고르는 기준까지."
date: 2024-11-05 10:00:00 +0900
slug: 'docker-guide-04-server-operation-types'
categories: [Dev, Docker]
series: docker
series_order: 2
tags: [docker, docker-theory, bare-metal, virtual-machine, hypervisor, container, kvm, hyper-v, wsl2, performance, windows-container]
---

이번 장에서는 서버 프로그램을 돌리는 세 가지 방식을 비교해 보겠다. 하드웨어에 운영체제를 바로 설치하는 베어메탈, 하이퍼바이저로 서버를 나누는 가상 머신, 커널이 프로세스를 격리하는 컨테이너다.

셋의 차이는 대부분 커널이 몇 개이고 무엇을 함께 쓰는지에서 나온다. 그래서 구조부터 보고 성능과 제약, 고르는 기준을 차례로 정리해 두었다.

* * *

## 1. 세 방식의 구조

![베어메탈, 가상 머신, 컨테이너의 구조](/assets/img/posts/docker-guide-04-server-operation-types/fig1-three-structures.svg){: width="860"}
_그림 1. 짙은 회색 칸이 커널이다. 베어메탈과 컨테이너는 서비스가 몇 개든 커널이 하나고, 가상 머신은 저마다 커널을 가진다. dockerd 는 컨테이너 아래에 깔린 층이 아니라 옆에서 도는 프로세스다._

### 베어메탈

베어메탈(bare metal)은 운영체제를 하드웨어에 바로 설치하고 그 위에서 서비스를 돌리는 방식이다. 하이퍼바이저를 거치지 않는다는 점을 밝힐 때 이 말을 쓴다. 서버 한 대에 서비스 하나만 돌린다는 뜻은 아니다. 여럿을 함께 설치해도 되지만, 그러면 서비스들이 커널뿐 아니라 파일과 라이브러리, 포트, 프로세스 목록까지 모두 함께 쓴다. 한 서비스에 맞춰 라이브러리를 올렸더니 다른 서비스가 멈추는 일이 여기서 생긴다.

### 가상 머신

가상 머신(virtual machine, VM)은 하이퍼바이저가 물리 서버를 나눠 만든 컴퓨터이고, 저마다 자기 커널을 부팅한다. 게스트 OS 와 오버커밋 같은 용어는 [1장](/posts/docker-guide-03-server-virtualization/)에 풀어 두었다. 하이퍼바이저는 놓이는 자리에 따라 둘로 나눈다.

- **Type 1** — 하드웨어 위에서 바로 돈다. VMware ESXi, Microsoft Hyper-V, Xen 이 여기에 든다. 서버에 주로 쓴다
- **Type 2** — 보통의 운영체제 위에서 프로그램으로 돈다. VirtualBox 와 VMware Workstation 이 여기에 든다. 데스크톱에 주로 쓴다

Linux 의 KVM 은 이 구분에 딱 들어맞지 않는다. KVM 은 Linux 커널을 하이퍼바이저로 만드는 기능이고, VM 하나가 호스트에서는 프로세스 하나로 보인다. 보통의 운영체제 위에서 도는 Type 2 와 비슷하지만 대개 Type 1 로 분류한다.

Hyper-V 는 Windows 위에서 도는 프로그램처럼 보여도 Type 1 이다. 기능을 켜면 하이퍼바이저가 하드웨어 바로 위에 놓이고, 원래 쓰던 Windows 는 루트 파티션(root partition)이라는 자리로 올라가 하이퍼바이저 위에서 돈다.

WSL 2(Windows Subsystem for Linux 2)도 Hyper-V 구조의 일부를 쓴다. 가벼운 VM 하나를 Windows 와 나란히 하이퍼바이저 위에 띄우고, 그 안에서 진짜 Linux 커널을 돌린다. WSL 에 배포판을 여럿 설치해도 VM 과 커널은 하나다.

### 컨테이너

컨테이너(container)는 호스트 커널이 격리한 프로세스다. 부팅하는 커널이 따로 없다. 커널이 프로세스마다 파일 시스템과 프로세스 목록, 네트워크를 다르게 보여 주기 때문에, 프로세스들은 저마다 다른 서버에 있는 것처럼 실행된다. 라이브러리와 명령어는 컨테이너의 이미지에 든 것을 쓴다. 커널이 격리하는 방법은 [3장](/posts/docker-guide-05-container-vs-hypervisor/)에 있다.

Docker Engine 은 이런 프로세스를 만들고 관리하는 프로그램이다. 컨테이너와 운영체제 사이에 Docker Engine 을 한 층으로 끼워 그린 그림이 흔한데, 컨테이너의 시스템 콜(system call, 프로세스가 커널에 보내는 요청)은 그런 층을 지나지 않고 호스트 커널이 바로 처리한다. Docker 는 컨테이너를 시작하고 멈추고, 로그를 받고, 다른 컨테이너의 이름을 주소로 바꿔 주는 일을 한다. 여기에 관여하는 프로그램들은 [4장](/posts/docker-guide-06-architecture/)에 있다.

컨테이너 하나에는 보통 서비스 하나만 담는다. 컨테이너는 처음 시작한 프로그램이 끝나면 함께 멈추므로, 여러 서비스를 한 컨테이너에 넣으면 그 프로그램이 끝날 때 나머지도 같이 멈춘다. 웹 서버와 앱, 데이터베이스를 각각 다른 컨테이너에 담아 네트워크로 이으면 하나를 새 버전으로 바꾸거나 다시 시작해도 나머지는 그대로 돈다. 네 개로 나눠 띄우는 예가 [실습 6장](/posts/docker-compose-stack/)에 있다.

* * *

## 2. 공유하는 것과 나뉘는 것

두 서비스를 돌릴 때 둘 사이에서 무엇이 나뉘는지를 표로 비교했다. 베어메탈은 서버를 따로 두는지 한 서버에 함께 설치하는지에 따라 크게 달라서 열을 둘로 나눴다.

| | 베어메탈, 서버를 따로 | 베어메탈, 한 서버에 함께 | 가상 머신 | 컨테이너 |
| :--- | :--- | :--- | :--- | :--- |
| 커널 | 따로 | 공유 | 따로 | 공유 |
| 파일과 라이브러리 | 따로 | 공유 | 따로 | 따로 |
| 주소와 포트 | 따로 | 공유 | 따로 | 따로 |
| 프로세스 목록 | 따로 | 공유 | 따로 | 따로 |
| 시스템 시각 | 따로 | 공유 | 따로 | 공유 |
| CPU, 메모리, 디스크 | 따로 | 공유 | 공유. VM 마다 줄 양을 정한다 | 공유. 한도는 따로 걸어야 한다 |
| 둘 사이를 막는 것 | 하드웨어 | 계정과 파일 권한 | 하이퍼바이저 | 호스트 커널 |

따로 두는 것이 많을수록 부담도 늘어난다. VM 은 나눈 수만큼 운영체제를 갱신해야 하고, 커널과 기본 서비스가 쓰는 메모리도 그 수만큼 든다.

### 커널을 함께 쓰는 제약

커널에 속한 것은 컨테이너마다 다르게 할 수 없다. 커널 버전이 같고, 넣어 둔 커널 모듈도 같다. 커널 설정(sysctl)은 네트워크 설정의 일부처럼 컨테이너마다 따로 있는 것만 `docker run --sysctl` 로 다르게 줄 수 있다. 나머지는 호스트에서 바꾸고, 그 값이 모든 컨테이너에 적용된다. 호스트의 커널을 갱신하느라 재부팅하면 그 위의 컨테이너도 모두 멈춘다.

격리의 세기도 여기서 달라진다. 컨테이너 사이를 막는 것이 커널이라서, 커널에 결함이 있으면 컨테이너 안에서 그 결함을 이용해 경계를 넘을 수 있다. 그래서 서로 믿지 못하는 프로그램을 한 서버에서 돌릴 때는 VM 을 고른다([3장](/posts/docker-guide-05-container-vs-hypervisor/)).

* * *

## 3. 성능과 시작 시간

### 실행 중의 성능

같은 일을 베어메탈, Docker, KVM 에서 돌려 비교한 자료로는 IBM 연구소의 2014년 보고서가 자주 인용된다(Felter 외, 2014). Xeon E5-2665 두 개와 메모리 256 GB 를 단 서버에서 커널 3.11, Docker 1.0, QEMU 1.5 로 쟀다. 표의 값은 베어메탈과 비교한 차이다.

| 작업 | Docker | KVM |
| :--- | :--- | :--- |
| 압축 속도 (PXZ) | -4 % | -22 %, 조정 후 -18 % |
| 행렬 계산 속도 (Linpack) | 차이 없음 | -17 %, 조정 후 -2 % |
| 메모리 임의 접근 속도 | -2 % | -1 % |
| TCP 전송 속도 (10 Gbps 회선) | 차이 없음 | 차이 없음 |
| 네트워크 왕복 지연 | NAT 를 거치면 약 2배 | 약 1.8배 |
| 디스크 임의 읽기와 쓰기의 처리량 | 차이 없음 | 절반 |
| MySQL 의 처리량 | 부하가 클 때 약 -2 % | -40 % 넘게 |

조정은 가상 CPU 를 물리 코어에 고정하고, 물리 CPU 의 코어와 캐시 구성을 VM 에 알려 준 것이다. NAT 는 컨테이너의 주소를 호스트의 주소로 바꿔 주고받는 방식이고, Docker 네트워크의 기본값이다.

계산은 세 방식 모두 CPU 가 직접 실행한다. Docker 가 베어메탈과 거의 같은 것도 그래서다. VM 이 느려지는 이유는 작업마다 다르다. 행렬 계산은 VM 이 CPU 의 구성을 모를 때 17 % 느렸다가, 알려 주자 2 % 차이로 줄었다. 압축은 조정한 뒤에도 18 % 느렸고, 보고서는 VM 의 메모리 주소를 물리 주소로 한 번 더 바꾸는 부담 때문이라고 추정한다.

디스크 입출력은 차이가 더 크다. VM 이 디스크를 읽으면 요청이 게스트 커널을 지나, VM 의 장치를 흉내 내는 호스트의 QEMU 프로세스까지 갔다 온다. 요청마다 붙는 시간이라서, 큰 파일을 한 번에 읽을 때보다 작은 요청을 많이 보낼 때 두드러진다. 컨테이너의 입출력은 호스트 커널이 바로 처리하므로 이 과정이 없다. MySQL 은 데이터가 모두 메모리에 올라간 상태로 재서 디스크와는 거의 상관이 없었고, KVM 이 크게 느린 이유를 보고서는 작은 네트워크 패킷이 많다는 데서 찾았다.

컨테이너도 언제나 베어메탈과 같지는 않다. NAT 를 거치면 지연이 늘고, 데이터를 컨테이너의 파일 시스템에 그대로 쓰면 느려진다. 이 파일 시스템은 읽기 전용인 이미지의 파일 위에, 컨테이너가 쓴 파일이 들어가는 쓰기 레이어(writable layer)를 한 겹 얹은 것이다. 구조는 [5장](/posts/docker-guide-08-image-basics/)에 있다. 표의 디스크와 MySQL 은 데이터를 볼륨(volume, 컨테이너 바깥에 두는 저장 공간)에 두고 잰 값이다. 보고서는 네트워크와 저장 위치를 모두 기본값으로 두면 KVM 보다 빠르지 않을 수 있다고 적었다. 2014년의 장비와 소프트웨어로 잰 것이므로, 절댓값보다 어떤 작업에서 차이가 나는지를 본다.

### 시작 시간

컨테이너에는 부팅이 없다. 프로세스 하나를 시작하는 일이라 이미지가 이미 있으면 1초 안팎이면 된다. VM 은 가상 장치를 준비하고, 게스트 커널을 부팅하고, 게스트의 기본 서비스를 띄운 뒤에야 프로그램을 시작한다. 앞의 IBM 보고서에는 컨테이너가 1초 미만, VM 이 11초 걸렸다는 값이 함께 나온다.

지금의 Docker 에서도 시간의 규모는 비슷하다. 아무 일도 하지 않고 끝나는 `true` 를 alpine:3.25 이미지로 11번씩 실행하면 이렇게 나온다. WSL 2 에 설치한 Docker 29.10.2 에서 잰 값이라 절댓값은 서버마다 다르다.

| 잰 구간 | 중앙값 | 최소 | 최대 |
| :--- | ---: | ---: | ---: |
| 만들어 둔 컨테이너를 시작해 끝날 때까지 (`docker start -a`) | 474 ms | 459 ms | 646 ms |
| 만들고 시작하고 지울 때까지 (`docker run --rm`) | 1,207 ms | 804 ms | 2,198 ms |

이미지가 서버에 없으면 받는 시간이 더해진다. 100 Mbps 회선에서 200 MB 를 받는 데만 16초가 걸리므로, 첫 실행은 대부분 받는 시간이다. 애플리케이션이 스스로 준비하는 시간도 있다. 데이터베이스가 복구를 마치거나 프로그램이 큰 파일을 읽어 들이는 시간은 컨테이너에서도 줄지 않는다.

VM 의 시작이 늘 느린 것은 아니다. 요청이 올 때만 코드를 실행하는 서버리스(serverless) 서비스용으로 만든 Firecracker 는 장치를 최소한으로 줄인 microVM 을 띄운다. 게스트 커널까지 최소한으로 줄이면 125 ms 안에 애플리케이션 코드가 실행된다(Agache 외, 2020). 게스트 커널을 Ubuntu 18.04 의 것으로 바꾸자 여기에 900 ms 가 더 걸렸다. VM 의 시작 시간은 게스트 OS 가 부팅하면서 하는 일에 크게 좌우된다.

시작이 빨라도 실행 속도는 앞의 표처럼 작업의 종류에 따라 달라진다.

### 메모리

VM 은 저마다 커널과 기본 서비스를 메모리에 올린다. 컨테이너는 커널을 함께 쓰므로, 프로세스가 쓰는 메모리에 컨테이너마다 하나씩 붙는 관리 프로세스(containerd-shim)의 몫만 더해진다. 시작 시간을 잰 환경에서 `sleep` 만 돌리는 alpine 컨테이너는 1.7 MiB 를 썼고, 관리 프로세스는 10 MB 정도를 썼다.

* * *

## 4. 호스트에 맞춰야 하는 것

컨테이너 이미지에는 커널이 들어 있지 않다. 이미지 안의 프로그램이 요구하는 커널과 CPU 는 호스트가 갖추고 있어야 한다.

### 커널

배포판이 서로 다른 이미지 셋을 한 호스트에서 실행하고 커널 버전과 배포판 이름을 찍어 본다.

```bash
uname -r        # 호스트의 커널
for i in alpine:3.25 debian:13-slim ubuntu:26.04; do
  docker run --rm $i sh -c '. /etc/os-release; echo "$(uname -r) / $PRETTY_NAME"'
done
```

```text
6.18.58.1-microsoft-standard-WSL2
6.18.58.1-microsoft-standard-WSL2 / Alpine Linux v3.25
6.18.58.1-microsoft-standard-WSL2 / Debian GNU/Linux 13 (trixie)
6.18.58.1-microsoft-standard-WSL2 / Ubuntu 26.04.1 LTS
```

배포판 이름은 이미지의 파일에서 읽은 것이라 저마다 다르고, 커널 버전은 셋 다 호스트와 같다. WSL 2 에서 실행해서 커널 이름에 `WSL2` 가 붙었다. 호스트의 배포판은 무엇이든 상관없다. AlmaLinux 서버에서 Ubuntu 이미지를 돌려도 된다.

따져야 하는 것은 커널의 버전과 켜져 있는 기능이다. 이미지 안의 프로그램이 새로 생긴 시스템 콜을 쓰면 오래된 커널에서는 실패한다. 개발 PC 와 서버의 커널이 다르면 서버의 커널에서도 한 번 실행해 본다.

### CPU 아키텍처

실행 파일은 CPU 의 명령어로 되어 있으므로 CPU 의 종류도 맞아야 한다. x86-64(amd64)용 이미지를 arm64 서버에서 그냥 실행하면 오류가 난다. 이미지 이름 하나에 여러 CPU 용이 함께 들어 있는 구조는 [5장](/posts/docker-guide-08-image-basics/)에, 그렇게 만들어 올리는 방법은 [실습 5장](/posts/docker-image-build/)에 있다.

### Windows 컨테이너

Windows 에도 컨테이너가 있다. Windows 프로그램은 Windows 커널이 있어야 하므로, **Linux 서버에서는 Windows 컨테이너를 돌릴 수 없다.** Windows 컨테이너의 격리 방식은 둘이다.

- **프로세스 격리** — `--isolation=process`. 호스트의 Windows 커널을 함께 쓴다. Windows Server 의 기본값이다. 호스트와 이미지의 Windows 버전이 맞아야 하고, 함께 쓸 수 있는 버전은 Microsoft 의 호환표에 있다
- **Hyper-V 격리** — `--isolation=hyperv`. 컨테이너마다 작은 VM 을 띄워 커널을 따로 준다. Windows 10 과 11 의 기본값이다

Windows 에서 Linux 컨테이너를 쓸 때는 반대로 Linux 커널이 필요하다. 이 커널은 Docker Desktop 이 띄우는 VM 에 들어 있다.

Linux 컨테이너에는 Linux 용으로 빌드한 프로그램을 넣는다. Windows 에서 쓰던 C/C++ 프로그램은 Win32 API 를 쓰는 부분을 고치고 Linux 용 컴파일러로 다시 빌드한다. C# 프로그램은 .NET 으로 만든 것이면 Linux 용으로 빌드할 수 있다. .NET Framework 나 WPF, Windows Forms 로 만든 것은 Windows 에서만 돌아서 Linux 컨테이너에 넣지 못한다. 이미지를 만들면서 빌드하는 방법은 [실습 5장](/posts/docker-image-build/)에 있다.

* * *

## 5. 가상 머신 안의 컨테이너

가상 머신과 컨테이너는 함께 쓸 수 있다. VM 안에서 컨테이너를 돌리는 구성이 흔하고, 클라우드와 Docker Desktop 이 모두 그렇다.

![가상 머신 안에서 도는 컨테이너](/assets/img/posts/docker-guide-04-server-operation-types/fig2-container-in-vm.svg){: width="860"}
_그림 2. 왼쪽은 클라우드에서 빌린 VM, 오른쪽은 개인 PC 의 Docker Desktop 이다. 어느 쪽이든 컨테이너들이 함께 쓰는 커널은 VM 안의 Linux 커널이다._

### 클라우드의 가상 머신

클라우드에서 빌리는 서버는 대개 VM 이다. 고객끼리는 VM 으로 나뉘고, 내 VM 안의 서비스는 컨테이너로 나눈다. 보안 경계는 VM 이 맡고, 컨테이너는 배포 단위로 쓴다. VM 위에 컨테이너를 얹는다고 성능이 좋아지지는 않는다. 앞의 IBM 보고서도 성능만 보면 두 겹으로 나누는 것이 군더더기라며 비교에서 뺐다. 이 구성은 배포와 갱신이 쉬워서 쓴다.

### Docker Desktop

Docker Desktop 도 VM 을 하나 띄우고 Linux 컨테이너를 모두 그 안에서 돌린다. Windows 에서는 기본으로 WSL 2 를, macOS 에서는 Apple 의 Virtualization framework 나 Docker 가 만든 Docker VMM 을 쓴다. Linux 용 Docker Desktop 도 VM 을 띄운다. 하이퍼바이저 없이 컨테이너를 돌리려면 Linux 에 Docker Engine 을 직접 설치한다.

VM 이 끼어 있어서 달라지는 점은 이렇다.

- 컨테이너가 쓸 수 있는 메모리와 CPU 는 PC 전체가 아니라 VM 에 준 만큼이고, 그 양은 설정에서 바꾼다([실습 1장](/posts/docker-guide-01-installation-setup/))
- 호스트의 폴더를 컨테이너에 붙이면 파일이 VM 의 경계를 넘어 오가므로 느리다([6장](/posts/docker-storage/))
- 컨테이너의 프로세스가 호스트의 작업 관리자나 활성 상태 보기에 나오지 않는다

* * *

## 6. 고르는 기준

| 상황 | 고를 방식 | 이유 |
| :--- | :--- | :--- |
| 직접 만드는 서비스를 여러 서버에 같은 모양으로 올린다 | 컨테이너 | 라이브러리까지 이미지에 담아 옮긴다 |
| 한 서버에 작은 서비스를 여럿 둔다 | 컨테이너 | 커널과 기본 서비스를 한 벌만 띄운다 |
| Windows 와 Linux 를 한 서버에서 돌린다 | 가상 머신 | 커널이 서로 다르다 |
| 서비스마다 커널 버전을 다르게 하거나 커널 모듈을 넣는다 | 가상 머신 | 컨테이너는 호스트 커널을 함께 쓴다 |
| 서로 믿지 못하는 고객의 시스템을 한 서버에 둔다 | 가상 머신 | 하이퍼바이저가 경계를 지킨다 |
| 한 서비스가 서버 전체를 쓰거나 디스크 지연에 민감하다 | 베어메탈 | 하이퍼바이저를 거치지 않는다 |

베어메탈과 컨테이너는 겹쳐 쓸 수 있다. 물리 서버에 Linux 와 Docker Engine 을 설치하면 하이퍼바이저 없이 서비스만 컨테이너로 나뉜다. GPU 서버에 RHEL 을 바로 설치하고 모델 서버를 컨테이너로 돌리는 예가 [AI 실습 2장](/posts/llm-server-build/)에 있다.

### 신뢰할 수 없는 코드

사용자가 올린 코드처럼 믿을 수 없는 프로그램을 돌려야 한다면 컨테이너만으로 나누지 않는다. VM 을 따로 주거나, 컨테이너가 호스트 커널을 바로 쓰지 않게 하는 런타임을 고른다. gVisor 는 사용자 공간에서 도는 커널이 시스템 콜을 대신 처리하고, Kata Containers 는 컨테이너를 게스트 커널이 있는 가벼운 VM 안에서 돌린다. 앞에서 본 Firecracker 도 서로 다른 고객의 코드를 한 서버에서 돌리려고 만든 것이다.

### 데이터베이스

데이터베이스는 컨테이너에 두면 안 된다는 말이 있는데, 데이터 폴더를 볼륨에 두면 속도의 차이는 작다. 3절의 측정에서 볼륨의 임의 읽기와 쓰기는 베어메탈과 차이가 없었고, MySQL 은 부하가 클 때 약 2 % 느렸다. 정할 때는 속도보다 백업과 버전 갱신, 장애가 났을 때 되살리는 절차를 본다. 볼륨은 [6장](/posts/docker-storage/)에, 백업과 복구는 [실습 7장](/posts/docker-volume-backup/)에 있다.

### 여러 서버로 늘리기

컨테이너로 바꿨다고 서비스가 저절로 여러 서버로 늘어나지는 않는다. 같은 이미지로 컨테이너를 더 띄우기는 쉽지만, 여러 서버에 나눠 배치하고 죽은 것을 다시 띄우는 일은 쿠버네티스(Kubernetes)나 Docker Swarm 같은 오케스트레이터(orchestrator)가 맡는다. 애플리케이션도 로그인 상태나 올린 파일을 자기 안에 저장하지 않게 만들어 두어야 한다.

* * *

## 7. 정리

| 질문 | 답 |
| :--- | :--- |
| 세 방식은 커널이 몇 개인가 | 베어메탈과 컨테이너는 하나를 함께 쓰고, 가상 머신은 저마다 하나씩 가진다 |
| Type 1 과 Type 2 는 어떻게 다른가 | Type 1 은 하드웨어 위에서 바로, Type 2 는 보통의 운영체제 위에서 돈다. KVM 은 대개 Type 1 로 본다 |
| Docker Engine 은 컨테이너 아래의 층인가 | 아니다. 컨테이너를 만들고 관리하는 프로세스이고, 컨테이너의 시스템 콜은 호스트 커널이 바로 처리한다 |
| 가상 머신은 컨테이너보다 느린가 | 작업에 따라 다르다. 3절의 측정에서 메모리 접근과 큰 데이터의 전송은 거의 같았고, 작은 디스크 입출력과 MySQL 은 크게 느렸다 |
| 컨테이너는 왜 빨리 뜨는가 | 부팅할 커널이 없고 프로세스 하나를 시작하기 때문이다. 이미지가 없으면 받는 시간이 더해진다 |
| Ubuntu 이미지는 Ubuntu 서버에서만 도는가 | 아니다. Linux 커널과 CPU 의 종류만 맞으면 배포판은 상관없다 |
| Linux 서버에서 Windows 컨테이너를 돌릴 수 있는가 | 없다. Windows 커널이 있어야 한다 |
| 가상 머신과 컨테이너를 함께 쓰는가 | 흔히 함께 쓴다. 클라우드의 서버와 Docker Desktop 이 가상 머신 안에서 컨테이너를 돌린다 |
| 데이터베이스를 컨테이너에 두어도 되는가 | 데이터 폴더를 볼륨에 두면 된다. 백업과 복구 절차를 함께 마련한다 |

## 참고 자료

- NIST, [*SP 800-125, Guide to Security for Full Virtualization Technologies*](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-125.pdf), 2011 — 하드웨어 위에서 바로 도는 하이퍼바이저와 호스트 OS 위에서 도는 하이퍼바이저의 구분
- IBM, [*What are hypervisors?*](https://www.ibm.com/think/topics/hypervisors) — Type 1 과 Type 2 의 예, KVM 의 분류
- Microsoft, [*Hyper-V architecture*](https://learn.microsoft.com/en-us/windows-server/administration/performance-tuning/role/hyper-v-server/architecture) — Type 1 하이퍼바이저와 루트 파티션
- Microsoft, [*What is the Windows Subsystem for Linux?*](https://learn.microsoft.com/en-us/windows/wsl/about), [*Frequently Asked Questions about Windows Subsystem for Linux*](https://learn.microsoft.com/en-us/windows/wsl/faq) — WSL 2 의 가벼운 VM, 배포판들이 함께 쓰는 커널, Hyper-V 와의 관계
- Docker, [*What is a container?*](https://docs.docker.com/learn/content/what-is-a-container/) — 컨테이너와 가상 머신의 차이, 클라우드의 VM 안에서 도는 컨테이너
- Docker, [*Run multiple processes in a container*](https://docs.docker.com/engine/containers/multi-service_container/) — 컨테이너 하나에 서비스 하나를 두라는 권고
- W. Felter 외, [*An Updated Performance Comparison of Virtual Machines and Linux Containers*](https://www.read.seas.harvard.edu/~kohler/class/cs260r-s19/containerperf14.pdf), IBM Research Report RC25482, 2014 — 베어메탈, Docker, KVM 의 작업별 성능과 시작 시간, KVM 의 구조
- A. Agache 외, [*Firecracker: Lightweight Virtualization for Serverless Applications*](https://www.usenix.org/conference/nsdi20/presentation/agache), NSDI, 2020 — microVM 의 시작 시간
- Docker, [*docker container run*](https://docs.docker.com/reference/cli/docker/container/run/) — 컨테이너에서 바꿀 수 있는 커널 설정의 범위
- Microsoft, [*Isolation modes*](https://learn.microsoft.com/en-us/virtualization/windowscontainers/manage-containers/hyperv-container), [*Windows container version compatibility*](https://learn.microsoft.com/en-us/virtualization/windowscontainers/deploy-containers/version-compatibility) — Windows 컨테이너의 두 격리 방식과 버전 조건
- Microsoft, [*Introduction to .NET*](https://learn.microsoft.com/en-us/dotnet/core/introduction), [*What is Windows Presentation Foundation*](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/), [*What is Windows Forms*](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/overview/) — .NET 과 .NET Framework 의 차이, Windows 에서만 도는 것
- Docker, [*Virtual Machine Manager*](https://docs.docker.com/desktop/features/vmm/), [*FAQs for Docker Desktop for Linux*](https://docs.docker.com/desktop/troubleshoot-and-support/faqs/linuxfaqs/) — 운영체제마다 Docker Desktop 이 쓰는 VM
- Docker, [*Alternative container runtimes*](https://docs.docker.com/engine/daemon/alternative-runtimes/) — gVisor 와 Kata Containers 를 쓰는 방법
- gVisor, [*What is gVisor?*](https://gvisor.dev/docs/) — 사용자 공간의 커널이 시스템 콜을 처리하는 구조
- Kata Containers, [*Kata Containers Architecture*](https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/README.md) — 컨테이너를 가벼운 VM 안에서 돌리는 구조
