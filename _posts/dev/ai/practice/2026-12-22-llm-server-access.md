---
title: "(AI 실습) 3. Local LLM 서버 접근 제어 — 사용자별 키, 요청 제한, 암호화, 기록"
description: "Local LLM 서버를 여러 사람에게 열기 전에 정할 것을 정리한다 — 사용자를 구분하는 곳과 서빙 엔진 키를 나눠 주지 않는 이유, 밖에서 닿는 경로를 좁히는 Nginx 설정, LiteLLM 으로 사람마다 키를 발급하고 막는 방법, 요청 크기로 세는 한도와 대기 순서에 따른 대기 시간, 내부 인증서와 방화벽, 대화 내용을 남기지 않는 로그, 열기 전에 확인할 목록까지."
date: 2026-12-22 10:00:00 +0900
slug: 'llm-server-access'
categories: [Dev, AI]
series: ai-practice
series_order: 3
tags: [ai, ai-practice, llm, local-llm, on-premise, vllm, litellm, nginx, api-gateway, access-control, rate-limiting, tls, logging]
---

이번 장에서는 Local LLM 서버를 여러 사람에게 열기 전에 정할 접근 제어를 다루겠다. 요청을 누가 보냈는지 구분하는 곳을 정하고, 서빙 엔진까지 가는 경로를 좁힌 다음, 한 사람이 서버를 혼자 쓰지 못하게 한도를 거는 순서다. 서버는 Nginx 뒤에 Open WebUI 와 LiteLLM 을 두고 둘 다 vLLM 을 부르는 구성이고, 설치 과정은 [실습 2장](/posts/llm-server-build/)에 있다. 설정은 2026년 12월 하순의 공식 문서에 맞춰 적었으므로, 쓰는 버전의 문서와 맞춰 보고 시험 서버에서 먼저 돌려 본다.

* * *

## 1. 사용자를 구분하는 곳

LLM 서버에는 인증이 여러 겹 있고, 겹마다 확인하는 대상이 다르다. 이름이 모두 계정이나 키라서 섞어 쓰기 쉽다. 먼저 어느 인증이 누구를 구분하는지 나눠 둔다.

| 인증 | 확인하는 곳 | 구분하는 대상 | 새어 나갔을 때 |
| :--- | :--- | :--- | :--- |
| 운영체제 계정 | SSH | 서버 관리자 | 서버 전체를 잃는다 |
| 화면 계정 | Open WebUI | 사용자 한 사람 | 그 사람의 대화와 문서가 보인다 |
| 사용자별 API 키 | LiteLLM | 개발자 한 사람 | 그 키의 한도 안에서 모델을 쓴다. 그 키만 막으면 된다 |
| 서빙 엔진 키 | vLLM | 구분하지 못한다 | 이 키를 쓰는 서비스의 설정을 전부 바꿔야 한다 |

![사용자를 구분할 수 있는 구간](/assets/img/posts/llm-server-access/fig1-identity-boundary.svg){: width="860"}
_그림 1. vLLM 이 받는 요청에는 누가 보냈는지가 남아 있지 않다. 사람에 따라 달라지는 판단은 모두 그 앞의 두 서비스에서 끝내야 한다._

서빙 엔진의 키는 서버 밖으로 내보내지 않는다. 이 키를 개발자에게 알려 주면 누가 얼마나 썼는지 알 수 없고, 한 사람만 막을 수도 없다. 개발자에게는 LiteLLM 이 발급한 자기 키를 준다.

모델을 쓸 권한은 모델 목록을 돌려줄 때와 답을 생성할 때 두 번 확인해야 한다. 목록에서 이름을 숨기기만 하면 이름을 아는 사람은 그대로 부를 수 있다. LiteLLM 은 키에 적힌 모델 목록을 생성 요청에서도 확인한다.

Open WebUI 는 처음 가입한 계정이 관리자가 되고, 그 뒤에는 가입 기능이 꺼진다. 서버를 열기 전에 관리자 계정부터 만든다. 사용자가 직접 가입하게 하려면 관리자 설정의 Authentication 에서 New Sign Ups 를 켜고, 새 계정이 관리자가 승인해야 쓸 수 있는 상태(pending)로 들어오는지 확인한다.

* * *

## 2. 서빙 엔진까지 가는 경로

### API 키가 지키는 범위

vLLM 의 `--api-key` 와 `VLLM_API_KEY` 는 `/v1`, `/v2` 처럼 정해진 접두어로 시작하는 경로만 지킨다. 나머지는 키가 없어도 열린다.

| 경로 | 키 없이 할 수 있는 것 |
| :--- | :--- |
| `/invocations` | 답 생성. `/v1/chat/completions` 와 같은 일을 한다 |
| `/pooling`, `/score`, `/rerank` | 임베딩과 재순위 계산 |
| `/tokenize`, `/detokenize` | 토큰 변환 |
| `/metrics`, `/load`, `/version` | 요청 수, 메모리 사용률, 버전 보기 |

`VLLM_SERVER_DEV_MODE=1` 을 켜면 엔진을 재우거나 가중치를 바꾸는 경로까지 키 없이 열리므로 운영 서버에서는 켜지 않는다. vLLM 문서도 API 키 하나에 기대지 말고, 필요한 경로만 통과시키는 프록시를 앞에 두라고 권한다.

### 닿을 수 있는 범위

그래서 vLLM 은 밖에서 접속할 수 없는 자리에 둔다.

- 포트는 `127.0.0.1:8000:8000` 처럼 주소까지 적어 연다. `8000:8000` 으로 적으면 모든 네트워크 카드에 열리고, firewalld 의 기본 설정은 컨테이너가 연 포트를 따로 막지 않으므로 방화벽에서 포트를 열지 않았어도 밖에서 닿는다
- 임베딩과 재순위 모델은 포트를 아예 열지 않고 컨테이너 네트워크 안에서만 부른다
- 같은 컨테이너 네트워크에 든 컨테이너는 vLLM 의 모든 경로에 닿는다. 관계없는 서비스를 이 네트워크에 넣지 않는다
- 서버에 로그인할 수 있는 계정도 `127.0.0.1` 에 닿는다. 모델을 쓰기만 하는 사람에게 서버 계정을 주지 않는다

### 밖에 여는 경로

Nginx 도 같은 방식으로 좁힌다. LiteLLM 에는 키를 발급하고 설정을 바꾸는 관리용 경로가 함께 있으므로, 포트 전체가 아니라 쓰는 경로만 하나씩 적는다.

```text
# /etc/nginx/conf.d/llm.conf 의 server 블록 안
location = /v1/models {
    limit_except GET { deny all; }
    proxy_pass http://127.0.0.1:4000/v1/models;
}
location = /v1/chat/completions {
    limit_except POST { deny all; }
    client_max_body_size 1m;
    proxy_pass http://127.0.0.1:4000/v1/chat/completions;
}
location /v1/ { return 404; }
```

`location =` 은 경로가 정확히 같을 때만 맞는다. `proxy_pass` 에는 경로까지 적는다. 주소와 포트만 적으면 Nginx 는 `/v1/x/../models` 처럼 `..` 이 섞인 경로도 받은 그대로 뒤로 넘기고, 그것을 어떻게 해석할지는 뒤의 서버에 달려 있다. 경로까지 적으면 뒤로 가는 주소가 하나로 고정된다. 이미지를 본문에 담아 보내는 기능을 API 에서도 쓴다면 `client_max_body_size` 는 그만큼 늘린다.

관리용 경로는 서버에 SSH 로 들어온 관리자가 `127.0.0.1:4000` 으로 부른다.

* * *

## 3. 사용자별 키

### LiteLLM 설정

LiteLLM 은 OpenAI 와 같은 API 를 열고, 받은 요청을 정해 둔 서버로 넘기는 게이트웨이다. 키마다 쓸 수 있는 모델과 한도, 만료일을 적어 두고 사용량을 센다.

```text
# /etc/llm/litellm.yaml
model_list:
  - model_name: chat                          # 사용자가 부르는 이름
    litellm_params:
      model: hosted_vllm/qwen3.8-27b          # vLLM 의 --served-model-name
      api_base: http://vllm-main:8000/v1
      api_key: os.environ/VLLM_API_KEY

litellm_settings:
  request_timeout: 1800
  turn_off_message_logging: true

router_settings:
  num_retries: 0

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  database_url: os.environ/DATABASE_URL
```

```text
# /etc/llm/litellm.env  (권한 600)
VLLM_API_KEY=<llm.env 의 VLLM_API_KEY 와 같은 값>
LITELLM_MASTER_KEY=sk-<openssl rand -hex 32 로 만든 값>
LITELLM_SALT_KEY=<openssl rand -hex 32 로 만든 값>
LITELLM_LOCAL_MODEL_COST_MAP=True
DATABASE_URL=postgresql://litellm:<비밀번호>@litellm-db:5432/litellm
```

```text
# /etc/containers/systemd/litellm.container
[Unit]
After=litellm-db.service

[Container]
ContainerName=litellm
Image=ghcr.io/berriai/litellm:<버전 태그>
Network=llm.network
PublishPort=127.0.0.1:4000:4000
Volume=/etc/llm/litellm.yaml:/app/config.yaml:ro,Z
EnvironmentFile=/etc/llm/litellm.env
Exec=--config /app/config.yaml --port 4000

[Service]
Restart=always

[Install]
WantedBy=multi-user.target
```

```text
# /etc/containers/systemd/litellm-db.container
[Container]
ContainerName=litellm-db
Image=docker.io/library/postgres:<버전 태그>
Network=llm.network
Volume=/data/litellm-db:/var/lib/postgresql:Z
EnvironmentFile=/etc/llm/litellm-db.env

[Service]
Restart=always

[Install]
WantedBy=multi-user.target
```

- 사용자가 부르는 이름은 모델 버전이 아니라 용도로 짓는다. 나중에 모델을 바꿔도 사람마다 설정을 고칠 필요가 없다
- `LITELLM_MASTER_KEY` 는 모든 권한을 가진 관리자 키이고 `sk-` 로 시작해야 한다. `LITELLM_SALT_KEY` 는 데이터베이스에 넣는 모델 접속 키를 암호화하는 값이라, 모델을 등록한 뒤에 바꾸면 저장해 둔 키를 읽지 못한다
- `LITELLM_LOCAL_MODEL_COST_MAP` 은 기동할 때 모델 가격표를 인터넷에서 받지 않고 이미지에 든 것을 쓰게 한다
- 데이터베이스는 PostgreSQL 컨테이너를 같은 네트워크에 `litellm-db` 라는 이름으로 띄우고, 포트는 열지 않는다. `litellm-db.env` 도 권한을 600 으로 하고, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` 를 `DATABASE_URL` 에 적은 사용자, 비밀번호, 데이터베이스 이름과 같게 적는다. 데이터 폴더를 붙이는 위치는 공식 이미지 18 부터 `/var/lib/postgresql` 이고, 그 전 버전은 `/var/lib/postgresql/data` 다

```bash
sudo mkdir -p /data/litellm-db
sudo systemctl daemon-reload
sudo systemctl start litellm-db litellm
```

### 발급과 회수

키는 사람마다, 쓰는 도구마다 하나씩 발급한다. 한 도구에서 샌 키를 막아도 다른 도구는 계속 쓸 수 있다.

```bash
# 관리자 키를 명령줄에 적지 않고 표준 입력으로 넘긴다
admin() {
  sudo sed -n 's/^LITELLM_MASTER_KEY=/Authorization: Bearer /p' /etc/llm/litellm.env |
    curl -s -H @- -H "Content-Type: application/json" "http://127.0.0.1:4000$1" -d "$2"
}

admin /key/generate '{"user_id": "<사용자>", "key_alias": "<사용자>-ide", "models": ["chat"],
                      "duration": "90d", "rpm_limit": 60, "max_parallel_requests": 4}'
admin /key/block '{"key": "<막을 키>"}'
```

명령줄에 적은 값은 실행되는 동안 `ps` 로 보이고 셸 기록에도 남는다. `curl -H @-` 는 헤더를 표준 입력에서 읽으므로 관리자 키가 드러나지 않는다.

만료일을 두면 회수를 잊은 키도 언젠가는 멈춘다. 새 키를 먼저 주고 며칠 뒤 옛 키를 막으면 교체하는 동안 작업이 끊기지 않는다. 퇴사하거나 노트북을 잃어버렸을 때는 화면 계정과 API 키를 함께 막아야 하므로, 누구에게 무엇을 발급했는지 목록을 한곳에 둔다.

### 도구가 거치는 경로

대화 앱 중에는 OpenAI 와 비슷한 API 를 따로 여는 것이 있다. 이 경로에 코드 편집기를 연결하면 답은 나오지만 기능 일부가 빠질 수 있다. AnythingLLM 의 개발자 API 가 그렇다. 1.21.0 을 기준으로 메시지, 온도, 스트리밍 여부만 읽고 도구 정의(`tools`), 출력 형식(`response_format`), 최대 길이(`max_tokens`)는 버린다. 오류가 나지 않아서 모델이 도구를 못 쓰는 것으로 오해하기 쉽다.

**도구 호출이 필요한 프로그램은 대화 앱을 거치지 않고 LiteLLM 에 바로 연결한다.** 도구를 부르지 못할 때는 모델을 의심하기 전에 요청이 어느 경로로 들어갔는지부터 확인한다.

* * *

## 4. 요청 제한

### 요청의 크기로 세는 한도

LLM 요청은 한 건의 크기가 서로 크게 다르다. 짧은 질문은 수백 토큰이고 긴 문서를 붙이면 십만 토큰이 넘는다. 두 요청이 GPU 메모리에서 차지하는 자리도 그만큼 차이 나므로, 건수만 세면 큰 요청 몇 개로 서버가 가득 차는 것을 막지 못한다.

그래서 한도는 KV 캐시가 담는 토큰 수에서 시작해 정한다. vLLM 은 기동할 때 이 값을 `GPU KV cache size` 로 로그에 남긴다. 요청 하나가 차지하는 자리는 입력 토큰 수에 답의 최대 길이를 더해 잡는다. 로그에 800,000 토큰이 나왔다면 이렇게 나눌 수 있다.

| 항목 | 정하는 방법 | 값 |
| :--- | :--- | ---: |
| 나눠 줄 전체 양 | KV 캐시의 80 % | 640,000 토큰 |
| 요청 하나 | 전체 양의 3분의 1 과 `--max-model-len` 중 작은 값 | 131,072 토큰 |
| 한 사람이 동시에 쓰는 양 | 전체 양의 절반 | 320,000 토큰 |
| 처음 온 사람을 위해 비워 두는 양 | 전체 양의 10분의 1 | 64,000 토큰 |

비율은 시작점이다. 실제 사용량을 보고 고친다. `max_tokens` 를 적지 않은 요청은 모델이 허용하는 길이까지 답을 만들 수 있으므로, 도구마다 답의 최대 길이를 적어 두게 한다.

### 한도를 거는 곳

| 위치 | 걸 수 있는 한도 | 넘었을 때 |
| :--- | :--- | :--- |
| LiteLLM 키 | 분당 요청 수(`rpm_limit`), 분당 토큰 수(`tpm_limit`), 동시 요청 수(`max_parallel_requests`) | 기다리게 하지 않고 429 로 거절한다. 다시 보낼 시간을 `retry-after` 헤더에 적어 준다 |
| vLLM `--max-model-len` | 요청 하나의 길이 | 400 으로 거절한다 |
| vLLM `--max-num-seqs` | 서버 전체의 동시 처리 수 | 엔진 안에서 기다린다. 기본은 온 순서다 |

LiteLLM 의 키 한도는 사람마다 걸리지만 KV 캐시의 자리를 직접 세지는 않는다. 위 표의 값은 동시 요청 수와 요청 길이를 정할 때 쓴다. 예를 들어 한 사람 몫이 320,000 토큰이고 도구가 보내는 요청이 80,000 토큰 이하라면 동시 요청 수는 4 다.

### 대기 순서

한도를 넘지 않은 요청도 서버가 바쁘면 기다린다. 이때 누구를 먼저 처리하느냐에 따라 짧은 질문을 하는 사람의 대기 시간이 크게 달라진다.

서버가 한 번에 10건을 처리하고, 문서를 자동으로 만드는 프로그램처럼 요청을 몰아 보내는 사람이 둘 있는 경우를 계산해 보았다. 이들은 한 건에 30~50초 걸리는 요청을 늘 8건씩 줄에 세워 두고, 동시 요청 수 한도를 넘은 요청도 줄에 그대로 남는다. 다른 한 사람은 5~10초짜리 질문을 하고, 답을 읽은 뒤 10~30초 뒤에 다시 묻는다. 한 건의 처리 시간은 동시 처리 수와 관계없이 일정하다고 두었다. 표의 대기 시간은 중앙값이다.

| 처리 방식 | 짧은 질문의 대기 (몰아 쓰는 사람 둘) | 짧은 질문의 대기 (셋) | 몰아 쓰는 요청의 처리량 (둘) |
| :--- | ---: | ---: | ---: |
| 온 순서대로 | 66초 | 98초 | 시간당 893건 |
| 온 순서 + 한 사람 동시 4건 | 0초 | 98초 | 시간당 719건 |
| 처리 중인 요청이 없는 사람 먼저 | 3초 | 3초 | 시간당 878건 |

![대기 순서에 따른 대기 시간](/assets/img/posts/llm-server-access/fig2-queue-order.svg){: width="860"}
_그림 2. 한도를 넘은 요청을 줄에 남겨 두면, 동시 요청 수 제한은 몰아 쓰는 사람이 둘일 때만 효과가 있다. 셋이 되면 한도 안에서도 자리가 다 차서 온 순서대로 처리할 때와 같아진다. 순서를 바꾸면 사람 수가 늘어도 대기 시간이 그대로다._

동시 요청 수 제한은 자리를 비워 두는 방법이라, 몰아 쓰는 사람이 둘이면 두 자리가 놀아 처리량이 19 % 줄고 셋이면 12건이 되어 10자리를 다 채운다. 지금 처리 중인 요청이 없는 사람을 먼저 받으면 자리를 비워 두지 않으면서도 기다리는 시간은 한 건이 끝날 때까지로 줄어든다.

LiteLLM 은 한도를 넘은 요청을 줄에 남기지 않고 429 로 거절하므로 줄이 이만큼 길어지지 않는다. 몰아 쓰는 프로그램이 앞 요청이 끝나는 대로 다음 요청을 보낸다고 두고 계산하면, 셋일 때 짧은 질문의 대기는 12초쯤이다.

**처음에는 LiteLLM 의 키 한도로 시작하고, 몰아 쓰는 사람이 늘어 짧은 질문이 밀리면 순서를 바꾼다.** 순서를 바꾸는 방법은 두 가지다.

- vLLM 을 `--scheduling-policy priority` 로 띄우고 요청에 `priority` 값을 붙인다. 값이 작을수록 먼저 처리한다. 사용자가 보낸 값을 그대로 믿으면 모두가 자기 요청을 앞에 세우므로 게이트웨이에서 값을 정하고, 본문보다 우선하는 `X-Vllm-Priority` 헤더도 앞에서 지운다
- 게이트웨이 앞에 사용자별로 번갈아 보내는 작은 대기열 서버를 둔다. 처리 중인 요청 수를 한곳에서 세야 하므로 프로세스 하나로 돌린다

LiteLLM 에도 우선순위 대기열이 있지만 문서에 시험용 베타로 적혀 있다. LiteLLM 을 여러 개 띄워 대기열을 함께 쓰려면 Redis 도 필요하다.

### 시간 제한과 재시도

요청 하나가 여러 층을 지나므로 시간 제한과 재시도도 층마다 따로 있다. 각각 무엇을 재는지 알고 맞춰야 한다.

- Nginx 의 `proxy_read_timeout` 은 답 전체의 시간이 아니라 뒤에서 오는 두 조각 사이의 간격이다. 스트리밍으로 받으면 긴 답도 끊기지 않지만, 스트리밍을 쓰지 않으면 답이 다 만들어질 때까지가 한 간격이 된다
- LiteLLM 의 `request_timeout` 은 기본값이 6,000초다. 위 설정에서는 30분으로 줄였다. 스트리밍을 쓰지 않는 요청은 그 전에 Nginx 의 600초에 걸리므로, 답이 길어지는 작업은 스트리밍으로 받게 한다
- 재시도는 맨 앞의 클라이언트에서만 한다. 중간의 두 층이 실패할 때마다 두 번씩 다시 보내면 요청 하나가 최대 3 × 3 = 9건으로 늘어, 서버가 바쁠 때 부담을 더 키운다. LiteLLM 의 `num_retries` 는 기본값이 2 라서 0 으로 바꿨다

사용자가 답을 받다가 창을 닫으면 그 취소가 vLLM 까지 전달돼야 자리가 비워진다. 긴 답을 요청하고 도중에 끊은 뒤 `/metrics` 의 `vllm:num_requests_running` 이 줄어드는지 본다. 스트리밍을 쓰는 요청과 쓰지 않는 요청을 따로 확인한다.

### 오류 코드

사용자가 받은 오류로 무엇을 해야 할지 알 수 있게 코드를 나눠 쓴다.

| 코드 | 뜻 | 사용자가 할 일 |
| ---: | :--- | :--- |
| 400 | 요청이 너무 길거나 형식이 틀렸다 | 입력을 줄이거나 고친다. 다시 보내도 같다 |
| 401 | 키가 없거나 만료됐거나 막혔다 | 키를 확인하고 새로 받는다 |
| 403 | 키에 그 모델을 쓸 권한이 없다 | 모델 이름을 확인하고, 필요하면 권한을 요청한다 |
| 413 | 본문이 크다 | 파일을 나눈다 |
| 429 | 자기 한도를 넘었다 | `retry-after` 에 적힌 시간이 지난 뒤 다시 보낸다 |
| 500 | LiteLLM 이 vLLM 에 연결하지 못했거나 내부 오류가 났다 | 관리자에게 알린다 |
| 502, 504 | LiteLLM 이나 Open WebUI 가 응답하지 않는다 | 관리자에게 알린다 |
| 503 | 점검 중이다 | 안내된 시간까지 기다린다 |

* * *

## 5. 암호화와 네트워크

### 내부 인증서

사내망이라도 HTTPS 를 쓴다. 평문이면 같은 망에서 통신을 엿보는 것만으로 대화 내용과 API 키를 모두 얻는다. 분리망에서는 공인 인증서를 받기 어려우므로 내부 인증 기관(CA, certificate authority)을 만들어 서버 인증서에 서명한다. 회사에 이미 내부 CA 가 있으면 그것을 쓴다.

```bash
# 내부 CA. 키에 암호를 걸고, LLM 서버가 아닌 곳에 보관한다
# keyUsage 가 없는 CA 는 Python 3.13 이상이 거부한다
openssl req -x509 -newkey rsa:3072 -sha256 -days 1825 \
  -keyout ca.key -out ca.crt -subj "/CN=Internal LLM CA" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"

# 서버 키와 서명 요청
openssl req -newkey rsa:3072 -nodes -keyout llm.key -out llm.csr -subj "/CN=llm.internal"
cat > llm.ext <<'EOF'
subjectAltName=DNS:llm.internal,IP:192.0.2.10
extendedKeyUsage=serverAuth
basicConstraints=critical,CA:FALSE
EOF
openssl x509 -req -in llm.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -days 397 -sha256 -extfile llm.ext -out llm.crt

# 접속할 이름으로 검증되는지 확인한다. -x509_strict 는 Python 3.13 처럼 엄격하게 본다
openssl verify -x509_strict -CAfile ca.crt -verify_hostname llm.internal llm.crt
```

브라우저는 접속한 주소를 `subjectAltName` 에서 찾는다. IP 로 접속하는 사람이 있으면 IP 도 적어야 한다. 만든 `llm.crt` 와 `llm.key` 는 서버로 옮겨 Nginx 설정에 적은 위치에 둔다.

```bash
sudo install -m 644 llm.crt /etc/pki/tls/certs/llm.crt
sudo install -m 600 llm.key /etc/pki/tls/private/llm.key
sudo nginx -t && sudo systemctl reload nginx      # 2절에서 바꾼 설정도 이때 적용된다
```

사용자 PC 에는 `ca.crt` 만 배포한다. Windows 인증서 저장소에 넣으면 브라우저는 바로 믿지만, 자기 인증서 목록을 따로 쓰는 프로그램이 많다. Node.js 기반 도구는 `NODE_EXTRA_CA_CERTS`, Python 의 requests 는 `REQUESTS_CA_BUNDLE` 환경 변수로 알려 준다.

> 인증서 오류가 난다고 검증을 끄지 않는다(`curl -k`, `verify=False`, `NODE_TLS_REJECT_UNAUTHORIZED=0`). 검증을 끈 프로그램은 가짜 서버에도 API 키를 보낸다.
{: .prompt-warning }

### 밖으로 나가는 통신

LLM 서버에서 밖으로 나가는 접속도 막는다. 설정으로 끌 수 있는 것은 모델 내려받기(`HF_HUB_OFFLINE=1`)와 사용 통계 전송(`VLLM_NO_USAGE_STATS=1`), 업데이트 확인(Open WebUI 의 `OFFLINE_MODE=true`)이다.

이미지 입력을 받는 모델은 밖으로 접속하는 경우가 하나 더 있다. 요청에 이미지 주소를 적으면 vLLM 이 그 주소로 직접 접속한다. 사용자가 사내의 다른 서버 주소를 적으면 LLM 서버가 대신 접속하게 되는데, 이런 공격을 SSRF(server-side request forgery)라 한다. `--allowed-media-domains` 로 접속해도 되는 도메인을 정하고, `VLLM_MEDIA_URL_ALLOW_REDIRECTS=0` 으로 다른 주소로 넘어가는 것을 막는다.

설정은 버전이 바뀌면서 빠질 수 있으므로, 서버에서 나가는 접속은 네트워크 장비에서도 기본으로 막고 백업 저장소와 시간 서버처럼 필요한 목적지만 연다.

### 원격에서 방화벽을 바꿀 때

SSH 로 접속해 방화벽을 바꾸다가 규칙을 잘못 넣으면 자기 접속이 끊겨 되돌릴 수 없다. 바꾸기 전에 자동으로 되돌리는 예약을 걸어 둔다.

```bash
# 10분 뒤 저장된 설정으로 되돌린다. Podman 규칙도 함께 살린다
sudo systemd-run --unit=fw-revert --on-active=10min \
  sh -c 'firewall-cmd --reload && podman network reload --all'

sudo firewall-cmd --remove-service=cockpit        # 예: 지금 설정에서만 뺀다

# 새 터미널을 열어 SSH 와 443 접속을 확인한 다음, 예약을 풀고 같은 내용을 저장한다
sudo systemctl stop fw-revert.timer
sudo firewall-cmd --permanent --remove-service=cockpit
```

이미 연결된 SSH 는 규칙이 바뀌어도 이어질 수 있으므로 반드시 새로 접속해서 확인한다. 이 방법은 저장된 설정이 정상일 때만 안전하다. 시작하기 전에 `firewall-cmd --list-all` 과 `firewall-cmd --permanent --list-all` 의 서비스와 포트가 같은지 먼저 본다.

* * *

## 6. 기록

사용량을 집계하고 장애를 추적하려면 요청마다 기록이 필요하다. 하지만 대화 본문까지 남기면 로그가 사내 문서의 사본이 된다. 로그는 백업되고 여러 사람이 보므로 원본보다 관리가 느슨해지기 쉽다.

| 남긴다 | 남기지 않는다 |
| :--- | :--- |
| 시각, 요청 번호, 사용자, 키 별칭 | 질문과 답의 본문, 도구 호출의 인자 |
| 모델, 경로, 응답 코드와 거절 이유 | API 키, 인증 헤더 |
| 입력과 출력 토큰 수, 첫 토큰 시간, 전체 시간 | 첨부 파일의 이름과 내용 |

구성 요소마다 확인할 설정은 이렇다.

- **LiteLLM** — `turn_off_message_logging` 은 외부 로그 도구로 본문이 나가는 것을 막는다. 데이터베이스에 본문을 저장하는 `store_prompts_in_spend_logs` 는 기본으로 꺼져 있으므로 켜지 않는다
- **vLLM** — 요청 기록(`--enable-log-requests`)은 기본으로 꺼져 있다. 켜더라도 로그 수준을 DEBUG 로 낮추지 않으면 본문은 남지 않는다
- **Nginx** — 기본 접속 로그에는 본문이 없지만 주소의 `?` 뒤는 남는다. 키를 주소에 붙여 보내는 도구를 쓰지 않는다
- **Open WebUI** — 대화를 저장하는 것이 제품의 기능이다. 보관 기간과 관리자가 다른 사람의 대화를 열어 볼 수 있는지(`ENABLE_ADMIN_CHAT_ACCESS`)를 정하고 사용자에게 알린다

설정이 맞는지는 표시 문자열로 확인한다. 화면과 API 로 이 문자열이 든 질문을 한 번씩 보내고 로그에서 찾는다.

```bash
MARK="log-check-$(date +%s)"; echo "$MARK"        # 이 문자열을 넣어 질문한다

sudo journalctl --since "10 min ago" | grep -cF "$MARK"     # 0 이 나와야 한다
sudo sh -c 'cat /var/log/nginx/*.log' | grep -cF "$MARK"    # 0 이 나와야 한다
```

Nginx 로그 폴더의 목록은 root 만 볼 수 있다. `sudo cat /var/log/nginx/*.log` 로 적으면 `*` 를 일반 사용자의 셸이 풀지 못해, 로그를 읽지 않고도 0 이 나온다.

표시 문자열은 영문과 숫자로 만든다. 한글은 로그에 `\uXXXX` 형태로 바뀌어 적히는 경우가 있어 그대로 찾으면 나오지 않는다. 데이터 등급에 따른 보관 범위와 기간은 [이론 8장](/posts/ax-air-gapped/) 7절과 8절의 기준을 따른다.

* * *

## 7. 열기 전에 확인할 것

확인은 서버 안이 아니라 사용자 자리의 PC 에서 한다. 서버 안에서는 `127.0.0.1` 에 닿으므로 막혀 있는지 알 수 없다.

| 해 볼 것 | 나와야 하는 결과 |
| :--- | :--- |
| 3000, 4000, 8000 포트로 접속 | 연결되지 않는다 |
| 키 없이 `/v1/chat/completions` 호출 | 401 |
| `/v1/embeddings` 처럼 열지 않은 경로 호출 | 404 |
| `/metrics`, `/key/generate` 호출 | vLLM 지표나 키가 나오지 않는다 |
| 권한이 없는 모델 이름으로 호출 | 거절된다 |
| 막은 키로 호출 | 401 |
| 한도보다 많은 요청을 동시에 보내기 | 넘는 만큼 429 |
| 긴 답을 받다가 연결 끊기 | `vllm:num_requests_running` 이 줄어든다 |
| 표시 문자열을 넣어 질문한 뒤 로그 찾기 | 나오지 않는다 |

버전을 올리거나 설정을 바꾼 뒤에도 같은 표를 다시 돌린다. 서버 전체를 한 번에 열지 말고 한 명, 서너 명, 전체 순으로 넓히면서 한도 값을 맞춘다.

* * *

## 8. 정리

| 질문 | 답 |
| :--- | :--- |
| 사용자는 어디서 구분하는가 | 화면은 Open WebUI, API 는 LiteLLM 이다. vLLM 은 누가 보냈는지 모른다 |
| vLLM 에 키를 걸면 충분한가 | 아니다. `/v1` 같은 일부 접두어만 지키므로 밖에서 닿지 않게 두고, 프록시에서 쓰는 경로만 연다 |
| 한도는 무엇을 기준으로 정하는가 | KV 캐시가 담는 토큰 수다. 요청 하나는 입력과 답의 최대 길이를 더해 센다 |
| 동시 요청 수 제한이면 되는가 | 몰아 쓰는 사람이 적을 때만 효과가 있다. 늘어나면 처리 중인 요청이 없는 사람을 먼저 받는다 |
| 재시도는 어디서 하는가 | 클라이언트에서만 한다 |
| 로그에는 무엇을 남기는가 | 누가, 언제, 어느 모델을, 토큰 몇 개나 썼는지 남기고 본문과 키는 남기지 않는다 |

## 참고 자료

- vLLM, [*Security*](https://docs.vllm.ai/en/latest/usage/security/) — API 키가 지키는 경로와 지키지 않는 경로, 프록시 권고, 이미지 주소 제한
- vLLM, [*vllm serve*](https://docs.vllm.ai/en/latest/cli/serve/) — 요청 기록, 동시 처리 수, 처리 순서 옵션
- vLLM, [*Usage Stats Collection*](https://docs.vllm.ai/en/latest/usage/usage_stats/) — 사용 통계 전송을 끄는 방법
- LiteLLM, [*Virtual Keys*](https://docs.litellm.ai/docs/proxy/virtual_keys), [*Config Settings*](https://docs.litellm.ai/docs/proxy/config_settings), [*Best Practices for Production*](https://docs.litellm.ai/docs/proxy/prod) — 키 발급과 한도, 시간 제한과 재시도 기본값, 본문 기록 설정
- LiteLLM, [*Rate Limits*](https://docs.litellm.ai/docs/proxy/rate_limits), [*Error Reference*](https://docs.litellm.ai/docs/proxy/error_reference) — 한도를 넘었을 때의 응답 코드와 헤더, 그 밖의 오류 코드
- LiteLLM, [*Request Prioritization*](https://docs.litellm.ai/docs/scheduler) — 우선순위 대기열의 상태와 요구 조건
- vLLM, [*OpenAI-Compatible Server*](https://docs.vllm.ai/en/latest/serving/online_serving/openai_compatible_server/) — 요청의 우선순위 값
- firewalld, [*Strict Filtering of Docker Containers*](https://firewalld.org/2024/11/strict-forward-ports) — 컨테이너가 연 포트를 다루는 기본 동작
- Nginx, [*ngx_http_proxy_module*](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) — `proxy_pass` 의 경로 처리, `proxy_read_timeout` 의 뜻
- Open WebUI, [*Environment Variable Configuration*](https://docs.openwebui.com/reference/env-configuration), [*Roles*](https://docs.openwebui.com/features/authentication-access/rbac/roles/) — 첫 계정과 가입 기능, 가입 계정의 기본 역할, 관리자의 대화 열람
- Python, [*ssl*](https://docs.python.org/3/library/ssl.html) — 3.13 부터 엄격해진 인증서 검증 기본값
- curl, [*curl(1)*](https://curl.se/docs/manpage.html) — 헤더를 표준 입력에서 읽는 `-H @-`
