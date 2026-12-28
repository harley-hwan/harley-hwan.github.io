---
title: "(Docker) 7. 네트워크 — 브리지, 이름 해석, 포트 게시, 방화벽, 주소 대역"
description: "컨테이너가 서로, 그리고 호스트 밖과 통신하는 길을 정리한다 — 컨테이너마다 따로 있는 네트워크 네임스페이스와 브리지, IP 대신 이름으로 찾는 내장 DNS, 게시한 포트에서 목적지가 바뀌는 과정, 호스트 방화벽의 차단이 듣지 않는 이유와 DOCKER-USER 체인, 사내망과 겹치기 쉬운 주소 대역, 그리고 host·none·overlay·macvlan 드라이버와 internal 네트워크의 차이까지."
date: 2026-12-20 10:00:00 +0900
slug: 'docker-network'
categories: [Dev, Docker]
series: docker
series_order: 7
tags: [docker, docker-theory, network, bridge, dns, nat, port-publishing, iptables, firewall, ufw, subnet]
---

이번 장에서는 컨테이너가 서로, 그리고 호스트 밖과 통신하는 방법을 다루겠다. `docker run -p 8080:80 nginx:1.31-alpine` 한 줄로 웹 서버를 띄우면 호스트에는 가상 인터페이스, NAT 규칙, 방화벽 규칙이 함께 만들어진다.

컨테이너가 서로를 이름으로 찾지 못하거나, 방화벽에서 막은 포트가 밖에서 열려 있거나, Docker 를 설치한 뒤 사내 서버 하나에만 접속이 안 되는 문제의 원인도 함께 정리했다. 출력은 Linux 호스트에 설치한 Docker Engine 의 것이다. 방화벽은 기본값인 iptables 방식을 기준으로 설명하겠다. iptables 는 Linux 커널의 방화벽 규칙과 주소 변환 규칙을 넣고 보는 명령이다.

* * *

## 1. 네트워크 네임스페이스와 브리지

컨테이너마다 네트워크 네임스페이스(network namespace)가 따로 있다. 네트워크 인터페이스, IP 주소, 경로 표(routing table), 열어 둔 포트를 따로 갖게 하는 커널의 기능이다. 그래서 컨테이너 여러 개가 저마다 80 포트를 열어도 부딪치지 않고, 컨테이너 안의 `127.0.0.1` 은 호스트가 아니라 그 컨테이너 자신이다. 네임스페이스의 종류는 [3장](/posts/docker-guide-05-container-vs-hypervisor/)에 있다.

따로 떨어진 이 공간들을 잇는 것이 브리지(bridge)다. 커널 안에서 도는 가상 스위치로, 연결된 인터페이스끼리 패킷을 전달한다. Docker 는 컨테이너를 띄울 때 서로 이어진 가상 인터페이스 한 쌍(veth)을 만들어, 한쪽은 컨테이너 안에 `eth0` 이라는 이름으로 넣고 다른 쪽은 호스트의 브리지에 연결한다.

![컨테이너가 네트워크에 연결되는 모양](/assets/img/posts/docker-network/fig1-bridge-network.svg){: width="860"}
_그림 1. 컨테이너는 자기 네트워크의 브리지에만 연결된다. 브리지가 다르면 바로 통신하지 못하고, 밖으로 나가는 패킷은 출발지가 호스트의 주소로 바뀐다._

Docker 를 설치하면 네트워크 세 개가 처음부터 있다. `docker network ls` 의 출력이다.

```text
NETWORK ID     NAME      DRIVER    SCOPE
a2b86da44f4b   bridge    bridge    local
eb6632650620   host      host      local
a7ee984ce445   none      null      local
```

`--network` 를 적지 않은 컨테이너는 모두 `bridge` 라는 이름의 네트워크에 들어간다. 이것을 기본 브리지라 하고, 호스트에서는 `docker0` 인터페이스로 보인다. `host` 와 `none` 은 6절에서 비교한다. 네트워크를 직접 만들면 전용 브리지가 하나 더 생긴다.

```bash
docker network create app-net
docker run -d --name web --network app-net -p 127.0.0.1:8080:80 nginx:1.31-alpine
docker run --rm --network app-net alpine:3.25 sh -c 'ip -4 addr show eth0; ip route'
```

```text
2: eth0@if61: <BROADCAST,MULTICAST,UP,LOWER_UP,M-DOWN> mtu 1500 qdisc noqueue state UP
    inet 172.18.0.3/16 brd 172.18.255.255 scope global eth0
       valid_lft forever preferred_lft forever
default via 172.18.0.1 dev eth0
172.18.0.0/16 dev eth0 scope link  src 172.18.0.3
```

`172.18.0.1` 은 호스트에 있는 브리지의 주소다. 같은 대역인 `172.18.x.x` 로 가는 패킷은 브리지를 지나 상대 컨테이너로 바로 가고, 나머지는 기본 경로를 따라 호스트로 간다. 호스트에서 `ip link` 를 보면 브리지와 `web` 컨테이너로 이어지는 veth 의 다른 쪽 끝이 나온다. `master` 뒤에 적힌 것이 연결된 브리지다.

```text
56: br-9e2f1f00196f: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP ...
59: vethf773e54@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-9e2f1f00196f ...
```

컨테이너의 주소는 호스트 안에서만 통하는 사설 주소다. 이 주소를 출발지로 적어 내보내면 답이 돌아올 길이 없으므로, 호스트는 패킷을 내보내면서 출발지를 자기 주소로 바꾼다. 지나가는 패킷의 주소를 바꾸는 일을 NAT(network address translation)라 하고, 그중 이 방식을 마스커레이드(masquerade)라 한다. 컨테이너가 사내의 다른 서버에 접속하면 그 서버의 기록에는 호스트의 주소가 남는다. 상대 서버의 방화벽에서 허용할 주소도 호스트의 주소다.

서로 다른 네트워크에 있는 컨테이너는 바로 통신하지 못한다. 이름으로 부르면 `bad address` 가 나오고, IP 를 적으면 답이 없어 시간 초과가 난다. 브리지가 다르고, 호스트를 거쳐 넘어가려는 패킷은 Docker 가 넣어 둔 방화벽 규칙이 버리기 때문이다. 서비스마다 네트워크를 따로 만들면 한 서버에서 돌아도 서로의 내부 포트에 접속하지 못하고, `-p` 로 호스트에 열어 둔 포트에만 닿는다.

* * *

## 2. 이름 해석

### IP 를 적어 두지 않는 이유

컨테이너의 IP 는 고정된 값이 아니다. 컨테이너가 시작할 때 네트워크에서 비어 있는 주소를 받는다. 데이터베이스 컨테이너를 지우고 다시 만드는 사이에 다른 컨테이너가 먼저 뜨면, 원래 주소는 그 컨테이너가 받고 데이터베이스는 새 주소를 받는다. 앱의 설정에 IP 를 적어 두었다면 그때부터 엉뚱한 컨테이너에 접속한다.

그래서 **컨테이너끼리는 이름으로 통신하고, 설정에 IP 를 적지 않는다.** 직접 만든 네트워크(user-defined network)에서는 컨테이너의 이름이 그대로 호스트 이름이 된다.

```bash
docker run --rm --network app-net alpine:3.25 sh -c 'grep nameserver /etc/resolv.conf; nslookup web'
```

```text
nameserver 127.0.0.11
...
Name:	web
Address: 172.18.0.2
```

`127.0.0.11` 은 Docker 가 컨테이너마다 열어 주는 내장 DNS 서버다. 같은 네트워크에 있는 컨테이너의 이름을 물으면 지금 주소로 답하고, 모르는 이름이면 호스트가 쓰는 DNS 서버에 물어 결과를 전한다. 컨테이너를 다시 만들어 주소가 바뀌면 답도 바뀐다.

### 기본 브리지와 직접 만든 네트워크

기본 브리지에서는 컨테이너의 이름을 찾아 주지 않는다.

| | 기본 브리지 | 직접 만든 네트워크 |
| :--- | :--- | :--- |
| 들어가는 컨테이너 | `--network` 를 적지 않은 것 전부 | 그 네트워크를 적은 것만 |
| 다른 컨테이너를 부르는 방법 | IP | 이름과 IP |
| DNS 설정 | 호스트의 `/etc/resolv.conf` 를 복사한다 | 내장 DNS `127.0.0.11` |
| 대역 같은 설정을 바꾸려면 | `daemon.json` 을 고치고 엔진을 다시 시작한다 | 네트워크를 만들 때 정한다 |

Docker 문서는 기본 브리지를 옛 방식으로 보고 운영에는 권하지 않는다. 기본 브리지에서 이름을 쓰게 하던 `--link` 옵션도 29.6 부터 경고가 나오고 30.0 에서 빠질 예정이다. 이미 기본 브리지에서 도는 컨테이너가 있다면 지우지 않고도 다른 네트워크에 함께 붙일 수 있다.

```bash
docker run -d --name old nginx:1.31-alpine    # 기본 브리지에 들어간다
docker network connect app-net old            # old 안에 eth1 이 생기고 web 을 이름으로 찾는다
```

Compose 는 컨테이너 여러 개의 설정을 파일에 적어 두고 명령 하나로 띄우는 도구다([실습 6장](/posts/docker-compose-stack/)). 파일 하나로 띄운 묶음을 프로젝트라 한다. Compose 는 프로젝트마다 네트워크를 따로 만들고, 그 안의 컨테이너들이 파일에 적은 서비스 이름으로 서로를 찾게 해 준다.

### 주소를 한 번만 찾는 프로그램

이름을 써도 주소가 바뀐 것을 모르는 프로그램이 있다. Nginx 는 `proxy_pass http://app:8000` 에 적힌 이름을 시작할 때 한 번만 찾는다. 그 뒤에 `app` 컨테이너를 다시 만들어 주소가 바뀌면 옛 주소로 계속 보내다가 502 를 낸다. Nginx 가 이름을 다시 찾게 하는 설정은 [실습 6장](/posts/docker-compose-stack/)에 있다.

* * *

## 3. 포트 게시

### 목적지를 바꾸는 규칙

브리지에 연결된 컨테이너의 포트는 호스트 밖에서 보이지 않는다. 밖에서 접속하려면 호스트의 포트 하나를 컨테이너의 포트로 이어야 하고, 이것을 포트 게시(publish)라 한다. `-p 127.0.0.1:8080:80` 은 왼쪽부터 호스트의 주소, 호스트의 포트, 컨테이너의 포트다.

Docker 는 이 옵션을 호스트의 NAT 규칙으로 옮긴다. `sudo iptables -t nat -S DOCKER` 로 보면 이렇다.

```text
-A DOCKER -d 127.0.0.1/32 ! -i br-9e2f1f00196f -p tcp -m tcp --dport 8080
    -j DNAT --to-destination 172.18.0.2:80
```

목적지가 `127.0.0.1` 의 8080 포트인 TCP 패킷은 목적지를 `172.18.0.2` 의 80 포트로 바꾸라는 규칙이다. 목적지를 바꾸는 NAT 를 DNAT(destination NAT)라 한다. 커널은 바꾼 내용을 연결마다 기억해 두었다가 답장의 주소를 원래대로 되돌리므로, 접속한 쪽에서는 컨테이너의 주소가 보이지 않는다.

`-d` 뒤에는 게시할 때 적은 호스트의 주소가 들어간다. **주소를 적지 않고 `-p 8080:80` 으로 게시하면 이 조건이 빠져서 호스트의 모든 주소에 포트가 열린다.** IPv6 주소도 포함되고, 같은 사내망의 다른 PC 에서도 접속된다. 호스트 안에서만 쓸 포트에는 `127.0.0.1` 을 적는다. 28.0.0 보다 낮은 버전에서는 `127.0.0.1` 로 게시한 포트에도 같은 스위치에 연결된 장비가 닿을 수 있었다.

게시는 네트워크 밖에서 접속할 포트에만 필요하다. 같은 네트워크의 컨테이너끼리는 게시하지 않은 포트에도 바로 닿으므로, 앱만 쓰는 데이터베이스는 게시하지 않는다. 다만 Linux 에서는 호스트에서 컨테이너의 주소로도 바로 접속되므로, 게시하지 않았다고 해서 그 서버에 로그인한 사용자까지 막히는 것은 아니다.

### 컨테이너에 보이는 접속자의 주소

게시한 포트로 접속했을 때 컨테이너의 Nginx 기록에 남는 주소는 접속한 곳에 따라 다르다.

| 접속한 곳 | 접속한 주소 | Nginx 에 남는 주소 |
| :--- | :--- | :--- |
| 다른 장비 | 호스트의 IPv4 주소 | 그 장비의 IP |
| 다른 장비 | 호스트의 IPv6 주소 | 브리지의 IP |
| 호스트 자신 | 호스트의 IP | 호스트의 IP |
| 호스트 자신 | `127.0.0.1` | 브리지의 IP |

마지막 줄이 다른 것은 NAT 규칙을 지나지 않기 때문이다. Docker 는 호스트 자신이 `127.0.0.1` 로 보낸 패킷을 NAT 에서 빼 두므로, 위에서 본 `-d 127.0.0.1/32` 규칙도 이 접속에는 쓰이지 않는다. 대신 `docker-proxy` 라는 프로세스가 그 포트를 듣고(listen) 있다가 접속이 들어오면 컨테이너에 새로 접속해 내용을 넘긴다. IPv6 로 온 접속도 이 프로세스를 거치므로 브리지의 IP 로 보인다. 호스트에 설치한 Nginx 를 앞에 두고 컨테이너를 `127.0.0.1` 로 게시하면 앱에는 모든 접속이 같은 주소로 보인다. 원래 주소가 필요하면 Nginx 가 `X-Forwarded-For` 같은 헤더에 적어 넘기게 한다.

### 접속되지 않을 때

앱이 컨테이너 안에서 `127.0.0.1` 만 듣고 있으면 게시한 포트로는 닿지 않는다. 밖에서 온 접속은 컨테이너의 `eth0` 주소로 들어오기 때문이다. 컨테이너 안에서는 되는데 호스트에서 `127.0.0.1` 로 접속하면 `Connection reset by peer` 가, 다른 장비에서 접속하면 `Connection refused` 가 나온다. Django 나 Flask 의 개발용 서버처럼 기본으로 `127.0.0.1` 만 듣는 프로그램은 컨테이너 안에서 `0.0.0.0` 으로 듣게 하고, 어디까지 열지는 `-p` 에 적는 주소로 정한다.

반대로 컨테이너에서 호스트의 프로그램에 접속할 때 `127.0.0.1` 을 적으면 컨테이너 자신을 부른 것이라 `Connection refused` 가 나온다. Docker Desktop 에서는 `host.docker.internal` 이라는 이름이 호스트를 가리킨다. Linux 에 설치한 Engine 에서는 이 이름을 직접 등록한다.

```bash
docker run --rm --add-host host.docker.internal:host-gateway alpine:3.25 grep internal /etc/hosts
```

```text
172.17.0.1	host.docker.internal
```

`172.17.0.1` 은 기본 브리지 `docker0` 에 붙은 호스트의 주소다. 호스트의 프로그램이 `127.0.0.1` 만 듣고 있으면 이 주소로도 닿지 않으므로, 그 프로그램이 이 주소에서도 듣게 한다. 이 접속은 호스트의 `INPUT` 규칙을 지난다. ufw 처럼 들어오는 접속을 기본으로 막는 방화벽이 켜져 있으면 시간 초과가 나므로, 컨테이너의 대역에서 그 포트로 오는 접속을 허용한다.

* * *

## 4. 방화벽

### INPUT 을 지나지 않는 패킷

방화벽에서 막아 둔 포트라도 컨테이너의 포트를 그 번호로 게시하면 밖에서 열리는 일이 있다. 게시한 포트로 온 패킷이 방화벽 도구가 규칙을 넣는 곳을 지나지 않기 때문이다.

커널은 방화벽 규칙을 처리 단계마다 묶어 두고, 이 묶음을 체인(chain)이라 부른다. 밖에서 들어온 패킷은 먼저 `PREROUTING` 을 지난다. 그다음 커널이 목적지를 보고 갈 곳을 정한다. 목적지가 호스트 자신이면 `INPUT` 을 지나 프로그램으로 가고, 다른 곳이면 `FORWARD` 를 지나 넘어간다.

3절의 DNAT 규칙은 `PREROUTING` 에서 적용된다. 게시한 포트로 온 패킷은 여기서 목적지가 컨테이너의 주소로 바뀌므로, 갈 곳을 정할 때는 이미 호스트로 온 패킷이 아니다. 그래서 `FORWARD` 로 가고, **`INPUT` 에 넣어 둔 차단 규칙은 이 패킷에 걸리지 않는다.**

![게시한 포트로 들어온 패킷이 지나는 순서](/assets/img/posts/docker-network/fig2-published-port-path.svg){: width="860"}
_그림 2. 초록 선이 게시한 포트로 온 패킷이다. 목적지가 먼저 바뀌어 아래쪽 FORWARD 로 가고, INPUT 은 호스트에서 바로 도는 프로그램으로 가는 패킷만 지난다._

`ufw deny 8081` 처럼 방향을 적지 않은 ufw 규칙은 호스트로 들어오는 트래픽에 적용된다. Docker 문서는 ufw 가 규칙을 두는 곳이 `INPUT` 과 `OUTPUT` 이고, 게시한 포트의 트래픽은 거기 닿기 전에 갈라져 나가므로 ufw 설정이 무시된다고 설명한다.

### 규칙을 하나씩 넣었을 때

아래는 ufw 를 쓰지 않고 iptables 로 차단 규칙을 하나씩 넣으면서 다른 장비에서 접속한 결과다. 8081 은 `-p 8081:80` 으로 게시한 Nginx 이고, 8085 는 호스트의 네트워크를 그대로 쓰는 웹 서버다.

| 차단 규칙 | 8081 (게시한 포트) | 8085 (호스트의 포트) |
| :--- | :--- | :--- |
| 없음 | 접속된다 | 접속된다 |
| `INPUT` 에서 8081 과 8085 | 접속된다 | 막힌다 |
| `DOCKER-USER` 에서 `--dport 8081` | 접속된다 | 접속된다 |
| `DOCKER-USER` 에서 `--dport 80` | 막힌다 | 접속된다 |
| `DOCKER-USER` 에서 `--ctorigdstport 8081` | 막힌다 | 접속된다 |

`INPUT` 에 8081 을 막는 규칙만 두고 접속한 다음 `sudo iptables -L INPUT -n -v` 를 보면 규칙에 걸린 패킷이 없다. 맨 앞의 두 열이 걸린 패킷과 바이트의 수다.

```text
 pkts bytes target     prot opt in     out     source               destination
    0     0 DROP       tcp  --  *      *       0.0.0.0/0            0.0.0.0/0            tcp dpt:8081
```

### 게시한 포트를 막는 방법

밖에 열 필요가 있는지부터 본다. 호스트 안에서만 쓰는 포트라면 `127.0.0.1` 로 게시한다. 다른 장비에서는 접속되지 않으므로 방화벽 규칙을 넣지 않아도 된다.

밖에 열되 정해 둔 주소에서만 접속하게 하려면 `DOCKER-USER` 체인에 규칙을 넣는다. Docker 가 `FORWARD` 의 맨 앞에서 부르고 내용은 사용자에게 맡겨 둔 체인이다. `FORWARD` 의 끝에 덧붙인 규칙은 Docker 의 규칙이 이미 통과시킨 패킷을 보지 못한다.

여기 온 패킷은 목적지가 바뀐 뒤라서, 표의 셋째 줄처럼 게시한 포트 번호를 `--dport` 에 적으면 아무것도 걸리지 않는다. 포트를 적는 방법은 두 가지다.

- **바뀐 뒤의 포트** — `--dport 80` 처럼 컨테이너의 포트를 적는다. 안에서 80 을 쓰는 다른 컨테이너까지 함께 걸린다
- **원래 포트** — 커널이 연결마다 기억해 둔 처음 목적지를 본다. conntrack 모듈의 `--ctorigdstport 8081` 이며, 게시한 포트 하나만 고른다

밖에서 8081 로 오는 접속만 막는 규칙은 이렇게 된다.

```text
-i eth0 -p tcp -m conntrack --ctorigdstport 8081 --ctdir ORIGINAL -j DROP
```

`--ctdir ORIGINAL` 은 접속을 건 쪽이 보낸 패킷만 보라는 조건이다. 빼면 컨테이너가 바깥 서버의 8081 포트에 접속했을 때 돌아오는 답까지 막힌다. `-i eth0` 는 밖과 이어진 인터페이스로 들어온 패킷만 보라는 조건이다. 이 조건 없이 `--dport 80` 을 막으면 컨테이너가 바깥의 웹 서버로 나가는 접속까지 막히고, 호스트의 설정에 따라서는 컨테이너끼리의 80 포트 통신도 막힌다. 허용할 주소만 남기는 규칙과 재부팅 뒤에도 유지하는 방법은 [실습 3장](/posts/docker-engine-config/)에 있다.

이 규칙은 IPv4 로 온 접속에만 걸린다. 따로 켜지 않으면 Docker 네트워크에는 IPv4 주소만 있고, 호스트의 IPv6 주소로 온 접속은 3절의 `docker-proxy` 가 받아 컨테이너에 새로 접속한다. 그래서 `INPUT` 은 지나고 `DOCKER-USER` 는 지나지 않으며, `ip6tables` 의 `DOCKER-USER` 에 같은 규칙을 넣어도 막히지 않는다. 호스트에 IPv6 주소가 있으면 `-p 10.0.10.5:8081:80` 처럼 호스트의 IPv4 주소를 적어 게시한다. 그러면 IPv6 로는 열리지 않는다.

### firewalld, nftables, Docker Desktop

RHEL 계열에서 쓰는 firewalld 는 인터페이스를 zone 이라는 묶음으로 나누고 묶음마다 규칙을 둔다. firewalld 가 켜져 있으면 Docker 는 `docker` 라는 zone 을 만들어 브리지를 넣고, 어느 zone 에서 온 패킷이든 그 zone 으로 넘기는 것을 허용하는 정책을 추가한다. 바깥 인터페이스의 zone 에 포트를 열지 않아도 게시한 포트가 통과한다는 뜻이다.

Docker 29 부터는 규칙을 iptables 대신 nftables 로 만드는 방식을 고를 수 있다. 아직 실험 기능이고, 이 방식에는 `DOCKER-USER` 체인이 없어서 규칙을 별도의 nftables 표에 넣는다. 지금 쓰는 방식은 `docker info` 의 `Firewall Backend` 에 나온다.

Docker Desktop 에서는 이 규칙들이 Linux 가상 머신 안에 있다. Windows 와 macOS 에서 게시한 포트를 듣는 것은 `com.docker.backend` 프로세스이므로, 호스트의 방화벽에서는 이 프로세스를 허용하거나 막는다.

* * *

## 5. 주소 대역

### 자동으로 정해지는 대역

네트워크를 만들 때 대역을 적지 않으면 Docker 가 정해진 목록에서 비어 있는 것을 고른다. 대역은 `172.17.0.0/16` 처럼 적는다. 빗금 뒤의 숫자는 주소의 앞에서부터 고정된 비트의 수다. 이 예는 `172.17` 로 시작하는 주소 전부를 가리킨다. 숫자가 클수록 대역은 작다. 기본 목록은 `172.17.0.0/16` 부터 `172.31.0.0/16` 까지의 15개와, `192.168.0.0/16` 을 `/20` 으로 나눈 16개다. 기본 브리지가 하나를 쓰므로 직접 만들 수 있는 네트워크는 30개까지고, 그다음부터는 오류가 난다.

```text
Error response from daemon: all predefined address pools have been fully subnetted
```

Compose 는 프로젝트마다 네트워크를 만들기 때문에 서비스가 많은 서버에서는 이 수에 닿기도 한다. `/16` 하나에 주소가 6만 5천여 개 들어 있으니 대부분은 비어 있다. 목록을 더 작은 대역으로 나눠 두면 같은 범위에서 네트워크를 훨씬 많이 만들 수 있다. 29.0.0 부터는 네트워크를 만들 때 `--subnet 0.0.0.0/24` 처럼 크기만 적어도 된다. 그러면 목록에서 그 크기만큼 잘라 준다.

### 사내망과 겹칠 때

목록에 있는 주소는 사내망에서도 쓰는 사설 주소다. Docker 네트워크를 만들면 호스트의 경로 표에 그 대역은 브리지로 보내라는 줄이 생긴다. 사내에 같은 대역의 서버가 있으면 호스트가 그 서버로 보낸 패킷이 밖으로 나가지 않고 브리지로 들어간다.

사내 서버의 주소가 `172.22.5.10` 이라고 하자. `ip route get 172.22.5.10` 은 패킷이 나갈 곳을 알려 주는 명령이다. `172.22.0.0/16` 을 쓰는 Docker 네트워크를 만들기 전과 만든 뒤의 출력은 다음과 같다.

```text
172.22.5.10 via 10.231.77.1 dev eth0 src 10.231.77.2      # 만들기 전
172.22.5.10 dev br-d41608c09e3a src 172.22.0.1            # 만든 뒤
```

**다른 PC 에서는 되는데 Docker 호스트에서만 사내 서버 하나에 접속되지 않으면 `ip route get` 부터 쳐 본다.** `docker0` 이나 `br-` 로 시작하는 이름이 나오면 대역이 겹친 것이다.

Docker 는 호스트에 바로 붙어 있는 대역(`ip route` 에 `scope link` 로 나오는 줄)과 `/etc/resolv.conf` 에 적힌 DNS 서버의 주소만 피해서 고른다. 그래서 다음 경우에는 겹친다.

- 사내에서 쓰는 대역이 게이트웨이 너머에 있다. 경로 표에 `172.16.0.0/12 via 10.0.0.1` 처럼 적혀 있어도 피하지 않는다
- 네트워크를 만든 뒤에 켠 VPN 이 같은 대역을 쓴다
- `--subnet` 으로 대역을 직접 적었다. 다른 Docker 네트워크와 겹치면 오류가 나지만, 호스트의 경로와 겹치는 것은 막지 않는다

사내에서 쓰지 않는 대역을 네트워크 담당자에게 받아 `daemon.json` 의 `default-address-pools` 에 적어 두면 Docker 가 그 안에서만 고른다. 적는 방법은 [실습 3장](/posts/docker-engine-config/)에 있다.

* * *

## 6. 드라이버 비교

네트워크를 어떤 방식으로 만들지는 드라이버(driver)가 정한다. 따로 적지 않으면 `bridge` 다.

| 드라이버 | 컨테이너의 네트워크 | 쓰는 경우 | 알아 둘 점 |
| :--- | :--- | :--- | :--- |
| `bridge` | 호스트 안의 사설 주소 | 서버 한 대에서 도는 서비스 | 밖에서 접속할 포트만 게시한다 |
| `host` | 호스트의 네트워크를 그대로 쓴다 | 포트를 넓은 범위로 쓰거나 NAT 를 빼야 할 때 | `-p` 가 무시된다. 호스트의 `INPUT` 규칙이 적용된다 |
| `none` | 자기 자신과만 통신하는 `lo` 하나뿐이다 | 통신할 일이 없는 계산 작업 | 밖으로 나가지도 못한다 |
| `overlay` | 여러 호스트에 걸친 사설 주소 | 서버 여러 대를 Swarm 으로 묶을 때 | Swarm 을 켜지 않으면 만들어지지 않는다 |
| `macvlan`, `ipvlan` | 사내망의 주소 | 컨테이너가 사내망에 직접 붙어야 할 때 | 컨테이너와 그 호스트는 서로 통신하지 못한다 |

Swarm 은 서버 여러 대를 묶어 컨테이너를 나눠 돌리는 Docker 의 클러스터 기능이다.

`host` 를 쓰면 컨테이너와 호스트의 네트워크가 나뉘지 않는다. 컨테이너가 연 포트는 게시하지 않아도 호스트의 포트로 열리고, 같은 포트를 쓰는 다른 프로그램이 있으면 부딪친다. Docker Desktop 에서는 4.34 부터 되고, Docker 계정으로 로그인한 뒤 설정에서 켜야 한다. `macvlan` 은 컨테이너마다 MAC 주소를 따로 주고 `ipvlan` 은 호스트의 것을 함께 쓴다. `macvlan` 은 대부분의 클라우드에서 막혀 있고 Docker Desktop 에서도 되지 않는다.

### 밖으로 나가지 못하는 네트워크

네트워크를 만들 때 `--internal` 을 주면 밖으로 나가는 기본 경로가 없는 네트워크가 된다. 같은 네트워크의 컨테이너끼리는 통신하지만 사내망이나 인터넷으로 보낸 패킷은 `Network unreachable` 로 끝난다. `-p` 를 적어도 오류 없이 넘어가고 포트만 열리지 않는다.

```bash
docker network create --internal back-net
```

데이터베이스처럼 앱하고만 통신하는 컨테이너를 이런 네트워크에 두고, 앱은 이 네트워크와 일반 네트워크에 함께 붙인다. 그러면 데이터베이스 컨테이너에서 바로 밖으로 접속하는 길이 없어진다. 다만 호스트에는 닿는다. 호스트의 모든 주소에서 듣는 프로그램에는 이 네트워크의 브리지 주소로 접속된다. 두 네트워크로 나눈 구성은 [실습 6장](/posts/docker-compose-stack/)에 있다.

### 다른 컨테이너의 네트워크를 함께 쓰기

`--network container:web` 으로 띄운 컨테이너는 `web` 과 같은 네트워크 네임스페이스를 쓴다. 인터페이스가 같으므로 `127.0.0.1` 로 `web` 의 포트에 접속된다.

```bash
docker run --rm --network container:web alpine:3.25 wget -qO- http://127.0.0.1
```

셸도 `curl` 도 없는 컨테이너의 통신 문제를 찾을 때는 도구가 든 이미지를 이렇게 띄워, 그 컨테이너의 네트워크 네임스페이스 안에서 명령을 실행한다.

여기서 만든 컨테이너와 네트워크는 이렇게 지운다.

```bash
docker rm -f web old
docker network rm app-net back-net
```

* * *

## 7. 정리

| 질문 | 답 |
| :--- | :--- |
| 컨테이너 안의 `127.0.0.1` 은 | 그 컨테이너 자신이다. 호스트는 `host.docker.internal` 로 부르고, Linux 에서는 `--add-host` 로 이 이름을 등록한다 |
| 컨테이너끼리 통신하려면 | 네트워크를 만들어 함께 붙이고 이름으로 부른다. IP 는 다시 만들 때 바뀔 수 있다 |
| 이름을 찾지 못하는 것은 | 기본 브리지에 있거나 서로 다른 네트워크에 있기 때문이다 |
| `-p 8080:80` 은 어디까지 열리는가 | 호스트의 모든 주소에 열린다. 호스트 안에서만 쓰려면 `127.0.0.1:8080:80` 으로 적는다 |
| 호스트 방화벽에서 막은 포트가 열리는 것은 | 목적지가 먼저 컨테이너로 바뀌어 `INPUT` 이 아니라 `FORWARD` 로 가기 때문이다 |
| 게시한 포트에 규칙을 걸려면 | `DOCKER-USER` 에 넣는다. 포트는 컨테이너의 포트나 `--ctorigdstport` 로 적는다. IPv6 로 온 접속에는 걸리지 않으므로 호스트의 IPv4 주소를 적어 게시한다 |
| Docker 호스트에서만 사내 서버 하나에 접속되지 않으면 | `ip route get` 으로 Docker 의 대역과 겹치는지 본다 |
| 앱만 쓰는 데이터베이스는 | 게시하지 않는다. 밖으로 나갈 일이 없으면 `--internal` 네트워크에 둔다 |

## 참고 자료

- Docker, [*Networking overview*](https://docs.docker.com/engine/network/) — 기본 주소 대역, 내장 DNS, `container:` 방식
- Docker, [*Bridge network driver*](https://docs.docker.com/engine/network/drivers/bridge/) — 기본 브리지와 직접 만든 브리지의 차이
- Docker, [*Legacy container links*](https://docs.docker.com/engine/network/links/) — `--link` 가 빠지는 일정
- Docker, [*Port publishing and mapping*](https://docs.docker.com/engine/network/port-publishing/) — 모든 주소에 열리는 기본값, 마스커레이드, 28.0.0 이전의 동작
- Docker, [*docker container run*](https://docs.docker.com/reference/cli/docker/container/run/) — `--add-host` 와 `host-gateway`
- Docker, [*Packet filtering and firewalls*](https://docs.docker.com/engine/network/packet-filtering-firewalls/) — ufw 설정이 무시되는 이유, firewalld 에 만드는 zone 과 정책
- Docker, [*Docker with iptables*](https://docs.docker.com/engine/network/firewall-iptables/), [*Docker with nftables*](https://docs.docker.com/engine/network/firewall-nftables/) — `DOCKER-USER` 의 위치, conntrack 으로 원래 포트를 보는 방법, nftables 방식의 차이
- Docker, [*Host network driver*](https://docs.docker.com/engine/network/drivers/host/), [*Overlay network driver*](https://docs.docker.com/engine/network/drivers/overlay/) — 게시 옵션이 무시되는 이유, Swarm 이 필요한 조건
- Docker, [*Macvlan network driver*](https://docs.docker.com/engine/network/drivers/macvlan/), [*IPvlan network driver*](https://docs.docker.com/engine/network/drivers/ipvlan/) — MAC 주소를 주는 방식, 호스트와 통신하지 못하는 제한
- Docker, [*Networking on Docker Desktop*](https://docs.docker.com/desktop/features/networking/) — 게시한 포트를 듣는 프로세스와 호스트 방화벽
- netfilter, [*iptables(8)*](https://man7.org/linux/man-pages/man8/iptables.8.html), [*iptables-extensions(8)*](https://man7.org/linux/man-pages/man8/iptables-extensions.8.html) — 체인마다 보는 패킷, `--ctorigdstport` 와 `--ctdir`
- Ubuntu, [*ufw(8)*](https://manpages.ubuntu.com/manpages/noble/en/man8/ufw.8.html) — 방향을 적지 않은 규칙이 적용되는 트래픽
- Django Software Foundation, [*django-admin and manage.py*](https://docs.djangoproject.com/en/stable/ref/django-admin/), Pallets, [*Flask Development Server*](https://flask.palletsprojects.com/en/stable/server/) — 개발용 서버가 기본으로 듣는 주소
