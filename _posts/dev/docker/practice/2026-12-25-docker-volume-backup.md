---
title: "(Docker 실습) 7. 백업과 복구 — pg_dump, 볼륨 사본, 복구 연습, 버전 올리기"
description: "Compose 로 띄운 PostgreSQL 의 데이터를 백업하고 되돌리는 방법을 정리한다 — 따로 남겨야 하는 것, pg_dump 로 만든 파일을 컨테이너에서 꺼내고 되돌리는 명령, 다른 프로젝트 이름으로 하는 복구 연습, 볼륨을 통째로 묶을 때 멈춰야 하는 이유, 매일 돌리는 스크립트와 보관, 그리고 주 버전을 올리는 순서까지."
date: 2026-12-25 10:00:00 +0900
slug: 'docker-volume-backup'
categories: [Dev, Docker]
series: docker-practice
series_order: 7
tags: [docker, docker-practice, docker-compose, postgresql, pg-dump, backup, restore, volume, upgrade]
---

이번 장에서는 Compose 로 띄운 PostgreSQL 의 데이터를 백업하고 되돌리는 방법을 다루겠다. 컨테이너는 지워도 이미지로 다시 만들면 되지만, 데이터는 사본이 없으면 되찾을 수 없다. [실습 6장](/posts/docker-compose-stack/)의 메모 스택을 그대로 쓰고, 명령은 모두 `compose.yaml` 이 있는 `memo` 폴더에서 친다. 버전은 2026년 12월 기준으로 Docker Engine 29.10.2, Compose v5.8.1, PostgreSQL 18.7, Docker Desktop 4.103 이다.

명령은 bash 와 zsh 에 맞춰 적었다. zsh 에서는 먼저 `setopt interactive_comments` 를 실행한다. 이 설정이 꺼져 있으면 `#` 뒤의 설명까지 인자로 읽는다. PowerShell 에서는 줄 끝의 `\` 를 `` ` `` 로 바꾸고, Windows PowerShell 5.1 에서는 `curl` 을 `curl.exe` 로 적는다.

* * *

## 1. 남겨야 하는 것

서버를 통째로 잃었을 때 이 스택을 다시 만들려면 무엇이 있어야 하는지부터 정한다.

| 무엇 | 있는 자리 | 남기는 방법 |
| :--- | :--- | :--- |
| 메모 | `memo_db-data` 볼륨 | 2절의 덤프, 5절의 볼륨 사본 |
| 비밀번호 | `secrets/db_password.txt` | 백업 파일과 다른 곳에 따로 둔다 |
| `compose.yaml`, Dockerfile, 설정 파일 | `memo` 폴더 | Git 에 올린다 |
| 앱 이미지 | 엔진의 이미지 저장소 | 소스에서 다시 만든다. 똑같은 이미지가 필요하면 [실습 5장](/posts/docker-image-build/)처럼 레지스트리에 올린다 |
| 조회 수 | `cache` 컨테이너 | 남기지 않는다 |

볼륨(volume)은 컨테이너 바깥에 데이터를 두는 저장 공간이라 컨테이너를 지워도 남지만, 그것은 원본이지 백업이 아니다. 디스크가 고장 나거나, `docker compose down -v` 를 치거나, `DELETE` 를 잘못 실행하면 볼륨에 든 데이터가 없어진다. 그때도 남아 있을 사본을 볼륨 바깥에 만들어 두는 것이 백업이다.

사본을 만드는 방법은 둘이다. 하나는 데이터베이스에 접속해 표와 행을 읽어 파일로 적는 것이고, 이것을 논리 백업(logical backup)이라 한다. 다른 하나는 볼륨 안의 파일을 통째로 묶는 것이다.

![두 가지 백업과 되돌릴 수 있는 곳](/assets/img/posts/docker-volume-backup/fig1-two-backups.svg){: width="860"}
_그림 1. 덤프는 데이터베이스를 켠 채로 만들고 더 새로운 버전에도 넣을 수 있다. 볼륨 사본은 멈춘 다음에 만들어야 하고, 주 버전(major version)과 CPU 종류, 이미지의 계열이 모두 같은 곳에서만 쓴다._

데이터베이스는 논리 백업을 기본으로 한다. 볼륨 사본은 큰 작업을 하기 직전의 상태를 통째로 남겼다가 같은 자리에 되돌릴 때 쓴다. 사용자가 올린 파일처럼 데이터베이스가 아닌 것이 든 볼륨도 이 방법으로 남긴다.

스택을 띄우고 시험에 쓸 메모를 세 개 넣어 둔다. 이미 넣어 둔 메모가 있으면 아래에 나오는 개수와 번호가 그만큼 커진다.

```bash
docker compose up -d --build --wait
curl --data "first memo" http://127.0.0.1:8080/
curl --data "second memo" http://127.0.0.1:8080/
curl --data "third memo" http://127.0.0.1:8080/
```

* * *

## 2. 논리 백업

`pg_dump` 는 데이터베이스 하나의 표와 행을 읽어 파일로 적는 PostgreSQL 의 도구다. 이렇게 만든 파일을 덤프(dump)라 한다. 시작한 순간의 내용을 끝까지 그대로 읽으므로, 도는 동안 앱이 메모를 써도 앞뒤가 맞는 사본이 나온다. 앱의 읽기와 쓰기를 막지도 않는다. PostgreSQL 이미지에 들어 있어 `db` 컨테이너 안에서 바로 실행한다.

```bash
mkdir backup
chmod 700 backup                                               # PowerShell 에서는 건너뛴다
docker compose exec db pg_dump -U memo -d memo -Fc -f /tmp/memo.dump
docker compose exec db pg_restore --list /tmp/memo.dump        # 무엇이 들었는지 본다
docker compose cp db:/tmp/memo.dump backup/memo.dump           # 호스트로 꺼낸다
docker compose exec db rm /tmp/memo.dump
```

`--list` 의 출력에서 필요한 줄만 옮기면 이렇다.

```text
;     dbname: memo
;     Format: CUSTOM
;     Dumped from database version: 18.7
...
220; 1259 16386 TABLE public memo memo
219; 1259 16385 SEQUENCE public memo_id_seq memo
3474; 0 16386 TABLE DATA public memo memo
3482; 0 0 SEQUENCE SET public memo_id_seq memo
```

`TABLE` 은 표의 모양, `TABLE DATA` 는 행, `SEQUENCE SET` 은 새 메모에 붙일 번호가 어디까지 갔는지다. 번호까지 들어 있어 되돌린 다음에 쓴 메모에는 이어지는 번호가 붙는다.

- `-Fc` 는 압축해서 담는 형식이다. 되돌릴 때는 `pg_restore` 를 쓴다
- 컨테이너 안에 파일로 만든 다음 `docker compose cp` 로 꺼낸다. `docker compose exec ... > backup/memo.dump` 로 바로 받지는 않는다. Windows PowerShell 5.1 의 `>` 는 출력을 글자로 바꿔 저장하면서 덤프를 망가뜨린다. bash 에서는 `pg_dump` 가 실패해도 빈 `memo.dump` 가 남아 백업이 있는 것처럼 보인다
- 덤프에는 데이터가 모두 들어 있으므로 `backup` 폴더는 다른 사용자가 열지 못하게 700 으로 둔다. Git 으로 관리한다면 `.gitignore` 에 `backup/` 도 적는다
- `docker compose exec` 는 서비스 이름 `db` 를 받는다. `docker exec` 를 쓰려면 컨테이너 이름인 `memo-db-1` 을 적어야 한다

PostgreSQL 의 사용자와 비밀번호는 덤프에 들어 있지 않다. 이 스택에서는 이미지가 환경 변수를 보고 `memo` 사용자를 만들어 주므로 괜찮다. SQL 로 사용자를 더 만들어 쓰고 있다면 `pg_dumpall --globals-only` 의 출력도 함께 남긴다.

* * *

## 3. 복구

메모를 잘못 지운 상황을 만들고 되돌려 보겠다.

```bash
docker compose exec db psql -U memo -d memo -c 'DELETE FROM memo'     # DELETE 3
```

> 복구하면 표의 내용이 덤프를 만든 때로 돌아가고, 그 뒤에 쓴 메모는 없어진다. 지금 남아 있는 것도 필요할 수 있으면 되돌리기 전에 2절의 명령으로 이름이 다른 덤프를 하나 더 만든다.
{: .prompt-warning }

```bash
docker compose stop web app
docker compose cp backup/memo.dump db:/tmp/memo.dump
docker compose exec db pg_restore -U memo -d memo \
  --clean --if-exists --single-transaction /tmp/memo.dump
docker compose exec db psql -U memo -d memo -c 'ANALYZE'
docker compose exec db rm /tmp/memo.dump
docker compose up -d --wait
curl http://127.0.0.1:8080/                 # 메모 세 개가 다시 보인다
```

- 되돌리는 사이에 들어온 메모는 남지 않으므로 앱부터 멈춘다. `web` 도 함께 멈춘다. 켜 두면 `app` 이 멈춘 동안 Nginx 가 그 이름을 찾다가 실패해서, 앱이 다시 뜬 뒤에도 10초까지 502 를 낸다
- `--clean` 은 덤프에 든 것과 이름이 같은 표를 지우고 새로 만든다. `--if-exists` 를 함께 적으면 지울 표가 없어도 오류를 내지 않는다
- `ANALYZE` 는 질의를 어떤 순서로 실행할지 정할 때 쓰는 통계를 다시 모은다. `pg_dump` 는 이 통계를 기본으로 담지 않는다

`--single-transaction` 은 복구 전체를 한 묶음으로 처리한다. 끝까지 성공하면 모두 반영하고, 도중에 실패하면 하나도 반영하지 않는다. 끝이 잘린 덤프를 되돌리면 이 옵션이 있든 없든 같은 오류가 난다.

```text
pg_restore: error: could not read from input file: end of file
```

옵션을 붙였으면 원래 있던 행이 그대로 남는다. **붙이지 않았으면 옛 표를 지우고 빈 표를 만든 데까지 반영되어 행이 하나도 남지 않는다.**

메모 몇 개만 되살리면 될 때는 운영 중인 표를 통째로 되돌리지 않는다. 4절처럼 옆에 되돌려 놓고 필요한 행만 옮긴다.

* * *

## 4. 새 환경에서 복구 연습

덤프를 받아 두기만 하지 말고, 사고가 나기 전에 한 번 되돌려 본다. 운영 중인 스택은 건드리지 않아도 된다. Compose 는 프로젝트 이름이 다르면 컨테이너, 네트워크, 볼륨을 모두 따로 만든다. `-p` 로 이름만 바꾸면 같은 `compose.yaml` 로 빈 데이터베이스가 옆에 하나 더 뜬다.

> 볼륨에 `name` 이나 `external: true` 를 적어 이름을 고정했거나 데이터 폴더를 바인드 마운트한 `compose.yaml` 은 `-p` 를 바꿔도 같은 데이터를 연다. 그대로 띄우면 데이터베이스 둘이 운영 중인 파일을 함께 고쳐 데이터가 없어진다. 띄우기 전에 `docker compose -p memo-restore config` 를 쳐서, 끝부분의 `volumes` 에 적힌 이름이 `memo-restore_db-data` 인지 본다.
{: .prompt-warning }

![운영 중인 스택과 연습용 프로젝트](/assets/img/posts/docker-volume-backup/fig2-restore-rehearsal.svg){: width="860"}
_그림 2. 연습용 데이터베이스는 `memo-restore_db-data` 라는 다른 볼륨을 쓴다. 덤프를 잘못 넣어도 운영 중인 `memo_db-data` 에는 영향이 없다._

```bash
docker compose -p memo-restore up -d --wait db
docker compose -p memo-restore cp backup/memo.dump db:/tmp/memo.dump
docker compose -p memo-restore exec db pg_restore -U memo -d memo \
  --clean --if-exists --single-transaction /tmp/memo.dump

# 연습용과 운영 중인 쪽의 행 수와 마지막 번호를 견준다
docker compose -p memo-restore exec db psql -U memo -d memo -c 'SELECT count(*), max(id) FROM memo'
docker compose exec db psql -U memo -d memo -c 'SELECT count(*), max(id) FROM memo'
```

연습용 데이터베이스에는 `init.sql` 이 만든 빈 표가 이미 있다. `--clean` 이 그 표를 지우고 덤프의 표로 바꾼다. 두 쪽에서 같은 결과가 나오면 된다. 덤프를 만든 뒤에 쓴 메모가 있으면 그만큼 차이가 난다.

```text
 count | max
-------+-----
     3 |   3
(1 row)
```

서비스를 `db` 하나만 띄웠으므로 8080 포트가 겹치지 않는다. 다 봤으면 연습용만 지운다.

```bash
docker compose -p memo-restore down
docker volume rm memo-restore_db-data
```

`down -v` 를 쓰면 한 줄로 끝나지만, 그때 `-p memo-restore` 를 빠뜨리면 운영 중인 볼륨이 지워진다. 볼륨은 이름을 적어 따로 지우는 편이 안전하다.

### 다른 서버에서 되살리기

서버를 잃었거나 옮길 때도 순서는 거의 같다.

1. Git 에서 `memo` 폴더를 받는다. `backup` 과 `secrets` 는 Git 에 올리지 않는 폴더이므로 `mkdir backup secrets` 로 만들고 `chmod 700 backup secrets` 를 친다
2. 보관해 둔 덤프를 `backup/memo.dump` 로 넣고, [실습 6장](/posts/docker-compose-stack/) 1절의 명령으로 `secrets/db_password.txt` 를 만든다. 덤프에는 비밀번호가 없으므로 새로 만든 값이어도 된다
3. `docker compose up -d --wait db` 로 데이터베이스만 띄운다
4. 3절의 명령 가운데 `cp`, `pg_restore`, `ANALYZE` 를 실행한다
5. `docker compose up -d --build --wait` 로 나머지를 띄운다

데이터베이스만 먼저 띄우는 것은 되돌리기 전에 앱이 빈 표에 메모를 쓰는 일을 막기 위해서다.

* * *

## 5. 볼륨 사본

### 멈춘 다음 묶기

볼륨을 임시 컨테이너에 붙이고 `tar` 로 묶는다. 데이터베이스는 먼저 멈춘다.

```bash
docker compose stop
docker run --rm -v memo_db-data:/data:ro -v ./backup:/backup alpine:3.25 \
  tar czf /backup/db-data.tar.gz -C /data .
docker compose up -d --wait
```

`-v` 를 두 번 적어 볼륨은 `/data` 에 읽기 전용으로, 호스트의 `backup` 폴더는 `/backup` 에 붙였다. 볼륨에는 PostgreSQL 이 쓰는 파일이 모두 들어 있어 사용자와 비밀번호, 인덱스까지 그대로 남는다. 크기도 그만큼 크다. 같은 메모 세 개가 덤프로는 2.6 KB, 볼륨 사본으로는 7 MB 쯤 된다.

### 볼륨 이름을 틀렸을 때

`docker run -v` 는 없는 이름을 적으면 그 이름으로 빈 볼륨을 만든다. `memo_db-data` 를 `db-data` 로 잘못 적어도 오류가 나지 않고, 볼륨만 하나 늘어난다.

```bash
docker run --rm -v db-data:/data:ro alpine:3.25 ls -A /data      # 빈 볼륨이라 아무것도 나오지 않는다
docker volume ls -q
```

```text
db-data
memo_db-data
```

첫 명령에서 아무것도 나오지 않았으면 방금 잘못 생긴 빈 볼륨이므로 `docker volume rm db-data` 로 지운다. 파일이 나왔으면 전부터 그 이름으로 쓰던 볼륨이므로 지우지 않는다.

이름을 이렇게 잘못 적은 채로 `tar` 를 돌리면 빈 폴더를 묶고 성공으로 끝난다. 묶기 전에 `docker volume ls -q` 로 이름을 보고, 묶은 뒤에 `ls -lh backup`(PowerShell 에서는 `ls backup`)으로 크기를 본다. 빈 볼륨을 묶은 파일은 100 바이트가 되지 않는다.

### 실행 중에 묶으면 안 되는 이유

PostgreSQL 은 변경 하나를 여러 파일에 나눠 적는다. `tar` 는 파일을 차례로 읽으므로, 읽는 동안 변경이 일어나면 먼저 읽은 파일에는 고치기 전의 내용이, 나중에 읽은 파일에는 고친 뒤의 내용이 담긴다. 서버가 메모리에만 두고 아직 파일에 적지 않은 변경도 있다.

![실행 중인 데이터베이스를 tar 로 묶을 때](/assets/img/posts/docker-volume-backup/fig3-live-copy.svg){: width="860"}
_그림 3. 파일마다 읽은 시각이 달라 서로 맞지 않는 사본이 된다. `tar` 는 내용이 맞는지 보지 않으므로 오류 없이 끝나도 사본이 온전하다는 뜻은 아니다._

이런 사본도 뜰 때가 있어서 문제를 알아채기 어렵다. 아무도 쓰지 않을 때 묶은 사본은 서버가 갑자기 꺼졌을 때처럼 변경 기록을 다시 적용한 다음 뜬다.

```text
LOG:  database system was interrupted; last known up at ...
LOG:  database system was not properly shut down; automatic recovery in progress
```

접속 여덟 개가 쉬지 않고 쓰는 동안 세 번 묶었을 때는 두 개가 이 과정을 거쳐 떴고, 하나는 아래 오류를 내며 뜨지 않았다. 뜨지 않은 사본을 묶을 때도 `tar` 는 성공으로 끝났다. 이 시험에서는 변경 기록을 자주 정리하도록 `max_wal_size` 를 32 MB, `checkpoint_timeout` 을 30초로 줄여 문제가 드러나기 쉽게 했다.

```text
LOG:  invalid checkpoint record
PANIC:  could not locate a valid checkpoint record at 0/5902FF8
```

PostgreSQL 문서도 파일로 백업하려면 서버를 꺼야 한다고 적고 있다. 멈출 수 없는 데이터베이스의 파일을 복사해야 하면 그 용도로 만든 `pg_basebackup` 을 쓴다.

### 되돌리기

> 아래 명령은 지금 쓰는 `memo_db-data` 볼륨을 지우고 사본으로 바꾼다. 사본을 만든 뒤에 쓴 메모는 없어진다. 지금 남아 있는 것도 필요할 수 있으면 먼저 위의 명령으로 이름이 다른 사본을 하나 더 만든다.
{: .prompt-warning }

볼륨을 지우고 나면 이 사본밖에 남지 않으므로, 사본이 끝까지 읽히고 데이터가 들어 있는지부터 본다.

```bash
docker run --rm -v ./backup:/backup:ro alpine:3.25 \
  sh -c 'tar tzf /backup/db-data.tar.gz > /tmp/list && grep docker/PG_VERSION /tmp/list'
```

```text
./18/docker/PG_VERSION
```

이 줄이 나오면 되돌린다. 아무것도 나오지 않거나 오류가 나오면 쓸 수 없는 사본이므로 볼륨을 지우지 않는다.

```bash
docker compose down
docker volume rm memo_db-data
docker compose create db               # 빈 볼륨과 컨테이너를 만들고 시작하지는 않는다
docker run --rm -v memo_db-data:/data -v ./backup:/backup:ro alpine:3.25 \
  tar xzf /backup/db-data.tar.gz -C /data
docker compose up -d --wait
```

- 사본은 PostgreSQL 의 주 버전과 CPU 종류, 이미지의 계열이 모두 같은 곳에서만 쓴다. `postgres:18-alpine` 으로 만든 사본을 Debian 계열인 `postgres:18` 로 열면 글자를 정렬하는 순서가 달라져, 글자 열에 만든 인덱스가 틀린 결과를 낼 수 있다. Apple silicon Mac 에서 amd64 서버로 옮기거나 이미지의 계열을 바꿀 때는 덤프를 쓴다
- 비밀번호도 사본을 만든 때의 것으로 돌아간다. 그 뒤에 바꿨다면 그때의 비밀값 파일로 되돌려야 앱이 접속한다
- 빈 볼륨은 `docker volume create` 로 만들지 않고 Compose 가 만들게 한다. 손으로 만들면 Compose 가 자기가 만든 볼륨이 아니라는 경고를 내고, `down -v` 로도 지우지 않는다

* * *

## 6. 정해진 시각에 돌리기와 보관

### 백업 스크립트

2절의 명령을 `memo/backup.sh` 로 묶는다. 셸 스크립트이므로 Windows 에서는 WSL 의 셸에서 실행한다.

```bash
#!/bin/sh
set -eu
cd "$(dirname "$0")"
mkdir -p backup && chmod 700 backup
out=backup/memo-$(date +%Y%m%d-%H%M%S).dump
trap 'rm -f "$out.tmp"' EXIT

docker compose exec -T db pg_dump -U memo -d memo -Fc -f /tmp/memo.dump
docker compose cp db:/tmp/memo.dump "$out.tmp"
docker compose exec -T db rm /tmp/memo.dump
docker compose exec -T db pg_restore -f /dev/null < "$out.tmp"
mv "$out.tmp" "$out"

find backup -name 'memo-*.dump' -mtime +14 -delete
echo "$out"
```

- `set -eu` 를 적으면 명령 하나가 실패했을 때 거기서 멈춘다. 옛 덤프를 지우는 줄이 맨 뒤에 있으므로, 새 덤프를 만들지 못한 날에는 옛 덤프도 지워지지 않는다
- 덤프는 `.tmp` 로 받아 끝까지 읽어 본 다음 이름을 바꾼다. 도중에 끊긴 파일이 백업으로 남지 않게 하려는 것이다. 어디서 실패하든 `trap` 줄이 `.tmp` 를 지우고 끝난다
- `pg_restore -f /dev/null` 은 덤프를 SQL 로 풀어서 버린다. 끝이 잘린 파일이면 여기서 실패한다. `--list` 는 앞에 적힌 목록만 읽으므로 잘린 파일도 통과시킨다
- `-T` 는 터미널을 붙이지 않는다는 뜻이다. 예약 작업처럼 터미널이 없는 곳에서 쓴다
- `-mtime +14` 는 만든 지 15일이 지난 파일이다. 보관할 날수에 맞춰 바꾼다

```bash
chmod +x backup.sh
./backup.sh                            # backup/memo-20261225-055836.dump
```

### 예약

Linux 서버에서는 cron 에 등록한다. `crontab -e` 로 열어 한 줄을 더한다. `/srv/memo` 는 폴더가 있는 자리로 바꾼다.

```text
0 3 * * * /srv/memo/backup.sh >> /srv/memo/backup.log 2>&1
```

매일 새벽 3시에 돌고 결과와 오류는 `backup.log` 에 쌓인다. cron 에 등록한 사용자가 `docker` 명령을 쓸 수 있어야 한다. docker 그룹에 넣는 방법은 [실습 2장](/posts/docker-engine-install/)에 있다. Compose 에도 정해진 시각에 컨테이너를 돌리는 `jobs` 가 있지만 아직 실험 기능이고 엔진의 확장을 따로 켜야 한다.

### 보관

- 덤프를 같은 서버에만 두면 디스크가 고장 났을 때 원본과 함께 잃는다. 다른 기계에도 복사한다
- 예약 작업은 실패해도 화면에 아무것도 나오지 않는다. `find backup -name 'memo-*.dump' -mtime -1` 은 만든 지 하루가 안 된 덤프를 찾는다. 아무것도 나오지 않으면 `backup.log` 를 본다
- 하루에 한 번 덤프하면 마지막 덤프 뒤에 쓴 것은 되살리지 못한다. 하루치도 잃으면 안 되거나 덤프가 오래 걸릴 만큼 데이터가 크면, 변경 기록을 계속 모아 두는 연속 아카이빙(continuous archiving)을 쓴다. PostgreSQL 문서도 단순한 경우가 아니면 `pg_dump` 가 운영 데이터베이스의 정기 백업에 맞지 않는다고 적고 있다

* * *

## 7. PostgreSQL 주 버전 올리기

### 부 버전과 주 버전

`18.7` 에서 앞의 18 이 주 버전(major version), 뒤의 7 이 부 버전(minor version)이다. 부 버전은 데이터를 저장하는 형식이 같아서 새 이미지로 다시 띄우면 된다. 따로 해야 할 일이 적혀 있는지 릴리스 노트만 먼저 읽는다. `postgres:18-alpine` 은 18 의 최신 부 버전으로 옮겨 가는 태그라 `compose.yaml` 을 고칠 필요가 없다.

```bash
docker compose pull db
docker compose up -d --wait
```

주 버전이 바뀌면 형식이 달라져 새 서버가 옛 데이터 폴더를 열지 못한다. 태그만 `postgres:19-alpine` 으로 바꾸면 데이터베이스가 뜨지 않는다. 이미지의 시작 스크립트가 볼륨에서 다른 버전의 데이터를 발견하고 오류를 내며 멈추기 때문이다. 옛 데이터는 건드리지 않으므로 태그를 되돌리면 다시 뜬다.

PostgreSQL 문서에 나온 방법은 셋이다. 덤프와 복구, 데이터 폴더를 바꿔 주는 `pg_upgrade`, 새 서버로 복제하다가 옮겨 가는 논리 복제(logical replication)다. `pg_upgrade` 는 두 버전의 프로그램이 함께 있어야 하는데 공식 이미지에는 한 버전만 들어 있다. 데이터가 작으면 덤프와 복구가 가장 간단하므로 여기서는 이 방법으로 18 에서 19 로 옮긴다. 중간 버전을 건너뛰어도 되지만, 바뀐 동작은 사이에 있는 주 버전의 릴리스 노트까지 읽어야 알 수 있다.

### 연습용 프로젝트에서 먼저 해 보기

이미지만 바꾼 파일을 `compose.19.yaml` 로 하나 둔다.

```text
services:
  db:
    image: postgres:19-alpine
```

```bash
docker compose -p memo-restore -f compose.yaml -f compose.19.yaml up -d --wait db
```

`-f` 로 파일을 둘 적으면 뒤의 파일이 앞의 설정을 덮는다. 19 로 뜬 빈 데이터베이스에 4절의 `cp` 부터 똑같이 하고, 앱이 쓰는 질의도 몇 개 실행해 본다. 문제가 없으면 연습용을 지우고 실제로 옮긴다.

### 옮기기

```bash
docker compose stop web app                    # 여기서부터 새 메모가 들어오지 않는다
docker compose exec db pg_dump -U memo -d memo -Fc -f /tmp/memo.dump
docker compose cp db:/tmp/memo.dump backup/before-19.dump
docker compose down
```

`compose.yaml` 에서 이미지와 볼륨 이름을 바꾼다. 고칠 곳은 세 줄이다.

```text
  db:
    image: postgres:19-alpine
    ...
    volumes:
      - db-data-19:/var/lib/postgresql
...
volumes:
  db-data-19:
```

```bash
docker compose up -d --wait db                 # 빈 볼륨에 19 로 새 데이터베이스를 만든다
docker compose cp backup/before-19.dump db:/tmp/memo.dump
docker compose exec db pg_restore -U memo -d memo \
  --clean --if-exists --single-transaction /tmp/memo.dump
docker compose exec db psql -U memo -d memo -c 'ANALYZE'
docker compose exec db rm /tmp/memo.dump
docker compose up -d --wait
curl http://127.0.0.1:8080/
```

볼륨 이름을 바꾼 것은 옛 볼륨 `memo_db-data` 를 그대로 남겨 두려는 것이다. 문제가 생기면 `compose.yaml` 을 되돌리고 `docker compose up -d --wait` 를 치면 18 로 돌아간다. 다만 19 로 옮긴 뒤에 쓴 메모는 옛 볼륨에 없다. 며칠 써 보고 이상이 없으면 `docker volume rm memo_db-data` 로 지운다.

PostgreSQL 문서는 새 버전의 `pg_dump` 로 덤프하기를 권한다. 옛 버전으로 만든 덤프도 새 버전에 들어가므로, 여기서는 떠 있는 컨테이너에 든 것을 썼다.

### PostgreSQL 17 이하에서 옮길 때

공식 이미지는 18 부터 데이터가 놓이는 폴더와 볼륨을 붙이는 자리가 바뀌었다.

| 이미지 | 데이터 폴더 | 볼륨을 붙이는 자리 |
| :--- | :--- | :--- |
| 17 이하 | `/var/lib/postgresql/data` | `/var/lib/postgresql/data` |
| 18 | `/var/lib/postgresql/18/docker` | `/var/lib/postgresql` |
| 19 | `/var/lib/postgresql/19/docker` | `/var/lib/postgresql` |

순서는 위와 같고, 새 볼륨을 붙이는 자리만 `/var/lib/postgresql` 로 바꿔 적는다. 덤프는 옛 버전이 떠 있을 때 만들어야 한다. 이미 태그를 18 로 올려 뜨지 않는 상태라면 이미지와 볼륨 자리를 원래대로 되돌려 띄운 다음 덤프한다. 원래 버전이 기억나지 않으면 볼륨에 적힌 번호를 읽는다.

```bash
docker run --rm -v <볼륨 이름>:/data:ro alpine:3.25 cat /data/PG_VERSION
```

PostgreSQL 은 주 버전마다 5년 동안 수정 버전을 낸다. 14 는 2026년 11월에 지원이 끝났으므로 14 이하를 쓰고 있다면 옮길 계획을 세운다.

* * *

## 8. 정리

| 질문 | 답 |
| :--- | :--- |
| 볼륨이 있으면 백업은 없어도 되는가 | 볼륨은 원본이다. 디스크 고장이나 잘못 친 명령에 함께 없어지므로 바깥에 사본을 둔다 |
| 데이터베이스를 켜 둔 채로 백업하려면 | `pg_dump` 로 덤프를 만든다. 시작한 순간의 내용이 그대로 담긴다 |
| 덤프는 어떻게 되돌리는가 | 앱을 멈추고 `pg_restore --clean --if-exists --single-transaction` 으로 넣은 다음 `ANALYZE` 를 실행한다 |
| 덤프를 쓸 수 있는지 알려면 | `-p` 로 이름을 바꾼 프로젝트에 되돌려 행 수를 견준다. 운영 중인 볼륨은 건드리지 않는다 |
| 볼륨을 통째로 묶어도 되는가 | 데이터베이스를 멈춘 다음에 묶는다. 켜 둔 채로 묶으면 뜨지 않는 사본이 나올 수 있다 |
| 매일 돌리는 백업에서 챙길 것은 | 끝까지 읽히는 파일인지 보고, 옛 파일은 맨 뒤에 지우고, 다른 기계에 복사한다 |
| PostgreSQL 태그만 올렸는데 뜨지 않으면 | 태그를 되돌려 덤프하고, 새 버전과 새 볼륨으로 띄워 복구한다 |

## 참고 자료

- PostgreSQL, [*pg_dump*](https://www.postgresql.org/docs/current/app-pgdump.html), [*SQL Dump*](https://www.postgresql.org/docs/current/backup-dump.html) — 일관된 사본, 담기지 않는 것, 복구 뒤의 `ANALYZE`, 정기 백업에 쓸 때의 한계
- PostgreSQL, [*pg_restore*](https://www.postgresql.org/docs/current/app-pgrestore.html), [*pg_dumpall*](https://www.postgresql.org/docs/current/app-pg-dumpall.html) — 복구 옵션, 사용자 정보만 덤프하는 방법
- PostgreSQL, [*File System Level Backup*](https://www.postgresql.org/docs/current/backup-file.html), [*pg_basebackup*](https://www.postgresql.org/docs/current/app-pgbasebackup.html), [*Continuous Archiving and Point-in-Time Recovery*](https://www.postgresql.org/docs/current/continuous-archiving.html) — 서버를 꺼야 하는 이유, 켜 둔 채로 복사하는 도구, 변경 기록 보관
- PostgreSQL, [*Upgrading a PostgreSQL Cluster*](https://www.postgresql.org/docs/current/upgrading.html), [*Versioning Policy*](https://www.postgresql.org/support/versioning/) — 주 버전과 부 버전, 옮기는 방법, 지원 기간
- Docker Official Images, [*postgres*](https://hub.docker.com/_/postgres), [*docker-library/postgres*](https://github.com/docker-library/postgres) — 버전마다의 데이터 폴더와 볼륨 자리, 다른 버전의 데이터를 발견했을 때의 동작
- Docker, [*docker compose cp*](https://docs.docker.com/reference/cli/docker/compose/cp/), [*Specify a project name*](https://docs.docker.com/compose/how-tos/project-name/), [*Jobs*](https://docs.docker.com/reference/compose-file/jobs/) — 파일 꺼내기, 프로젝트 이름, 실험 기능인 `jobs`
- Docker, [*Volumes*](https://docs.docker.com/engine/storage/volumes/) — 임시 컨테이너로 볼륨을 백업하고 되돌리는 방법
