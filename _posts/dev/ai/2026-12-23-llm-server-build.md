---
title: "(AI) 11. Local LLM 서버 구축 — 모델 선정, 서빙 엔진, GPU 배치, RHEL 설치, 운영"
description: "RTX A6000 4장을 꽂은 RHEL 서버에 Local LLM 서비스를 올리는 과정을 정리한다 — Ampere 세대에서 쓸 수 있는 정밀도와 생성 속도의 상한, 하이브리드 구조인 Qwen3.8-27B 를 고른 이유와 KV 캐시 크기, vLLM·SGLang·Strata 의 차이, 2소켓 서버에서 텐서 병렬과 데이터 병렬을 나누는 기준, 드라이버·Podman·Quadlet 설치와 서비스 등록, 벤치마크로 엔진과 배치를 정하는 방법, 그리고 운영에서 챙길 항목까지."
date: 2026-12-23 10:00:00 +0900
slug: 'llm-server-build'
categories: [Dev, AI]
series: ai
series_order: 11
tags: [ai, ax, llm, on-premise, vllm, sglang, qwen, gpu, rhel, podman, rag]
math: true
---

이번 장에서는 RTX A6000 네 장을 꽂은 서버 한 대에 Local LLM 서비스를 올리는 과정을 다루겠다. 모델과 서빙 엔진을 고르고, GPU 메모리를 계산해 배치를 정한 다음, RHEL 위에 드라이버와 컨테이너를 설치해 서비스로 등록하는 데까지 순서대로 적어 두겠다. 서버는 인터넷과 분리된 망에 둔다는 전제다. 모델과 소프트웨어 버전은 2026년 12월 하순 기준이고, 지원 범위가 자주 바뀌므로 설치 전에 각 문서를 다시 확인한다.

* * *

## 1. 서버 구성

### 기준 제원

| 항목 | 값 | 출처 |
| :--- | :--- | :--- |
| CPU, 메모리, 저장 장치 | Xeon 2소켓 합계 112 코어 이상, 시스템 메모리 128 GB 이상, OS 용 512 GB, 데이터용 SSD 2 TB 이상 | 서버 구성 |
| 네트워크, 운영체제 | 10 GbE, Red Hat Enterprise Linux (RHEL) | 서버 구성 |
| GPU | NVIDIA RTX A6000 × 4 | 서버 구성 |
| GPU 메모리 | 장당 48 GB GDDR6 (ECC) | NVIDIA RTX A6000 데이터시트 |
| 메모리 대역폭 | 장당 768 GB/s | NVIDIA RTX A6000 데이터시트 |
| 최대 소비 전력 | 장당 300 W | NVIDIA RTX A6000 데이터시트 |
| GPU 간 연결 | 두 장을 잇는 NVLink 브리지, 양방향 112.5 GB/s | NVIDIA RTX A6000 데이터시트 |
| 세대 | Ampere, compute capability 8.6 | NVIDIA CUDA GPU 목록 |

### 전체 구조

사용자는 브라우저로 Nginx 를 거쳐 채팅 화면에 들어온다. 개발자가 쓰는 IDE 확장이나 스크립트는 API 게이트웨이를 거쳐 같은 모델을 부른다. 문서 검색에 쓰는 임베딩 모델과 재순위 모델은 메인 모델이 남긴 GPU 메모리에 함께 올린다.

![Local LLM 서비스 구성](/assets/img/posts/llm-server-build/fig1-service-architecture.svg){: width="860"}
_그림 1. 사용자 쪽에서 닿는 것은 Nginx 하나다. 나머지는 같은 서버 안의 컨테이너 네트워크에서만 서로 부른다. 서빙 엔진은 OpenAI 호환 API 로 통신하므로 엔진을 바꿔도 앞단은 그대로 둔다._

| 구성 요소 | 고른 것 | 하는 일 |
| :--- | :--- | :--- |
| 서빙 엔진 | vLLM (SGLang 과 비교한 뒤 확정) | 모델을 GPU 에 올리고 여러 요청을 묶어 처리한다 |
| 메인 모델 | Qwen3.8-27B | 대화, 요약, 코드, 문서 질의 |
| 임베딩 | bge-m3 | 문서 조각과 질문을 벡터로 바꾼다 |
| 재순위 | bge-reranker-v2-m3 | 검색해 온 조각을 질문과의 관련도로 다시 정렬한다 |
| 사용자 화면 | Open WebUI, 소규모 그룹에는 AnythingLLM | 대화, 문서 업로드, 사용자 권한 |
| API 게이트웨이 | LiteLLM | 개발자별 API 키, 사용량 집계, 여러 인스턴스로 요청 분배 |
| 역방향 프록시 | Nginx | HTTPS 와 접속 지점 |

### 사용자 화면

화면은 용도에 따라 고른다. 셋 다 OpenAI 호환 API 로 붙으므로 한 서빙 엔진에 둘 이상을 함께 연결해도 된다.

| | Open WebUI | AnythingLLM | Dify |
| :--- | :--- | :--- | :--- |
| 성격 | ChatGPT 와 비슷한 채팅 포털 | 작업 공간별 문서 질의 | 업무용 AI 앱과 워크플로를 만드는 도구 |
| 사용자와 권한 | 그룹, 역할 기반 권한, OIDC·LDAP 연동 | Docker 판에서 다중 사용자 지원, 권한은 단순하다 | 팀과 앱 단위 |
| 문서 검색 | 내장 | 내장, 설정이 가장 쉽다 | 파이프라인을 세밀하게 짠다 |
| 라이선스 | BSD 기반 자체 라이선스. 이용자가 50명을 넘으면 브랜딩 표기를 유지해야 한다 | MIT | 멀티테넌트 SaaS 를 제한하는 조건부 오픈소스 |
| 맞는 경우 | 전체 사용자가 쓰는 창구 | 10명 안팎의 팀 | 챗봇이나 자동화를 직접 만들 때 |

여기서는 Open WebUI 를 기본으로 두고, 문서 질의만 필요한 소규모 그룹에는 AnythingLLM 을 따로 붙인다.

* * *

## 2. A6000 에서 쓸 수 있는 정밀도와 생성 속도

### 정밀도

Ampere 세대의 텐서 코어는 BF16, FP16, INT8 연산을 하드웨어로 지원한다. FP8 연산은 Ada 와 Hopper 부터, FP4 연산은 Blackwell 부터 들어갔다. 요즘 모델 카드와 서빙 레시피의 예시는 대부분 H100, B200 같은 GPU 를 기준으로 FP8 이나 NVFP4 체크포인트를 쓴다. A6000 에서는 이런 체크포인트의 가중치만 줄어든 채로 두고 계산은 16비트로 한다.

| 형식 | A6000 에서 | 설명 |
| :--- | :--- | :--- |
| BF16 | 쓸 수 있다 | 모델 원본 그대로다. 품질 비교의 기준으로 삼는다 |
| INT4 (AWQ, GPTQ) | 쓸 수 있다 | 원래 가중치만 4비트인 형식이다. vLLM 의 Marlin 커널이 16비트로 풀어 계산한다(W4A16). 가중치 메모리가 4분의 1 남짓으로 준다 |
| FP8 | 가중치만 | Marlin 커널이 8비트 가중치를 16비트로 풀어 계산한다(W8A16). 읽을 바이트는 절반이 되지만 연산은 빨라지지 않는다 |
| FP4 (NVFP4) | 가중치만 | 같은 방식이다(W4A16). 메모리는 INT4 와 비슷하게 줄지만 Blackwell 의 FP4 연산 속도는 나오지 않는다 |

**A6000 에서는 BF16 원본을 기본으로 두고, 양자화가 필요하면 4비트 체크포인트(AWQ, GPTQ, NVFP4)를 먼저 본다.** 어느 쪽이든 품질은 평가 세트로 비교한다.

### 생성 속도의 상한

답을 한 토큰씩 만드는 단계에서는 토큰마다 가중치를 메모리에서 한 번씩 읽으므로, 메모리 대역폭이 속도의 상한을 정한다. 텐서 병렬(tensor parallel, TP)로 모델을 여러 장에 나누면 한 장이 읽을 몫이 줄어 상한이 올라간다. 아래 식의 유도는 [8장](/posts/ax-air-gapped/) 4절에 있다.

$$
\text{초당 토큰 수 상한} \approx \frac{\text{GPU 한 장의 메모리 대역폭}}{\text{GPU 한 장이 토큰마다 읽는 가중치 바이트 수}}
$$

Qwen3.8-27B 는 파라미터가 약 278억 개라 BF16 가중치가 56 GB 다. 이 가운데 임베딩 표와 이미지 인코더, MTP 층은 토큰을 하나씩 만들 때 통째로 읽지 않으므로, 토큰마다 읽는 가중치는 51 GB 쯤이다.

| 나누는 장수 | 한 장이 담는 가중치 | 한 장이 토큰마다 읽는 가중치 | 상한 (요청 하나, MTP 끔) |
| ---: | ---: | ---: | ---: |
| 1 | 56 GB | 48 GB 에 들어가지 않는다 | |
| 2 | 28 GB | 25.6 GB | 30.0 토큰/초 |
| 4 | 14 GB | 12.8 GB | 59.9 토큰/초 |

이 값은 KV 캐시 읽기, GPU 간 통신, 커널 효율을 뺀 상한이라 실제 속도는 이보다 낮다.

같은 식으로 보면 MoE(mixture of experts) 모델이 A6000 에서 유리한 이유가 나온다. MoE 는 토큰마다 전문가(expert) 일부만 골라 계산하므로 토큰마다 읽는 가중치가 활성 파라미터 몫뿐이다. Qwen4-35B-A3B 는 활성 파라미터가 약 30억 개로 27B Dense 모델의 9분의 1 이다. KV 캐시 읽기와 n-gram 임베딩(이어진 토큰 두세 개의 묶음마다 벡터를 찾아 쓰는 표) 조회는 여기에 따로 붙는다.

생성 속도를 더 올리는 방법으로 MTP(multi-token prediction) 투기적 디코딩이 있다. 모델에 붙은 작은 예측 층이 다음 토큰 몇 개를 추측하면 본 모델이 한 번의 계산으로 검사한다. 맞은 토큰들은 가중치를 한 번 읽어 함께 얻으므로 요청 하나의 속도가 위 표의 상한을 넘을 수 있다. Qwen3.8 계열은 MTP 층을 함께 학습해 배포한다. 투기적 디코딩의 원리는 [7장](/posts/llm-inference-basics/) 6절에 있다.

* * *

## 3. 모델 선정

### 후보

| 모델 | 구조 | 이 서버에서의 메모리 | 라이선스 | 판단 |
| :--- | :--- | :--- | :--- | :--- |
| Qwen3.8-27B | Dense 27B, 하이브리드 어텐션, 이미지 입력, 기본 컨텍스트 262,144 토큰 | BF16 56 GB, 네 장에 여유 있게 들어간다 | Apache 2.0 | 메인 모델 |
| Qwen4-35B-A3B | MoE 35B, 토큰마다 3B 활성, n-gram 임베딩 20B 별도, 기본 컨텍스트 1,048,576 토큰 | BF16 에서 GPU 에 올라가는 몫 72.7 GB, n-gram 테이블은 호스트 메모리 | Apache 2.0 | A6000 지원이 확인되면 교체 후보 |
| Qwen3.8-Flash-Next | MoE 125B, 토큰마다 6B 활성, n-gram 임베딩 51B 별도 | FP8 에서 GPU 에 올라가는 몫 125 GiB, n-gram 테이블 51 GB 는 호스트 메모리 | Qwen Community License | 이 서버에는 맞지 않는다 |

Qwen3.8-27B 는 2026년 8월에 나와 서빙 엔진 지원이 자리를 잡았다. vLLM 은 0.17 이상에서 이 구조를 지원하고, 같은 구조 계열인 Qwen3.5-27B 를 A100(Ampere) 한 장에서 vLLM 으로 돌린 사례도 공개돼 있다.

Qwen4-35B-A3B 는 2026년 12월 4일에 나왔다. 활성 파라미터가 적어 A6000 에서 속도 이점이 크지만, vLLM 은 0.36 이상이 필요한데 아직 후보판(rc)과 nightly 로만 나와 있다. 공개 첫날 vLLM 이 지원을 밝힌 하드웨어는 Hopper, Blackwell 과 AMD, Alibaba 가속기로 Ampere 가 없다. 이 모델은 KV 캐시를 NVFP4 로 저장하도록 학습됐는데, vLLM 은 이 캐시를 Ada 이상에서만 다룬다. SGLang 레시피는 인덱서(어텐션이 볼 토큰을 먼저 골라내는 작은 층)의 캐시를 FP8 로 두는데, 이 옵션은 Hopper 이상을 요구한다. 그래서 엔진들이 Ampere 경로를 확인해 줄 때까지 교체를 미뤄 둔다.

Qwen3.8-Flash-Next 는 FP8 체크포인트가 172.78 GiB 다. vLLM 이 n-gram 테이블을 호스트 메모리로 빼 주어도 장당 31 GiB 쯤이 GPU 에 올라가서, 5절의 0.80 한도에서는 KV 캐시로 쓸 자리가 장당 7 GiB 밖에 남지 않는다. 시스템 메모리 128 GB 에서 51 GB 를 표 하나가 차지하는 것도 부담이다. 레시피가 확인한 GPU 에 Ampere 가 없고, 라이선스도 Apache 2.0 이 아니라 따로 검토해야 한다.

### 하이브리드 구조와 KV 캐시

Qwen3.8-27B 의 64개 층은 Gated DeltaNet 층 세 개 다음에 어텐션 층 하나가 오는 묶음이 16번 반복된다. Gated DeltaNet 은 선형 어텐션(linear attention)의 한 종류로, 지나간 토큰을 크기가 정해진 상태 하나에 눌러 담는다. 그래서 토큰마다 KV 캐시가 쌓이는 층은 어텐션 층 16개뿐이다.

![Qwen3.8-27B 의 층 구성](/assets/img/posts/llm-server-build/fig2-hybrid-layers.svg){: width="860"}
_그림 2. 네 층마다 한 층만 토큰마다 KV 캐시를 쌓는다. 나머지 층의 상태는 대화가 길어져도 크기가 그대로지만, 엔진이 요청마다 여러 벌을 잡으므로 짧은 요청에서는 이쪽이 더 클 수 있다._

어텐션 층의 KV 헤드는 4개, 헤드 차원은 256 이다. BF16 으로 저장하면 토큰 하나의 KV 캐시는 다음과 같다. 맨 앞의 2 는 키와 값 두 가지, 맨 뒤의 2 B 는 BF16 한 개의 크기다.

$$
2 \times 16 \times 4 \times 256 \times 2\ \text{B} = 65{,}536\ \text{B} = 64\ \text{KiB}
$$

64개 층이 모두 어텐션인 구조였다면 256 KiB 로 네 배다. 대신 Gated DeltaNet 층 48개가 크기가 정해진 상태를 가진다. 상태 한 벌은 FP32 로 153.9 MB, BF16 으로 78.4 MB 이고 대화가 길어져도 그대로다.

다만 서빙 엔진은 요청 하나에 상태를 여러 벌 잡는다. vLLM 은 앞부분 캐시(4절)를 켜면 두 벌까지 잡고, 투기적 디코딩을 켜면 추측하는 토큰마다 한 벌을 더 잡는다. 추측이 틀리면 그 앞의 상태로 돌아가야 하기 때문이다. FP32 상태로 계산하면 다음과 같다.

| 요청 하나의 길이 | KV 캐시 | 고정 상태 두 벌 (MTP 끔) | 고정 상태 다섯 벌 (MTP 로 토큰 3개를 추측) |
| ---: | ---: | ---: | ---: |
| 16,384 토큰 | 1 GiB | 308 MB | 770 MB |
| 32,768 토큰 | 2 GiB | 308 MB | 770 MB |
| 131,072 토큰 | 8 GiB | 308 MB | 770 MB |

### 생각 모드

Qwen3.8 은 답하기 전에 추론 과정을 길게 생성하는 생각(thinking) 모드가 기본으로 켜져 있고, 추론 강도의 기본값도 가장 높은 단계다. 2절의 속도로 보면 추론 토큰 수천 개를 먼저 만드는 데 수십 초에서 몇 분이 걸린다. 그래서 서버 기본값은 생각 모드를 끈 상태로 두고, 깊은 추론이 필요한 요청에만 `chat_template_kwargs` 의 `enable_thinking` 으로 켠다. 화면에서는 같은 모델을 빠른 답변용과 깊은 추론용 두 프리셋으로 나눠 두면 사용자가 고르기 쉽다.

한국어 답변 품질은 모델 카드의 벤치마크로는 알 수 없다. 영어나 한자가 섞이는 경우가 있어 시스템 프롬프트로 답변 언어를 고정하고, 실제 업무 질문으로 만든 평가 세트로 확인한다. 평가 세트를 만드는 방법은 [10장](/posts/ax-pilot-evaluation/) 5절에 있다.

* * *

## 4. 서빙 엔진

서빙 엔진은 동시에 들어오는 요청을 계속 묶어 처리하고(continuous batching) KV 캐시를 블록 단위로 관리한다. 두 방식의 원리는 [7장](/posts/llm-inference-basics/) 6절에 있다.

### vLLM, SGLang, Strata

| 항목 | vLLM | SGLang | Strata |
| :--- | :--- | :--- | :--- |
| 목적 | 범용 서빙 | 고성능 서빙, 앞부분이 반복되는 대화와 에이전트 요청에 강하다 | GPU 보다 큰 MoE 모델을 소비자용 GPU 한 장에서 돌린다 |
| 다중 사용자 | 지원 | 지원 | 기본은 한 번에 요청 하나, 옵션으로 여덟 개까지 묶는다 |
| 멀티 GPU | 텐서·데이터·전문가 병렬 | 텐서·데이터·전문가 병렬 | 층을 나눠 담는 방식만 지원 |
| 앞부분 캐시 | 블록 해시로 자동 재사용 | RadixAttention 트리, HiCache 로 CPU 메모리까지 확장 | 대화 단위 재사용 |
| Qwen3.8-27B | 공식 레시피, 0.17 이상 | 공식 쿡북, v0.5.19 에서 검증 | 지원 목록에 없다 |
| Qwen4-35B-A3B | 0.36 필요(아직 rc), Ampere 미확인 | v1.0.1 부터 정식 지원, FP8 인덱서는 Hopper 이상 요구 | 지원, RTX 3090 에서 돌린 사용자 보고가 있다 |
| 모델 형식 | safetensors 원본과 양자화 체크포인트 | safetensors 원본과 양자화 체크포인트 | GGUF 저비트 양자화 |

### 앞부분 캐시

채팅에서는 같은 시스템 프롬프트가 모든 요청의 앞에 붙고, 문서 질의에서는 같은 문서 조각을 붙인 질문이 이어진다. 앞부분이 같으면 그 부분의 KV 캐시를 다시 계산할 필요가 없다. 이렇게 앞 요청이 계산해 둔 KV 캐시를 재사용하는 것을 앞부분 캐시(prefix caching)라 한다.

![앞부분 캐시](/assets/img/posts/llm-server-build/fig3-prefix-cache.svg){: width="860"}
_그림 3. 요청 2 는 시스템 프롬프트와 문서가 요청 1 과 같아 질문 근처만 새로 계산한다. 요청 3 은 시스템 프롬프트까지만 같다. 재사용은 블록 경계까지만 되므로 겹치는 부분의 끝자락은 다시 계산한다._

vLLM 은 KV 블록을 해시로 찾아 재사용하고, SGLang 은 요청들의 앞부분을 트리로 관리하면서 캐시가 잘 맞는 순서로 요청을 처리할 수 있다. SGLang 의 HiCache 는 GPU 에서 밀려난 KV 캐시를 CPU 메모리에 두었다가 다시 가져온다. OSDI '26 의 Strata 연구도 SGLang 위에 구현한 계층 KV 캐시인데, 아래 Strata 엔진과는 이름만 같다.

Gated DeltaNet 이 섞인 모델은 KV 캐시와 함께 그 위치의 상태도 저장돼 있어야 이어서 계산할 수 있다. vLLM 은 상태를 블록 경계에만 저장하고, 이 서버의 설정에서는 블록 하나가 832 토큰이다(기동 로그의 `Setting attention block size`). 겹치는 앞부분이 이보다 짧으면 재사용되지 않는다. 요청들이 갈라지는 지점의 상태는 같은 앞부분이 두 번째로 들어올 때 저장되므로, 이 모델에서는 그림 3 의 재사용이 한 요청 늦게 시작될 수 있다.

### A6000 에서 확인할 것

- 두 엔진의 Qwen3.8 레시피는 H200, RTX 5090, RTX PRO 6000 같은 Hopper 와 Blackwell 장비와 AMD, Intel, Ascend 장비에서 검증됐다. Ampere 결과는 어느 쪽에도 없으므로 직접 띄워서 확인한다
- SGLang 레시피는 KV 캐시를 FP8 로 두는 `--kv-cache-dtype fp8_e4m3` 를 고정해 두었다. A6000 에서는 이 옵션을 빼고 BF16 KV 캐시로 시작한다
- 두 엔진의 지금 이미지는 모두 CUDA 13 으로 만들어져 있다. 호스트의 NVIDIA 드라이버는 580 이상이어야 한다
- 4비트 체크포인트는 두 엔진 모두 Ampere 에서 Marlin 커널로 돌린다. vLLM 은 FP8 체크포인트도 같은 방식으로 지원한다
- 같은 Ampere 라도 A100(sm80)과 A6000(sm86)은 SM 하나의 공유 메모리 크기가 달라서, A100 에서 도는 Triton 커널이 A6000 에서 자원 부족으로 실패하는 경우가 있다

Red Hat 이 상용으로 지원하는 vLLM 제품(Red Hat AI Inference Server)도 있지만, 지원 대상이 데이터센터 GPU 라 Ampere 는 A2, A10, A16, A30, A40, A100 만 올라 있다. A6000 은 목록 밖이므로 커뮤니티가 배포하는 이미지를 쓴다.

### Strata

Strata 는 GPU 한 장에 큰 MoE 모델을 담으려고 만든 엔진으로, llama.cpp 의 ggml 을 바탕으로 했고 MIT 라이선스다. 자주 쓰이는 전문가만 GPU 에 두고 나머지는 시스템 메모리에서 CPU 로 계산하며, n-gram 테이블은 SSD 에서 필요한 행만 읽는다. 멀티 GPU 는 층을 나눠 담는 방식이라, 모델이 한 장에 다 들어가면 장수를 늘려도 요청 하나가 빨라지지 않는다. VRAM 이 192 GB 인 이 서버의 메인 엔진으로는 맞지 않는다. vLLM 과 SGLang 이 Ampere 를 확인해 주기 전에 Qwen4-35B-A3B 의 답을 미리 볼 때만 쓰고, 저비트 양자화로 도는 결과라 교체 판단의 근거로 삼지 않는다.

**엔진은 vLLM 으로 시작하고, 9절의 벤치마크에서 SGLang 이 이 서버의 요청 패턴에서 낫게 나오면 바꾼다.**

* * *

## 5. GPU 배치

### 텐서 병렬과 데이터 병렬

텐서 병렬은 층마다 가중치를 여러 장에 나눠 담고, 각 장이 계산한 부분 결과를 층마다 합친다(all-reduce). 토큰을 섞는 쪽(어텐션이나 Gated DeltaNet)과 FFN 쪽에서 한 번씩 합치므로 64개 층이면 토큰 하나에 128번이다. 생성 단계에서 요청 하나가 한 번에 합치는 데이터는 은닉 벡터 하나라 5,120 × 2 B = 10 KiB 밖에 안 된다. 그래서 대역폭보다 한 번 주고받는 데 걸리는 지연 시간이 속도를 정한다.

데이터 병렬(data parallel, DP)은 모델 전체를 여러 벌 띄우고 요청을 나눠 보낸다. 벌끼리는 주고받을 것이 없다.

### 소켓과 GPU 의 연결

GPU 는 각각 한 CPU 소켓의 PCIe 에 연결되고, 두 소켓은 UPI 로 이어진다. NVLink 브리지는 두 장씩만 잇는다. 보통 GPU 0·1 이 한 소켓, GPU 2·3 이 다른 소켓에 붙는데, 보드마다 다르므로 `nvidia-smi topo -m` 으로 확인하고 NVLink 브리지를 같은 소켓의 GPU 끼리 묶는다.

![2소켓 서버의 GPU 연결](/assets/img/posts/llm-server-build/fig4-gpu-topology.svg){: width="860"}
_그림 4. 네 장으로 나누면 층마다 결과를 합치는 통신 일부가 소켓 사이를 지난다. 두 장씩 두 벌로 나누면 합치는 통신이 NVLink 쌍 안에서 끝난다._

| 구성 | 방식 | 나아지는 것 | 맞는 경우 |
| :--- | :--- | :--- | :--- |
| A. TP=4 | 모델 하나를 네 장에 나눈다 | 요청 하나의 응답 속도, KV 캐시 총량 | 동시 사용자가 많지 않고 체감 속도가 중요할 때 |
| B. DP=2 × TP=2 | 두 장씩 모델 두 벌 | 동시 처리량, 소켓 간 통신 없음. 서비스를 둘로 나눠 띄우면 한 벌이 죽어도 나머지가 받는다 | 동시 요청이 많을 때 |
| C. 혼합 | GPU 0·1 메인 모델, 2·3 은 다른 모델이나 시험용 | 여러 모델 운영, 새 모델 시험 | 교체 후보를 시험하는 기간 |

A 와 B 중 무엇이 나은지는 소켓 사이 통신이 실제로 얼마나 느린지에 달려 있어 계산만으로 정하지 않는다. 처음에는 설정이 단순한 A 로 띄우고, 9절에서 B 와 함께 재서 정한다. vLLM 은 GPU 마다 가까운 소켓의 CPU 와 메모리를 쓰도록 스스로 맞추지만, 컨테이너에 권한이 없으면 맞추지 않은 채로 뜬다. 8절 서비스 파일의 `AddCapability=CAP_SYS_NICE` 가 그 권한이다.

B 는 가중치를 두 벌 담으므로 KV 캐시 자리가 A 의 절반이다. 아래의 0.80 한도에서 네 장을 합쳐 A 가 약 102 GiB, B 가 약 50 GiB 다. 긴 문서를 붙인 요청이 많으면 B 는 처리량이 높아도 동시에 받는 수가 먼저 막힌다.

### 메모리 예산

A 구성에서 GPU 한 장의 메모리를 나눠 본다. A6000 은 ECC 를 끄면 `nvidia-smi` 에 49,140 MiB 로 나오므로 장당 48 GiB 로 잡는다. ECC 를 켜면 16분의 1 이 오류 정정용으로 빠져 46,000 MiB 쯤이 된다. `nvidia-smi -q -d ECC` 로 먼저 확인한다. 메인 모델이 쓸 한도는 `--gpu-memory-utilization 0.80` 으로 정하고, 남은 20 % 가운데 일부에 임베딩과 재순위 모델을 올린다.

| GPU 한 장 | 크기 |
| :--- | ---: |
| 전체 | 48 GiB |
| 메인 모델 한도 (0.80) | 38.4 GiB |
| 그중 가중치 | 12.9 GiB |
| 그중 KV 캐시, 고정 상태, 활성값, CUDA 그래프 | 25.5 GiB |
| 임베딩 또는 재순위 모델 한도 (GPU 2, 3 에 0.08 씩) | 3.8 GiB |
| 여유 | GPU 0, 1 은 9.6 GiB, GPU 2, 3 은 5.8 GiB |

bge-m3 는 FP16 가중치가 1.14 GB 라 3.8 GiB 안에 넉넉히 들어간다.

![GPU 별 메모리 배치](/assets/img/posts/llm-server-build/fig5-vram-layout.svg){: width="860"}
_그림 5. 가중치는 네 장에 고르게 나뉘고, 메인 모델 한도 안에서 남는 몫 대부분이 KV 캐시로 간다. 임베딩과 재순위 모델은 한도 바깥의 여유에 들어간다._

동시 사용량으로 확인해 본다. 32명이 각자 32,768 토큰을 채운 경우다.

| | MTP 로 토큰 3개를 추측 (8절 설정) | MTP 끔 |
| :--- | ---: | ---: |
| KV 캐시 | 64 GiB | 64 GiB |
| MTP 층의 KV 캐시 | 4 GiB | 없음 |
| 고정 상태 | 다섯 벌씩 22.9 GiB | 두 벌씩 9.2 GiB |
| 합계 | 90.9 GiB | 73.2 GiB |
| GPU 한 장의 몫 | 22.7 GiB | 18.3 GiB |

8절 설정으로도 25.5 GiB 안에 들어가지만, 활성값과 CUDA 그래프(커널 호출 순서를 미리 녹화해 둔 것)까지 넣으면 여유가 거의 없다. ECC 를 켜면 25.5 GiB 가 23.1 GiB 로 줄어 더 빠듯하다. 모자라면 MTP 를 끈다. 실제 용량은 기동 로그의 `GPU KV cache size` 로 확인한다.

* * *

## 6. 서버 사양 점검

| 항목 | 평가 | 조치 |
| :--- | :--- | :--- |
| 시스템 메모리 | 최소선이다 | 256 GB 로 늘리고 소켓별 메모리 채널을 고르게 채운다 |
| OS 디스크 | 용량은 충분하다. 다만 컨테이너 이미지가 기본으로 여기에 쌓인다 | 컨테이너 저장소를 데이터 디스크로 옮긴다 |
| 데이터 SSD | 모델 대여섯 개와 이미지, 대화 기록이 들어간다 | NVMe 로 둔다. 여러 버전을 보관하려면 4 TB |
| 전원 | GPU 만 1,200 W 라 서버 전원부와 냉각이 감당해야 한다 | 랙 서버라면 A6000 장착을 벤더가 지원하는지 확인한다 |

시스템 메모리 128 GB 는 VRAM 합계 192 GB 보다 작고, 2소켓 서버에 이만큼만 꽂으면 소켓마다 메모리 채널이 절반만 채워지는 구성이 흔하다. 시스템 메모리를 따로 쓰는 것도 많다. Qwen4-35B-A3B 의 n-gram 테이블은 BF16 이면 41 GB, FP8 이면 20.5 GB 이고, SGLang 의 HiCache 와 문서 파싱도 여기를 쓴다.

데이터 디스크는 모델을 띄울 때마다 수십 GB 를 읽는다. 56 GB 를 순차로 읽는다고 하면 초당 3 GB 를 내는 NVMe 로 19초, 초당 0.55 GB 인 SATA SSD 로 102초다.

10 GbE 는 같은 파일을 옮기는 데 45초(프로토콜 부담을 뺀 값)가 걸려 모델 반입과 백업에는 넉넉하다. 하지만 서버 여러 대를 텐서 병렬로 묶기에는 느리므로, 나중에 서버를 늘릴 때는 서버마다 같은 모델을 띄우고 요청을 나눠 보낸다.

* * *

## 7. 설치: BIOS, RHEL, 드라이버

이 절과 8절의 패키지 설치 명령은 저장소에 연결된 상태를 기준으로 적었다. 분리망에서는 그대로 실패하므로, 서버를 분리망에 넣기 전에 패키지 설치까지 마쳐 둔다. 그럴 수 없으면 인터넷이 되는 같은 버전의 RHEL 에서 `dnf reposync --download-metadata` 로 저장소를 받아 옮기고, `/etc/yum.repos.d/` 에 `baseurl=file:///...` 로 등록한 뒤 같은 `dnf install` 을 실행한다.

### BIOS

- Above 4G Decoding 과 Resizable BAR 를 켠다
- GPU 0·1, 2·3 에 NVLink 브리지를 단다. 각 쌍이 같은 소켓에 연결된 슬롯인지 보드 설명서에서 확인한다
- Secure Boot 를 유지할지 정한다. RHEL 10 은 Red Hat 이 서명한 드라이버를 쓰면 그대로 켜 둘 수 있다. RHEL 9 는 커널이 바뀔 때마다 서버에서 모듈을 다시 빌드하는 DKMS 방식이라, 직접 만든 키를 MOK 로 등록하거나 Secure Boot 를 꺼야 한다

### RHEL 기본 설정

예시는 RHEL 9 기준이다. RHEL 10 은 저장소 이름의 9 를 10 으로 바꾸고 EPEL 은 켜지 않는다. EPEL 은 DKMS 를 받으려고 쓰는 것이고, RHEL 10 드라이버가 든 Extensions 저장소와 함께 켜는 것은 Red Hat 이 권하지 않는다.

```bash
# 구독 저장소와 EPEL
sudo subscription-manager repos \
  --enable=rhel-9-for-x86_64-appstream-rpms \
  --enable=rhel-9-for-x86_64-baseos-rpms \
  --enable=codeready-builder-for-rhel-9-x86_64-rpms
sudo dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
sudo dnf install -y podman tuned numactl pciutils policycoreutils-python-utils dnf-plugins-core

# GPU 서버용 성능 프로파일을 고르고, 새 커널로 다시 켠다
sudo systemctl enable --now tuned
sudo tuned-adm profile accelerator-performance
sudo dnf update -y && sudo reboot
```

데이터 SSD 를 `/data` 에 붙이고, 이미지를 하나도 받기 전에 컨테이너 이미지 저장 위치를 이 디스크로 옮긴다.

> `mkfs.xfs` 는 장치의 기존 데이터를 지운다. `lsblk` 로 빈 데이터 디스크가 맞는지 확인하고 장치 이름을 바꿔 적은 뒤 실행한다.
{: .prompt-warning }

```bash
lsblk                                    # 데이터 SSD 장치 이름 확인 (예: /dev/nvme1n1)
sudo mkfs.xfs /dev/nvme1n1
echo "UUID=$(sudo blkid -s UUID -o value /dev/nvme1n1) /data xfs defaults,noatime 0 0" \
  | sudo tee -a /etc/fstab
sudo mkdir -p /data && sudo mount -a
sudo mkdir -p /data/models /data/containers/storage /data/vllm-cache /data/webui /data/backup

# 컨테이너 저장소를 /data 로 옮기고 SELinux 라벨을 기본 위치와 같게 맞춘다
sudo semanage fcontext -a -e /var/lib/containers /data/containers
sudo restorecon -R -v /data/containers

# RHEL 10 은 기본 파일이 /usr/share 에만 있으므로 복사해서 고친다
[ -f /etc/containers/storage.conf ] || sudo cp /usr/share/containers/storage.conf /etc/containers/
sudo sed -i 's|^#* *graphroot = .*|graphroot = "/data/containers/storage"|' /etc/containers/storage.conf
sudo podman info | grep graphRoot:       # /data/containers/storage 가 나와야 한다
```

### NVIDIA 드라이버

드라이버는 오픈 커널 모듈로 설치한다. NVIDIA 가 570 이후 버전부터 패키지를 이 방식으로 정리했고, Ampere 는 오픈 커널 모듈을 지원한다. 화면 출력이 없는 서버라 연산용 패키지만 넣는다.

RHEL 10.1 이상은 Red Hat 이 서명한 사전 컴파일 모듈을 쓴다. 커널 모듈은 Extensions 저장소에, 사용자 공간 드라이버는 Supplementary 저장소에 있다.

```bash
sudo subscription-manager repos \
  --enable=rhel-10-for-x86_64-extensions-rpms \
  --enable=rhel-10-for-x86_64-supplementary-rpms
sudo dnf install -y kmod-nvidia-open nvidia-driver-cuda
sudo reboot
```

RHEL 9 는 NVIDIA 저장소에서 DKMS 방식으로 설치한다.

```bash
sudo dnf install -y kernel-devel-matched kernel-headers
sudo dnf config-manager --add-repo \
  https://developer.download.nvidia.com/compute/cuda/repos/rhel9/x86_64/cuda-rhel9.repo
sudo dnf clean expire-cache
sudo dnf module enable -y nvidia-driver:open-dkms
sudo dnf install -y nvidia-driver-cuda kmod-nvidia-open-dkms
sudo reboot
```

재부팅한 뒤 GPU 와 연결 상태를 확인한다.

```bash
nvidia-smi                    # GPU 4장, 드라이버 버전(580 이상), 지원 CUDA 버전
nvidia-smi topo -m            # GPU 사이 연결(NV# 는 NVLink, SYS 는 소켓 간)과 GPU 별 NUMA 노드
nvidia-smi nvlink --status
sudo systemctl enable --now nvidia-persistenced
```

`topo -m` 의 GPU 0 과 1 사이에 `NV#` 가 보이면 브리지가 연결된 것이다. NUMA Affinity 열이 그 GPU 가 붙은 소켓을 알려 준다.

* * *

## 8. 설치: 컨테이너와 서비스 등록

### Podman 과 NVIDIA CDI

RHEL 의 기본 컨테이너 도구는 Podman 이다. Podman 에서는 CDI(Container Device Interface)라는 장치 정의 파일로 GPU 를 컨테이너에 넘긴다. NVIDIA Container Toolkit 1.18 부터는 드라이버를 바꾸거나 재부팅할 때 이 파일을 systemd 서비스가 다시 만든다.

```bash
curl -s -L https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo \
  | sudo tee /etc/yum.repos.d/nvidia-container-toolkit.repo
sudo dnf install -y nvidia-container-toolkit
sudo systemctl enable --now nvidia-cdi-refresh.path nvidia-cdi-refresh.service

nvidia-ctk cdi list           # nvidia.com/gpu=0 ~ 3 과 all 이 보이면 된다
```

`/usr/share/containers/oci/hooks.d/oci-nvidia-hook.json` 파일이 있으면 CDI 와 충돌하므로 지운다. Docker CE 도 RHEL 8, 9, 10 을 지원하지만 podman 과 runc 를 지워야 하고 Red Hat 의 지원 범위를 벗어난다.

### 모델과 이미지 반입

모델과 이미지는 인터넷이 되는 PC 에서 받아 해시를 기록하고, 해시 파일은 따로 옮긴다. 반입 절차와 공급망 점검 항목은 [8장](/posts/ax-air-gapped/) 5절에 있다. 모델 폴더는 서버의 `/data/models` 에 둔다.

```bash
# 인터넷 쪽 PC
python3 -m venv ~/hf && ~/hf/bin/pip install -U huggingface_hub
~/hf/bin/hf download Qwen/Qwen3.8-27B        --local-dir models/Qwen3.8-27B
~/hf/bin/hf download BAAI/bge-m3             --local-dir models/bge-m3
~/hf/bin/hf download BAAI/bge-reranker-v2-m3 --local-dir models/bge-reranker-v2-m3

# LiteLLM 과 PostgreSQL, AnythingLLM 을 쓰면 함께 적는다
IMAGES="docker.io/vllm/vllm-openai:<버전 태그>
  docker.io/lmsysorg/sglang:<버전 태그>
  ghcr.io/open-webui/open-webui:<버전 태그>"
for i in $IMAGES; do podman pull "$i"; done
podman save -m -o images.tar $IMAGES           # -m 은 이미지 여러 개를 한 파일에 담는다
find models images.tar -type f -exec sha256sum {} + > SHA256SUMS

# 분리망 서버: 옮겨 온 폴더에서 해시를 확인하고 제자리에 둔다
sha256sum --quiet -c SHA256SUMS
sudo cp -r models/. /data/models/
sudo podman load -i images.tar

# 반입한 이미지로 GPU 가 보이는지 확인한다
sudo podman run --rm --device nvidia.com/gpu=all --security-opt=label=disable \
  --entrypoint nvidia-smi docker.io/vllm/vllm-openai:<버전 태그> -L
```

이미지는 `latest` 대신 시험을 마친 버전 태그로 고정한다(예: `v0.35.0`). bge-m3 의 공식 저장소에는 safetensors 가 없고 `pytorch_model.bin` 만 있다. vLLM 은 이 파일을 그 안의 코드가 실행되지 않는 방식(`weights_only=True`)으로 읽는다.

### Quadlet 으로 vLLM 등록

Quadlet 은 systemd 유닛 파일 형식으로 적어 둔 컨테이너 설정을 Podman 이 systemd 서비스로 만들어 주는 기능이다. 서버가 재부팅되면 같이 올라오고, 죽으면 다시 띄우고, 로그는 `journalctl` 로 본다.

먼저 컨테이너끼리 이름으로 통신할 네트워크와 공용 환경 파일을 만든다. 환경 파일은 `/etc/llm` 폴더를 만들어 두고, 키가 들어 있으므로 권한을 600 으로 한다.

```text
# /etc/containers/systemd/llm.network
[Network]
NetworkName=llm
```

```text
# /etc/llm/llm.env
VLLM_API_KEY=<openssl rand -hex 32 로 만든 값>
HF_HUB_OFFLINE=1
```

메인 모델 서비스다.

```text
# /etc/containers/systemd/vllm-main.container
[Unit]
Description=vLLM Qwen3.8-27B (GPU 0-3)

[Container]
ContainerName=vllm-main
Image=docker.io/vllm/vllm-openai:<버전 태그>
AddDevice=nvidia.com/gpu=all
SecurityLabelDisable=true
AddCapability=CAP_SYS_NICE
Network=llm.network
PublishPort=127.0.0.1:8000:8000
Volume=/data/models:/models:ro
Volume=/data/vllm-cache:/root/.cache/vllm
EnvironmentFile=/etc/llm/llm.env
PodmanArgs=--ipc=host
HealthCmd=curl -sf http://localhost:8000/health
HealthInterval=30s
HealthStartPeriod=25m
Notify=healthy
Exec=/models/Qwen3.8-27B --served-model-name qwen3.8-27b \
     --tensor-parallel-size 4 --max-model-len 131072 \
     --gpu-memory-utilization 0.80 --enable-prefix-caching \
     --reasoning-parser qwen3 \
     --enable-auto-tool-choice --tool-call-parser qwen3_coder \
     --mm-encoder-tp-mode data \
     --speculative-config '{"method":"mtp","num_speculative_tokens":3}' \
     --default-chat-template-kwargs '{"enable_thinking": false}' \
     --override-generation-config '{"temperature": 0.7, "top_p": 0.8}'

[Service]
Restart=always
TimeoutStartSec=1800

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl start --no-block vllm-main    # 모델이 응답할 때까지 기다리지 않고 바로 돌아온다
journalctl -u vllm-main -f                   # 첫 기동은 컴파일과 CUDA 그래프 캡처로 몇 분 걸린다
```

옵션을 정한 이유는 아래와 같다.

- `--max-model-len 131072` 는 모델이 지원하는 262,144 의 절반이다. 긴 요청 하나가 KV 캐시를 혼자 차지하는 것을 막는다
- `--gpu-memory-utilization` 의 기본값은 1.0 이다. 같은 GPU 에 임베딩과 재순위 모델을 함께 올리려고 0.80 으로 낮춘다
- vLLM 은 기동이 끝날 때 남은 메모리를 한 번 재서 KV 캐시 크기를 정한다. 그 사이에 다른 서비스가 같은 GPU 를 쓰지 않도록 `Notify=healthy`(Podman 5.0 이상)로 메인 모델이 응답할 때까지 기다리게 하고, 임베딩과 재순위 서비스는 그 뒤에 띄운다
- Quadlet 은 시작할 때마다 컨테이너를 새로 만들므로, 컴파일 결과를 `/data/vllm-cache` 에 남겨 매번 다시 컴파일하지 않게 한다
- `--reasoning-parser` 와 `--tool-call-parser` 는 vLLM 레시피의 값이다. 추론 과정과 도구 호출을 API 응답의 정해진 필드로 나눠 준다
- `--mm-encoder-tp-mode data` 는 이미지 인코더를 GPU 마다 통째로 두고 이미지를 나눠 처리한다. 가중치가 5절의 표보다 장당 0.6 GiB 늘어난다
- `--speculative-config` 는 2절의 MTP 다. Ampere 에서 기동 중 오류가 나면 이 줄을 빼고 다시 띄운다
- `--override-generation-config` 는 요청에 값이 없을 때 쓸 온도와 top_p 다. 모델 폴더에 든 기본값(1.0, 0.95)은 생각 모드용이라, 생각 모드를 끌 때의 모델 카드 권장값으로 바꾼다. 깊은 추론용 프리셋에는 1.0 과 0.95 를 따로 적는다
- 이미지 입력을 쓰지 않는다면 `--language-model-only` 를 더해 이미지 인코더 몫의 메모리를 KV 캐시로 돌린다
- API 키는 `VLLM_API_KEY` 환경 변수로 넘긴다. 명령줄에 적지 않아야 `ps` 나 로그에 남지 않는다

### 임베딩, 재순위, 채팅 화면

임베딩과 재순위 모델도 같은 형식으로 등록한다. 메인 서비스 파일을 복사해 파일 이름과 `Description`, `ContainerName` 을 서비스 이름으로 바꾸고, `[Unit]` 에 `After=vllm-main.service` 를 더한다. 서버 밖에서 부를 일이 없으므로 `PublishPort` 는 뺀다. `AddDevice` 와 `Exec` 는 아래 값으로 바꾼다.

| 서비스 | `AddDevice` | `Exec` |
| :--- | :--- | :--- |
| vllm-embed | `nvidia.com/gpu=2` | `/models/bge-m3 --served-model-name bge-m3 --gpu-memory-utilization 0.08` |
| vllm-rerank | `nvidia.com/gpu=3` | `/models/bge-reranker-v2-m3 --served-model-name bge-reranker --gpu-memory-utilization 0.08` |

vLLM 이 모델 구조를 보고 임베딩용인지 판단하는데, 인식하지 못하면 `--runner pooling` 을 더한다.

Open WebUI 는 GPU 가 필요 없다.

```text
# /etc/containers/systemd/open-webui.container
[Container]
ContainerName=open-webui
Image=ghcr.io/open-webui/open-webui:<버전 태그>
Network=llm.network
PublishPort=127.0.0.1:3000:8080
Volume=/data/webui:/app/backend/data:Z
EnvironmentFile=/etc/llm/webui.env

[Service]
Restart=always

[Install]
WantedBy=multi-user.target
```

```text
# /etc/llm/webui.env  (권한 600)
OPENAI_API_BASE_URL=http://vllm-main:8000/v1
OPENAI_API_KEY=<llm.env 의 VLLM_API_KEY 와 같은 값>
ENABLE_OLLAMA_API=false
OFFLINE_MODE=true
WEBUI_SECRET_KEY=<openssl rand -hex 32 로 만든 값>

RAG_EMBEDDING_ENGINE=openai
RAG_EMBEDDING_MODEL=bge-m3
RAG_OPENAI_API_BASE_URL=http://vllm-embed:8000/v1
RAG_OPENAI_API_KEY=<llm.env 의 VLLM_API_KEY 와 같은 값>

ENABLE_RAG_HYBRID_SEARCH=true
RAG_RERANKING_ENGINE=external
RAG_RERANKING_MODEL=bge-reranker
RAG_EXTERNAL_RERANKER_URL=http://vllm-rerank:8000/v1/rerank
RAG_EXTERNAL_RERANKER_API_KEY=<llm.env 의 VLLM_API_KEY 와 같은 값>
```

```bash
sudo systemctl daemon-reload
sudo systemctl start --no-block vllm-embed vllm-rerank open-webui
```

같은 `llm` 네트워크 안에서는 컨테이너 이름이 그대로 주소가 된다. 재순위 모델은 하이브리드 검색을 켜야 쓰이고, `OFFLINE_MODE` 는 업데이트 확인과 모델 내려받기를 막는다. 주소와 키, 검색 설정은 처음 기동할 때 데이터베이스에 저장되므로, 나중에 바꿀 때는 이 파일이 아니라 관리자 설정에서 고친다. AnythingLLM 은 LLM 공급자와 임베딩 공급자를 모두 Generic OpenAI 로 고르고 같은 주소와 키를 넣는다.

HWP 는 대부분의 문서 검색 도구가 읽지 못한다. 색인할 문서에 HWP 가 있다면 그 전에 PDF 나 DOCX 로 바꾸는 단계를 따로 둔다.

### Nginx 와 방화벽

```bash
sudo dnf install -y nginx
sudo setsebool -P httpd_can_network_connect 1
sudo firewall-cmd --add-service=https                 # 지금 설정과 영구 설정에 한 번씩 연다
sudo firewall-cmd --permanent --add-service=https
```

`httpd_can_network_connect` 를 켜지 않으면 SELinux 가 Nginx 의 연결을 막아 502 오류가 난다. `firewall-cmd --reload` 는 Podman 이 만든 방화벽 규칙까지 지워 컨테이너 포트를 끊으므로 쓰지 않는다. 이미 했다면 `sudo podman network reload --all` 로 되살린다. 아래 설정의 `llm.crt` 와 `llm.key` 는 미리 만들어 둔 서버 인증서다.

```text
# /etc/nginx/conf.d/llm.conf
server {
    listen 443 ssl;
    server_name <서버 주소>;
    ssl_certificate     /etc/pki/tls/certs/llm.crt;
    ssl_certificate_key /etc/pki/tls/private/llm.key;
    client_max_body_size 100m;

    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_buffering off;
    proxy_read_timeout 600s;

    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}
```

```bash
sudo nginx -t && sudo systemctl enable --now nginx
```

Open WebUI 화면은 답을 WebSocket 으로 받으므로 `Upgrade` 헤더를 넘긴다. API 를 직접 부르는 스크립트는 HTTP 스트림으로 받으므로, Nginx 가 응답을 모았다가 보내지 않도록 `proxy_buffering` 을 끈다. 긴 답변이 끊기지 않게 읽기 시간 제한도 늘린다.

개발자용 API 는 LiteLLM 컨테이너를 같은 `llm` 네트워크에 올리고 `PublishPort=127.0.0.1:4000:4000` 으로 연 다음, Nginx 에 `location /v1/` 을 하나 더 만들어 4000번 포트로 넘긴다. 프록시 설정은 `server` 블록에 적어 두었으므로 여기에도 그대로 적용된다. 사람마다 키를 발급하고 회수하는 기능은 PostgreSQL 이 있어야 동작하므로 데이터베이스 컨테이너도 함께 둔다.

* * *

## 9. 동작 확인과 벤치마크

### 동작 확인

```bash
VLLM_API_KEY=$(sudo grep '^VLLM_API_KEY=' /etc/llm/llm.env | cut -d= -f2)
curl http://127.0.0.1:8000/v1/chat/completions \
  -H "Authorization: Bearer $VLLM_API_KEY" -H "Content-Type: application/json" \
  -d '{"model": "qwen3.8-27b",
       "messages": [{"role": "user", "content": "리눅스에서 디스크 사용량을 확인하는 명령을 알려줘"}]}'
```

기동 로그에서 `GPU KV cache size` 를 찾아 5절의 예산과 맞는지 본다. `Maximum concurrency` 는 모든 요청이 `--max-model-len` 을 끝까지 채운다고 본 수라 실제로 받을 수 있는 요청 수보다 훨씬 작게 나온다.

### 측정할 것

엔진과 배치는 같은 입력으로 재서 정한다. 재는 값은 세 가지다.

- 첫 토큰까지의 시간(TTFT, time to first token): 질문을 보내고 답이 나오기 시작할 때까지
- 토큰당 시간(TPOT, time per output token): 답이 나오기 시작한 뒤 토큰 하나에 걸리는 시간. 사용자 한 명이 체감하는 속도다
- 전체 처리량: 서버 전체가 초당 만드는 토큰 수

동시 요청 수를 1, 8, 16, 32 로 바꿔 가며 잰다. 입력 길이는 실제 사용에 맞춘다. 문서 질의에는 검색 결과가 붙으므로 여기서는 4,000 토큰으로 잡는다.

| | TP=4 | DP=2 × TP=2 |
| :--- | :--- | :--- |
| vLLM | `--tensor-parallel-size 4` | `--data-parallel-size 2 --tensor-parallel-size 2` |
| SGLang | `--tp 4` | `--dp 2 --tp 2` |

측정 도구는 vLLM 의 `vllm bench serve` 하나로 통일한다. OpenAI 호환 서버면 SGLang 에도 그대로 붙는다. `prefix_repetition` 은 같은 앞부분 뒤에 다른 내용을 붙인 요청을 만들어, 시스템 프롬프트와 문서를 붙인 질문과 비슷하다. MTP 는 무작위 토큰에서는 이득이 나오지 않으므로 엔진을 비교할 때는 양쪽 모두 끄고, 켰을 때의 이득은 평가 세트의 실제 질문으로 따로 잰다.

```bash
# bench <포트> <동시 요청 수>. 동작 확인에서 넣은 VLLM_API_KEY 를 그대로 쓴다
bench() {
  sudo podman run --rm --network host --security-opt=label=disable \
    -v /data/models:/models:ro -e HF_HUB_OFFLINE=1 -e OPENAI_API_KEY="$VLLM_API_KEY" \
    --entrypoint vllm docker.io/vllm/vllm-openai:<버전 태그> bench serve \
    --host 127.0.0.1 --port "$1" --max-concurrency "$2" --num-prompts 200 \
    --model /models/Qwen3.8-27B --served-model-name qwen3.8-27b \
    --dataset-name prefix_repetition --prefix-repetition-num-prefixes 10 \
    --prefix-repetition-prefix-len 3500 --prefix-repetition-suffix-len 500 \
    --prefix-repetition-output-len 500 --ignore-eos
}

# vLLM: vllm-main.container 에서 --speculative-config 줄을 뺀 뒤 다시 띄우고 잰다
sudo systemctl daemon-reload && sudo systemctl restart vllm-main
bench 8000 16
```

SGLang 은 메인 서비스를 멈추고 같은 GPU 에 띄운다.

```bash
sudo systemctl stop vllm-main
sudo podman run -d --name sglang-test \
  --device nvidia.com/gpu=all --security-opt=label=disable --ipc=host \
  --network host -v /data/models:/models:ro \
  docker.io/lmsysorg/sglang:<버전 태그> \
  sglang serve --model-path /models/Qwen3.8-27B --served-model-name qwen3.8-27b \
    --tp 4 --mem-fraction-static 0.80 --context-length 131072 \
    --mamba-full-memory-ratio 2.6 \
    --reasoning-parser qwen3 --tool-call-parser qwen3_coder \
    --host 127.0.0.1 --port 30000
# 기동이 끝날 때까지 기다린다. 10분이 넘으면 Ctrl+C 로 멈추고 podman logs 로 오류를 본다
until curl -sf http://127.0.0.1:30000/health; do sleep 10; done
sudo podman logs sglang-test 2>&1 | grep max_running_requests
bench 30000 16

# 다 재면 뺀 --speculative-config 줄을 되돌리고 원래 서비스를 다시 띄운다
sudo podman rm -f sglang-test && sudo systemctl daemon-reload
sudo systemctl start --no-block vllm-main
```

`--mamba-full-memory-ratio` 는 고정 상태와 KV 캐시에 메모리를 나누는 비율이다. 기본값 0.9 로는 짧은 요청에서 상태 자리가 먼저 차서 동시 요청 수가 조용히 줄어든다. SGLang 은 투기적 디코딩을 꺼도 요청마다 상태를 다섯 벌 잡으므로, 길이 4,500 토큰이면 상태가 KV 캐시의 2.6 배다. 로그의 `max_running_requests` 가 재려는 동시 요청 수보다 작으면 이 값을 올린다. 어텐션 커널 오류가 나면 `--attention-backend triton` 으로 바꿔 본다.

결과가 비슷하면 vLLM 을 그대로 둔다. 앞부분이 겹치는 요청에서 SGLang 의 첫 토큰 시간이 뚜렷이 짧으면 SGLang 으로 바꾼다. DP=2 × TP=2 는 요청 하나의 속도 상한이 TP=4 의 절반이다. 동시 16명 이상에서 처리량이 뚜렷이 높고, 한 명일 때의 속도도 읽는 속도보다 빠르면 B 구성으로 옮긴다.

* * *

## 10. 운영

### 접근 제어

- 방화벽은 443 만 연다. 서빙 엔진은 127.0.0.1 과 컨테이너 네트워크에만 둔다
- SELinux 는 enforcing 으로 둔다. GPU 컨테이너만 라벨 검사를 끄고(`SecurityLabelDisable`), 나머지 컨테이너는 볼륨에 `:Z` 를 붙여 라벨을 맞춘다
- SSO(OIDC)를 쓴다면 Open WebUI 를 거기에 붙여 계정을 따로 만들지 않게 한다
- 개발자용 API 키는 사람마다 따로 발급해 사용량을 보고, 필요하면 회수한다

데이터 등급, 검색 단계의 권한 필터, 로그 보관 범위는 [8장](/posts/ax-air-gapped/) 7절과 8절의 기준을 그대로 따른다.

### 모니터링과 백업

- vLLM 은 `/metrics` 로 Prometheus 지표를 낸다. SGLang 은 `--enable-metrics` 를 켠다. 대기 중인 요청 수, KV 캐시 사용률, TTFT 를 본다
- GPU 온도, 전력, 메모리 오류는 DCGM Exporter 로 모은다
- 대화 기록과 벡터 DB 가 든 `/data/webui` 는 10 GbE 로 NAS 에 정기 백업한다. 모델 파일은 해시만 남겨 두면 다시 반입할 수 있다

### 갱신

- 새 버전 이미지는 C 구성으로 GPU 한 쌍에 띄워 평가 세트를 돌려 본 뒤 바꾼다
- Qwen4-35B-A3B 는 vLLM 이나 SGLang 이 Ampere 경로를 공식 레시피에 올리면 같은 방법으로 시험한다

### 소음과 발열

A6000 은 블로워 팬 방식이라 네 장이 동시에 최대 부하로 돌면 소리가 크다. 서버실이 아닌 곳에 둔다면 `sudo nvidia-smi -pl 250` 처럼 전력 상한을 낮추는 방법이 있다. 속도가 얼마나 줄어드는지는 9절의 방법으로 재 보고 정한다. 이 설정은 재부팅하면 풀리므로 systemd 서비스로 기동 때마다 적용한다.

* * *

## 11. 정리

| 질문 | 답 |
| :--- | :--- |
| A6000 에서 어떤 정밀도를 쓰는가 | BF16 원본이 기본이다. 줄여야 하면 4비트 가중치를 쓴다. FP8 과 FP4 는 가중치만 줄고 연산은 16비트로 한다 |
| 메인 모델은 | Qwen3.8-27B 다. BF16 56 GB 로 네 장에 넉넉히 들어가고 Apache 2.0 이다 |
| KV 캐시는 얼마나 드는가 | 토큰당 64 KiB 이고, 여기에 길이와 무관한 상태가 요청마다 여러 벌 붙는다. 32명이 32,768 토큰씩 채우면 MTP 를 켰을 때 장당 22.7 GiB, 껐을 때 18.3 GiB 다 |
| 생성 속도의 상한은 | 네 장으로 나누면 요청 하나에 약 60 토큰/초, 두 장이면 약 30 토큰/초다. 투기적 디코딩을 켜면 이보다 빨라질 수 있다 |
| 서빙 엔진은 | vLLM 으로 시작하고 SGLang 과 같은 조건으로 재서 정한다. API 가 같아 바꾸기 쉽다 |
| 2소켓 서버의 배치는 | TP=4 로 시작해 DP=2 × TP=2 와 비교한다. NVLink 쌍은 같은 소켓의 GPU 끼리 묶는다 |
| RHEL 에서 GPU 컨테이너는 | Podman 과 CDI 로 넘기고 Quadlet 으로 systemd 서비스에 등록한다 |
| 자주 막히는 곳은 | 생각 모드 기본값, 레시피의 FP8 KV 캐시 옵션, SELinux 의 Nginx 차단, 하이브리드 모델의 상태 메모리, 소켓을 넘는 텐서 병렬이다 |

## 참고 자료

- NVIDIA, *NVIDIA RTX A6000 Datasheet* — 메모리 용량, 대역폭, 최대 전력, NVLink 대역폭
- Qwen Team, [*Qwen3.8-27B* 모델 카드](https://huggingface.co/Qwen/Qwen3.8-27B), Hugging Face — 층 구성, 어텐션 헤드, 컨텍스트 길이, 생각 모드, 온도 권장값, 라이선스
- Qwen Team, [*Qwen4-35B-A3B* 모델 카드](https://huggingface.co/Qwen/Qwen4-35B-A3B), Hugging Face — 활성 파라미터, n-gram 임베딩, 라이선스
- Qwen Team, [*Qwen3.8-Flash-Next* 모델 카드](https://huggingface.co/Qwen/Qwen3.8-Flash-Next), Hugging Face — 구조와 라이선스
- vLLM, [*Qwen3.8-27B 레시피*](https://recipes.vllm.ai/Qwen/Qwen3.8-27B) — 실행 옵션, 최소 버전, 체크포인트 종류
- vLLM, [*Qwen4-35B-A3B 레시피*](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B)와 [공개 첫날 지원 공지](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) — 지원 하드웨어, 최소 버전, GPU 상주 메모리, 호스트 메모리
- vLLM, [*Qwen3.8-Flash-Next 레시피*](https://recipes.vllm.ai/Qwen/Qwen3.8-Flash-Next) — 체크포인트 크기, n-gram 테이블의 호스트 메모리 배치
- vLLM, [*Quantization: Supported Hardware*](https://docs.vllm.ai/en/latest/features/quantization/) — Ampere 에서 쓸 수 있는 양자화 커널
- vLLM, [*Optimization and Tuning*](https://docs.vllm.ai/en/latest/configuration/optimization/) — KV 캐시 크기를 정하는 방식, 소켓에 맞춘 CPU 와 메모리 배치
- vLLM, [*Automatic Prefix Caching*](https://docs.vllm.ai/en/latest/features/automatic_prefix_caching/) — 하이브리드 모델에서 상태를 저장하는 위치와 재사용 단위
- H. B. Ademtew, [*Running Qwen3.5-27B on a Single A100*](https://henokb.github.io/blog/qwen-a100.html) — Ampere 에서 vLLM 으로 돌린 사례
- SGLang, [*Qwen3.8-27B 쿡북*](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen3.8-27B), [*Qwen4-35B-A3B 쿡북*](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B), [*Install*](https://docs.sglang.io/get_started/install.html) — 고정 상태 크기와 메모리 비율 계산, FP8 인덱서 요구 조건, CUDA 13 이미지
- W. Kwon et al., "Efficient Memory Management for Large Language Model Serving with PagedAttention", *SOSP*, 2023 — KV 캐시 블록 관리
- L. Zheng et al., "SGLang: Efficient Execution of Structured Language Model Programs", *NeurIPS*, 2024 — RadixAttention
- Z. Xie et al., "Strata: Hierarchical Context Caching for Long Context Language Model Serving", *OSDI*, 2026 — CPU 메모리까지 넓힌 KV 캐시 계층
- Niko1221, [*Strata*](https://github.com/Niko1221/Strata), GitHub — 전문가 오프로딩 방식, 지원 GPU, 묶음 처리와 멀티 GPU 방식
- NVIDIA, [*Driver Installation Guide: Red Hat Enterprise Linux*](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/red-hat-enterprise-linux.html) — 저장소, 오픈 커널 모듈, RHEL 10 사전 컴파일 드라이버
- Red Hat, [*Introducing a new and simplified AI accelerator driver experience on RHEL*](https://www.redhat.com/en/blog/introducing-new-and-simplified-ai-accelerator-driver-experience-rhel) — RHEL 10.1 의 드라이버 저장소와 EPEL
- NVIDIA, [*Container Toolkit Install Guide*](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html), [*CDI Support*](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/cdi-support.html) — CDI 정의 파일 생성과 자동 갱신, Podman 실행 옵션
- Docker, [*Install Docker Engine on RHEL*](https://docs.docker.com/engine/install/rhel/) — 지원 RHEL 버전과 충돌 패키지
- Red Hat, *Red Hat AI Inference Server: Supported Product and Hardware Configurations* — 지원 가속기 목록
- Podman, [*podman-systemd.unit(5)*](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html), [*podman-network-reload(1)*](https://docs.podman.io/en/latest/markdown/podman-network-reload.1.html) — Quadlet 유닛 파일의 키, 방화벽 규칙 되살리기
- Open WebUI, [*Reverse Proxy Requirements*](https://docs.openwebui.com/getting-started/advanced-topics/https/requirements) — WebSocket 헤더, 응답 버퍼링, 시간 제한
- LiteLLM, [*Virtual Keys*](https://docs.litellm.ai/docs/proxy/virtual_keys) — 사용자별 키 발급과 데이터베이스 요구 조건
