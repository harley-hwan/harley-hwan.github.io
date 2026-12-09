---
title: "(AI) 11. Local LLM 서버 구축 — 모델 선정, 서빙 엔진, GPU 배치, RHEL 설치, 운영"
description: "RTX A6000 4장을 꽂은 RHEL 서버에 Local LLM 서비스를 올리는 과정을 정리한다 — Ampere 세대에서 쓸 수 있는 정밀도와 생성 속도의 상한, 하이브리드 구조인 Qwen3.8-27B 를 고른 이유와 KV 캐시 크기, vLLM·SGLang·Strata 의 차이, 2소켓 서버에서 텐서 병렬과 데이터 병렬을 나누는 기준, 드라이버·Podman·Quadlet 설치와 서비스 등록, 벤치마크로 엔진과 배치를 정하는 방법, 그리고 운영에서 챙길 항목까지."
date: 2026-12-09 10:00:00 +0900
slug: 'llm-server-build'
categories: [Dev, AI]
series: ai
series_order: 11
tags: [ai, ax, llm, on-premise, vllm, sglang, qwen, gpu, rhel, podman, rag]
math: true
---

이번 장에서는 RTX A6000 네 장을 꽂은 서버 한 대에 Local LLM 서비스를 올리는 과정을 다루겠다. 모델과 서빙 엔진을 고르고, GPU 메모리를 계산해 배치를 정한 다음, RHEL 위에 드라이버와 컨테이너를 설치해 서비스로 등록하는 데까지 순서대로 적어 두겠다. 서버는 인터넷과 분리된 망에 둔다는 전제다. 모델과 소프트웨어 버전은 2026년 12월 기준이다. 이 분야는 몇 달 사이에도 지원 범위가 바뀌므로 설치 전에 각 프로젝트 문서를 다시 확인한다.

* * *

## 1. 서버 구성

### 기준 제원

| 항목 | 값 | 출처 |
| :--- | :--- | :--- |
| CPU | Xeon 2소켓, 합계 112 코어 이상 | 서버 구성 |
| 시스템 메모리 | 128 GB 이상 | 서버 구성 |
| 저장 장치 | OS 용 512 GB, 데이터용 SSD 2 TB 이상 | 서버 구성 |
| 네트워크 | 10 GbE | 서버 구성 |
| 운영체제 | Red Hat Enterprise Linux (RHEL) | 서버 구성 |
| GPU | NVIDIA RTX A6000 × 4 | 서버 구성 |
| GPU 메모리 | 장당 48 GB GDDR6 (ECC) | NVIDIA RTX A6000 데이터시트 |
| 메모리 대역폭 | 장당 768 GB/s | NVIDIA RTX A6000 데이터시트 |
| 최대 소비 전력 | 장당 300 W | NVIDIA RTX A6000 데이터시트 |
| GPU 간 연결 | 두 장을 잇는 NVLink 브리지, 112.5 GB/s | NVIDIA RTX A6000 데이터시트 |
| 세대 | Ampere, compute capability 8.6 | NVIDIA CUDA GPU 목록 |

### 전체 구조

사용자는 브라우저로 Nginx 를 거쳐 채팅 화면에 들어온다. 개발자가 쓰는 IDE 확장이나 스크립트는 API 게이트웨이를 거쳐 같은 모델을 부른다. 모델은 서빙 엔진이 GPU 에 올려 OpenAI 호환 API 로 열어 두고, 문서 검색에 쓰는 임베딩 모델과 재순위 모델은 메인 모델이 남긴 GPU 메모리에 함께 올린다.

![Local LLM 서비스 구성](/assets/img/posts/llm-server-build/fig1-service-architecture.svg){: width="860"}
_그림 1. 사용자 쪽에서 닿는 것은 Nginx 하나다. 서빙 엔진은 서버 안쪽 네트워크에만 열려 있고 OpenAI 호환 API 로 통신하므로, 엔진을 바꿔도 앞단은 그대로 둔다._

| 구성 요소 | 고른 것 | 하는 일 |
| :--- | :--- | :--- |
| 서빙 엔진 | vLLM (SGLang 과 비교한 뒤 확정) | 모델을 GPU 에 올리고 여러 요청을 묶어 처리한다 |
| 메인 모델 | Qwen3.8-27B | 대화, 요약, 코드, 문서 질의 |
| 임베딩 | bge-m3 | 문서 조각과 질문을 벡터로 바꾼다 |
| 재순위 | bge-reranker-v2-m3 | 검색해 온 조각을 질문과의 관련도로 다시 정렬한다 |
| 사용자 화면 | Open WebUI, 소규모 그룹에는 AnythingLLM | 대화, 문서 업로드, 사용자 권한 |
| API 게이트웨이 | LiteLLM | 개발자별 API 키, 사용량 집계, 여러 인스턴스로 요청 분배 |
| 역방향 프록시 | Nginx | HTTPS 와 접속 지점 |
| 컨테이너 | Podman, NVIDIA Container Toolkit | RHEL 기본 컨테이너 도구로 GPU 컨테이너를 돌린다 |

### 사용자 화면

화면은 용도에 따라 고른다. 셋 다 OpenAI 호환 API 로 붙으므로 한 서빙 엔진에 둘 이상을 함께 연결해도 된다.

| | Open WebUI | AnythingLLM | Dify |
| :--- | :--- | :--- | :--- |
| 성격 | ChatGPT 와 비슷한 채팅 포털 | 작업 공간별 문서 질의 | 업무용 AI 앱과 워크플로를 만드는 도구 |
| 사용자와 권한 | 그룹, 역할 기반 권한, OIDC·LDAP 연동 | Docker 판에서 다중 사용자 지원, 권한은 단순하다 | 팀과 앱 단위 |
| 문서 검색 | 내장 | 내장, 설정이 가장 쉽다 | 파이프라인을 세밀하게 짠다 |
| 라이선스 | BSD 기반 자체 라이선스, 브랜딩 표기 유지 조항이 있다 | MIT | 멀티테넌트 SaaS 를 제한하는 조건부 오픈소스 |
| 맞는 경우 | 전체 사용자가 쓰는 창구 | 10명 안팎의 팀 | 챗봇이나 자동화를 직접 만들 때 |

여기서는 전체 사용자 창구로 Open WebUI 를 두고, 문서 질의만 필요한 소규모 그룹에는 AnythingLLM 을 따로 붙이는 구성으로 정했다.

* * *

## 2. A6000 에서 쓸 수 있는 정밀도와 생성 속도

### 정밀도

Ampere 세대의 텐서 코어는 BF16, FP16, INT8 연산을 하드웨어로 지원한다. FP8 연산은 Ada 와 Hopper 부터, FP4 연산은 Blackwell 부터 들어갔다. 요즘 모델 카드와 서빙 레시피의 예시는 대부분 H100, B200 같은 GPU 를 기준으로 FP8 이나 NVFP4 체크포인트를 쓰는데, 이 형식은 A6000 에서 그대로 돌지 않거나 다른 경로로 돈다.

| 형식 | A6000 에서 | 설명 |
| :--- | :--- | :--- |
| BF16 | 쓸 수 있다 | 모델 원본 그대로다. 품질 비교의 기준으로 삼는다 |
| INT4 (AWQ, GPTQ) | 쓸 수 있다 | Marlin 커널로 돈다. 가중치 메모리가 4분의 1 남짓으로 준다 |
| FP8 | 가중치만 | Marlin 커널이 8비트로 저장된 가중치를 16비트로 풀어 계산한다(W8A16). 메모리와 읽을 바이트는 절반이 되지만 연산은 빨라지지 않고, 모델 구조에 따라 지원되지 않을 수 있다 |
| FP4 (NVFP4) | 쓸 수 없다 | Blackwell 의 FP4 연산기가 필요하다 |

**A6000 에서는 BF16 원본을 기본으로 두고, 양자화가 필요하면 INT4 를 먼저 본다.**

### 생성 속도의 상한

답을 한 토큰씩 만드는 단계에서는 토큰마다 GPU 가 맡은 가중치를 메모리에서 한 번씩 읽는다. 텐서 병렬(tensor parallel)로 모델을 여러 장에 나누면 GPU 한 장이 읽을 몫이 줄어들어 상한이 올라간다. 메모리 대역폭으로 생성 속도의 상한을 구하는 식의 유도는 [8장](/posts/ax-air-gapped/) 4절에 있다. 여러 장으로 나눌 때는 GPU 한 장 기준으로 쓴다.

$$
\text{초당 토큰 수 상한} \approx \frac{\text{GPU 한 장의 메모리 대역폭}}{\text{GPU 한 장이 맡은 가중치 바이트 수}}
$$

Qwen3.8-27B 는 이미지 인코더를 포함해 파라미터가 약 280억 개다. BF16 이면 가중치가 56 GB 다.

| 나누는 장수 | 한 장이 맡는 가중치 | 상한 (요청 하나 기준) |
| ---: | ---: | ---: |
| 1 | 56 GB | 48 GB 에 들어가지 않는다 |
| 2 | 28 GB | 27.4 토큰/초 |
| 4 | 14 GB | 54.9 토큰/초 |

이 값은 KV 캐시 읽기, GPU 간 통신, 커널 효율을 뺀 상한이라 실제 속도는 이보다 낮다. 여러 요청을 묶어 처리하면 가중치를 한 번 읽어 여러 요청에 함께 쓰므로, 요청 하나의 속도는 조금 내려가도 전체 처리량은 크게 늘어난다.

같은 식으로 보면 MoE(mixture of experts) 모델이 A6000 에서 유리한 이유가 나온다. MoE 는 토큰마다 전문가(expert) 일부만 골라 계산하므로 토큰마다 읽는 가중치가 활성 파라미터 몫뿐이다. Qwen4-35B-A3B 는 토큰마다 약 30억 개가 활성이라, 활성 파라미터만 비교하면 27B Dense 모델의 9분의 1 이다. n-gram 임베딩 조회와 KV 캐시 읽기는 여기에 따로 붙는다.

생성 속도를 더 올리는 방법으로 MTP(multi-token prediction) 투기적 디코딩이 있다. 모델에 붙은 작은 예측 층이 다음 토큰 몇 개를 미리 추측하고, 본 모델이 그것을 한 번의 계산으로 검증한다. 맞은 토큰들은 가중치를 한 번 읽어 함께 얻으므로 요청 하나의 속도가 올라간다. Qwen3.8 계열은 MTP 층을 함께 학습해 배포한다.

* * *

## 3. 모델 선정

### 후보

| 모델 | 구조 | 이 서버에서의 메모리 | 라이선스 | 판단 |
| :--- | :--- | :--- | :--- | :--- |
| Qwen3.8-27B | Dense 27B, 하이브리드 어텐션, 이미지 입력, 기본 컨텍스트 262,144 토큰 | BF16 56 GB, 네 장에 여유 있게 들어간다 | Apache 2.0 | 메인 모델 |
| Qwen4-35B-A3B | MoE, 토큰마다 3B 활성, n-gram 임베딩 20B 별도, 기본 컨텍스트 1,048,576 토큰 | BF16 에서 GPU 에 올라가는 몫 72.7 GB, n-gram 테이블은 호스트 메모리 | Apache 2.0 | A6000 지원이 확인되면 교체 후보 |
| Qwen3.8-Flash-Next | MoE 125B 와 n-gram 임베딩 51B, 토큰마다 6B 활성 | FP8 체크포인트만 172.78 GiB | Qwen Community License | 이 서버에는 맞지 않는다 |

Qwen3.8-27B 는 2026년 8월에 나와 서빙 엔진 지원이 자리를 잡았다. vLLM 은 0.17 이상에서 이 구조를 지원하고, 같은 구조 계열인 Qwen3.5-27B 를 A100(Ampere) 한 장에서 vLLM 으로 돌린 사례도 공개돼 있다.

Qwen4-35B-A3B 는 2026년 12월 4일에 나왔다. 활성 파라미터가 적어 A6000 에서 속도 이점이 크지만, vLLM 0.36 이상이 필요하고 이 글을 쓰는 시점에 이 버전은 nightly 로만 나와 있다. 공개 첫날 vLLM 이 지원을 밝힌 하드웨어는 Hopper, Blackwell, AMD MI350X·MI355X, Alibaba PPU 로 Ampere 가 없다. 이 모델은 KV 캐시를 NVFP4 로 저장하도록 학습됐고, SGLang 레시피의 FP8 인덱서 옵션은 SM90 이상을 요구한다. 그래서 엔진들이 Ampere 경로를 확인해 줄 때까지 교체를 미뤄 둔다.

Qwen3.8-Flash-Next 는 FP8 체크포인트만으로 172.78 GiB 다. 네 장을 합친 192 GiB 에서 빼면 장당 4.8 GiB 남짓이 남는데, 여기에 KV 캐시와 실행 메모리를 넣을 수 없다. 라이선스도 Apache 2.0 이 아니라 별도 검토가 필요하다.

### 하이브리드 구조와 KV 캐시

Qwen3.8-27B 의 64개 층은 Gated DeltaNet 층 세 개 다음에 어텐션 층 하나가 오는 묶음이 16번 반복된다. Gated DeltaNet 은 선형 어텐션(linear attention)의 한 종류로, 지나간 토큰을 크기가 정해진 상태 하나에 눌러 담는다. 그래서 토큰마다 KV 캐시가 쌓이는 층은 어텐션 층 16개뿐이다.

![Qwen3.8-27B 의 층 구성](/assets/img/posts/llm-server-build/fig2-hybrid-layers.svg){: width="860"}
_그림 2. 네 층마다 한 층만 토큰마다 KV 캐시를 쌓는다. 나머지 층은 대화가 길어져도 크기가 변하지 않는 상태 하나만 들고 가므로, 토큰 하나가 차지하는 KV 캐시가 같은 크기의 일반 구조보다 작다._

어텐션 층의 KV 헤드는 4개, 헤드 차원은 256 이다. BF16 으로 저장하면 토큰 하나의 KV 캐시는 다음과 같다.

$$
2 \times 16 \times 4 \times 256 \times 2\ \text{B} = 65{,}536\ \text{B} = 64\ \text{KiB}
$$

64개 층이 모두 어텐션인 구조였다면 256 KiB 로 네 배다. 대신 Gated DeltaNet 층 48개가 요청마다 고정 상태를 하나씩 가진다. 상태를 FP32 로 두면 요청 하나에 153.9 MB, BF16 으로 두면 78.4 MB 이고, 대화 길이와 상관없이 이 크기 그대로다.

| 요청 하나의 길이 | KV 캐시 | 고정 상태 (FP32) |
| ---: | ---: | ---: |
| 16,384 토큰 | 1 GiB | 153.9 MB |
| 32,768 토큰 | 2 GiB | 153.9 MB |
| 131,072 토큰 | 8 GiB | 153.9 MB |

### 생각 모드

Qwen3.8 은 답하기 전에 추론 과정을 길게 생성하는 생각(thinking) 모드가 기본으로 켜져 있고, 추론 강도의 기본값도 가장 높은 단계다. 2절의 속도로 보면 추론 토큰 수천 개를 먼저 만드는 데 수십 초에서 몇 분이 걸린다. 그래서 서버 기본값은 생각 모드를 끈 상태로 두고, 깊은 추론이 필요한 요청에만 켠다. 화면에서는 같은 모델을 빠른 답변용과 깊은 추론용 두 프리셋으로 나눠 두면 사용자가 고르기 쉽다.

> 생각 모드는 요청마다 `chat_template_kwargs` 의 `enable_thinking` 으로 켜고 끌 수 있다. 서버 기본값은 vLLM 의 `--default-chat-template-kwargs` 로 정한다.
{: .prompt-tip }

한국어 답변 품질은 모델 카드의 벤치마크로는 알 수 없다. 영어나 한자가 섞이는 경우가 있어 시스템 프롬프트로 답변 언어를 고정하고, 실제 업무 질문으로 만든 평가 세트로 확인한다. 평가 세트를 만드는 방법은 [10장](/posts/ax-pilot-evaluation/)에 있다.

* * *

## 4. 서빙 엔진

서빙 엔진은 모델을 GPU 에 올리고, 동시에 들어오는 요청을 계속 묶어 처리하고(continuous batching), KV 캐시를 블록 단위로 관리하고, OpenAI 호환 API 로 요청을 받는다. 여러 사람이 함께 쓰는 서버라면 이 기능이 갖춰진 엔진이어야 한다.

### vLLM, SGLang, Strata

| 항목 | vLLM | SGLang | Strata |
| :--- | :--- | :--- | :--- |
| 목적 | 범용 서빙 | 고성능 서빙, 앞부분이 반복되는 대화와 에이전트 요청에 강하다 | GPU 보다 큰 MoE 모델을 소비자용 GPU 한 장에서 돌린다 |
| 다중 사용자 | 지원 | 지원 | 묶음 처리 옵션은 있으나 문서가 부족하다 |
| 멀티 GPU | 텐서·데이터·전문가 병렬 | 텐서·데이터·전문가 병렬 | 층을 나눠 담는 방식만 지원 |
| 앞부분 캐시 | 블록 해시로 자동 재사용 | RadixAttention 트리, HiCache 로 CPU 메모리까지 확장 | 대화 단위 재사용 |
| Qwen3.8-27B | 공식 레시피, 0.17 이상 | 공식 쿡북, v0.5.19 에서 검증 | 지원 목록에 없다 |
| Qwen4-35B-A3B | nightly 필요, Ampere 미확인 | 전용 이미지, FP8 인덱서가 SM90 이상 요구 | 지원, RTX 3090 에서 돌린 사용자 보고가 있다 |
| 모델 형식 | safetensors 원본과 양자화 체크포인트 | safetensors 원본과 양자화 체크포인트 | GGUF 저비트 양자화 |
| 튜닝 | 기본값으로 시작하기 쉽다 | 하이브리드 모델용 메모리 옵션이 많다 | 설치 프로그램 위주라 단순하다 |

### 앞부분 캐시

채팅에서는 같은 시스템 프롬프트가 모든 요청의 앞에 붙고, 문서 질의에서는 같은 문서 조각을 붙인 질문이 이어진다. 앞부분이 같으면 그 부분의 KV 캐시를 다시 계산할 필요가 없다. 이렇게 앞 요청이 계산해 둔 KV 캐시를 재사용하는 것을 앞부분 캐시(prefix caching)라 한다.

![앞부분 캐시](/assets/img/posts/llm-server-build/fig3-prefix-cache.svg){: width="860"}
_그림 3. 요청 2 는 요청 1 과 시스템 프롬프트와 문서가 같아 질문 부분만 새로 계산한다. 요청 3 은 시스템 프롬프트까지만 같으므로 문서부터 다시 계산한다._

두 엔진 모두 이 기능이 있다. vLLM 은 KV 블록을 해시로 찾아 재사용하고, SGLang 은 요청들의 앞부분을 트리로 관리하면서 캐시가 잘 맞는 순서로 요청을 처리하는 스케줄 정책을 둘 수 있다. SGLang 의 HiCache 는 GPU 에서 밀려난 KV 캐시를 CPU 메모리에 두었다가 다시 가져오는 기능이다. Stanford 와 NVIDIA 가 OSDI '26 에 낸 Strata 연구도 SGLang 위에 구현한 계층 KV 캐시다. 아래 Strata 엔진과는 이름만 같다.

### A6000 에서 확인할 것

- 두 엔진의 Qwen3.8 레시피는 H200, RTX 5090, RTX PRO 6000 같은 Hopper 와 Blackwell 장비와 AMD, Ascend 장비에서 검증됐다. Ampere 결과는 어느 쪽에도 없으므로 직접 띄워서 확인한다
- SGLang 레시피는 KV 캐시를 FP8 로 두는 `--kv-cache-dtype fp8_e4m3` 를 고정해 두었다. A6000 에서는 이 옵션을 빼고 BF16 KV 캐시로 시작한다
- SGLang 이미지는 CUDA 13 환경으로만 배포된다. 드라이버가 CUDA 13 을 지원해야 한다
- Ampere 에서 쓸 수 있는 양자화 커널은 vLLM 쪽이 더 넓다
- 같은 Ampere 라도 A100(sm80)과 A6000(sm86)은 SM 하나의 공유 메모리 크기가 달라서, A100 에서 도는 Triton 커널이 A6000 에서 자원 부족으로 실패하는 경우가 있다

Red Hat 에는 vLLM 을 기반으로 한 상용 지원 제품(Red Hat AI Inference Server)이 있다. 지원 대상이 데이터센터 GPU 로 한정돼 있고 Ampere 는 A2, A10, A16, A30, A40, A100 만 올라 있다. A6000 은 목록 밖이므로 이 서버에서는 커뮤니티가 배포하는 이미지를 쓴다.

### Strata

Strata 는 llama.cpp 의 ggml 을 바탕으로 만든 MIT 라이선스 추론 엔진이다. 자주 쓰이는 전문가만 GPU 에 올려 두고 나머지 전문가는 시스템 메모리에서 CPU 로 계산하며, n-gram 테이블은 SSD 에서 필요한 행만 읽는다. 목적이 GPU 한 장에 큰 모델을 담는 것이라, VRAM 이 192 GB 인 이 서버에서는 그 장점이 쓰이지 않는다. 멀티 GPU 는 층을 나눠 담을 뿐이라 장수를 늘려도 요청 하나의 속도는 거의 그대로다.

다만 vLLM 과 SGLang 이 Ampere 에서 아직 확인해 주지 않은 Qwen4-35B-A3B 를 미리 써 볼 수 있다. GGUF 저비트 양자화로 돌리므로 품질은 BF16 원본보다 낮을 수 있고, 교체 판단의 최종 근거로 쓰지 않는다.

**엔진은 vLLM 으로 시작하고, 9절의 벤치마크에서 SGLang 이 우리 요청 패턴에서 낫게 나오면 바꾼다.** 두 엔진 모두 OpenAI 호환 API 라서 바꿀 때 앞단은 손대지 않는다.

* * *

## 5. GPU 배치

### 텐서 병렬과 데이터 병렬

텐서 병렬은 층마다 가중치를 여러 장에 나눠 담고, 각 장이 계산한 부분 결과를 층마다 합친다(all-reduce). 토큰을 섞는 쪽(어텐션이나 Gated DeltaNet)과 FFN 쪽에서 한 번씩 합치므로 64개 층이면 토큰 하나에 128번이다. 생성 단계에서 한 번에 합치는 데이터는 은닉 벡터 하나라 5,120 × 2 B = 10 KiB 밖에 안 된다. 그래서 대역폭보다 한 번 주고받는 데 걸리는 지연 시간이 속도를 정한다.

데이터 병렬(data parallel)은 모델 전체를 여러 벌 띄우고 요청을 나눠 보낸다. 벌끼리는 주고받을 것이 없다.

### 소켓과 GPU 의 연결

GPU 는 각각 한 CPU 소켓의 PCIe 에 연결되고, 두 소켓은 UPI 로 이어진다. NVLink 브리지는 두 장씩만 잇는다. 보통 GPU 0·1 이 한 소켓, GPU 2·3 이 다른 소켓에 붙는데, 보드마다 다르므로 `nvidia-smi topo -m` 으로 확인하고 NVLink 브리지를 같은 소켓의 GPU 끼리 묶는다.

![2소켓 서버의 GPU 연결](/assets/img/posts/llm-server-build/fig4-gpu-topology.svg){: width="860"}
_그림 4. 네 장으로 나누면 층마다 결과를 합치는 통신 일부가 소켓 사이를 지난다. 두 장씩 두 벌로 나누면 합치는 통신이 NVLink 쌍 안에서 끝난다._

| 구성 | 방식 | 나아지는 것 | 맞는 경우 |
| :--- | :--- | :--- | :--- |
| A. TP=4 | 모델 하나를 네 장에 나눈다 | 요청 하나의 응답 속도, KV 캐시 총량 | 동시 사용자가 많지 않고 체감 속도가 중요할 때 |
| B. DP=2 × TP=2 | 두 장씩 모델 두 벌 | 동시 처리량, 소켓 간 통신 없음, 한 벌이 죽어도 서비스 유지 | 동시 요청이 많을 때 |
| C. 혼합 | GPU 0·1 메인 모델, 2·3 은 다른 모델이나 시험용 | 여러 모델 운영, 새 모델 시험 | 교체 후보를 시험하는 기간 |

A 와 B 중 무엇이 나은지는 소켓 사이 통신이 실제로 얼마나 느린지에 달려 있어 계산만으로 정하지 않는다. 처음에는 설정이 단순한 A 로 띄우고, 9절에서 B 와 함께 재서 정한다. B 로 갈 때는 인스턴스마다 GPU 가 붙은 소켓의 CPU 코어와 메모리만 쓰도록 묶어 준다.

### 메모리 예산

A 구성에서 GPU 한 장의 메모리를 나눠 본다. A6000 은 ECC 를 끈 기본 상태에서 `nvidia-smi` 에 49,140 MiB 로 나오므로 장당 48 GiB 로 잡는다. ECC 를 켜면 일부가 오류 정정용으로 빠져 쓸 수 있는 용량이 줄어든다. vLLM 에 `--gpu-memory-utilization 0.80` 을 주면 메인 모델이 장당 38.4 GiB 까지 쓴다. 그중 가중치가 13.04 GiB(14 GB)이고 남는 25.36 GiB 에 KV 캐시, 고정 상태, 활성값, CUDA 그래프용 메모리가 들어간다. 남은 20%(9.6 GiB) 가운데 GPU 2 와 3 에는 임베딩과 재순위 모델을 3.84 GiB 씩 올린다. bge-m3 는 파라미터가 5.68억 개라 FP16 가중치가 1.14 GB 다.

![GPU 별 메모리 배치](/assets/img/posts/llm-server-build/fig5-vram-layout.svg){: width="860"}
_그림 5. 가중치는 네 장에 고르게 나뉘고, 메인 모델 한도 안에서 남는 몫 대부분이 KV 캐시로 간다. 임베딩과 재순위 모델은 한도 바깥의 여유에 들어간다._

동시 사용량으로 확인해 보면, 32명이 각자 32,768 토큰을 채운 경우 KV 캐시가 64 GiB, 고정 상태가 4.59 GiB 로 합계 68.59 GiB 다. 네 장으로 나누면 장당 17.15 GiB 라 25.36 GiB 안에 들어간다. 활성값과 CUDA 그래프가 실제로 얼마를 쓰는지는 모델과 옵션에 따라 다르므로, vLLM 이 기동할 때 로그에 찍는 KV 캐시 용량(`GPU KV cache size`)과 최대 동시 요청 수(`Maximum concurrency`)로 확인한다.

* * *

## 6. 서버 사양 점검

| 항목 | 사양 | 평가 | 조치 |
| :--- | :--- | :--- | :--- |
| CPU | Xeon 2소켓, 112 코어 이상 | 서빙에는 충분하다. 2소켓이라 NUMA 노드가 둘이다 | GPU 의 소켓 위치를 확인하고, 데이터 병렬로 갈 때 소켓별로 묶는다 |
| 시스템 메모리 | 128 GB 이상 | 최소선이다 | 256 GB 로 늘리고 소켓별 메모리 채널을 고르게 채운다 |
| OS 디스크 | 512 GB | 충분하다. 다만 컨테이너 이미지가 기본으로 여기에 쌓인다 | 컨테이너 저장소를 데이터 디스크로 옮긴다 |
| 데이터 SSD | 2 TB 이상 | 모델 대여섯 개와 이미지, 대화 기록이 들어간다 | NVMe 로 둔다. 여러 버전을 보관하려면 4 TB |
| 네트워크 | 10 GbE | 채팅 트래픽에는 넉넉하다 | 모델 반입, 문서 업로드, 백업에 쓴다 |
| 전원 | GPU 만 1,200 W | 서버 전원부와 냉각이 감당해야 한다 | 랙 서버라면 A6000 장착을 벤더가 지원하는지 확인한다 |

시스템 메모리를 늘리는 이유는 세 가지다. 128 GB 는 VRAM 합계 192 GB 보다 작다. Qwen4-35B-A3B 는 n-gram 테이블을 호스트 메모리에 두는데 BF16 이면 41 GB, FP8 이면 20.5 GB 다. SGLang 의 HiCache 와 문서 파싱도 시스템 메모리를 쓴다. 또 2소켓 서버에 128 GB 만 꽂으면 소켓마다 메모리 채널이 절반만 채워지는 구성이 흔하다.

데이터 디스크는 모델을 띄울 때마다 수십 GB 를 읽는다. 56 GB 를 순차로 읽는다고 하면 초당 3 GB 를 내는 NVMe 로 19초, 초당 0.55 GB 인 SATA SSD 로 102초다. 10 GbE 는 회선 속도가 초당 1.25 GB 라 프로토콜 부담을 빼면 같은 파일을 45초에 옮긴다. 대신 서버 여러 대를 텐서 병렬로 묶기에는 느리므로, 나중에 서버를 늘릴 때는 서버마다 같은 모델을 띄우고 요청을 나눠 보낸다.

* * *

## 7. 설치: BIOS, RHEL, 드라이버

### BIOS

- Above 4G Decoding 과 Resizable BAR 를 켠다
- GPU 0·1, 2·3 에 NVLink 브리지를 단다. 각 쌍이 같은 소켓에 연결된 슬롯인지 보드 설명서에서 확인한다
- Secure Boot 를 유지할지 정한다. RHEL 10 은 Red Hat 이 서명한 드라이버를 쓰면 그대로 켜 둘 수 있다. RHEL 9 의 DKMS 방식은 직접 만든 키를 MOK 로 등록하거나 Secure Boot 를 꺼야 한다

### RHEL 기본 설정

예시는 RHEL 9 기준이다. RHEL 10 은 저장소 이름의 숫자만 바꾼다.

```bash
# 구독 저장소와 EPEL
sudo subscription-manager repos \
  --enable=rhel-9-for-x86_64-appstream-rpms \
  --enable=rhel-9-for-x86_64-baseos-rpms \
  --enable=codeready-builder-for-rhel-9-x86_64-rpms
sudo dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
sudo dnf install -y tuned numactl pciutils policycoreutils-python-utils
sudo dnf update -y && sudo reboot

# GPU 서버용 성능 프로파일
sudo tuned-adm profile accelerator-performance
```

데이터 SSD 를 `/data` 에 붙이고, 컨테이너 이미지 저장 위치를 이 디스크로 옮긴다. 저장 위치는 이미지를 하나도 받기 전에 옮긴다.

```bash
lsblk                                    # 데이터 SSD 장치 이름 확인 (예: /dev/nvme1n1)
sudo mkfs.xfs /dev/nvme1n1
echo "UUID=$(sudo blkid -s UUID -o value /dev/nvme1n1) /data xfs defaults,noatime 0 0" \
  | sudo tee -a /etc/fstab
sudo mkdir -p /data && sudo mount -a
sudo mkdir -p /data/models /data/containers/storage /data/webui /data/backup

# 컨테이너 저장소를 /data 로 옮기고 SELinux 라벨을 기본 위치와 같게 맞춘다
sudo semanage fcontext -a -e /var/lib/containers /data/containers
sudo restorecon -R -v /data/containers
# /etc/containers/storage.conf 의 graphroot 를 "/data/containers/storage" 로 바꾼다
```

> `mkfs.xfs` 는 장치의 기존 데이터를 지운다. `lsblk` 로 빈 데이터 디스크가 맞는지 확인한 뒤 실행한다.
{: .prompt-warning }

### NVIDIA 드라이버

드라이버는 오픈 커널 모듈로 설치한다. NVIDIA 가 570 이후 버전부터 패키지를 이 방식으로 정리했고, Ampere 는 오픈 커널 모듈을 지원한다.

RHEL 10 은 Red Hat 이 서명한 사전 컴파일 모듈을 쓴다. 커널 헤더나 DKMS 가 필요 없고 Secure Boot 도 그대로 둔다.

```bash
sudo subscription-manager repos --enable rhel-10-for-x86_64-extensions-rpms
sudo dnf install -y kmod-nvidia-open nvidia-driver nvidia-driver-cuda
sudo reboot
```

RHEL 9 는 NVIDIA 저장소에서 DKMS 방식으로 설치한다. 화면 출력이 없는 서버라 연산용 패키지만 넣는다.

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
nvidia-smi                    # GPU 4장, 드라이버 버전, 지원 CUDA 버전
nvidia-smi topo -m            # GPU 사이 연결(NV# 는 NVLink, SYS 는 소켓 간)과 GPU 별 NUMA 노드
nvidia-smi nvlink --status
sudo systemctl enable --now nvidia-persistenced
```

`topo -m` 의 GPU 0 과 1 사이에 `NV#` 가 보이면 브리지가 제대로 연결된 것이다. 같은 표의 CPU Affinity 와 NUMA Affinity 열이 GPU 가 붙은 소켓을 알려 준다.

* * *

## 8. 설치: 컨테이너와 서비스 등록

### Podman 과 NVIDIA CDI

RHEL 의 기본 컨테이너 도구는 Podman 이다. Podman 에서는 CDI(Container Device Interface)라는 장치 명세 파일로 GPU 를 컨테이너에 넘긴다. NVIDIA Container Toolkit 1.18 부터는 드라이버를 바꾸거나 재부팅할 때 이 명세를 systemd 서비스가 다시 만든다.

```bash
sudo dnf install -y podman
curl -s -L https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo \
  | sudo tee /etc/yum.repos.d/nvidia-container-toolkit.repo
sudo dnf install -y nvidia-container-toolkit
sudo systemctl enable --now nvidia-cdi-refresh.path nvidia-cdi-refresh.service

nvidia-ctk cdi list           # nvidia.com/gpu=0 ~ 3 과 all 이 보이면 된다
sudo podman run --rm --device nvidia.com/gpu=all --security-opt=label=disable \
  docker.io/library/ubuntu:24.04 nvidia-smi -L
```

`/usr/share/containers/oci/hooks.d/oci-nvidia-hook.json` 파일이 있으면 CDI 와 충돌하므로 지운다. 팀이 Docker 에 익숙하다면 Docker CE 도 RHEL 8, 9, 10 을 공식 지원한다. 다만 설치할 때 podman 과 runc 패키지를 지워야 하고 Red Hat 의 지원 범위를 벗어난다.

### 모델과 이미지 반입

모델과 이미지는 인터넷이 되는 PC 에서 받아 해시를 기록하고 분리망 서버로 옮긴다. 반입 절차와 공급망 점검 항목은 [8장](/posts/ax-air-gapped/) 5절에 있다.

```bash
# 인터넷 쪽 PC
python3 -m venv ~/hf && ~/hf/bin/pip install -U huggingface_hub
~/hf/bin/hf download Qwen/Qwen3.8-27B        --local-dir models/Qwen3.8-27B
~/hf/bin/hf download BAAI/bge-m3             --local-dir models/bge-m3
~/hf/bin/hf download BAAI/bge-reranker-v2-m3 --local-dir models/bge-reranker-v2-m3
podman pull docker.io/vllm/vllm-openai:<버전 태그>
podman save -o vllm-openai.tar docker.io/vllm/vllm-openai:<버전 태그>

# 분리망 서버: 해시를 다시 확인한 뒤
sudo podman load -i vllm-openai.tar
```

이미지는 `latest` 대신 시험을 마친 버전 태그로 고정한다. Qwen3.8-27B 는 vLLM 0.17 이상이 필요하다.

### Quadlet 으로 vLLM 등록

Quadlet 은 컨테이너 설정을 systemd 유닛 파일 형식으로 적어 두면 Podman 이 그 컨테이너를 systemd 서비스로 만들어 주는 기능이다. 서버가 재부팅되면 같이 올라오고, 죽으면 다시 띄우고, 로그는 `journalctl` 로 본다.

먼저 컨테이너끼리 이름으로 통신할 내부 네트워크와 공용 환경 파일을 만든다.

```text
# /etc/containers/systemd/llm.network
[Network]
NetworkName=llm
```

```text
# /etc/llm/llm.env  (권한 600)
VLLM_API_KEY=<openssl rand -hex 32 로 만든 값>
HF_HUB_OFFLINE=1
```

메인 모델 서비스다.

```text
# /etc/containers/systemd/vllm-main.container
[Unit]
Description=vLLM Qwen3.8-27B (GPU 0-3)
After=network-online.target

[Container]
ContainerName=vllm-main
Image=docker.io/vllm/vllm-openai:<버전 태그>
AddDevice=nvidia.com/gpu=all
SecurityLabelDisable=true
Network=llm.network
PublishPort=127.0.0.1:8000:8000
Volume=/data/models:/models:ro
EnvironmentFile=/etc/llm/llm.env
PodmanArgs=--ipc=host
Exec=--model /models/Qwen3.8-27B --served-model-name qwen3.8-27b \
     --tensor-parallel-size 4 --max-model-len 131072 \
     --gpu-memory-utilization 0.80 --enable-prefix-caching \
     --reasoning-parser qwen3 \
     --enable-auto-tool-choice --tool-call-parser qwen3_coder \
     --mm-encoder-tp-mode data \
     --default-chat-template-kwargs '{"enable_thinking": false}' \
     --speculative-config '{"method":"mtp","num_speculative_tokens":3}'

[Service]
Restart=always
TimeoutStartSec=1800

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl start vllm-main
journalctl -u vllm-main -f        # 첫 기동은 컴파일과 CUDA 그래프 캡처로 몇 분 걸린다
```

옵션을 정한 이유는 아래와 같다.

- `--max-model-len 131072` 는 모델이 지원하는 262,144 의 절반이다. 컨텍스트 상한을 높게 잡을수록 동시에 받을 수 있는 요청 수가 줄어든다
- `--gpu-memory-utilization 0.80` 은 임베딩과 재순위 모델이 들어갈 자리를 남긴 값이다
- `--reasoning-parser` 와 `--tool-call-parser` 는 vLLM 레시피의 값이다. 생각 모드의 출력과 도구 호출을 API 응답의 정해진 필드로 나눠 준다
- `--speculative-config` 는 2절의 MTP 다. Ampere 에서 기동 중 오류가 나면 이 줄을 빼고 다시 띄운다
- 이미지 입력을 쓰지 않는다면 `--language-model-only` 를 더해 이미지 인코더 몫의 메모리를 KV 캐시로 돌린다
- API 키는 `VLLM_API_KEY` 환경 변수로 넘긴다. 명령줄에 적지 않아야 `ps` 나 로그에 남지 않는다

### 임베딩, 재순위, 채팅 화면

임베딩과 재순위 모델도 같은 형식으로 등록한다. 메인 서비스 파일에서 아래 항목만 바꾼다.

| 서비스 | `AddDevice` | `Exec` |
| :--- | :--- | :--- |
| vllm-embed | `nvidia.com/gpu=2` | `--model /models/bge-m3 --served-model-name bge-m3 --gpu-memory-utilization 0.08` |
| vllm-rerank | `nvidia.com/gpu=3` | `--model /models/bge-reranker-v2-m3 --served-model-name bge-reranker --gpu-memory-utilization 0.08` |

두 서비스는 서버 밖에서 부를 일이 없으므로 `PublishPort` 를 빼고 내부 네트워크로만 연다. vLLM 이 모델 구조를 보고 임베딩용인지 판단하는데, 인식하지 못하면 `--runner pooling` 을 더한다.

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
WEBUI_SECRET_KEY=<openssl rand -hex 32 로 만든 값>
```

같은 `llm` 네트워크 안에서는 컨테이너 이름이 그대로 주소가 된다. 관리자 설정의 문서 항목에서 임베딩 엔진을 OpenAI 호환으로 바꾸고 `http://vllm-embed:8000/v1` 과 모델 `bge-m3` 를 넣는다. AnythingLLM 은 LLM 공급자와 임베딩 공급자를 모두 Generic OpenAI 로 고르고 같은 주소를 넣는다.

업무 문서에 HWP 가 많다면 대부분의 문서 검색 도구가 HWP 를 읽지 못한다. 색인하기 전에 PDF 나 DOCX 로 바꾸는 단계를 따로 둔다.

### Nginx 와 방화벽

```bash
sudo dnf install -y nginx
sudo setsebool -P httpd_can_network_connect 1
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

`httpd_can_network_connect` 를 켜지 않으면 SELinux 가 Nginx 에서 3000번 포트로 넘기는 연결을 막아 502 오류가 난다.

```text
# /etc/nginx/conf.d/llm.conf
server {
    listen 443 ssl;
    server_name <서버 주소>;
    ssl_certificate     /etc/pki/tls/certs/llm.crt;
    ssl_certificate_key /etc/pki/tls/private/llm.key;
    client_max_body_size 100m;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 600s;
    }
}
```

Open WebUI 는 답을 스트리밍할 때 WebSocket 을 쓰므로 `Upgrade` 헤더를 넘겨야 한다. 긴 답변이 중간에 끊기지 않도록 읽기 시간 제한도 늘려 둔다.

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

기동 로그에서 `GPU KV cache size` 와 `Maximum concurrency` 줄을 찾아 5절의 예산과 맞는지 본다.

### 측정할 것

엔진과 배치는 같은 입력으로 재서 정한다. 재는 값은 세 가지다.

- 첫 토큰까지의 시간(TTFT, time to first token): 질문을 보내고 답이 나오기 시작할 때까지
- 토큰 사이 시간(TPOT, time per output token): 답이 나오는 속도. 사용자 한 명이 체감하는 속도다
- 전체 처리량: 서버 전체가 초당 만드는 토큰 수

동시 요청 수를 1, 8, 16, 32 로 바꿔 가며 잰다. 입력 길이는 실제 사용에 맞춘다. 문서 질의는 검색 결과를 붙이므로 4,000 토큰 안팎이 흔하다.

| | TP=4 | DP=2 × TP=2 |
| :--- | :--- | :--- |
| vLLM | `--tensor-parallel-size 4` | `--data-parallel-size 2 --tensor-parallel-size 2` |
| SGLang | `--tp 4` | `--dp 2 --tp 2` |

vLLM 은 컨테이너 안의 `vllm bench serve` 로 잰다.

```bash
sudo podman exec -it vllm-main sh -c 'OPENAI_API_KEY=$VLLM_API_KEY vllm bench serve \
  --model /models/Qwen3.8-27B --served-model-name qwen3.8-27b \
  --dataset-name random --random-input-len 4000 --random-output-len 500 \
  --max-concurrency 16 --num-prompts 200'
```

SGLang 은 메인 서비스를 멈추고 같은 GPU 에 띄운다.

```bash
sudo systemctl stop vllm-main
sudo podman run --rm --name sglang-test \
  --device nvidia.com/gpu=all --security-opt=label=disable --ipc=host \
  -p 127.0.0.1:30000:30000 -v /data/models:/models:ro \
  docker.io/lmsysorg/sglang:<버전 태그> \
  sglang serve --model-path /models/Qwen3.8-27B --served-model-name qwen3.8-27b \
    --tp 4 --mem-fraction-static 0.80 --context-length 131072 \
    --reasoning-parser qwen3 --tool-call-parser qwen3_coder \
    --host 0.0.0.0 --port 30000

# 다른 터미널에서. --random-range-ratio 1 로 입력과 출력 길이를 고정한다
sudo podman exec -it sglang-test python3 -m sglang.bench_serving \
  --backend sglang-oai --port 30000 --model /models/Qwen3.8-27B \
  --dataset-name random --random-input-len 4000 --random-output-len 500 \
  --random-range-ratio 1 --max-concurrency 16 --num-prompts 200
```

SGLang 에서 어텐션 커널 오류가 나면 `--attention-backend triton` 으로 바꿔 본다. FlashInfer 커널은 sm75 이상을 지원하지만 하이브리드 모델의 일부 빠른 경로는 Blackwell 에서만 열려 있다.

점수가 비슷하면 운영 경험이 많이 쌓인 vLLM 을 그대로 둔다. 채팅과 문서 질의처럼 앞부분이 겹치는 요청이 많은 패턴에서 SGLang 의 첫 토큰 시간이 뚜렷이 짧으면 SGLang 으로 바꾼다. DP=2 × TP=2 가 동시 16명 이상에서 처리량이 높고 한 명일 때 속도 차이가 작으면 B 구성으로 옮긴다.

* * *

## 10. 운영

### 접근 제어

- 방화벽은 443 만 연다. 서빙 엔진은 127.0.0.1 과 내부 네트워크에만 둔다
- SELinux 는 enforcing 으로 둔다. GPU 컨테이너만 라벨 검사를 끄고(`SecurityLabelDisable`), 나머지 컨테이너는 볼륨에 `:Z` 를 붙여 라벨을 맞춘다
- Open WebUI 는 기존 SSO(OIDC)에 붙여 계정을 따로 만들지 않게 한다
- 개발자용 API 는 LiteLLM 에서 팀별 키를 발급하고 사용량을 본다. 키를 회수할 수 있어야 한다

데이터 등급, 검색 단계의 권한 필터, 로그 보관 범위는 [8장](/posts/ax-air-gapped/) 7절과 8절의 기준을 그대로 따른다.

### 모니터링과 백업

- vLLM 은 `/metrics` 로 Prometheus 지표를 낸다. SGLang 은 `--enable-metrics` 를 켠다. 대기 중인 요청 수, KV 캐시 사용률, TTFT 를 본다
- GPU 온도, 전력, 메모리 오류는 DCGM Exporter 로 모은다
- `/data/webui` 와 벡터 DB 는 10 GbE 로 NAS 에 정기 백업한다. 모델 파일은 원본 해시와 함께 보관하면 다시 받으면 된다

### 갱신

- 이미지 태그를 고정한다. 새 버전은 GPU 한 쌍에서 평가 세트를 돌려 본 뒤 바꾼다
- Qwen4-35B-A3B 는 vLLM 이나 SGLang 이 Ampere 경로를 공식 레시피에 올리거나 정식 버전에 포함하면 C 구성으로 시험한다. 그 전까지는 Strata 로 품질만 먼저 본다
- 시스템 메모리를 256 GB 로 늘리면 Qwen4 계열의 n-gram 테이블과 HiCache 를 여유 있게 쓸 수 있다

### 소음과 발열

A6000 은 블로워 팬 방식이라 네 장이 동시에 최대 부하로 돌면 소리가 크다. 서버실이 아닌 곳에 둔다면 `nvidia-smi -pl 250` 처럼 전력 상한을 낮추는 방법이 있다. 생성 속도가 메모리 대역폭에 묶여 있어 전력 상한을 조금 낮춰도 속도 손실이 크지 않은 경우가 많지만, 얼마나 줄어드는지는 9절의 방법으로 재 보고 정한다. 이 설정은 재부팅하면 풀리므로 systemd 서비스로 기동 때마다 적용한다.

* * *

## 11. 정리

| 질문 | 답 |
| :--- | :--- |
| A6000 에서 어떤 정밀도를 쓰는가 | BF16 원본이 기본이다. 줄여야 하면 INT4(AWQ, GPTQ)다. FP8 은 가중치만 줄고 FP4 는 쓸 수 없다 |
| 메인 모델은 | Qwen3.8-27B 다. BF16 56 GB 로 네 장에 넉넉히 들어가고 Apache 2.0 이다 |
| KV 캐시는 얼마나 드는가 | 토큰당 64 KiB 에 요청마다 고정 상태 153.9 MB 다. 32명이 32,768 토큰씩 채워도 장당 17.15 GiB 다 |
| 생성 속도의 상한은 | 네 장으로 나누면 요청 하나에 54.9 토큰/초, 두 장이면 27.4 토큰/초다 |
| Qwen4-35B-A3B 는 | 활성 파라미터가 적어 A6000 에서 유리하지만 Ampere 지원이 확인되지 않아 기다린다 |
| 서빙 엔진은 | vLLM 으로 시작하고 SGLang 과 같은 조건으로 재서 정한다. API 가 같아 바꾸기 쉽다 |
| 2소켓 서버의 배치는 | TP=4 로 시작해 DP=2 × TP=2 와 비교한다. NVLink 쌍은 같은 소켓의 GPU 끼리 묶는다 |
| 사양에서 보강할 것은 | 시스템 메모리 256 GB, NVMe 데이터 디스크, 컨테이너 저장소 이전이다 |
| RHEL 에서 GPU 컨테이너는 | Podman 과 CDI 로 넘기고 Quadlet 으로 systemd 서비스에 등록한다 |
| 자주 막히는 곳은 | 생각 모드 기본값, 레시피의 FP8 옵션, SELinux 의 Nginx 프록시 차단, 소켓을 넘는 텐서 병렬이다 |

## 참고 자료

- NVIDIA, *NVIDIA RTX A6000 Datasheet* — 메모리 용량, 대역폭, 최대 전력, NVLink 대역폭
- Qwen Team, [*Qwen3.8-27B* 모델 카드](https://huggingface.co/Qwen/Qwen3.8-27B), Hugging Face — 층 구성, 어텐션 헤드, 컨텍스트 길이, 생각 모드, 라이선스
- Qwen Team, [*Qwen4-35B-A3B* 모델 카드](https://huggingface.co/Qwen/Qwen4-35B-A3B), Hugging Face — 활성 파라미터, n-gram 임베딩, 라이선스
- Qwen Team, [*Qwen3.8-Flash-Next* 모델 카드](https://huggingface.co/Qwen/Qwen3.8-Flash-Next), Hugging Face — 구조와 라이선스
- vLLM, [*Qwen3.8-27B 레시피*](https://recipes.vllm.ai/Qwen/Qwen3.8-27B) — 실행 옵션, 최소 버전, 체크포인트 종류
- vLLM, [*Qwen4-35B-A3B 레시피*](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B)와 [공개 첫날 지원 공지](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) — 지원 하드웨어, 최소 버전, GPU 상주 메모리, 호스트 메모리
- vLLM, [*Qwen3.8-Flash-Next 레시피*](https://recipes.vllm.ai/Qwen/Qwen3.8-Flash-Next) — 체크포인트 크기
- vLLM, *Quantization: Supported Hardware* 문서 — Ampere 에서 쓸 수 있는 양자화 커널
- SGLang, [*Qwen3.8-27B 쿡북*](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen3.8-27B), [*Qwen4-35B-A3B 쿡북*](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B), [*Install*](https://docs.sglang.io/get_started/install.html) — 고정 상태 크기, FP8 인덱서 요구 조건, CUDA 13 이미지
- W. Kwon et al., "Efficient Memory Management for Large Language Model Serving with PagedAttention", *SOSP*, 2023 — KV 캐시 블록 관리
- L. Zheng et al., "SGLang: Efficient Execution of Structured Language Model Programs", *NeurIPS*, 2024 — RadixAttention
- Z. Xie et al., "Strata: Hierarchical Context Caching for Long Context Language Model Serving", *OSDI*, 2026 — CPU 메모리까지 넓힌 KV 캐시 계층
- Niko1221, [*Strata*](https://github.com/Niko1221/Strata), GitHub — 전문가 오프로딩 방식, 지원 GPU, 멀티 GPU 방식
- NVIDIA, [*Driver Installation Guide: Red Hat Enterprise Linux*](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/red-hat-enterprise-linux.html) — 저장소, 오픈 커널 모듈, RHEL 10 사전 컴파일 드라이버
- NVIDIA, [*Container Toolkit Install Guide*](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html), [*CDI Support*](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/cdi-support.html) — CDI 명세 생성과 자동 갱신, Podman 실행 옵션
- Docker, [*Install Docker Engine on RHEL*](https://docs.docker.com/engine/install/rhel/) — 지원 RHEL 버전과 충돌 패키지
- Red Hat, *Red Hat AI Inference Server: Supported Product and Hardware Configurations* — 지원 가속기 목록
- Podman, *podman-systemd.unit(5)* — Quadlet 유닛 파일의 키
