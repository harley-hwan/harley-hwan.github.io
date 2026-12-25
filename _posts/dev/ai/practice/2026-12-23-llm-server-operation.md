---
title: "(AI 실습) 4. Local LLM 서버 운영 — 지표, 학습 전환, 백업, 장애 대응, 갱신"
description: "Local LLM 서버를 연 뒤에 계속 해야 하는 일을 정리한다 — vLLM 지표를 읽고 병목을 구분하는 방법, 같은 GPU 를 추론과 학습에 번갈아 쓰는 절차와 스크립트, 사고마다 남는 사본이 다른 백업과 용량 계산, 되돌려 보는 연습, 장애가 났을 때 첫 5분에 볼 것과 하지 말 것, 예비 모델로 넘기는 조건, 새 버전으로 바꾸는 순서, 소음과 발열까지."
date: 2026-12-23 10:00:00 +0900
slug: 'llm-server-operation'
categories: [Dev, AI]
series: ai-practice
series_order: 4
tags: [ai, ai-practice, llm, local-llm, on-premise, vllm, monitoring, prometheus, backup, disaster-recovery, fine-tuning, systemd]
---

이번 장에서는 Local LLM 서버를 연 뒤에 계속 해야 하는 일을 다루겠다. 상태를 보는 지표, 같은 GPU 로 추론과 학습을 번갈아 하는 절차, 백업과 복구, 장애 대응, 새 버전으로 바꾸는 순서를 정리해 두었다. 서버는 RTX A6000 네 장에 vLLM 을 띄우고 Nginx 뒤에 Open WebUI 와 LiteLLM 을 둔 구성이며, 서비스 이름과 폴더는 [실습 2장](/posts/llm-server-build/)에서 만든 것을 그대로 쓴다.

* * *

## 1. 지표

### vLLM 이 알려 주는 것

vLLM 은 `/metrics` 로 Prometheus 형식의 지표를 낸다. 종류가 많지만 평소에는 다섯 개만 봐도 서버가 바쁜지, 무엇이 모자라는지 알 수 있다.

| 지표 | 뜻 | 살펴볼 때 |
| :--- | :--- | :--- |
| `vllm:num_requests_waiting` | 엔진 안에서 차례를 기다리는 요청 수 | 5분 넘게 0 으로 돌아오지 않는다 |
| `vllm:kv_cache_usage_perc` | KV 캐시 사용률. 1 이 100 % 다 | 0.9 위에 머문다 |
| `vllm:num_preemptions` | 자리가 모자라 처리하던 요청을 밀어낸 횟수 | 계속 늘어난다 |
| `vllm:time_to_first_token_seconds` | 첫 토큰까지의 시간 | 95번째 백분위가 10초를 넘는다 |
| `vllm:inter_token_latency_seconds` | 답이 나오는 동안의 토큰 간격 | 답이 읽는 속도보다 느리게 나온다 |

기준 값은 출발점이다. 처음 몇 주의 값을 모아 이 서버의 평소 범위를 알고 나서 고친다.

Prometheus 는 정해진 간격으로 지표를 읽어 저장하고, 아래와 같은 식으로 계산해 보여 주는 서버다. vLLM 의 8000번 포트는 서버 밖에서 닿지 않으므로, Prometheus 를 같은 서버에 컨테이너로 띄워 `llm` 네트워크에 넣고 `vllm-main:8000` 을 읽게 한다. 세는 값(counter)은 이름 뒤에 `_total` 이 붙어 나온다.

```text
# 첫 토큰 시간의 95번째 백분위
histogram_quantile(0.95, sum by (le) (rate(vllm:time_to_first_token_seconds_bucket[5m])))

# 10분 동안 밀려난 횟수
increase(vllm:num_preemptions_total[10m])

# 앞부분 캐시 적중률 (토큰 기준)
rate(vllm:prefix_cache_hits_total[5m]) / rate(vllm:prefix_cache_queries_total[5m])
```

### 병목 구분

지표 하나로는 원인이 나오지 않는다. 대기 수와 KV 캐시 사용률을 함께 보면 고칠 곳이 갈린다.

| 보이는 것 | 원인 | 먼저 해 볼 것 |
| :--- | :--- | :--- |
| 대기가 있고 KV 캐시가 차 있다 | 긴 요청이 자리를 채웠다 | 요청 길이와 한 사람 몫을 줄인다 |
| 대기가 있는데 KV 캐시는 비어 있다 | 동시 처리 수 한도에 먼저 걸렸다 | `--max-num-seqs` 를 늘려 보고 토큰 간격이 느려지는지 본다 |
| 대기가 없는데 첫 토큰이 늦다 | 입력이 길어, 답을 만들기 전에 입력 전체를 계산하는 단계(프리필, prefill)가 오래 걸리거나 앞단에서 늦어진다 | 입력 길이와 앞부분 캐시 적중률을 보고, vLLM 을 직접 불러 시간을 비교한다 |
| 첫 토큰은 빠른데 답이 느리다 | 동시에 도는 요청이 많거나 GPU 클럭이 내려갔다 | `nvidia-smi -q -d PERFORMANCE` 에서 클럭을 제한한 이유를 본다 |
| 밀려나는 횟수가 늘어난다 | KV 캐시보다 많은 요청을 받아들였다 | 동시 처리 수를 줄인다. 밀려난 요청은 처음부터 다시 계산한다 |

GPU 온도와 전력, 메모리 오류는 DCGM Exporter 로 모은다. SGLang 은 `--enable-metrics` 를 켜야 지표가 나온다. 디스크 사용량과 인증서 만료일도 같은 화면에 둔다. 둘 다 며칠 전에 알 수 있는데 놓치면 서비스가 통째로 멈춘다.

`/health` 는 프로세스가 살아 있다는 뜻일 뿐이다. 몇 분마다 짧은 질문을 하나 보내 답이 맞는지 보는 확인을 따로 둔다. 이 요청은 Nginx 와 LiteLLM 을 거치게 해서 사용자와 같은 경로를 시험한다.

* * *

## 2. 추론과 학습 바꾸기

### 순서

파인튜닝도 같은 서버에서 한다면 GPU 를 번갈아 써야 한다. vLLM 이 KV 캐시로 GPU 메모리를 미리 잡아 두므로 추론을 켠 채로는 학습을 시작할 수 없다. 추론 서비스를 그냥 끄면 받고 있던 답이 끊기고, 학습 중에 서버가 재부팅되면 추론이 먼저 떠서 GPU 를 차지한다. 그래서 순서를 정해 둔다.

![추론과 학습을 바꾸는 순서](/assets/img/posts/llm-server-operation/fig1-mode-switch.svg){: width="860"}
_그림 1. 끄기 전에 새 요청부터 막고, 켠 뒤에는 답을 확인하고 나서 연다. 처리 중인 답이 끝나지 않으면 학습으로 넘어가지 않고 원래대로 되돌린다._

### 설정

새 요청을 막는 일은 Nginx 가 맡는다. 파일 하나가 있으면 503 과 안내문을 돌려준다.

```text
# /etc/nginx/conf.d/llm.conf 의 server 블록 안, location 들보다 앞
if (-f /etc/nginx/llm-closed) { return 503; }
error_page 503 @closed;
location @closed {
    default_type text/plain;
    charset utf-8;
    add_header Retry-After 600 always;
    return 503 "GPU 학습 중이라 잠시 닫았다. 끝나면 다시 연다.\n";
}
```

학습 중에 재부팅돼도 추론이 뜨지 않게, vLLM 서비스 파일 세 개의 `[Unit]` 에 조건을 한 줄씩 넣는다. 파일이 있으면 systemd 는 서비스를 실패로 처리하지 않고 건너뛴다.

```text
# vllm-main, vllm-embed, vllm-rerank 의 .container 파일
[Unit]
ConditionPathExists=!/var/lib/llm/no-serve
```

두 설정은 다시 읽혀야 적용된다.

```bash
sudo nginx -t && sudo systemctl reload nginx
sudo systemctl daemon-reload
```

### 스크립트

순서를 손으로 하면 언젠가 한 단계를 빠뜨리므로 스크립트로 묶는다.

```bash
#!/bin/bash
# /usr/local/sbin/llm-mode  train | serve
set -euo pipefail
CLOSED=/etc/nginx/llm-closed NOSERVE=/var/lib/llm/no-serve GPUS=4
UNITS="vllm-embed vllm-rerank vllm-main"

die() { echo "[중단] $*" >&2; exit 1; }
left() {   # 처리 중이거나 기다리는 요청 수. 지표를 못 읽으면 실패한다
  curl -sf -m 5 http://127.0.0.1:8000/metrics |
    awk '/^vllm:num_requests_(running|waiting)[{ ]/ {s += $NF; n++} END {if (!n) exit 1; print int(s)}'
}
gpus_empty() {
  local used; used=$(nvidia-smi --query-gpu=memory.used --format=csv,noheader,nounits) || return 1
  awk -v want="$GPUS" 'NF {n++} $1 > 1000 {bad = 1} END {exit bad || n != want}' <<< "$used"
}
wait_for() {   # wait_for <초> <명령>
  local end=$((SECONDS + $1)); shift
  until "$@"; do ((SECONDS < end)) || return 1; sleep 5; done
}
idle() { [ "$(left)" = 0 ]; }

case "${1:-}" in
train)
  touch "$CLOSED"
  if systemctl is-active --quiet vllm-main; then   # 이미 꺼져 있으면 기다릴 요청이 없다
    wait_for 600 idle || { rm -f "$CLOSED"; die "10분 안에 처리 중인 요청이 0 이 되지 않아 다시 열었다"; }
  fi
  mkdir -p "${NOSERVE%/*}"; touch "$NOSERVE"
  systemctl stop $UNITS
  wait_for 60 gpus_empty || die "GPU 를 쓰는 프로세스가 남아 있다. nvidia-smi 로 확인한다"
  echo "학습을 시작해도 된다. 사용자에게는 닫혀 있다" ;;
serve)
  gpus_empty || die "학습이 아직 GPU 를 쓰고 있다"
  rm -f "$NOSERVE"
  systemctl start vllm-main
  systemctl start vllm-embed vllm-rerank
  echo "추론을 켰다. 짧은 질문으로 답을 확인한 뒤 $CLOSED 를 지운다" ;;
*) echo "사용법: llm-mode train | serve" >&2; exit 2 ;;
esac
```

확인하지 못한 것을 괜찮다고 넘기지 않게 짰다. 지표를 읽지 못하면 요청이 0 건인 것으로 보지 않고, `nvidia-smi` 가 GPU 를 네 장 다 보여 주지 않아도 비었다고 보지 않는다. `serve` 가 끝나도 사용자에게는 닫혀 있다. 관리자가 서버 안에서 vLLM 에 직접 질문해 답이 맞는지 본 다음 `llm-closed` 를 지운다.

파인튜닝이 필요한 경우와 방법의 선택은 [이론 5장](/posts/llm-integration/) 4절에 있다.

* * *

## 3. 백업

### 사본을 두는 곳

백업은 사본의 수보다 어떤 사고에서 살아남는지가 중요하다. 디스크를 두 장으로 묶는 미러링(RAID 1)은 디스크 고장에는 서비스를 이어 주지만, 파일을 지우면 두 장에서 함께 지워진다.

![사고마다 남는 사본](/assets/img/posts/llm-server-operation/fig2-backup-copies.svg){: width="860"}
_그림 2. 서버가 쓰기 권한을 가진 곳은 침입자도 지울 수 있다. 네 가지 사고를 모두 견디는 것은 서버에서 떼어 다른 장소에 둔 사본뿐이다._

침입자는 관리자 권한을 얻으면 백업부터 지우는 경우가 많다. 서버가 NAS 에 밀어 넣는 대신 NAS 가 서버에서 가져가게 하면 서버에 NAS 의 쓰기 권한이 없어도 된다. 여기에 한 달에 한 번은 외장 디스크에 복사해 떼어 놓는다.

### 대상

자산마다 잃었을 때 되찾는 방법이 다르므로 주기도 다르게 잡는다.

| 자산 | 주기와 보관 | 방법 |
| :--- | :--- | :--- |
| 설정 (`/etc/llm`, `/etc/containers/systemd`, `/etc/nginx/conf.d`)과 이 글에서 만드는 `llm-mode`, `gpu-power-limit.service` | 매일, 14일과 월별 6개 | 파일 복사. 키가 든 `.env` 는 뺀다 |
| 대화 기록과 벡터 DB (`/data/webui`) | 매일, 14일 | 서비스를 잠깐 멈추고 복사 |
| LiteLLM 데이터베이스 | 매일, 14일 | `pg_dump` |
| 학습 자료, 체크포인트 | 매일, 바뀐 것만 | 파일 복사와 해시 |
| 모델, 컨테이너 이미지 | 반입할 때 한 번 | 반입한 매체와 해시를 보관한다 |
| API 키, 인증서 개인키 | 백업하지 않는다 | 잃으면 새로 만들어 배포한다. `LITELLM_SALT_KEY` 는 예외다 |

키를 백업에 넣으면 백업 매체를 잃어버렸을 때 서버 키까지 함께 샌다. 대신 어떤 키가 어디에 쓰이는지 목록만 남겨 둔다. `LITELLM_SALT_KEY` 만은 새로 만들어 대신할 수 없다. LiteLLM 관리 화면에서 모델을 등록했다면 모델 접속 키가 이 값으로 암호화돼 데이터베이스에 들어 있어서, 값을 잃으면 데이터베이스를 되돌려도 그 키를 읽지 못한다. 이 값은 백업 매체와 다른 곳에 따로 보관한다.

실행 중인 데이터베이스 파일을 그대로 복사하면 쓰는 도중의 상태가 섞여 복구할 때 열리지 않을 수 있다. Open WebUI 는 대화 기록과 벡터 DB 가 한 폴더에 있으므로 잠깐 멈추고 폴더째 복사한다.

```bash
D=$(date +%F-%H%M)      # 같은 이름의 폴더가 있으면 cp 가 그 안에 복사하므로 시각까지 적는다
sudo systemctl stop open-webui
sudo cp -a --reflink=auto /data/webui "/data/backup/webui-$D"
sudo systemctl start open-webui

sudo sh -c "podman exec litellm-db pg_dump -U litellm -Fc litellm > /data/backup/litellm-$D.dump" ||
  echo "pg_dump 가 실패했다. litellm-$D.dump 는 버린다" >&2
```

`--reflink=auto` 는 XFS 에서 데이터 블록을 복사하지 않고 공유하므로 폴더가 커도 금방 끝난다. 이렇게 만든 사본을 NAS 가 가져간다.

### 용량

필요한 용량은 지금 크기에 보관하는 동안 바뀌는 양을 더하고, 디스크를 80 % 까지만 쓴다고 보고 나눈다. 아래는 크기를 가정해 계산한 예다. NAS 가 스냅숏이나 중복 제거로 바뀐 부분만 저장한다고 보았다.

| 자산 | 지금 크기 | 바뀌는 양과 보관 | 더해지는 양 |
| :--- | ---: | :--- | ---: |
| 모델, 이미지 | 90 GB | 한 벌 | 0 |
| 대화 기록과 벡터 DB | 20 GB | 하루 0.5 GB, 14일 | 6.5 GB |
| 학습 자료 | 500 GB | 하루 5 GB, 14일 | 65 GB |
| 체크포인트 | 100 GB | 바꿀 때 50 GB, 3세대 | 100 GB |
| 설정 | 0.2 GB | 통째로 20벌 | 4 GB |

합치면 710 GB 에 175.5 GB 를 더한 885.5 GB 이고, 0.8 로 나누면 약 1.1 TB 다. NAS 가 날짜별 폴더를 통째로 쌓으면 대화 기록만 14벌에 280 GB 라 약 1.4 TB 로 늘어난다. 어느 쪽이든 2 TB 디스크면 들어간다. 첫 복사는 초당 120 MB 인 외장 하드디스크로 1.6시간, 초당 400 MB 인 SSD 로 30분이 걸린다. 다시 읽어 해시까지 확인하면 두 배로 잡는다.

* * *

## 4. 복구 연습

백업 작업이 성공했다는 로그는 파일을 썼다는 뜻이다. 되돌릴 수 있는지는 되돌려 봐야 안다. 운영 서버가 아닌 다른 PC 나 가상 머신에서 해 본다.

| 연습 | 확인할 것 | 주기 |
| :--- | :--- | :--- |
| 설정 파일 하나 되돌리기 | 원하는 날짜의 파일을 5분 안에 찾는다 | 매달 |
| 대화 기록 되돌리기 | 다른 PC 의 Open WebUI 에서 옛 대화가 열린다 | 분기 |
| LiteLLM 데이터베이스 되돌리기 | `pg_restore` 가 오류 없이 끝나고 키 목록이 나온다 | 분기 |
| 떼어 둔 매체 읽기 | 매체의 해시가 전부 맞는다 | 분기 |
| 빈 서버에서 전체 설치 | 백업과 문서만으로 답이 나오기까지 걸린 시간 | 해마다 |

모델과 이미지 90 GB 는 초당 120 MB 로 읽으면 12.5분이면 돌아온다. 전체 복구에서 오래 걸리는 것은 파일 복사가 아니라 운영체제 설치와 드라이버, 빠뜨린 설정을 찾는 일이다. 그래서 연습할 때 막힌 곳을 설치 문서에 바로 적어 넣는다.

옛 데이터베이스를 되돌리면 그 뒤에 막은 키와 계정이 다시 살아난다. 막은 날짜와 대상을 데이터베이스 밖에 따로 적어 두고, 복구한 다음 서비스를 열기 전에 목록대로 다시 막는다.

* * *

## 5. 장애 대응

### 첫 5분

원인을 추측하기 전에 어디까지 살아 있는지부터 본다. 사용자 쪽에서 GPU 쪽으로 한 층씩 내려간다.

| 순서 | 볼 것 | 알 수 있는 것 |
| ---: | :--- | :--- |
| 1 | 화면과 API 중 어느 쪽이 안 되는가, 한 사람인가 모두인가 | 한쪽만이면 그 서비스, 한 사람만이면 계정이나 한도 문제다 |
| 2 | `curl http://127.0.0.1:8000/health` 와 짧은 질문 | 여기서 답이 오면 vLLM 은 정상이고 앞단이 문제다 |
| 3 | `systemctl status vllm-main`, `journalctl -u vllm-main -n 100` | 서비스가 죽었는지, 다시 뜨는 중인지 |
| 4 | `nvidia-smi`, `journalctl -k -g xid` | GPU 가 네 장 다 보이는지, 드라이버가 남긴 오류 번호(Xid) |
| 5 | `df -h /data /`, 최근에 바꾼 것 | 디스크가 찼는지, 갱신이나 설정 변경 직후인지 |

급할 때 하기 쉬운데 일을 키우는 것이 있다.

- 상태를 적어 두기 전에 재부팅하지 않는다. GPU 상태와 메모리에만 있던 정보가 사라져 같은 장애가 다시 나도 원인을 모른다. 2~4번의 출력을 파일로 남기고 재부팅한다
- 당장 쓰게 해 달라는 요청에 8000번 포트를 밖으로 열지 않는다. 임시로 연 포트는 잊히기 쉽다
- 떼어 둔 백업을 고장 난 서버에 바로 꽂지 않는다. 원인이 디스크 컨트롤러나 침입자라면 마지막 사본까지 잃는다. 다른 PC 에서 먼저 한 벌 더 복사한다

### 예비 모델로 넘기는 조건

다른 GPU 서버에 작은 모델을 띄워 두었다면 LiteLLM 의 `fallbacks` 로 장애 때 요청을 넘길 수 있다. 다만 오류마다 넘겨도 되는지가 다른데, 상태 코드를 골라 넘기는 설정은 LiteLLM 문서에 없다. 키 전체에 건 한도를 넘은 429 는 그대로 거절되지만, 입력이 너무 긴 400 은 예비 모델로 넘어갈 수 있다. 아래처럼 나누려면 요청을 보내는 프로그램에서 오류를 보고 예비 모델을 부른다.

| 상황 | 넘기는가 | 이유 |
| :--- | :--- | :--- |
| 연결 거부, 연결 시간 초과가 연달아 난다 | 넘긴다 | 서버가 죽었다 |
| 400, 401, 413 | 넘기지 않는다 | 요청이 잘못됐으므로 다른 모델에서도 실패한다 |
| 429 | 넘기지 않는다 | 한도를 건 뜻이 없어진다 |
| 503 점검 안내 | 넘기지 않는다 | 일부러 닫은 것이다. 작은 예비 서버로 모든 요청이 몰린다 |
| 답이 나오다가 끊겼다 | 넘기지 않는다 | 두 모델의 답이 한 문장 안에서 섞인다. 오류로 끝내고 다시 묻게 한다 |

일반 대화만 넘기고, 도구를 부르거나 문서를 만드는 작업은 넘기지 않는다. 이런 작업에 쓰는 키에는 metadata 에 `disable_fallbacks: true` 를 넣는다. 작은 모델이 도구 인자를 틀리게 채우면 결과물이 조용히 나빠진다. 화면에는 예비 모델이 답했다는 표시를 남긴다.

### 침입이 의심될 때

고장과는 순서가 다르다. 네트워크 선을 뽑고 전원은 그대로 둔다. 전원을 끄면 메모리에 남은 흔적이 사라진다. 백업 매체가 연결돼 있으면 떼고, 디스크를 복제해 증거를 남긴 다음 보안 담당자에게 알린다. 복구는 침입 시점보다 앞선 백업으로 하고, 서버에 있던 키와 인증서는 새지 않았다고 확신할 수 없으므로 전부 새로 발급한다.

* * *

## 6. 갱신

vLLM 과 모델은 몇 주마다 새 버전이 나온다. 최신을 따라가기보다 필요한 변화가 있을 때 묶어서 바꾼다.

1. 바꾸기 전에 지금 버전으로 평가 세트와 벤치마크를 돌려 결과를 저장한다. 비교할 기준이 없으면 나빠진 것을 알 수 없다
2. 새 이미지와 모델을 반입해 해시를 확인한다. 절차는 [이론 8장](/posts/ax-air-gapped/) 5절에 있다
3. 사용자가 적은 시간에 메인 모델을 GPU 두 장으로 줄이고, 나머지 두 장에 새 버전을 띄운다. 이 배치는 [실습 1장](/posts/llm-server-design/) 5절의 C 구성이다
4. 같은 평가 세트와 벤치마크를 돌려 답의 품질, 첫 토큰 시간, 도구 호출이 나빠지지 않았는지 본다
5. 서비스 파일의 `Image=` 나 모델 경로를 바꿔 다시 띄운다. 이전 이미지와 모델 폴더는 한 달쯤 남겨 두면 값만 되돌려 바로 돌아갈 수 있다

운영체제를 갱신할 때는 커널과 GPU 드라이버를 함께 바꾸고 서빙 엔진은 따로 바꾼다. 한꺼번에 바꾸면 문제가 생겼을 때 어느 쪽인지 나눌 수 없다. 재부팅한 뒤에는 `nvidia-smi` 와 컨테이너 안의 GPU 를 확인하고 나서 서비스를 연다.

Qwen4-35B-A3B 처럼 아직 Ampere 지원이 확인되지 않은 모델은 vLLM 이나 SGLang 이 공식 레시피에 Ampere 를 올리면 같은 순서로 시험한다.

* * *

## 7. 소음과 발열

A6000 은 블로워 팬 방식이라 네 장이 동시에 최대 부하로 돌면 소리가 크다. 서버실이 아닌 곳에 둔다면 전력 상한을 낮추는 방법이 있다. 이 설정은 재부팅하면 풀리므로 systemd 서비스로 기동할 때마다 적용한다.

```text
# /etc/systemd/system/gpu-power-limit.service
[Unit]
Description=Limit GPU power to 250 W
After=nvidia-persistenced.service

[Service]
Type=oneshot
ExecStart=/usr/bin/nvidia-smi -pl 250

[Install]
WantedBy=multi-user.target
```

속도가 얼마나 줄어드는지는 [실습 2장](/posts/llm-server-build/) 8절의 벤치마크를 상한을 바꿔 가며 돌려 보고 정한다. 답을 만드는 단계는 메모리 대역폭이 속도를 정하므로, 연산이 많은 프리필과 학습 쪽이 더 많이 느려질 것으로 예상한다.

* * *

## 8. 정리

| 질문 | 답 |
| :--- | :--- |
| 평소에 볼 지표는 | 대기 수, KV 캐시 사용률, 밀려난 횟수, 첫 토큰 시간, 토큰 간격이다. 대기 수와 사용률을 함께 봐야 원인이 갈린다 |
| 같은 GPU 로 학습도 하려면 | 새 요청을 막고, 남은 답을 기다리고, 끄고, GPU 가 비었는지 본 뒤 학습한다. 켠 뒤에는 답을 확인하고 연다 |
| 백업은 어디에 두는가 | NAS 가 가져가게 하고, 한 벌은 떼어 다른 장소에 둔다 |
| 백업이 되는지는 어떻게 아는가 | 다른 PC 에 되돌려 본다. 되돌린 뒤에는 막았던 키를 다시 막는다 |
| 장애가 나면 | 사용자 쪽에서 GPU 쪽으로 내려가며 어디까지 살아 있는지 보고, 상태를 남긴 뒤에 손댄다 |
| 새 버전은 | 바꾸기 전 결과를 저장하고, GPU 두 장에서 비교한 뒤 바꾼다 |

## 참고 자료

- vLLM, [*Metrics*](https://docs.vllm.ai/en/latest/design/metrics/), [*Production Metrics*](https://docs.vllm.ai/en/latest/usage/metrics/) — 지표의 이름과 뜻, 적중률을 계산하는 방법
- NVIDIA, [*DCGM Exporter*](https://docs.nvidia.com/datacenter/dcgm/latest/gpu-telemetry/dcgm-exporter.html) — GPU 온도, 전력, 메모리 오류 수집
- NVIDIA, [*Xid Errors*](https://docs.nvidia.com/deploy/xid-errors/) — 드라이버가 커널 로그에 남기는 오류 번호
- systemd, [*systemd.unit(5)*](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html) — `ConditionPathExists` 의 동작
- Nginx, [*ngx_http_rewrite_module*](https://nginx.org/en/docs/http/ngx_http_rewrite_module.html), [*ngx_http_core_module*](https://nginx.org/en/docs/http/ngx_http_core_module.html) — 파일이 있을 때 503 을 돌려주는 방법과 이름 붙인 location
- PostgreSQL, [*pg_dump*](https://www.postgresql.org/docs/current/app-pgdump.html) — 실행 중인 데이터베이스의 일관된 사본
- LiteLLM, [*Fallbacks*](https://docs.litellm.ai/docs/proxy/reliability), [*Rate Limits*](https://docs.litellm.ai/docs/proxy/rate_limits) — 장애 때 다른 모델로 넘기는 설정, 키 한도를 넘은 요청의 처리
