---
title: "(AI) 6. 규모와 가중치 공개 모델 — 학습 연산량, 스케일링 법칙, MoE, 증류, 모델 이름과 파일 읽기"
description: "로컬에서 돌릴 모델을 고르기 전에 알아 둘 배경을 정리한다 — 학습 연산량 6ND 와 주요 모델의 실제 값, Kaplan 과 Chinchilla 의 스케일링 법칙, 추론 비용 때문에 작은 모델을 오래 학습하게 된 흐름, 창발 능력 논쟁, MoE 의 총 파라미터와 활성 파라미터가 메모리와 속도에 걸리는 방식, 증류와 Base·Instruct·Thinking 변형, open weights 와 open source 의 차이, 그리고 모델 이름과 저장소 파일을 읽는 방법까지."
date: 2026-12-15 10:00:00 +0900
slug: 'scaling-and-open-models'
categories: [Dev, AI]
series: ai
series_order: 6
tags: [ai, ai-theory, ax, llm, scaling-law, chinchilla, moe, distillation, open-weights, hugging-face, benchmark]
math: true
---

이번 장에서는 로컬 서버에 올릴 모델을 고를 때 알아 둘 배경을 다루겠다. 모델 목록을 보면 이름에 30B, A3B, Instruct, 2507, FP8 같은 조각이 붙어 있고, 크기가 비슷한데 학습 토큰 수는 열 배 넘게 차이 나기도 한다. 이 차이가 어디서 왔는지 알면 이름과 저장소 파일만 보고도 메모리와 속도를 어림할 수 있다. 학습 연산량에서 시작해 모델을 키우는 방향, MoE 와 증류, 공개 모델의 이름과 파일 읽는 법을 차례로 정리해 두겠다.

* * *

## 1. 학습 연산량

모델 하나를 학습하는 데 든 계산은 부동소수점 연산(FLOP)의 횟수로 센다. 트랜스포머는 파라미터 수 $N$ 과 학습 토큰 수 $D$ 만으로 이 값을 어림할 수 있다.

$$
C \approx 6ND
$$

토큰 하나가 순방향으로 지나갈 때 파라미터마다 곱셈과 덧셈이 한 번씩 있어 $2N$ 이 들고, 역방향에서는 입력 쪽과 가중치 쪽 기울기를 따로 구하느라 그 두 배인 $4N$ 이 든다. 유도는 [2장](/posts/neural-network-basics/) 6절에 있다. 어텐션 점수 계산은 문맥이 수천 토큰일 때 몫이 작아 뺀다. GPT-3 논문은 그 몫이 보통 10 % 미만이라고 적었다.

토큰마다 파라미터의 일부만 계산하는 MoE 모델은 $N$ 자리에 토큰 하나가 실제로 계산하는 활성 파라미터를 넣는다. 세는 것은 사전학습뿐이라 강화학습처럼 그 뒤에 쓴 연산은 들어 있지 않다. 표에서 B 는 10억, T 는 1조다.

| 모델 | 공개 | $N$ | $D$ | $C = 6ND$ |
| :--- | :---: | ---: | ---: | ---: |
| GPT-3 | 2020 | 175B | 300B | 3.15×10²³ |
| Gopher | 2021 | 280B | 300B | 5.04×10²³ |
| Chinchilla | 2022 | 70B | 1.4T | 5.88×10²³ |
| LLaMA 65B | 2023 | 65.2B | 1.4T | 5.48×10²³ |
| Llama 2 70B | 2023 | 70B | 2T | 8.40×10²³ |
| Llama 3 8B | 2024 | 8B | 15T 이상 | 7.20×10²³ |
| Llama 3 70B | 2024 | 70B | 15T 이상 | 6.30×10²⁴ |
| Llama 3.1 405B | 2024 | 405B | 15.6T | 3.79×10²⁵ |
| Qwen2.5 72B | 2024 | 72.7B | 18T | 7.85×10²⁴ |
| DeepSeek-V3 (MoE, 총 671B) | 2024 | 활성 37B | 14.8T | 3.29×10²⁴ |
| Qwen3-32B | 2025 | 32.8B | 36T | 7.08×10²⁴ |
| Qwen3-235B-A22B (MoE) | 2025 | 활성 22B | 36T | 4.75×10²⁴ |
| DeepSeek-V4-Pro (MoE, 총 1.6T) | 2026 | 활성 49B | 33T | 9.70×10²⁴ |

어림값이지만 논문이 밝힌 값과 거의 같다. Llama 3.1 405B 는 기술 보고서에 3.8×10²⁵, GPT-3 는 논문 부록 표에 3.14×10²³ 으로 적혀 있다. Llama 3 8B 와 70B 는 모델 카드에 15T 이상이라고만 적혀 있어 표의 값이 하한이다.

![학습 연산량의 연도별 변화](/assets/img/posts/scaling-and-open-models/fig1-training-compute.svg){: width="860"}
_그림 1. 표의 모델에서 2020년 GPT-3 부터 2024년 Llama 3.1 405B 까지 학습 연산량이 약 120 배 늘었다. 그 뒤에 나온 모델은 10²⁵ 아래에 있고, 활성 파라미터를 줄인 MoE 가 많다._

늘어난 학습 연산의 대부분은 모델 크기가 아니라 학습 토큰에 들어갔다. GPT-3 에서 Llama 3.1 405B 로 가는 동안 $N$ 은 2.3 배, $D$ 는 52 배 늘었다. 이유는 2절의 스케일링 법칙과 3절의 추론 비용에 있다.

* * *

## 2. 스케일링 법칙

### Kaplan 의 거듭제곱 법칙

스케일링 법칙(scaling law)은 모델 크기, 데이터 양, 연산량을 늘렸을 때 사전학습 손실이 얼마나 내려가는지를 적은 식이다. Kaplan et al.(2020)은 임베딩을 뺀 파라미터가 768 개에서 15억 개인 모델들을 학습해서, 다른 두 변수가 병목이 아닐 때 손실이 각 변수의 거듭제곱을 따른다는 것을 보였다.

$$
L(N) = \left(\frac{N_c}{N}\right)^{\alpha_N}, \quad
L(D) = \left(\frac{D_c}{D}\right)^{\alpha_D}, \quad
L(C) = \left(\frac{C_c}{C}\right)^{\alpha_C}
$$

지수는 $\alpha_N \approx 0.076$, $\alpha_D \approx 0.095$, $\alpha_C \approx 0.050$ 으로 작아서, 파라미터를 10 배로 늘려도 손실은 16 % 만 준다. 대신 이 관계가 넓은 범위에서 꺾이지 않으므로 작은 모델의 결과로 큰 모델의 손실을 미리 계산할 수 있게 됐다. Kaplan et al. 은 연산량이 늘면 주로 모델을 키우고($N \propto C^{0.73}$) 데이터는 천천히 늘리라고 권했다. 2020~2021년의 큰 모델은 대부분 300B 토큰 안팎만 학습했다.

### Chinchilla 의 계산 최적

Hoffmann et al.(2022)은 학습 토큰 수까지 바꿔 가며 모델을 400 개 넘게 학습해서 다시 맞췄다. 결론은 연산량이 늘면 모델 크기와 학습 토큰을 같은 비율로 늘려야 한다는 것이다. 주어진 연산량에서 손실이 가장 낮은 조합을 계산 최적(compute-optimal)이라 하며, 이때 파라미터 하나당 약 20 토큰을 학습한다.

두 연구의 결론이 갈린 이유로 Hoffmann et al. 은 Kaplan et al. 이 모든 모델에 같은 학습 토큰 수와 학습률 스케줄을 쓴 점을 들었다. 뒤에 나온 분석(Pearce and Song, 2024)은 임베딩을 뺀 파라미터만 세고 작은 모델에서 잰 점을 주된 이유로 꼽는다.

파라미터당 약 20 토큰이라는 비율은 상수가 아니라 학습 데이터와 설정에 따라 달라진다. Llama 3 보고서가 스케일링 법칙을 따로 맞춰 구한 계산 최적은 3.8×10²⁵ FLOP 에서 402B 파라미터와 16.55T 토큰으로, 파라미터당 약 41 토큰이다.

Hoffmann et al. 은 손실을 세 항으로 나눠 맞췄다.

$$
L(N, D) = E + \frac{A}{N^{\alpha}} + \frac{B}{D^{\beta}}
$$

$E$ 는 글 자체의 불확실성이라 모델을 아무리 키워도 남는 손실이고, 둘째 항은 모델이 작아서, 셋째 항은 덜 학습해서 남는 손실이다.

논문에 실린 적합값은 적합 계산이 수렴하기 전에 멈춘 값이라, 그것으로 최적점을 풀면 파라미터당 약 20 토큰이라는 논문의 결론과 맞지 않는다. 그래서 아래 계산에는 Besiroglu et al.(2024)이 같은 식을 다시 맞춘 $E = 1.8172$, $A = 482.01$, $B = 2085.43$, $\alpha = 0.3478$, $\beta = 0.3658$ 을 썼다.

### 같은 연산량에서 Gopher 와 Chinchilla

| | Gopher | Chinchilla |
| :--- | ---: | ---: |
| 파라미터 | 280B | 70B |
| 학습 토큰 | 300B | 1.4T |
| 파라미터당 토큰 | 1.1 | 20 |
| $6ND$ | 5.04×10²³ | 5.88×10²³ |
| 모델이 작아서 남는 손실 $A/N^{\alpha}$ | 0.050 | 0.081 |
| 덜 학습해서 남는 손실 $B/D^{\beta}$ | 0.132 | 0.075 |
| MMLU 정답률 (예시 5 개) | 60.0 % | 67.6 % |

6ND 로 세면 Chinchilla 쪽이 17 % 많다. Chinchilla 논문은 Gopher 의 학습 연산량을 5.76×10²³ 으로 계산하고 두 모델을 같은 예산으로 다뤘는데, Gopher 논문이 밝힌 값은 6.31×10²³ 이다. 어텐션과 임베딩, 메모리를 아끼려고 다시 계산한 활성값을 어디까지 세느냐에 따라 이 정도 차이는 난다. 그림 2 는 연산량을 5.76×10²³ 으로 고정하고 모델 크기만 바꿔 두 손실과 그 합을 계산한 것이다. 세로축은 $E$ 를 뺀 손실이다.

![연산량을 고정했을 때의 모델 크기와 손실](/assets/img/posts/scaling-and-open-models/fig2-compute-optimal.svg){: width="860"}
_그림 2. 학습 연산량을 고정하면 모델을 키울수록 학습 토큰이 줄어든다. 두 손실의 합이 가장 낮은 크기는 Chinchilla 근처이고, Gopher 는 그보다 커서 덜 학습한 쪽 손실이 크다._

Gopher 는 덜 학습해서 남은 손실이 모델이 작아서 남은 손실의 2.6 배다. Chinchilla 는 두 손실이 비슷하고, 크기도 식이 고르는 최적값 72B 와 거의 같다. 크기를 4 분의 1 로 줄이고 토큰을 4.7 배 늘린 Chinchilla 는 객관식 벤치마크 MMLU 에서 7.6 포인트 앞섰고, 작아진 만큼 추론 비용도 줄었다. **같은 연산이라면 모델을 키우기보다 토큰을 더 넣는 편이 나았다.**

* * *

## 3. 추론 비용과 학습 길이

### 추론 비용

계산 최적은 학습에 드는 연산만 따진 답이다. 모델을 다 만든 뒤 질문을 받을 때의 비용은 들어 있지 않다. 토큰 하나를 처리하는 데는 순방향 한 번, 곧 약 $2N$ 이 들고, 이 비용은 질문이 들어올 때마다 다시 든다.

$$
C_{\text{전체}} \approx 6ND + 2N D_{\text{추론}}
$$

$D_{\text{추론}}$ 은 모델이 쓰이는 동안 처리하는 토큰 전체다. 이것이 학습 토큰의 3 배가 되면 추론 연산이 학습 연산과 같아진다. 15T 토큰으로 학습한 모델이면 45T 토큰이다. 사용자가 많은 모델은 이 선을 넘기 쉬우므로 품질이 같다면 $N$ 이 작은 쪽이 낫다.

LLaMA 논문(Touvron et al., 2023)이 이 관점을 앞에 내세웠다. 7B 모델이 1T 토큰을 넘어서도 계속 좋아졌다고 보고했고, 그렇게 학습한 LLaMA-13B 는 대부분의 벤치마크에서 GPT-3 175B 를 앞섰다.

Llama 3 는 8B 모델을 15T 토큰으로 학습했다. 파라미터당 20 토큰으로 잡은 계산 최적 160B 토큰의 94 배다. 보고서는 이렇게 오래 학습한 작은 모델이 같은 추론 예산의 계산 최적 모델보다 낫다고 밝혔다. Sardana et al.(ICML 2024)은 Chinchilla 법칙에 추론 수요를 넣어 다시 풀었다. 요청이 10억 건쯤 예상되면 더 작은 모델을 더 오래 학습하는 편이 낫고, 파라미터당 10,000 토큰까지 늘려도 품질이 계속 올랐다.

![파라미터당 학습 토큰 수](/assets/img/posts/scaling-and-open-models/fig3-tokens-per-parameter.svg){: width="860"}
_그림 3. GPT-3 와 Gopher 는 파라미터당 한두 토큰만 학습했고, Chinchilla 부터 2023년까지는 20~30 토큰이다. 2024년부터는 405B 를 빼면 수백~수천 토큰으로 늘었고, 같은 Llama 3 계열에서도 작은 모델일수록 길게 학습했다. 가로축은 로그 축이다._

### 로컬 서버의 비용

내 서버는 학습이 끝난 모델을 받으므로 추론 비용만 남는다. 가중치 메모리와 토큰당 연산은 $N$ 에 비례하고, 요청 하나의 생성 속도 상한은 가중치 바이트에 반비례한다. Llama 3.1 70B 는 8B 보다 토큰마다 읽을 가중치가 8.8 배라 같은 GPU 에서 속도 상한도 그만큼 낮다. **점수가 비슷하다면 작게 만들어 오래 학습한 모델이 로컬 서버에 그대로 유리하다.** 메모리와 속도 계산은 [8장](/posts/ax-air-gapped/) 2~4절에 있다.

* * *

## 4. 창발 능력

손실은 완만하게 내려가는데 특정 작업의 점수는 어떤 크기까지 거의 0 이다가 갑자기 오르기도 한다. Wei et al.(2022)은 작은 모델에는 없고 큰 모델에는 있어서 작은 모델의 추세로는 예측할 수 없는 능력을 창발 능력(emergent ability)이라 불렀다.

Schaeffer et al.(NeurIPS 2023)은 이 급변이 측정 방식에서 나온다고 반박했다. 정답 문자열이 완전히 같아야 점수를 주는 지표에서는 토큰 하나만 틀려도 0 점이다. 답이 10 토큰이고 토큰마다 맞고 틀림이 독립이라고 보면 완전 일치 확률은 토큰당 정답률 $p$ 의 10 제곱이라, $p$ 가 0.7 일 때 3 % 도 안 되다가 0.9 에서 35 % 로 오른다. 연속적인 지표로 다시 재면 급변이 사라지는 경우가 많았다.

![토큰당 정답률과 완전 일치 점수](/assets/img/posts/scaling-and-open-models/fig4-exact-match.svg){: width="860"}
_그림 4. 답이 10 토큰인 문제다. 토큰당 정답률은 고르게 오르는데, 한 토큰만 틀려도 0 점인 완전 일치는 바닥에 머물다가 갑자기 솟는다._

어느 해석이든 벤치마크 점수의 크기나 급변만 보고 모델이 내 작업을 해낼지 알 수는 없다.

* * *

## 5. Dense 와 MoE

### 라우터와 전문가

토큰마다 모든 파라미터를 계산하는 구조를 Dense 라 한다. MoE(mixture of experts)는 층 안의 FFN(feed-forward network)을 전문가(expert)라 부르는 작은 FFN 여러 개로 나누고, 토큰마다 그중 몇 개만 계산한다. 어느 전문가를 쓸지는 라우터(router)가 정한다. 라우터는 토큰 벡터로 전문가마다 점수를 매기는 작은 선형 층이고, 점수 상위 $k$ 개 전문가의 출력을 점수로 가중합한다. 어텐션은 모든 토큰이 함께 쓴다.

이 구조는 Shazeer et al.(2017)이 큰 신경망에 썼고, Switch Transformer(Fedus et al., 2021)는 전문가를 하나만 고르게($k = 1$) 단순화해 파라미터를 1.6조 개까지 늘렸다.

![Dense 와 MoE 의 토큰 경로](/assets/img/posts/scaling-and-open-models/fig5-dense-vs-moe.svg){: width="860"}
_그림 5. MoE 에서 토큰 하나가 계산하는 것은 라우터가 고른 전문가뿐이다. 다음 토큰은 다른 전문가를 고를 수 있으므로 나머지 전문가도 메모리에 올라가 있어야 한다._

### 총 파라미터와 활성 파라미터

MoE 의 크기는 두 숫자로 말한다. 총 파라미터는 전문가 전부를 합친 것이고, 활성 파라미터는 토큰 하나가 실제로 계산하는 몫이다. 메모리에는 총 파라미터가 모두 올라가야 하고, 토큰당 연산과 읽는 바이트는 활성 파라미터에 비례한다.

아래 표의 BF16 가중치는 총 파라미터에 2 바이트를 곱한 값이다. 마지막 열은 총 파라미터를 활성 파라미터로 나눈 것으로, 요청 하나의 생성 속도 상한이 같은 크기의 Dense 모델보다 몇 배 높은지를 가리킨다.

| 모델 | 공개 | 전문가 선택 | 총 | 활성 | BF16 가중치 | 속도 상한 비율 |
| :--- | :---: | :--- | ---: | ---: | ---: | ---: |
| Mixtral 8x7B | 2023 | 8 개 중 2 개 | 46.7B | 12.9B | 93.4 GB | 3.6 배 |
| DeepSeek-V3 | 2024 | 늘 쓰는 공유 1 개와 256 개 중 8 개 | 671B | 37B | 1,342 GB | 18.1 배 |
| Qwen3-30B-A3B | 2025 | 128 개 중 8 개 | 30.5B | 3.3B | 61.0 GB | 9.2 배 |
| Qwen3-235B-A22B | 2025 | 128 개 중 8 개 | 235B | 22B | 470 GB | 10.7 배 |
| gpt-oss-120b | 2025 | 128 개 중 4 개 | 116.83B | 5.13B | 233.7 GB | 22.8 배 |
| gpt-oss-20b | 2025 | 32 개 중 4 개 | 20.91B | 3.61B | 41.8 GB | 5.8 배 |

Qwen3-30B-A3B 는 메모리로는 30B 급 Dense 모델만큼 차지하지만 생성 속도의 상한은 3B 급에 가깝다. 실제 배포본은 표의 BF16 보다 작기도 하다. DeepSeek-V3 는 FP8 이고, gpt-oss 는 전문가 가중치를 4 비트 형식(MXFP4)으로 줄여 120b 의 체크포인트가 65.3 GB(60.8 GiB)다. 숫자 형식은 [7장](/posts/llm-inference-basics/) 3절에 있다.

### 동시 요청

여러 요청을 묶어 처리하면 읽는 바이트의 이점이 줄어든다. 토큰마다 고르는 전문가가 달라서 한 단계에서 읽는 전문가가 그 합집합이 되기 때문이다. 전문가 128 개 중 8 개를 고르게 무작위로 고른다고 가정하면, 토큰 8 개를 함께 처리할 때 한 층 전문가의 40 % 를, 32 개면 87 % 를 읽는다. 실제 라우터는 고르게 고르지 않으므로 어림값이다. 토큰당 연산이 적은 이점은 그대로 남는다.

KV 캐시는 전문가 수가 아니라 어텐션 구성이 정한다. Qwen3-30B-A3B 는 총 파라미터가 Llama 3.1 8B 의 네 배 가까운데도 BF16 으로 둔 토큰당 KV 캐시는 96 KiB 로, 8B 의 128 KiB 보다 작다. 층은 더 많지만 키·값 헤드가 절반이기 때문이다. RTX A6000 서버에서 Qwen4-35B-A3B 를 어떻게 판단했는지는 [실습 1장](/posts/llm-server-design/) 3절에 있다.

* * *

## 6. 증류와 작은 모델

### 지식 증류

지식 증류(knowledge distillation)는 큰 모델(교사)의 출력을 작은 모델(학생)의 학습 목표로 쓰는 방법이다. Hinton et al.(2015)은 정답 하나 대신 softmax 온도를 높여 평평하게 편 교사의 확률 분포를 따라가게 했다. 오답에 준 작은 확률에도 어떤 답끼리 비슷한지가 들어 있다. LLM 에서는 두 갈래로 쓰인다.

- **확률 분포를 맞추는 방식** — Gemma 2 는 2B 와 9B 를 다음 토큰 예측 대신 증류로 학습했다. Qwen3 는 0.6B~14B 와 30B-A3B 의 사전학습 뒤 단계를 더 큰 Qwen3 모델의 출력에 맞춰 학습했고, 강화학습의 10 분의 1 정도 GPU 시간이 들었다고 보고했다
- **교사가 만든 답으로 학습하는 방식** — DeepSeek-R1 으로 모은 답 80만 개로 Qwen2.5 와 Llama 를 지도 학습만 해서 DeepSeek-R1-Distill 모델을 냈다. 그중 약 60만 개가 추론 과정까지 적은 답이다. Qwen 32B 기반의 수학 경시 문제(AIME 2024) 정답률은 72.6 % 로, 같은 기반에 강화학습을 직접 한 결과(47.0 %)보다 높았다

2026년에 Meta 가 낸 Muse Glimmer 30B 도 모델 카드에 Muse Spark 에서 증류했다고 적혀 있다. 증류 모델은 기반 모델의 조건도 함께 확인한다. DeepSeek-R1-Distill-Llama-8B 는 저장소 표기가 MIT 지만, 모델 카드는 기반이 Llama 3.1 라이선스라고 따로 밝힌다.

### Base, Instruct, Thinking

| 변형 | 학습 | 쓰임 |
| :--- | :--- | :--- |
| Base | 사전학습까지만 | 글을 이어 쓸 뿐 질문에 답하도록 학습되지 않았다. 파인튜닝의 출발점 |
| Instruct | 지시 튜닝과 선호 학습을 더함 | 채팅 템플릿에 맞춰 지시를 따른다. 서버의 기본 모델 |
| Thinking | 답 전에 추론 과정을 길게 생성하도록 학습(추론 모델) | 수학, 코드, 계획 문제에 강하지만 답 하나에 드는 토큰과 시간이 크게 는다 |

Qwen3 는 2025년 4월에 한 모델에 두 동작을 넣고 `enable_thinking` 으로 바꾸다가, 7월 갱신판에서 생각 블록을 내지 않는 `Instruct-2507` 과 생각 전용 `Thinking-2507` 로 나눴다. 서버에서 생각 모드를 어떻게 두는지는 [실습 1장](/posts/llm-server-design/) 3절에 있다.

* * *

## 7. 가중치 공개 모델

### open weights 와 open source

가중치를 받아 내 서버에서 돌릴 수 있다고 그 모델이 오픈소스인 것은 아니다.

| 공개 범위 | 가중치 | 추론 코드 | 학습 코드 | 학습 데이터 |
| :--- | :---: | :---: | :---: | :--- |
| 가중치 공개(open weights) | O | 대개 O | 대개 X | 개요 수준의 설명 |
| 전부 공개 | O | O | O | 데이터 목록과 처리 과정, 받을 수 있는 데이터 |

OSI(Open Source Initiative)는 2024년 10월 28일 Open Source AI Definition 1.0 을 냈다. 사용, 연구, 수정, 공유의 네 가지 자유를 보장하려면 세 가지를 OSI 승인 조건으로 공개해야 한다. 학습과 실행에 쓴 전체 코드, 가중치, 그리고 숙련된 사람이 실질적으로 같은 시스템을 다시 만들 수 있을 만큼의 데이터 정보다. 데이터 자체의 공개는 필수가 아니다.

OSI 가 살펴본 모델 가운데 OLMo, Pythia, Amber, CrystalCoder, T5 는 이 조건을 채웠고 Llama 2, Phi-2, Mixtral, Grok 은 채우지 못했다. 가중치 공개 모델도 로컬에서 돌리고 파인튜닝하는 데는 문제가 없지만, 학습 데이터를 모르니 벤치마크 문제를 학습했는지 확인할 수 없다. 라이선스의 갈래와 허용 용도는 [8장](/posts/ax-air-gapped/) 6절에 있다.

### 주요 계열

2026년 12월 Hugging Face 저장소 기준이고, 라이선스는 저장소에 표기된 것이다.

| 계열 | 만든 곳 | 최근 공개한 예 | 라이선스 |
| :--- | :--- | :--- | :--- |
| Llama, Muse | Meta | Llama 4 Scout·Maverick(2025), Muse Spark Open·Muse Glimmer 1.5(2026) | Llama 4 Community License, Spark Open 은 Muse Model License, Glimmer 는 Apache 2.0 |
| Qwen | Alibaba Qwen 팀 | Qwen3(2025), Qwen3.5·3.6·3.8·Qwen4(2026) | 대부분 Apache 2.0, Qwen3.8 의 2.4T-A95B 와 Flash-Next 는 별도 라이선스 |
| Mistral | Mistral AI | Mistral Large 3(2025), Small 4·Medium 3.5·Large 4(2026) | Large 3 와 Small 4 는 Apache 2.0, Medium 3.5 와 Large 4 는 MIT 를 고친 별도 라이선스 |
| Gemma | Google DeepMind | Gemma 3(2025), Gemma 4(2026) | Gemma 3 은 Gemma 이용 약관, Gemma 4 는 Apache 2.0 |
| DeepSeek | DeepSeek | R1·V3.2(2025), V4·V4.1-Flash(2026) | R1 이후 언어 모델은 MIT |
| Kimi | Moonshot AI | K2.6·K3·K3.1-Pro(2026) | K2.6 은 MIT 를 고친 라이선스, K3 와 K3.1-Pro 는 별도 라이선스 |
| GLM | Z.ai | GLM-5.2·5.3·5.3-Flash·5.4(2026) | 5.2 와 5.3-Flash 는 MIT, 5.3 과 5.4 는 별도 라이선스 |
| Nemotron | NVIDIA | Nemotron 3 Ultra·3.5 Lightning(2026) | OpenMDW 1.1 |
| gpt-oss | OpenAI | gpt-oss-120b·20b(2025) | Apache 2.0 |
| Phi | Microsoft | Phi-4 14B(2024), Phi-4-reasoning-vision-15B(2026) | MIT |
| OLMo | Ai2 | Olmo 3·3.1(2025) | Apache 2.0, 학습 데이터와 코드까지 공개 |

같은 계열 안에서도 Mistral Large 3 와 Large 4 처럼 라이선스가 바뀌므로, 계열 이름이 아니라 받을 저장소의 LICENSE 를 본다.

* * *

## 8. 모델 이름과 저장소 파일 읽기

### 이름

모델 이름은 표준이 아니라 관례다. 그림 6 은 `Qwen3-30B-A3B-Instruct-2507` 을 조각으로 나눈 것이고, A 는 activated 의 머리글자다.

![모델 이름의 조각과 뜻](/assets/img/posts/scaling-and-open-models/fig6-model-name.svg){: width="860"}
_그림 6. 30B 로는 메모리를, A3B 로는 생성 속도의 상한을 어림한다._

다른 이름에 자주 붙는 조각은 이렇게 읽는다.

| 이름 | 읽는 법 |
| :--- | :--- |
| `Llama-3.1-8B-Instruct` | Llama 3.1 계열, 8B Dense, 지시 튜닝 모델 |
| `-Base`, `-Thinking` | 사전학습만 마친 모델, 답 전에 추론 과정을 생성하는 모델 |
| `-FP8`, `-AWQ` | 8 비트 부동소수점으로 줄인 판, AWQ 방식으로 4 비트 양자화한 판 |
| `Llama-4-Scout-17B-16E` | 17B 는 활성 파라미터, 16E 는 전문가 16 개. 총 파라미터는 약 109B 다 |
| `...-Q4_K_M.gguf` | llama.cpp 의 GGUF 파일, 4 비트 k-quant, M 은 중간 크기 혼합 |

Llama 4 처럼 활성 파라미터만 이름에 쓴 계열도 있고, Qwen4-35B-A3B 처럼 따로 붙은 임베딩 20B 가 이름에 없는 모델도 있다. 메모리를 계산하기 전에 모델 카드나 config.json 으로 총 파라미터를 확인한다.

`Q4_K_M` 의 K 는 llama.cpp 의 k-quant 방식이다. 기본이 되는 Q4_K 는 가중치당 4.5 비트고, M 은 `attn_v` 와 `ffn_down` 텐서의 절반을 6 비트 형식(Q6_K)으로 두는 혼합이다. 그래서 파일은 4 비트로 어림한 것보다 크다. Llama 3.1 8B 는 가중치당 평균 4.89 비트이고, 토크나이저까지 든 파일은 4.92 GB 다. 블록 구조는 [7장](/posts/llm-inference-basics/) 4절에 있다.

### 저장소 파일

`meta-llama/Llama-3.1-8B-Instruct` 저장소를 예로 파일마다 무엇이 들어 있는지 정리해 두었다.

![공개 모델 저장소의 파일 구성](/assets/img/posts/scaling-and-open-models/fig7-repo-files.svg){: width="860"}
_그림 7. 서빙 엔진은 config.json 으로 골격을 만들고 index 를 따라 조각 파일의 가중치를 채운다. 토크나이저 파일과 채팅 템플릿이 맞아야 학습 때와 같은 형식으로 입력이 들어간다._

- **`config.json`** — 모델 구조 값. 가중치를 받기 전에 메모리를 계산할 수 있다
- **`model-0000N-of-0000M.safetensors`** — 가중치를 나눈 조각 파일. `model.safetensors.index.json` 은 가중치 이름마다 어느 조각에 있는지 적은 표이고 전체 바이트 수도 들어 있다
- **`tokenizer.json`, `tokenizer_config.json`** — 어휘와 합치기 규칙, 특수 토큰과 `chat_template`. 채팅 템플릿은 메시지 목록을 `<|start_header_id|>`, `<|eot_id|>` 같은 특수 토큰이 든 문자열 하나로 펼치는 Jinja 템플릿이다. 템플릿이 어긋나도 모델은 멈추지 않고 답만 나빠진다. 요즘 저장소는 템플릿을 `chat_template.jinja` 파일로 따로 두기도 한다
- **`generation_config.json`** — 생성 기본값. 이 모델은 `temperature` 0.6, `top_p` 0.9 와 끝 토큰 번호 세 개다
- **`README.md`, `LICENSE`, `USE_POLICY.md`** — 모델 카드, 라이선스, 허용 용도 정책

함께 있는 `original/consolidated.00.pth` 는 pickle 기반 형식이라 받지 않는다. 이유는 [8장](/posts/ax-air-gapped/) 5절에 있다.

### config.json 으로 메모리 구하기

| 키 | 값 | 뜻 |
| :--- | ---: | :--- |
| `num_hidden_layers` | 32 | 층 수 $L$ |
| `hidden_size` | 4096 | 은닉 차원 $h$ |
| `intermediate_size` | 14336 | MLP(5절의 FFN) 중간 차원 $d_{ff}$ |
| `num_attention_heads` | 32 | 질의 헤드 수. 헤드 차원은 $4096/32 = 128$ |
| `num_key_value_heads` | 8 | 키·값 헤드 수 $n_{kv}$ |
| `vocab_size` | 128256 | 어휘 크기 $V$ |
| `max_position_embeddings` | 131072 | 최대 위치 |
| `rope_theta` | 500000.0 | RoPE 회전 각도를 정하는 밑(base). 긴 문맥용 `rope_scaling` 이 따로 있다 |
| `tie_word_embeddings` | false | 입력 임베딩과 출력 층을 따로 둔다 |

입력 임베딩과 출력 층, 층마다의 어텐션과 MLP, 정규화를 더하면 파라미터 수가 나온다.

$$
N = 2Vh + L\left(2h^2 + 2h \cdot n_{kv} d_{head} + 3h \cdot d_{ff} + 2h\right) + h = 8{,}030{,}261{,}248
$$

`torch_dtype` 인 BF16 으로 16,060,522,496 바이트, 곧 16.06 GB 다. `model.safetensors.index.json` 의 `total_size` 가 정확히 이 값이다. KV 캐시는 토큰당 $2 \times 32 \times 8 \times 128 \times 2$ 바이트로 128 KiB 이고, 식은 [4장](/posts/llm-basics/) 6절에, 동시 요청을 넣은 메모리 예산 표는 [8장](/posts/ax-air-gapped/) 3절에 있다.

Qwen3 계열 MoE 모델의 config.json 에는 `num_experts`, `num_experts_per_tok`, `moe_intermediate_size` 가 더 있어서 같은 방식으로 총 파라미터와 활성 파라미터를 셀 수 있다. 키 이름은 계열마다 조금씩 다르다. 이미지 입력을 받는 모델은 이 키들이 `text_config` 안에 들어 있고, 새 저장소는 `torch_dtype` 대신 `dtype` 을 쓴다.

* * *

## 9. 벤치마크 읽기

| 이름 | 내용 |
| :--- | :--- |
| MMLU | 수학, 역사, 컴퓨터 과학, 법 등 57 개 과목의 객관식. 시험 세트는 배포본 기준 14,042 문항 |
| GPQA | 생물, 물리, 화학 전문가가 쓴 객관식 448 문항. 전문가 정답률 65 %, 웹 검색을 30 분 넘게 한 비전문가 34 %. 모델 카드에는 어려운 198 문항만 고른 GPQA Diamond 가 주로 실린다 |
| HumanEval | 함수 설명을 주고 Python 코드를 쓰게 하는 164 문제. 단위 시험 통과로 채점한다 |
| LiveCodeBench | LeetCode, AtCoder, Codeforces 의 새 문제를 계속 모은다. 공개 날짜로 모델의 학습 시점 이후 문제만 골라 잴 수 있다 |
| SWE-bench, Terminal-Bench | 실제 저장소의 이슈를 고치거나 터미널에서 작업을 끝내게 하고 시험으로 채점한다. 요즘 코드·에이전트 모델의 카드에 자주 실린다 |

공개된 지 오래된 벤치마크일수록 문제와 정답이 웹에 퍼져 학습 데이터에 섞이는 오염(contamination)이 생기기 쉽다. Zhang et al.(2024)이 초등 수학 벤치마크 GSM8k 와 같은 형식의 새 문제 GSM1k 로 다시 재 보니 정답률이 최대 8 포인트 떨어졌고, 몇몇 모델 계열은 거의 모든 크기에서 과적합 징후를 보였다.

공개 저장소의 이슈로 만든 SWE-bench 에서도 오염이 확인됐다. OpenAI 는 2026년 2월, SWE-bench 에서 500 문제를 추린 SWE-bench Verified 의 점수를 더는 발표하지 않겠다고 했다. 시험한 주요 모델이 모두 일부 문제에서 정답 수정본이나 문제 설명의 세부를 그대로 재현했기 때문이다. 문제 자체의 결함도 있었다. 자사 모델 o3 가 안정적으로 풀지 못한 138 문제를 검토해 보니 59.4 % 는 채점용 시험이나 문제 설명이 잘못돼 있었다. 대신 권했던 SWE-bench Pro 도 7월에 약 30 % 의 문제에 결함이 있다고 추정하고 권고를 거두었다.

모델 카드의 점수는 예시 개수, 생각 모드, 샘플링 설정을 모델마다 다르게 잰 경우가 많아 표끼리 바로 비교하기 어렵다. 후보를 줄이는 데만 쓰고 최종 선택은 내 작업으로 만든 평가 세트로 한다. 평가 세트를 만드는 방법은 [10장](/posts/ax-pilot-evaluation/) 5절에 있다.

* * *

## 10. 정리

| 질문 | 답 |
| :--- | :--- |
| 학습 연산량은 | $C \approx 6ND$ 다. MoE 는 $N$ 에 활성 파라미터를 넣는다 |
| 스케일링 법칙은 | 손실이 $N$, $D$, $C$ 의 거듭제곱으로 완만하게 준다. Chinchilla 의 계산 최적은 파라미터당 약 20 토큰이다 |
| 왜 작은 모델을 오래 학습하는가 | 추론 비용이 $2N$ 으로 질문마다 든다. 로컬 서버의 메모리와 속도도 $N$ 을 따르므로 점수가 비슷하면 작은 모델이 낫다 |
| MoE 에서 메모리와 속도를 정하는 것은 | 메모리는 총 파라미터, 토큰당 연산과 읽는 바이트는 활성 파라미터다. 동시 요청이 많으면 읽는 전문가가 늘어난다 |
| 증류 모델은 무엇인가 | 큰 모델의 확률 분포나 생성한 답으로 학습한 작은 모델이다. 기반 모델의 라이선스도 확인한다 |
| open weights 와 open source 의 차이는 | OSI 정의는 가중치에 더해 학습·실행 코드와 데이터 정보를 요건으로 둔다. 대부분의 공개 모델은 가중치 공개다 |
| 이름과 config.json 으로 알 수 있는 것은 | 계열, 크기, 활성 크기, 학습 단계, 양자화 형식, 그리고 받기 전의 가중치 메모리와 토큰당 KV 캐시다 |
| 벤치마크는 어떻게 쓰는가 | 후보를 줄이는 데만 쓴다. 창발 논쟁, 오염, 측정 조건 차이 때문에 최종 선택은 내 평가 세트로 한다 |

## 참고 자료

- J. Kaplan et al., *Scaling Laws for Neural Language Models*, arXiv:2001.08361, 2020 — 거듭제곱 관계와 지수, 6N 근사
- J. Hoffmann et al., *Training Compute-Optimal Large Language Models*, NeurIPS, 2022 — 계산 최적, 손실 적합식, Gopher 비교
- T. Besiroglu et al., *Chinchilla Scaling: A replication attempt*, arXiv:2404.10102, 2024 — 손실 적합식의 다시 맞춘 값
- T. Pearce, J. Song, *Reconciling Kaplan and Chinchilla Scaling Laws*, arXiv:2406.12907, 2024 — 두 결론이 갈린 이유
- J. Rae et al., *Scaling Language Models: Methods, Analysis & Insights from Training Gopher*, arXiv:2112.11446, 2021 — Gopher 의 학습 연산량
- T. Brown et al., *Language Models are Few-Shot Learners*, NeurIPS, 2020 — GPT-3 의 학습 토큰과 연산량
- H. Touvron et al., *LLaMA: Open and Efficient Foundation Language Models*, arXiv:2302.13971, 2023 — 학습 토큰과 추론 예산
- Meta, *Llama 2·Llama 3 Model Card*, github.com/meta-llama — 학습 토큰
- A. Grattafiori et al., *The Llama 3 Herd of Models*, arXiv:2407.21783, 2024 — 405B 의 연산량과 계산 최적, 작은 모델의 학습 길이
- Qwen Team, *Qwen2.5 Technical Report*, arXiv:2412.15115, 2024 — 학습 토큰 18T
- Qwen Team, *Qwen3 Technical Report*, arXiv:2505.09388, 2025 — 학습 토큰, MoE 구성, 증류
- DeepSeek-AI, *DeepSeek-V3 Technical Report*, arXiv:2412.19437, 2024 — 파라미터, 학습 토큰, 전문가 구성
- DeepSeek-AI, *DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence*, arXiv:2606.19348, 2026 — V4-Pro 의 활성 파라미터와 학습 토큰
- N. Sardana et al., *Beyond Chinchilla-Optimal: Accounting for Inference in Language Model Scaling Laws*, ICML, 2024 — 추론 수요를 넣은 최적 크기
- J. Wei et al., *Emergent Abilities of Large Language Models*, TMLR, 2022 — 창발 능력의 정의
- R. Schaeffer, B. Miranda, S. Koyejo, *Are Emergent Abilities of Large Language Models a Mirage?*, NeurIPS, 2023 — 지표가 만드는 급변
- N. Shazeer et al., *Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer*, ICLR, 2017 — 라우터와 전문가 구조
- W. Fedus et al., *Switch Transformers*, arXiv:2101.03961, 2021 — 전문가 하나만 고르는 라우팅
- Mistral AI, *Mixtral of experts*, mistral.ai, 2023 — Mixtral 8x7B 의 총·활성 파라미터
- OpenAI, *gpt-oss-120b & gpt-oss-20b Model Card*, arXiv:2508.10925, 2025 — 파라미터, 전문가 구성, 체크포인트
- G. Hinton, O. Vinyals, J. Dean, *Distilling the Knowledge in a Neural Network*, arXiv:1503.02531, 2015 — 지식 증류
- Gemma Team, *Gemma 2: Improving Open Language Models at a Practical Size*, arXiv:2408.00118, 2024 — 증류로 학습한 2B·9B
- DeepSeek-AI, *DeepSeek-R1*, arXiv:2501.12948, 2025 — 증류 모델
- Open Source Initiative, *The Open Source AI Definition 1.0*, opensource.org, 2024 — 공개 요건과 모델별 판정
- Hugging Face 모델 저장소, huggingface.co — 2026년 12월 기준 모델 목록, 라이선스 표기, 파라미터 수, config.json
- ggml-org, *GGUF* 문서, llama.cpp PR #1684 와 양자화 도구 문서, github.com/ggml-org — 이름 규칙, Q4_K 와 Q4_K_M, 평균 비트 수
- D. Hendrycks et al., *Measuring Massive Multitask Language Understanding*, ICLR, 2021 — MMLU
- D. Rein et al., *GPQA: A Graduate-Level Google-Proof Q&A Benchmark*, arXiv:2311.12022, 2023 — GPQA
- M. Chen et al., *Evaluating Large Language Models Trained on Code*, arXiv:2107.03374, 2021 — HumanEval
- N. Jain et al., *LiveCodeBench*, arXiv:2403.07974, 2024 — 코드 벤치마크
- C. Jimenez et al., *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?*, ICLR, 2024 — 저장소 이슈 해결 벤치마크
- OpenAI, *Why SWE-bench Verified no longer measures frontier coding capabilities*, *Separating signal from noise in coding evaluations*, openai.com, 2026 — SWE-bench Verified 의 오염, Verified 와 Pro 의 문제 결함
- H. Zhang et al., *A Careful Examination of Large Language Model Performance on Grade School Arithmetic*, arXiv:2405.00332, 2024 — GSM1k 와 오염
