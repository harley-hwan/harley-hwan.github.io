---
title: "(Docker) 3. 컨테이너와 하이퍼바이저 — 네임스페이스, cgroup, 권한 제한, 보안 경계"
description: "컨테이너가 무엇으로 격리되는지 커널의 기능을 하나씩 나눠 정리한다 — 시스템 콜이 지나는 길, 여덟 가지 네임스페이스와 Docker 의 기본값, 호스트에서 본 컨테이너 프로세스, cgroup 의 CPU·메모리 한도와 메모리 초과로 인한 종료, 이미지로 바꾼 루트 파일 시스템, capability 와 seccomp, 격리를 없애는 옵션과 더하는 방법, 그리고 LXC 에서 libcontainer 와 runc 로 바뀌어 온 과정까지."
date: 2025-02-05 10:00:00 +0900
slug: 'docker-guide-05-container-vs-hypervisor'
categories: [Dev, Docker]
series: docker
series_order: 3
tags: [docker, docker-theory, container, namespace, cgroup, overlayfs, capability, seccomp, container-security, lxc, runc, oci]
---

이번 장에서는 컨테이너가 무엇으로 격리되는지 커널의 기능을 하나씩 나눠 설명하겠다. 컨테이너를 띄워 놓고 호스트와 컨테이너 양쪽에서 같은 프로세스를 들여다보면서, 가상 머신의 격리와 어디가 다른지도 적어 두었다.

명령은 Linux 에 설치한 Docker Engine 을 기준으로 적었고, Windows 에서는 WSL 의 셸에서 실행한다. 출력은 WSL 2 에 설치한 Docker Engine 29.10.2 에서 나온 것이다. 프로세스 번호나 메모리 크기는 서버마다 다르다.

* * *

## 1. 격리를 맡는 것

격리(isolation)는 한 서버에서 도는 프로그램들이 서로의 파일과 메모리에 닿거나 동작을 방해하지 못하게 떼어 놓는 일이다. 가상 머신과 컨테이너는 이 일을 누가 맡는지가 다르다.

![시스템 콜이 지나는 길](/assets/img/posts/docker-guide-05-container-vs-hypervisor/fig1-syscall-path.svg){: width="860"}
_그림 1. 컨테이너의 시스템 콜은 호스트 커널이 바로 처리한다. VM 의 시스템 콜은 게스트 커널이 처리하고, 하드웨어가 필요할 때만 하이퍼바이저로 넘어간다. 빨간 점선이 지켜야 할 경계다._

가상 머신(virtual machine, VM)은 저마다 자기 커널을 부팅한다. 이 커널을 게스트 커널이라 한다. VM 안의 프로세스가 파일을 읽으려고 시스템 콜(system call)로 커널에 요청하면, 게스트 커널이 받아 처리한다. 물리 서버를 VM 들로 나누는 하이퍼바이저는 게스트 커널이 가상 디스크나 가상 네트워크 카드를 쓸 때 개입하고, VM 들이 서로의 메모리에 닿지 못하게 막는다. 하이퍼바이저의 구조는 [1장](/posts/docker-guide-03-server-virtualization/)과 [2장](/posts/docker-guide-04-server-operation-types/)에 있다.

컨테이너(container)에는 게스트 커널이 없다. 안의 프로세스가 부른 시스템 콜을 호스트 커널이 바로 처리하고, 격리도 호스트 커널이 맡는다. 커널에 컨테이너라는 기능이 따로 있는 것은 아니고, 다음 네 가지를 함께 걸어 둔 프로세스를 컨테이너라 부른다.

- **네임스페이스(namespace)** — 프로세스에게 보이는 것을 나눈다
- **cgroup** — 프로세스가 쓰는 CPU 와 메모리의 양을 재고 한도를 건다
- **루트 파일 시스템** — `/` 아래를 이미지(image)에 담긴 파일로 바꾼다
- **권한 제한** — root 의 권한과 부를 수 있는 시스템 콜을 줄인다

Docker 에서 이 설정을 하는 프로그램은 runc 다. 컨테이너를 시작할 때 실행되고, 설정을 마치면 끝난다. 시작하는 순서는 [4장](/posts/docker-guide-06-architecture/)에 있다.

* * *

## 2. 네임스페이스

### 종류

네임스페이스는 프로세스가 보는 시스템 자원을 묶음마다 따로 두는 커널 기능이다. 같은 네임스페이스에 든 프로세스들은 같은 것을 보고, 다른 네임스페이스에 있는 것은 보지 못한다. 나누는 대상에 따라 여덟 종류가 있다.

| 종류 | 나누는 것 | 컨테이너에서 보이는 모습 | Docker 의 기본값 |
| :--- | :--- | :--- | :--- |
| `mnt` | 마운트 목록 | `/` 아래에 이미지의 파일이 보인다 | 새로 만든다 |
| `pid` | 프로세스 번호 | 첫 프로세스가 1번이고, 바깥의 프로세스는 보이지 않는다 | 새로 만든다 |
| `net` | 네트워크 장치, 주소, 포트 | 컨테이너마다 80 포트를 따로 연다 | 새로 만든다 |
| `uts` | 호스트 이름 | `hostname` 이 컨테이너 ID 로 나온다 | 새로 만든다 |
| `ipc` | 공유 메모리, 세마포어, 메시지 큐 | 다른 컨테이너의 것에 붙지 못한다 | 새로 만든다 |
| `cgroup` | cgroup 의 경로 | 자기 cgroup 이 맨 위(`/`)로 보인다 | cgroup v2 에서 새로 만든다 |
| `time` | 부팅 뒤 흐른 시간 | 따로 맞추지 않으면 호스트와 같다 | 29.5.0 부터, 커널이 5.6 이상이면 새로 만든다 |
| `user` | 사용자와 그룹의 번호(UID, GID) | 컨테이너의 root 가 호스트의 root 와 같은 번호다 | **호스트 것을 그대로 쓴다** |

디스크 용량을 나누는 네임스페이스는 없다. 컨테이너들은 같은 디스크의 빈 공간을 함께 쓴다. 날짜와 시각도 나뉘지 않는다. `time` 이 나누는 것은 부팅 뒤 흐른 시간뿐이라, 컨테이너의 시각은 언제나 호스트의 시각이다.

### 호스트에서 본 컨테이너

Nginx 컨테이너를 하나 띄우고 컨테이너 안에서 프로세스 목록을 본다.

```bash
docker run -d --name web nginx:1.31-alpine
docker exec web ps -o pid,ppid,user,args
```

```text
5b5fbf240e3d...
PID   PPID  USER     COMMAND
    1     0 root     nginx: master process nginx -g daemon off;
   30     1 nginx    nginx: worker process
   31     1 nginx    nginx: worker process
...
   38     0 root     ps -o pid,ppid,user,args
```

같은 때에 호스트에서 보면 이렇다.

```bash
# 대괄호는 grep 자신이 목록에 끼지 않게 하려고 넣었다
ps -eo pid,ppid,user,args | grep -E '[c]ontainerd-shim|[n]ginx:'
```

```text
46049     1 root     .../containerd-shim-runc-v2 -namespace moby -id 5b5fbf240e3d...
46101 46049 root     nginx: master process nginx -g daemon off;
46152 46101 101      nginx: worker process
46153 46101 101      nginx: worker process
...
```

컨테이너 안의 1번과 호스트의 46101번은 같은 프로세스다. 커널이 프로세스 하나에 네임스페이스마다 번호를 하나씩 붙인다. 바깥에서는 안의 프로세스가 보이고, 안에서는 바깥이 보이지 않는다. 마스터의 부모인 containerd-shim 은 컨테이너마다 하나씩 붙는 관리 프로세스이고, `-id` 뒤의 값이 컨테이너 ID 다.

워커의 사용자는 안에서 `nginx`, 바깥에서 `101` 로 나온다. 커널이 아는 것은 UID 101 이라는 번호뿐이고, 이름은 `ps` 가 각자의 `/etc/passwd` 에서 찾아 붙인다. 이 호스트에는 101번 사용자가 없어서 번호가 그대로 나왔다. 호스트에서 101번을 쓰는 사용자가 있으면 Nginx 와 상관없는 그 이름이 나온다.

호스트에서 이 목록이 보이는 것은 Linux 에 Docker Engine 을 직접 설치했을 때다. Docker Desktop 은 컨테이너를 VM 안에서 돌리므로 PC 의 프로세스 목록에는 나오지 않는다. 이때는 `docker top` 으로 엔진이 도는 쪽에서 본 목록을 가져온다. 열의 구성은 그쪽에 있는 `ps` 를 따르므로 아래와 조금 다를 수 있다.

```bash
docker top web
```

```text
PID                 USER                TIME                COMMAND
46101               root                0:00                nginx: master process nginx -g daemon off;
46152               101                 0:00                nginx: worker process
46153               101                 0:00                nginx: worker process
...
```

### 네임스페이스 번호

프로세스가 어느 네임스페이스에 들어 있는지는 `/proc/<PID>/ns` 에 번호로 적혀 있다. 번호가 같으면 같은 네임스페이스다. 호스트의 셸과 컨테이너의 번호를 나란히 찍어 본다.

```bash
for n in mnt pid net uts ipc cgroup time user; do
  echo "$n $(readlink /proc/self/ns/$n) $(docker exec web readlink /proc/self/ns/$n)"
done
```

```text
mnt mnt:[4026532281] mnt:[4026532424]
pid pid:[4026532284] pid:[4026532427]
net net:[4026532217] net:[4026532489]
uts uts:[4026532282] uts:[4026532425]
ipc ipc:[4026532283] ipc:[4026532426]
cgroup cgroup:[4026532280] cgroup:[4026532428]
time time:[4026531834] time:[4026532751]
user user:[4026531837] user:[4026531837]
```

일곱은 번호가 다르고 `user` 만 같다. 컨테이너의 UID 0 과 호스트의 UID 0 이 같은 사용자라는 뜻이고, 이 때문에 생기는 문제는 6절에 적었다.

* * *

## 3. cgroup

### 한도를 거는 방법

cgroup(control group)은 프로세스를 묶고, 묶음마다 쓴 CPU 와 메모리를 재고 한도를 거는 커널 기능이다. Docker 는 컨테이너마다 cgroup 을 하나씩 만든다. **따로 정하지 않으면 CPU 와 메모리에 한도가 없다.** 컨테이너 하나가 호스트의 메모리를 모두 쓸 수 있고, 메모리가 바닥나면 커널이 다른 컨테이너나 호스트의 프로세스까지 종료하기 시작한다.

메모리를 512 MiB, CPU 를 0.5개로 묶은 컨테이너를 띄우고, 제한 없이 띄운 `web` 과 비교한다.

```bash
docker run -d --name limited --memory 512m --cpus 0.5 nginx:1.31-alpine
docker exec limited sh -c 'cd /sys/fs/cgroup && grep . memory.max cpu.max'
docker exec web sh -c 'cd /sys/fs/cgroup && grep . memory.max cpu.max'
```

```text
bb99dd5e3031...
memory.max:536870912
cpu.max:50000 100000
memory.max:max
cpu.max:max 100000
```

컨테이너 ID 다음의 두 줄이 `limited` 다. `memory.max` 는 512 MiB 를 바이트로 적은 것이고, `cpu.max` 는 100,000 µs 마다 50,000 µs 까지 쓴다는 뜻이다. `web` 에는 한도가 없다는 뜻의 `max` 가 적혀 있다.

프로세스의 수에는 `--pids-limit` 으로 한도를 건다. 잘못된 프로그램이 프로세스를 끝없이 만들어 호스트까지 느려지는 일을 막는다. 디스크를 읽고 쓰는 속도는 `--device-read-bps` 와 `--device-write-bps` 로 장치마다 제한한다. 열 수 있는 파일의 수는 cgroup 이 아니라 프로세스마다 붙는 한도인 ulimit 으로 정하고, 실행할 때 `--ulimit nofile=65536:65536` 처럼 준다. 모든 컨테이너의 기본값은 엔진 설정에서 바꾸며, 방법은 [실습 3장](/posts/docker-engine-config/)에 있다.

위의 파일 이름은 cgroup v2 의 것이다. 오래된 배포판의 cgroup v1 에서는 경로와 이름이 다르다. Docker 29 는 v1 을 지원 중단 예정으로 분류했고, 지원은 적어도 2029년 5월까지 이어진다.

### 컨테이너 안에서 보이는 값

한도를 걸어도 이 컨테이너 안에서 `nproc` 와 `free` 를 실행하면 호스트의 값이 나온다.

```bash
docker exec limited sh -c 'nproc; free -m'
```

```text
8
              total        used        free      shared  buff/cache   available
Mem:           7788        2269        2635          68        2883        5160
Swap:          2048           0        2048
```

CPU 0.5개와 메모리 512 MiB 로 묶은 컨테이너인데 CPU 는 8개, 메모리는 7,788 MiB 로 보인다. 이 이미지의 두 명령은 `cpu.max` 와 `memory.max` 를 읽지 않는다. 새로 나온 `nproc` 는 CPU 한도를 읽어서, 같은 한도로 띄운 ubuntu:26.04 컨테이너에서는 1 이 나온다. `free` 는 거기서도 호스트의 메모리를 보여 준다.

CPU 수만큼 스레드를 띄우는 프로그램은 스레드 8개로 CPU 0.5개를 나눠 쓰게 된다. Java 는 스스로 한도를 읽어 맞추고, Go 로 만든 프로그램도 1.25 부터는 CPU 한도에 맞춰 스레드 수를 정한다. 그런 기능이 없는 프로그램에는 스레드 수와 메모리 크기를 설정으로 정해 준다.

### 한도에 닿았을 때

CPU 와 메모리는 한도에 닿았을 때 일어나는 일이 다르다.

![CPU 한도와 메모리 한도](/assets/img/posts/docker-guide-05-container-vs-hypervisor/fig2-cpu-memory-limit.svg){: width="860"}
_그림 2. CPU 는 주기마다 받은 시간을 다 쓰면 다음 주기까지 기다린다. 메모리는 기다릴 방법이 없어서, 한도를 넘었는데 비울 것도 없으면 프로세스가 종료된다._

커널은 주기마다 쓸 수 있는 CPU 시간을 나눠 주고, 다 쓴 컨테이너를 다음 주기가 올 때까지 멈춰 둔다. 4초 동안 계산만 하는 프로그램을 CPU 0.5개로 돌리면 실제로 쓴 CPU 시간은 2초다.

```bash
docker run --rm --cpus 0.5 python:3.14-slim python3 -c '
import time
t, c = time.perf_counter(), time.process_time()
while time.perf_counter() - t < 4: pass
print("흐른 시간 %.2f s, CPU %.2f s" % (time.perf_counter() - t, time.process_time() - c))'
```

```text
흐른 시간 4.03 s, CPU 2.01 s
```

멈춰 세운 횟수는 컨테이너 안의 `/sys/fs/cgroup/cpu.stat` 에 `nr_throttled` 로 쌓인다. CPU 가 남는데도 응답이 들쭉날쭉하면 이 값이 늘고 있는지 본다.

메모리가 한도에 닿으면 커널은 먼저 파일 캐시처럼 다시 만들 수 있는 것을 비운다. 그래도 모자라면 컨테이너 안의 프로세스를 강제로 종료한다. 이것을 OOM kill(out-of-memory kill)이라 한다. 64 MiB 로 묶은 컨테이너에서 200 MiB 를 잡으면 이렇게 끝난다.

{% raw %}
```bash
docker run --name oom --memory 64m --memory-swap 64m python:3.14-slim \
  python3 -c 'bytearray(200 * 1024 * 1024)'
echo "종료 코드 $?"
docker inspect -f 'OOMKilled={{.State.OOMKilled}} ExitCode={{.State.ExitCode}}' oom
docker rm oom
```
{% endraw %}

```text
종료 코드 137
OOMKilled=true ExitCode=137
oom
```

137 은 128 에 강제 종료 신호 SIGKILL 의 번호 9 를 더한 값이다. `--memory-swap` 은 메모리와 스왑(swap, 메모리가 모자랄 때 대신 쓰는 디스크 공간)을 더한 한도라서, `--memory` 와 같은 값을 주면 스왑을 쓰지 않는다. 적지 않으면, 스왑이 있는 호스트에서는 `--memory` 와 같은 크기의 스왑을 더 쓴다.

커널이 종료하는 것은 프로세스 하나다. 그 프로세스가 컨테이너의 1번이면 컨테이너도 함께 끝난다. 1번이 아니면 컨테이너는 켜져 있는데 안에서 일하던 프로세스만 사라진다. 이때도 `docker inspect` 의 `OOMKilled` 는 `true` 로 나온다. 종료 코드의 목록과 자원 제한 옵션은 [실습 4장](/posts/docker-guide-07-container-practice/)에 있다.

* * *

## 4. 루트 파일 시스템

컨테이너 안에서 `/` 를 열면 이미지에 든 파일이 보인다. 컨테이너를 시작할 때 `mnt` 네임스페이스를 새로 만들고, 그 안에서 `/` 를 이미지의 파일을 붙여 둔 폴더로 바꾸기 때문이다. 여기에 쓰는 시스템 콜이 `pivot_root` 다. 원래의 루트는 컨테이너의 마운트 목록에서 떼어 내므로 호스트의 파일은 보이지 않는다.

이때 이미지를 복사하지는 않는다. 이미지의 파일은 읽기 전용 레이어로 두어 여러 컨테이너가 함께 쓰고, 컨테이너마다 빈 쓰기 레이어(writable layer) 하나를 그 위에 얹는다. 여러 폴더를 겹쳐 하나로 보여 주는 이 파일 시스템이 overlayfs 다. 그래서 큰 이미지로 컨테이너를 여럿 띄워도 디스크는 쓰기 레이어만큼만 더 쓴다. 쓰기 레이어는 컨테이너를 지울 때 함께 지워진다. 레이어의 구조와 쓰기 레이어의 크기를 보는 방법은 [5장](/posts/docker-guide-08-image-basics/)에, 남겨야 하는 데이터를 두는 곳은 [6장](/posts/docker-storage/)에 있다.

지금까지 띄운 컨테이너 둘은 이렇게 지운다.

```bash
docker rm -f web limited
```

* * *

## 5. 권한 제한

### capability

Linux 는 root 의 권한을 40여 개로 나눠 두었다. 그 하나하나를 capability 라 한다. Docker 는 이 가운데 14개만 남기고 컨테이너를 시작한다.

- **남는 권한** — 파일 소유자 바꾸기(`CHOWN`), 파일 권한 검사 지나치기(`DAC_OVERRIDE`), 다른 사용자로 바꾸기(`SETUID`, `SETGID`), 1024 보다 작은 번호의 포트 열기(`NET_BIND_SERVICE`)
- **빠지는 권한** — 마운트를 비롯한 넓은 관리 작업(`SYS_ADMIN`), 네트워크 설정(`NET_ADMIN`), 시각 변경(`SYS_TIME`), 커널 모듈 적재(`SYS_MODULE`), 재부팅(`SYS_BOOT`)

컨테이너 안에서 root 로 호스트 이름과 마운트, 시각을 바꿔 보면 모두 막힌다.

```bash
docker run --rm alpine:3.25 sh -c 'id -u; hostname x; mount -t tmpfs t /mnt; date -s "2020-01-01"'
```

```text
0
hostname: sethostname: Operation not permitted
mount: permission denied (are you root?)
date: can't set date: Operation not permitted
```

첫 줄의 `0` 은 지금 사용자가 root 라는 뜻이다. **컨테이너의 root 는 UID 만 0 이고 권한은 일부만 가진다.**

### seccomp

seccomp 는 프로세스가 부를 수 있는 시스템 콜을 걸러 내는 커널 기능이다. Docker 는 허용할 시스템 콜을 적어 둔 기본 프로필을 컨테이너마다 적용한다. 커널 6.18 의 x86-64 시스템 콜 383개 가운데 70개 남짓이 막힌다. 마운트와 재부팅, 커널 모듈 적재처럼 capability 로 이미 막혀 있는 것도 있고, 커널의 키 보관함을 쓰는 `keyctl` 처럼 네임스페이스로 나뉘지 않아서 막는 것도 있다. `--cap-add` 로 capability 를 더하면 기본 프로필도 그에 딸린 시스템 콜을 함께 풀어 준다.

### AppArmor 와 SELinux

둘은 프로그램마다 건드릴 수 있는 파일과 동작을 정책으로 정해 두는 커널의 보안 모듈이다. AppArmor 를 쓰는 Ubuntu 와 Debian 에서는 Docker 가 `docker-default` 프로필을 만들어 모든 컨테이너에 적용한다. SELinux 를 쓰는 RHEL 계열에서는 엔진 설정의 `selinux-enabled` 를 켜야 컨테이너에 SELinux 라벨이 붙는다. 기본값은 꺼짐이다.

호스트에 어떤 것이 켜져 있는지는 `docker info` 의 Security Options 에 나온다. 이와 별도로 Docker 는 `/proc/sys` 를 읽기 전용으로 붙이고, 커널 메모리를 보여 주는 `/proc/kcore` 를 빈 파일로 가린다.

### `--privileged`

`--privileged` 는 이 제한들을 한꺼번에 푼다. capability 를 모두 주고, seccomp 와 AppArmor 를 끄고, 호스트의 장치를 모두 붙인다. 기본값으로 띄운 컨테이너와 비교하면 이렇다.

```bash
docker run --rm alpine:3.25 grep -E 'CapEff|Seccomp:' /proc/self/status
docker run --rm --privileged alpine:3.25 grep -E 'CapEff|Seccomp:' /proc/self/status
```

```text
CapEff:	00000000a80425fb
Seccomp:	2
CapEff:	000001ffffffffff
Seccomp:	0
```

`CapEff` 는 지금 쓸 수 있는 capability 를 비트로 적은 값이다. 14비트만 켜져 있던 것이 41비트 전부로 바뀌었다. `Seccomp` 의 2 는 필터가 걸린 상태, 0 은 꺼진 상태다. 이 컨테이너의 root 는 호스트의 디스크를 마운트할 수 있으므로 호스트의 root 와 다르지 않다. 장치 하나나 권한 하나가 필요한 프로그램이라면 `--device` 나 `--cap-add` 로 그것만 준다.

* * *

## 6. 보안 경계

### 커널을 함께 쓰는 위험

컨테이너와 호스트 사이의 경계는 호스트 커널이 지킨다. 커널이나 runc 에 결함이 있으면 컨테이너 안의 프로그램이 그 결함으로 경계를 넘을 수 있고, 그런 결함은 계속 발견된다.

- **2024년 1월, CVE-2024-21626** — runc 가 열어 둔 호스트의 폴더를 닫지 않은 채 컨테이너에 넘겨, 컨테이너에서 호스트의 파일에 닿을 수 있었다. runc 1.1.12 에서 고쳤다
- **2025년 11월, CVE-2025-31133 외 둘** — runc 가 컨테이너의 `/proc` 을 가리고 `/dev/console` 을 붙이는 순간의 틈을 노려 경계를 넘을 수 있었다. runc 1.2.8 과 1.3.3 에서 고쳤다
- **2026년 4월, CVE-2026-31431** — 커널의 암호 기능에 있던 결함으로 일반 사용자가 root 권한을 얻을 수 있었다. 커널을 고쳐야 하는 문제이고, Docker 는 29.4.2 부터 이 기능으로 가는 소켓을 컨테이너에서 막는다. 32비트 프로그램이 소켓을 여는 길까지 막는 것은 AppArmor 나 SELinux 이므로, RHEL 계열에서는 `selinux-enabled` 도 켜야 한다

VM 에서 호스트로 넘어가려면 대개 게스트 커널의 권한을 얻은 다음 하이퍼바이저의 결함까지 찾아야 한다. 미국 국립표준기술연구소(NIST)의 컨테이너 보안 지침은 컨테이너의 격리가 VM 만큼 뚜렷한 경계는 아니라고 적었다(NIST SP 800-190, 2017). Microsoft 도 커널을 함께 쓰는 컨테이너를 충분한 보안 경계로 보지 않고, 서로 믿지 못하는 사용자의 프로그램은 VM 으로 나누라고 한다.

**호스트의 커널과 Docker 를 제때 갱신한다.** 이미지를 새로 받아도 호스트의 커널과 runc 는 그대로다.

### 컨테이너의 root 와 호스트의 root

Docker 는 기본으로 `user` 네임스페이스를 나누지 않으므로, 컨테이너의 UID 0 은 호스트에서도 UID 0 이다. 5절의 제한이 있어서 할 수 있는 일은 적지만, 호스트의 폴더를 붙여 주면 root 만 읽게 해 둔 파일도 읽고 고칠 수 있다. 결함을 이용해 경계를 넘은 프로세스도, 안에서 root 였다면 밖에서도 root 다.

root 가 필요 없는 프로그램은 일반 사용자로 돌린다. 이미지를 만들 때 `USER` 로 정하거나 `docker run --user 1000:1000` 처럼 실행할 때 준다. 일반 사용자로 시작한 프로세스는 `CapEff` 가 0 이라서 capability 를 하나도 쓰지 못한다. 앞의 Nginx 이미지처럼 1번 프로세스는 root 로 두고 요청을 처리하는 워커만 일반 사용자로 바꾸는 이미지도 있다. UID 가 달라 파일을 읽고 쓰지 못하는 문제는 [6장](/posts/docker-storage/)에 있다.

### 격리를 없애는 옵션

`docker run` 의 옵션 가운데 다음은 격리의 일부나 전부를 없앤다. 인터넷에서 찾은 명령에 들어 있으면 왜 필요한지부터 따져 본다.

| 옵션 | 달라지는 것 |
| :--- | :--- |
| `--privileged` | 5절의 제한을 모두 풀고 호스트의 장치를 모두 붙인다 |
| `--pid host` | 호스트의 프로세스가 모두 보인다. AppArmor 가 막지 않으면 신호를 보내 종료할 수도 있다 |
| `--network host` | 호스트의 네트워크를 그대로 쓴다. 호스트의 `127.0.0.1` 에만 열어 둔 서비스에도 접속된다 |
| `-v /:/host` | 호스트의 모든 파일을 root 로 읽고 고친다 |
| `-v /var/run/docker.sock:/var/run/docker.sock` | 컨테이너 안에서 위의 옵션을 붙인 새 컨테이너를 띄울 수 있다. 이유는 [4장](/posts/docker-guide-06-architecture/)에 있다 |

### 격리를 더하는 방법

아래 목록에서 앞의 셋은 `docker run` 의 옵션이라 컨테이너마다 바로 쓸 수 있다. 가운데 둘은 엔진을 설치하고 설정하는 방법이고, 마지막 둘은 runc 대신 쓰는 런타임이다.

- `--cap-drop ALL`, `--cap-add` — capability 를 모두 빼고 필요한 것만 더한다. 무엇이 필요한지는 이미지마다 찾아야 한다
- `--security-opt no-new-privileges` — 실행하면 주인의 권한을 얻는 setuid 파일로도 권한이 늘지 않게 한다. 안에서 `sudo` 로 root 권한을 얻지 못한다
- `--read-only` — 컨테이너의 `/` 를 읽기 전용으로 붙인다. 임시 파일을 둘 곳은 `--tmpfs /tmp` 로 따로 준다
- `userns-remap` — `user` 네임스페이스를 나눠, 컨테이너의 UID 0 을 호스트의 231072 처럼 권한 없는 UID 로 잇는다. 엔진 전체에 적용된다. 켜면 전에 받은 이미지가 보이지 않는다. Engine 29 를 새로 설치했을 때의 이미지 보관 방식인 containerd 이미지 저장소([5장](/posts/docker-guide-08-image-basics/))와는 함께 쓰지 못한다
- **rootless 모드** — `dockerd` 까지 일반 사용자로 돌린다. 1024 보다 작은 포트를 열려면 설정을 더해야 하고, AppArmor 를 쓰지 못한다
- **gVisor** — 사용자 공간에서 도는 커널이 시스템 콜을 대신 처리한다. 작은 요청이 잦은 프로그램은 느려지고, 지원하지 않는 시스템 콜이 있다
- **Kata Containers** — 컨테이너를 게스트 커널이 있는 가벼운 VM 안에서 돌린다. CPU 의 가상화 기능이 필요하다

사용자가 올린 코드처럼 믿을 수 없는 프로그램은 `docker run` 의 옵션만으로 막으려 하지 않는다. gVisor 나 Kata Containers 를 쓰거나 VM 을 따로 준다. NIST 의 같은 지침은 한 호스트의 커널 위에는 목적과 민감도가 같은 컨테이너만 모아 두라고 권한다.

* * *

## 7. LXC 에서 runc 까지

컨테이너는 Docker 가 처음 만든 것이 아니다. 프로세스가 보는 `/` 를 바꾸는 `chroot` 는 1979년의 Unix 7판에 있었다. FreeBSD 는 2000년에 나온 4.0 에서 이것을 넓혀 사용자와 프로세스, 네트워크까지 나누는 jail 을 넣었다. Linux 에는 2008년 1월에 나온 커널 2.6.24 에 cgroup 과 `pid`, `net` 네임스페이스가 들어갔고, 이 기능들을 묶어 컨테이너를 만드는 도구로 LXC(Linux Containers)가 나왔다. Docker 는 처음에 이 LXC 를 불러 컨테이너를 실행했다.

| 시기 | 달라진 것 |
| :--- | :--- |
| 2013년 3월 | Docker 0.1 이 나온다. LXC 로 컨테이너를 실행한다 |
| 2014년 3월 | Docker 0.9 가 직접 만든 라이브러리 libcontainer 를 기본으로 쓴다. LXC 도 설정으로 고를 수는 있다 |
| 2015년 6월 | Docker 가 libcontainer 와 runc 를 새로 만든 단체에 기증한다. 이 단체가 지금의 OCI 다 |
| 2016년 2월 | Docker 1.10 이 LXC 지원을 없앤다. 기본 seccomp 프로필과 `userns-remap` 이 들어간다 |
| 2016년 4월 | Docker 1.11 의 엔진이 containerd 와 runc 로 컨테이너를 실행한다 |

libcontainer 는 네임스페이스와 cgroup 을 다루는 Go 라이브러리이고, runc 는 그 라이브러리로 만든 명령줄 프로그램이다. libcontainer 의 소스는 지금도 runc 의 저장소 안에 있다.

OCI(Open Container Initiative)는 컨테이너의 표준을 정하는 단체다. 컨테이너를 실행하는 방법, 이미지의 형식, 이미지를 보관하는 서버인 레지스트리(registry)에 이미지를 올리고 내려받는 방법을 명세 셋으로 정해 두었다. Docker 로 만든 이미지를 Podman 이나 쿠버네티스(Kubernetes)에서 그대로 실행할 수 있는 것은 이 명세를 함께 쓰기 때문이다.

격리는 커널이 하고, Docker 가 여기에 더한 것은 이미지를 만드는 Dockerfile, 이미지를 나눠 쓰는 레지스트리, 그리고 이미지를 받아 네트워크와 볼륨까지 붙여 실행하는 일을 명령 하나로 묶은 엔진이다.

* * *

## 8. 정리

| 질문 | 답 |
| :--- | :--- |
| 컨테이너는 무엇인가 | 네임스페이스와 cgroup, 이미지로 바꾼 루트 파일 시스템, 권한 제한을 함께 건 호스트의 프로세스다 |
| 가상 머신의 격리와 무엇이 다른가 | 가상 머신은 하이퍼바이저가, 컨테이너는 모두가 함께 쓰는 호스트 커널이 경계를 지킨다 |
| 네임스페이스는 무엇을 하는가 | 프로세스에게 보이는 것을 나눈다. 여덟 종류 가운데 `user` 만 기본으로 나누지 않는다 |
| cgroup 은 무엇을 하는가 | CPU 와 메모리에 한도를 건다. 따로 정하지 않으면 한도가 없다 |
| 한도에 닿으면 어떻게 되는가 | CPU 는 다음 주기까지 기다리고, 메모리는 프로세스가 종료된다. 그때의 종료 코드는 137 이다 |
| 컨테이너를 만들 때 이미지를 복사하는가 | 하지 않는다. 읽기 전용 레이어를 함께 쓰고 빈 쓰기 레이어만 얹는다 |
| 컨테이너의 root 는 호스트의 root 인가 | UID 는 같은 0 이고 권한은 14개만 남는다. root 가 필요 없으면 일반 사용자로 돌린다 |
| `--privileged` 는 무엇을 푸는가 | capability, seccomp, AppArmor, 장치 제한을 모두 푼다. 호스트의 root 와 같아진다 |
| 믿을 수 없는 코드를 컨테이너로 돌려도 되는가 | 기본 컨테이너만으로는 부족하다. gVisor, Kata Containers 나 가상 머신을 쓴다 |
| libcontainer 와 runc 는 어떤 관계인가 | libcontainer 는 라이브러리이고, runc 는 그것으로 만든 실행 프로그램이다 |

## 참고 자료

- man-pages, [*namespaces(7)*](https://man7.org/linux/man-pages/man7/namespaces.7.html), [*pid_namespaces(7)*](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html), [*time_namespaces(7)*](https://man7.org/linux/man-pages/man7/time_namespaces.7.html) — 네임스페이스의 종류와 나누는 것, `/proc/<PID>/ns` 의 번호
- Docker, [*Docker Engine version 29 release notes*](https://docs.docker.com/engine/release-notes/29/) — `time` 네임스페이스의 기본값, cgroup v1 의 지원 기간, CVE-2026-31431 의 대응, `selinux-enabled` 의 기본값
- Linux Kernel Documentation, [*Control Group v2*](https://docs.kernel.org/admin-guide/cgroup-v2.html) — `cpu.max`, `memory.max`, `cpu.stat` 의 뜻
- Docker, [*Resource constraints*](https://docs.docker.com/engine/containers/resource_constraints/) — 기본으로 한도가 없는 것, `--memory-swap` 의 뜻, 호스트의 메모리가 바닥났을 때의 동작
- GNU coreutils, [*NEWS*](https://github.com/coreutils/coreutils/blob/master/NEWS), Go, [*Container-aware GOMAXPROCS*](https://go.dev/blog/container-aware-gomaxprocs), Oracle, [*The java Command*](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html) — cgroup 의 한도를 읽어 맞추는 `nproc` 와 실행 환경
- man-pages, [*pivot_root(2)*](https://man7.org/linux/man-pages/man2/pivot_root.2.html), Open Containers, [*libcontainer SPEC*](https://github.com/opencontainers/runc/blob/main/libcontainer/SPEC.md) — 컨테이너의 `/` 를 바꾸는 방법
- Docker, [*OverlayFS storage driver*](https://docs.docker.com/engine/storage/drivers/overlayfs-driver/) — 읽기 전용 레이어와 쓰기 레이어를 겹치는 방법
- man-pages, [*capabilities(7)*](https://man7.org/linux/man-pages/man7/capabilities.7.html), Docker, [*Docker Engine security*](https://docs.docker.com/engine/security/) — root 의 권한을 나눈 목록과 Docker 가 남기는 것
- Docker, [*Seccomp security profiles for Docker*](https://docs.docker.com/engine/security/seccomp/), [*AppArmor security profiles for Docker*](https://docs.docker.com/engine/security/apparmor/), Moby, [*seccomp/default.json*](https://github.com/moby/profiles/blob/seccomp/v0.3.0/seccomp/default.json) — 기본 프로필이 허용하는 시스템 콜과 `docker-default` 프로필
- Docker, [*docker container run*](https://docs.docker.com/reference/cli/docker/container/run/) — `--privileged` 가 푸는 제한과 격리에 관한 옵션
- Open Containers, [*runc GHSA-xr7r-f8xq-vfvv*](https://github.com/opencontainers/runc/security/advisories/GHSA-xr7r-f8xq-vfvv), oss-security, [*runc container breakouts via procfs writes*](https://www.openwall.com/lists/oss-security/2025/11/05/3), CERT/CC, [*VU#260001*](https://kb.cert.org/vuls/id/260001) — 컨테이너의 경계를 넘은 결함과 고친 버전
- NIST, [*SP 800-190, Application Container Security Guide*](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-190.pdf), 2017 — 컨테이너와 VM 의 경계 비교, 민감도가 같은 컨테이너끼리 두라는 권고
- Microsoft, [*Secure Windows containers*](https://learn.microsoft.com/en-us/virtualization/windowscontainers/manage-containers/container-security) — 커널을 함께 쓰는 컨테이너를 보안 경계로 보지 않는 이유
- Docker, [*Isolate containers with a user namespace*](https://docs.docker.com/engine/security/userns-remap/), [*Rootless mode*](https://docs.docker.com/engine/security/rootless/), [*Alternative container runtimes*](https://docs.docker.com/engine/daemon/alternative-runtimes/) — 격리를 더하는 방법과 제약
- gVisor, [*Performance Guide*](https://gvisor.dev/docs/architecture_guide/performance/), [*Applications*](https://gvisor.dev/docs/user_guide/compatibility/), Kata Containers, [*README*](https://github.com/kata-containers/kata-containers) — 두 런타임의 구조와 느려지는 경우, 필요한 하드웨어
- FreeBSD, [*Jails and Containers*](https://docs.freebsd.org/en/books/handbook/jails/), Linux Kernel Newbies, [*Linux 2.6.24*](https://kernelnewbies.org/Linux_2_6_24), LinuxContainers.org, [*What's LXC?*](https://linuxcontainers.org/lxc/introduction/) — Docker 이전의 격리 기술
- Moby, [*CHANGELOG*](https://github.com/moby/moby/blob/v17.05.0-ce/CHANGELOG.md), Docker, [*Docker 0.9: Introducing Execution Drivers and libcontainer*](https://www.docker.com/blog/docker-0-9-introducing-execution-drivers-and-libcontainer/), [*Docker 1.11: The first runtime built on containerd and based on OCI technology*](https://www.docker.com/blog/docker-engine-1-11-runc/) — LXC 에서 libcontainer, runc 로 바뀐 시점
- Open Container Initiative, [*About the Open Container Initiative*](https://opencontainers.org/about/overview/) — runc 의 기증과 세 가지 명세
