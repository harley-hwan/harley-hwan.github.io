---
title: "(Docker) 1. 서버와 가상화 — 커널과 프로세스, 하이퍼바이저, 가상 머신, 클라우드"
description: "컨테이너를 이해하는 데 필요한 서버와 가상화의 기초를 정리한다 — 서버와 클라이언트의 역할, 주소와 포트, 커널과 프로세스와 시스템 콜, 서버를 한 대로 합치는 이유와 CPU 사용률, 하이퍼바이저와 가상 머신의 구조, 오버커밋, 가상화로 해결되지 않는 장애와 백업, 그리고 IaaS·PaaS·SaaS 에서 누가 무엇을 맡는지까지."
date: 2024-11-05 10:00:00 +0900
slug: 'docker-guide-03-server-virtualization'
categories: [Dev, Docker]
series: docker
series_order: 1
tags: [docker, docker-theory, server, kernel, process, system-call, virtualization, hypervisor, virtual-machine, cloud, iaas]
---

이번 장에서는 서버가 하는 일과, 여러 서버를 컴퓨터 한 대에 모아 돌리는 가상화의 구조를 다루겠다. Docker 는 프로그램을 실행에 필요한 파일과 함께 이미지(image)로 묶고, 그 이미지를 격리된 프로세스인 컨테이너(container)로 띄우는 도구다. 프로세스를 서로 떼어 놓는 일은 Linux 커널이 한다. 커널과 프로세스를 알아 두면 컨테이너가 무엇이고 가상 머신과 어디가 다른지 이해하기 쉽다.

* * *

## 1. 서버와 클라이언트

### 역할의 이름

서버(server)는 요청을 받아 처리하고 답을 돌려주는 쪽이고, 클라이언트(client)는 요청을 보내는 쪽이다. 장비가 아니라 역할을 가리키는 말이다. 그 역할을 하는 프로그램도 서버라 부르고 그 프로그램을 돌리는 컴퓨터도 서버라 부르므로, 어느 쪽인지는 문맥으로 구분한다. 노트북에서 웹 서버 프로그램을 띄우면 그 노트북이 서버다. 서버용으로 파는 컴퓨터에 전원 장치가 둘 달려 있거나 오류를 고치는 ECC 메모리가 들어가는 것은 오래 켜 두기 위한 구성이지 서버의 조건이 아니다.

한 프로그램이 두 역할을 함께 하기도 한다. 웹 애플리케이션은 브라우저의 요청에는 서버로 답하고, 데이터베이스에 질의를 보낼 때는 클라이언트가 된다. Docker 도 이 구조다. 터미널에 입력하는 `docker` 명령이 클라이언트이고, 백그라운드에서 도는 `dockerd` 가 그 요청을 받아 컨테이너를 만드는 서버다. 둘이 무엇을 주고받는지는 [4장](/posts/docker-guide-06-architecture/)에 있다.

### 서버의 종류

같은 서버라도 맡은 일에 따라 부르는 이름이 다르다.

| 종류 | 하는 일 | 대표 프로그램 |
| :--- | :--- | :--- |
| 웹 서버 | HTTP 요청을 받아 HTML 이나 이미지 파일을 보내거나 애플리케이션 서버에 넘긴다 | Nginx, Apache HTTP Server |
| 애플리케이션 서버 | 업무 코드를 실행해 요청마다 답을 만든다. WAS(web application server)라고도 부른다 | Tomcat, WildFly, Gunicorn |
| 데이터베이스 서버 | 데이터를 저장하고 질의에 답한다 | PostgreSQL, MySQL |
| 캐시 서버 | 자주 읽는 값을 메모리에 두고 빨리 돌려준다 | Redis |
| 파일 서버 | 파일을 네트워크로 함께 쓰게 한다 | Samba, NFS 서버 |

### 주소와 포트

컴퓨터 한 대에서 서버 프로그램이 여럿 돌 수 있다. 그래서 요청을 보낼 때는 컴퓨터를 가리키는 IP 주소와, 그 안의 프로그램을 가리키는 포트(port) 번호를 함께 쓴다. HTTP 는 80, HTTPS 는 443, PostgreSQL 은 5432 를 관례로 쓴다. 서버 프로그램은 시작할 때 정해 둔 주소와 포트를 열고 접속을 기다린다. 이 상태를 수신 대기(listen)라 한다. 같은 주소의 같은 포트는 한 프로그램만 열 수 있어서, 80 포트를 쓰는 프로그램이 이미 있으면 다음 프로그램은 시작하다가 오류를 낸다.

어느 주소로 여느냐에 따라 접속할 수 있는 범위가 달라진다. `127.0.0.1` 은 언제나 자기 컴퓨터를 뜻하므로, 이 주소로 연 포트에는 같은 컴퓨터에서만 접속된다. `0.0.0.0` 은 그 컴퓨터가 가진 모든 주소를 뜻해서, 방화벽이 막지 않으면 다른 컴퓨터에서도 접속된다. Linux 에서는 열려 있는 포트를 `ss` 로 본다. Nginx 와 PostgreSQL 이 도는 서버에서는 이렇게 나온다.

```bash
ss -ltn      # 수신 대기 중인 TCP 포트
```

```text
State  Recv-Q Send-Q Local Address:Port Peer Address:Port
LISTEN 0      511          0.0.0.0:80        0.0.0.0:*
LISTEN 0      200        127.0.0.1:5432      0.0.0.0:*
LISTEN 0      511             [::]:80           [::]:*
```

Nginx 는 모든 주소의 80 포트를 열었고, PostgreSQL 은 `127.0.0.1` 의 5432 포트만 열었다. 이 데이터베이스에는 같은 서버에서 도는 프로그램만 접속할 수 있다. `[::]` 는 IPv6 의 모든 주소다. 컨테이너의 포트를 바깥에 여는 방법은 [7장](/posts/docker-network/)에 있다.

* * *

## 2. 커널과 프로세스

### 커널

커널(kernel)은 운영체제에서 하드웨어를 직접 다루는 부분이다. 프로그램마다 CPU 시간을 나눠 주고, 메모리를 배분하고, 디스크의 블록을 파일과 폴더로 보여 주고, 네트워크 카드로 패킷을 주고받는다. CPU 는 커널을 특권 모드에서, 나머지 프로그램을 제한된 모드에서 실행한다. 제한된 모드의 프로그램은 디스크나 네트워크 카드에 직접 명령을 내리지 못한다.

커널을 뺀 나머지를 사용자 공간(user space)이라 한다. 셸, `ls` 같은 명령, C 라이브러리, 웹 서버가 모두 여기에 든다. Ubuntu, Debian, RHEL 같은 Linux 배포판(distribution)은 저마다 고른 사용자 공간을 Linux 커널과 함께 묶은 것이다. 커널의 버전과 설정은 배포판마다 조금씩 달라도, 프로그램이 커널을 부르는 방법은 같다.

### 프로세스

실행 중인 프로그램을 프로세스(process)라 한다. 같은 프로그램을 두 번 실행하면 프로세스가 둘 생긴다. 커널은 프로세스마다 번호(PID)를 붙이고 메모리를 따로 준다. 그래서 한 프로세스가 잘못된 주소에 값을 써도 다른 프로세스의 메모리는 망가지지 않는다.

메모리 말고는 대부분 함께 쓴다. 한 서버의 프로세스들은 파일 시스템, 포트 번호, 프로세스 목록을 공유한다. 그래서 프로그램을 여럿 설치하면 라이브러리 버전이 부딪치거나 포트가 겹치는 일이 생긴다. 컨테이너는 이런 자원이 서로 다르게 보이도록 커널이 나눠 놓은 프로세스이고, 나누는 방법은 [3장](/posts/docker-guide-05-container-vs-hypervisor/)에 있다.

### 시스템 콜

프로세스가 파일을 읽거나 패킷을 보내려면 커널에 요청해야 한다. 이 요청을 시스템 콜(system call)이라 한다. C 의 `fopen` 은 안에서 `openat` 같은 시스템 콜을 부르고, `printf` 로 찍은 글자는 `write` 시스템 콜로 나간다. 커널은 요청한 프로세스의 권한을 보고, 허용되는 요청이면 대신 처리한 뒤 결과를 돌려준다. 덧셈이나 메모리 읽기에는 시스템 콜이 필요 없다. CPU 가 프로세스의 명령을 그대로 실행한다.

![사용자 공간의 프로세스와 커널](/assets/img/posts/docker-guide-03-server-virtualization/fig1-kernel-userspace.svg){: width="860"}
_그림 1. 프로세스가 디스크나 네트워크를 쓰려면 시스템 콜로 커널에 요청한다. 프로세스가 몇 개든 커널은 하나다._

* * *

## 3. 서버를 합치는 이유

### 서비스마다 서버를 따로 두던 이유

서버 한 대에 서비스를 여럿 설치해도 된다. 그런데도 서비스마다 전용 서버를 두는 일이 많았다. 두 프로그램이 같은 라이브러리의 다른 버전을 요구하면 한 운영체제에 함께 설치하기 어렵다(Felter 외, 2014). 한 서비스가 뚫렸을 때 옆의 서비스까지 번지지 않게 하려는 뜻도 있다(NIST SP 800-125, 2011). 운영체제를 갱신하고 재부팅할 때마다 그 위의 서비스가 모두 멈추는 것도 서버를 나누는 이유가 된다.

### 낮은 사용률

서비스마다 따로 둔 서버는 한가할 때가 더 많다. 미국의 환경 단체 NRDC 가 2014년에 낸 보고서는 서버의 평균 사용률이 2006년부터 2012년까지 12~18 % 에 머물렀다고 적었다. Google 이 서버 5,000여 대의 CPU 사용률을 6개월 동안 잰 결과도 비슷하다. 사용률은 대부분의 시간 동안 최대치의 10~50 % 사이였다(Barroso, Hölzle, 2007). NRDC 의 보고서는 운영자들이 1년 중 가장 바쁜 때에 맞춰 용량을 잡는 것을 이유로 들었다.

바쁜 시각이 서로 다른 서비스를 한 서버에 모으면 이 여유를 함께 쓸 수 있다. 낮에 바쁜 서비스와 밤에 바쁜 서비스는 동시에 최대치에 닿지 않는다. 그래서 부하를 더한 값의 최대치는 각각의 최대치를 더한 값보다 작다. 서버의 수가 줄면 놓을 자리와 전력, 냉각도 함께 줄어든다.

![세 서비스의 부하와 그 합](/assets/img/posts/docker-guide-03-server-virtualization/fig2-load-sum.svg){: width="860"}
_그림 2. 용량은 양쪽 모두 최대치에 같은 비율의 여유를 얹어 잡았다. 한 서버에 모으면 필요한 용량이 따로 둘 때의 합보다 훨씬 작다._

바쁜 시각이 모두 같다면 모아도 용량은 줄지 않는다. 모아 놓았다고 사용률이 저절로 오르지도 않는다. 같은 NRDC 보고서는 가상화한 서버 묶음도 보통 40 % 를 밑돈다고 적었다. 부하가 언제 몰릴지 예측하기 어렵고, 서비스끼리 자원을 다투게 될까 봐 여유를 남겨 두기 때문이다.

서비스를 한 운영체제에 그냥 모으면 라이브러리가 부딪치고 하나가 뚫릴 때 함께 위험해지는 문제가 다시 생긴다. 하드웨어는 함께 쓰면서 운영체제는 서비스마다 따로 주는 방법이 가상화다.

* * *

## 4. 하이퍼바이저와 가상 머신

### 구조

서버 가상화(server virtualization)는 물리 서버 한 대의 CPU, 메모리, 디스크, 네트워크를 나눠 컴퓨터가 여러 대 있는 것처럼 쓰는 기술이다. 나눠 주는 소프트웨어를 하이퍼바이저(hypervisor)라 하고, 그렇게 만들어진 컴퓨터 하나하나를 가상 머신(virtual machine, VM)이라 한다. 1960년대 IBM 메인프레임에서 시작했고, 1972년에 VM/370 이라는 제품으로 나왔다.

VM 에는 가상의 CPU, 메모리, 디스크, 네트워크 카드가 달려 있고, 그 위에 운영체제를 보통 컴퓨터처럼 설치하고 부팅한다. 이 운영체제를 게스트 OS(guest OS), 물리 서버 쪽의 운영체제를 호스트 OS(host OS)라 한다. **VM 은 저마다 자기 커널을 부팅한다.** 그래서 한 서버에서 Windows VM 과 Linux VM 을 함께 돌릴 수 있고, 게스트 OS 하나가 멈춰도 옆의 VM 은 계속 돈다.

VM 에 달린 장치가 물리 서버에서는 무엇인지 적으면 이렇다.

- **가상 CPU(vCPU)** — 물리 CPU 의 시간을 차례로 나눠 받는 실행 단위다
- **메모리** — 물리 메모리의 일부다
- **디스크** — 대개 호스트에 놓인 파일이다. 이 파일을 디스크 이미지(disk image)라 한다. 파일이라서 통째로 복사하거나 다른 서버로 옮기기 쉽다
- **네트워크 카드** — 하이퍼바이저가 만든 가상 스위치에 연결된다

### CPU 의 가상화 기능

운영체제는 하드웨어를 혼자 쓴다고 보고 만든 프로그램이다. 여러 게스트 OS 를 한 CPU 에서 돌리려면, 하드웨어를 건드리는 명령을 하이퍼바이저가 가로채 대신 처리해야 한다. 예전의 하이퍼바이저는 이 일을 소프트웨어로 해서 구조가 복잡하고 부담이 컸다. 지금의 CPU 에는 게스트의 명령을 그대로 실행하다가 하이퍼바이저가 필요할 때만 멈추는 기능이 들어 있다. Intel 은 VT-x, AMD 는 AMD-V 라 부른다.

Hyper-V 와 Linux 의 KVM 은 이 기능이 없으면 돌지 않는다. Hyper-V 는 VM 의 메모리 주소를 물리 메모리의 주소로 바꿔 주는 SLAT(second level address translation)도 요구한다. BIOS 설정에서 꺼져 있는 PC 가 있으므로, VM 이나 Docker Desktop 이 시작하지 않으면 이 설정부터 본다.

### 오버커밋

VM 들에 나눠 준 CPU 나 메모리의 합이 물리 서버가 가진 양보다 많아도 된다. 이것을 오버커밋(overcommit)이라 한다. 모든 VM 이 한꺼번에 최대치를 쓰는 일은 드물다는 점을 이용한 것으로, 그림 2 와 같은 계산이다.

모자랄 때 벌어지는 일은 CPU 와 메모리가 다르다. CPU 가 모자라면 vCPU 들이 차례를 기다리느라 VM 이 느려진다. 메모리가 모자라면 VM 의 메모리 일부가 디스크로 밀려나고, 메모리에서 읽을 값을 디스크에서 읽게 되므로 훨씬 심하게 느려진다. 그래서 메모리는 CPU 만큼 겹쳐 주지 않는다. 클라우드를 만드는 오픈소스 OpenStack 은 물리 서버에 VM 을 배치할 때 CPU 는 4배까지 겹쳐 주고 메모리는 겹쳐 주지 않는 것이 기본값이다. 성능이 들쭉날쭉해지는 것을 피하려고 CPU 도 겹쳐 주지 않는 클라우드 업체도 많다(Felter 외, 2014).

* * *

## 5. 가상화로 해결되지 않는 것

### 호스트 장애

물리 서버나 하이퍼바이저가 고장 나면 그 위의 VM 이 모두 함께 멈춘다. 서버를 합칠수록 고장 한 번에 멈추는 서비스가 많아진다.

장애가 나도 서비스가 이어지는 성질을 고가용성(high availability)이라 한다. 그러려면 물리 서버가 둘 이상 있어야 하고, 한쪽이 죽었을 때 그 위의 VM 을 다른 쪽에서 다시 시작하는 기능이 있어야 한다. 하이퍼바이저를 여럿 묶어 이 일을 하게 한 것이 클러스터(cluster)다. 컨테이너에서는 쿠버네티스(Kubernetes)나 Docker Swarm 같은 오케스트레이터(orchestrator)가 같은 일을 한다. 한 대를 여럿으로 나누는 가상화와 여러 대를 묶어 하나처럼 쓰는 클러스터는 서로 다른 기술이다.

### 이웃의 부하

VM 들은 여전히 같은 CPU 와 디스크, 네트워크를 쓴다. 옆의 VM 이 디스크를 쉬지 않고 읽으면 내 VM 의 응답도 느려진다. 이것을 noisy neighbor(시끄러운 이웃) 문제라 한다. 자원을 함께 쓰는 한 완전히 피할 수는 없고, VM 마다 쓸 수 있는 양에 한도를 두어 줄인다.

### 스냅샷과 백업

스냅샷(snapshot)은 어느 시점의 VM 상태를 남겨 두고 나중에 그 상태로 되돌리는 기능이다. 운영체제를 업데이트하기 직전에 떠 두면 잘못됐을 때 바로 되돌릴 수 있다. 대개 원본 디스크와의 차이만 기록하고 원본과 같은 저장소에 놓이므로, 그 디스크가 고장 나면 원본과 함께 잃는다. **스냅샷은 백업을 대신하지 못한다.** 백업은 다른 장비에 따로 둔 사본이다.

스냅샷을 떠 두어도 고가용성은 얻지 못한다. 되돌리는 동안 서비스는 멈춰 있고, 되돌린 시점 뒤에 쌓인 데이터는 사라진다.

### 같은 환경

VM 으로 나눈다고 서버들의 환경이 같아지지는 않는다. 손으로 설치하고 고친 VM 은 물리 서버와 똑같이 시간이 지나면서 서로 달라진다. 같은 환경은 설치를 마친 상태를 담아 둔 이미지로 다시 만든다. Docker 는 이 이미지를 애플리케이션 단위로 만들어 쓴다. 이미지의 구조는 [5장](/posts/docker-guide-08-image-basics/)에 있다.

* * *

## 6. 클라우드

클라우드 컴퓨팅(cloud computing)은 서버와 저장소 같은 자원을 필요할 때 네트워크로 빌려 쓰고, 쓴 양을 재는 방식이다(NIST SP 800-145, 2011). 업체는 자기 서버를 여러 고객이 나눠 쓰게 하고, 고객은 업체 직원을 거치지 않고 VM 을 만들고 지운다. 서비스의 종류는 업체가 어디까지 맡느냐로 나눈다.

| 층 | 직접 운영 | IaaS | PaaS | SaaS |
| :--- | :--- | :--- | :--- | :--- |
| 데이터, 계정 | 사용자 | 사용자 | 사용자 | 사용자 |
| 애플리케이션 | 사용자 | 사용자 | 사용자 | 업체 |
| 실행 환경(runtime), 게스트 OS | 사용자 | 사용자 | 업체 | 업체 |
| 하이퍼바이저, 서버, 전력 | 사용자 | 업체 | 업체 | 업체 |
| 예 | 사내 서버실 | Amazon EC2, Azure Virtual Machines | Heroku, Google App Engine | Gmail, Microsoft 365 |

IaaS(Infrastructure as a Service)는 VM 을 빌려주고, 운영체제부터는 사용자가 관리한다. PaaS(Platform as a Service)에는 애플리케이션만 올리고, 운영체제와 실행 환경은 업체가 관리한다. SaaS(Software as a Service)는 완성된 애플리케이션을 그대로 쓴다. 어느 쪽이든 데이터와 계정은 사용자가 책임진다.

PaaS 는 내부에서 컨테이너를 쓰는 경우가 많다. Heroku 에서 애플리케이션을 실행하는 단위인 dyno 는 Heroku 가 관리하는 Linux 컨테이너이고, App Engine 의 유연한 환경(flexible environment)은 VM 위에서 Docker 컨테이너를 돌린다.

클라우드에서 VM 을 빌려 Docker 를 직접 설치해 쓰는 것은 IaaS 다. **컨테이너를 쓰더라도 VM 의 운영체제 갱신과 방화벽, 백업은 내가 해야 한다.** 이미지를 새로 받아도 VM 의 커널은 바뀌지 않는다.

* * *

## 7. 정리

| 질문 | 답 |
| :--- | :--- |
| 서버는 무엇인가 | 요청을 받아 답을 돌려주는 역할이다. 그 일을 하는 프로그램도, 그 프로그램을 돌리는 컴퓨터도 서버라 부른다 |
| `127.0.0.1` 과 `0.0.0.0` 은 어떻게 다른가 | `127.0.0.1` 로 연 포트는 같은 컴퓨터에서만 접속된다. `0.0.0.0` 으로 열면 다른 컴퓨터에서도 접속된다 |
| 커널은 무엇을 하는가 | 하드웨어를 직접 다루고 프로세스들에 CPU 시간과 메모리를 나눠 준다. 프로세스는 시스템 콜로 커널에 요청한다 |
| 서버를 왜 합치는가 | 따로 둔 서버는 대부분의 시간이 한가하다. 바쁜 시각이 다른 서비스를 모으면 필요한 용량이 줄어든다 |
| 가상 머신은 무엇인가 | 하이퍼바이저가 물리 서버를 나눠 만든 컴퓨터다. 저마다 자기 커널을 부팅한다 |
| 오버커밋은 무엇인가 | 가진 것보다 많은 CPU 나 메모리를 VM 들에 나눠 준 상태다. 한꺼번에 몰리면 느려진다 |
| 가상화하면 장애에 안전한가 | 아니다. 물리 서버가 고장 나면 그 위의 VM 이 모두 멈춘다. 둘 이상의 서버와 클러스터가 있어야 한다 |
| 스냅샷이 백업이 되는가 | 되지 않는다. 대개 원본과 같은 저장소에 있어서 디스크가 고장 나면 함께 잃는다 |
| IaaS 와 PaaS 는 어떻게 다른가 | IaaS 는 운영체제부터 사용자가 관리하고, PaaS 는 운영체제와 실행 환경을 업체가 관리한다 |

## 참고 자료

- NIST, [*SP 800-125, Guide to Security for Full Virtualization Technologies*](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-125.pdf), 2011 — 가상화와 하이퍼바이저의 정의, 서비스마다 호스트를 따로 두던 이유, 디스크 이미지와 스냅샷, 가상 스위치
- man-pages, [*ip(7)*](https://man7.org/linux/man-pages/man7/ip.7.html), [*syscalls(2)*](https://man7.org/linux/man-pages/man2/syscalls.2.html) — 주소와 포트를 여는 규칙, `127.0.0.1` 과 `0.0.0.0` 의 뜻, 시스템 콜의 정의
- W. Felter 외, [*An Updated Performance Comparison of Virtual Machines and Linux Containers*](https://www.read.seas.harvard.edu/~kohler/class/cs260r-s19/containerperf14.pdf), IBM Research Report RC25482, 2014 — 서비스마다 운영체제를 따로 두게 된 이유, CPU 의 가상화 기능, 오버커밋을 피하는 클라우드 업체
- J. Whitney, P. Delforge, [*Data Center Efficiency Assessment*](https://www.nrdc.org/sites/default/files/data-center-efficiency-assessment-IP.pdf), NRDC, 2014 — 서버의 평균 사용률, 가상화한 서버 묶음의 사용률과 여유를 두는 이유
- L. A. Barroso, U. Hölzle, [*The Case for Energy-Proportional Computing*](https://www.cs.princeton.edu/courses/archive/spring13/cos598C/Barroso07_EnergyProp-clean.pdf), IEEE Computer, 2007 — Google 서버 5,000여 대의 CPU 사용률 분포
- IBM, [*z/VM History: Timeline*](https://www.ibm.com/support/pages/zvm/history/timeline.html) — 메인프레임의 가상 머신과 VM/370 의 발표
- Microsoft, [*System requirements for Hyper-V on Windows and Windows Server*](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/host-hardware-requirements) — Hyper-V 가 요구하는 가상화 기능과 SLAT
- Linux Kernel Newbies, [*Linux 2.6.20*](https://kernelnewbies.org/Linux_2_6_20) — KVM 이 요구하는 CPU 의 가상화 기능
- OpenStack Nova, [*Configuration Options*](https://docs.openstack.org/nova/latest/configuration/config.html) — CPU 와 메모리 오버커밋 비율의 기본값
- Microsoft, [*Failover Clustering in Windows Server and Azure Local*](https://learn.microsoft.com/en-us/windows-server/failover-clustering/failover-clustering-overview) — 고장 난 서버의 VM 을 다른 서버에서 다시 시작하는 클러스터
- Microsoft, [*Noisy Neighbor Antipattern*](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/noisy-neighbor/noisy-neighbor) — 자원을 함께 쓸 때 이웃의 부하가 주는 영향과 줄이는 방법
- Microsoft, [*Using checkpoints to revert virtual machines to a previous state*](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/checkpoints) — 스냅샷이 백업이 아닌 이유와 저장되는 위치
- NIST, [*SP 800-145, The NIST Definition of Cloud Computing*](https://csrc.nist.gov/pubs/sp/800/145/final), 2011 — 클라우드의 특징과 IaaS, PaaS, SaaS 의 정의
- Microsoft, [*Shared responsibility in the cloud*](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility) — 서비스 종류마다 사용자와 업체가 맡는 범위
- Heroku, [*Dynos (App Containers)*](https://devcenter.heroku.com/articles/dynos) — 애플리케이션을 실행하는 dyno 가 Linux 컨테이너라는 것
- Google Cloud, [*Choose an App Engine environment*](https://docs.cloud.google.com/appengine/docs/the-appengine-environments) — 유연한 환경이 VM 위의 Docker 컨테이너라는 것
