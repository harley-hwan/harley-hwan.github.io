---
title: "(AI) 7. GPU 와 추론 — 숫자 형식, 양자화, 연산 강도, 프리필과 디코드, 배치, 병렬화, 실행 도구"
description: "Local LLM 서버의 속도와 메모리를 정하는 원리를 정리한다 — GPU 가 행렬 곱에 맞는 이유와 메모리 계층, 연산 강도와 루프라인으로 본 디코드와 프리필, FP32 부터 FP4 까지 숫자 형식의 범위와 정밀도, 스케일과 묶음으로 하는 양자화와 이상값 문제, 연속 배치와 블록 단위 KV 캐시 관리, FlashAttention 과 투기적 디코딩, 여러 GPU 로 나누는 방법과 통신 경로, 그리고 llama.cpp 부터 vLLM 까지 실행 도구를 고르는 기준까지."
date: 2026-12-16 10:00:00 +0900
slug: 'llm-inference-basics'
categories: [Dev, AI]
series: ai
series_order: 7
tags: [ai, ai-theory, ax, llm, gpu, cuda, roofline, quantization, fp8, kv-cache, continuous-batching, pagedattention, speculative-decoding, tensor-parallel, vllm, llama-cpp]
math: true
---

이번 장에서는 Local LLM 서버의 속도와 메모리를 정하는 원리를 다루겠다. 같은 모델을 같은 GPU 에 올려도 숫자 형식, 함께 처리하는 요청 수, 서빙 엔진에 따라 처리량이 몇 배씩 달라진다. 서버 옵션을 고를 때 근거로 쓰려고 GPU 의 계산 방식부터 실행 도구까지 정리해 두겠다. 예로 드는 GPU 는 RTX A6000 이다.

* * *

## 1. CPU 와 GPU

### 코어와 SIMT

CPU 는 코어 하나가 복잡한 명령 흐름을 빨리 처리하도록 분기 예측과 큰 캐시를 갖췄다. GPU 는 코어를 단순하게 만드는 대신 개수를 늘렸다. RTX A6000 에는 FP32 연산을 하는 CUDA 코어가 10,752 개 있고, 128 개씩 묶여 SM(streaming multiprocessor) 84 개를 이룬다.

GPU 는 스레드 32 개를 워프(warp)로 묶어 같은 명령을 함께 실행한다. 스레드마다 데이터만 다르므로 이 방식을 SIMT(single instruction, multiple threads)라 한다. 워프 안에서 분기가 갈리면 경로를 차례로 실행하므로, 모든 스레드가 같은 계산을 하는 일에 잘 맞는다.

2007년 CUDA 가 나오면서 GPU 를 일반 계산에 쓸 수 있게 됐고, 2017년 V100 에는 작은 행렬 곱을 한 번에 처리하는 텐서 코어(tensor core)가 처음 들어갔다. A6000 에는 3세대 텐서 코어가 336 개 있다.

### 행렬 곱의 병렬성

LLM 추론의 연산 대부분은 행렬 곱이고, 행렬 곱은 나눠 하기 쉽다. $C = AB$ 에서 $C$ 의 원소 하나는 $A$ 의 한 행과 $B$ 의 한 열의 내적이라 원소끼리 기다릴 것이 없고, $C$ 를 타일로 나눠 스레드 묶음에 맡기면 된다. 게다가 한 번 읽은 값을 여러 번 쓴다. $m \times k$ 와 $k \times n$ 행렬을 곱하면 연산은 $2mkn$ 번인데 읽는 원소는 $mk + kn$ 개다. 이 재사용 정도가 2절의 연산 강도다. 행렬 곱이 신경망의 어디에 나오는지는 [2장](/posts/neural-network-basics/) 2절에 있다.

### 메모리 계층

GPU 의 메모리는 연산 장치에서 멀수록 크고 느리다.

| 계층 | 위치 | A6000 | 쓰임 |
| :--- | :--- | ---: | :--- |
| 레지스터 | SM 안 | SM 당 256 KB | 계산 중인 값 |
| L1 / 공유 메모리 | SM 안 | SM 당 128 KB (공유 메모리는 최대 100 KB) | 행렬 타일 |
| L2 캐시 | 칩 전체 | 6 MB | 모든 SM 이 함께 쓴다 |
| VRAM | 칩 밖 | 48 GB GDDR6, 768 GB/s | 가중치와 KV 캐시 |

가중치와 KV 캐시(앞 토큰의 계산 결과, [4장](/posts/llm-basics/) 6절)는 수십 GB 라 VRAM 에만 들어가므로, 토큰 하나를 만들 때 VRAM 에서 얼마나 읽는지가 속도를 정하는 경우가 많다.

* * *

## 2. 연산 강도와 루프라인

### 연산 강도

메모리에서 1 바이트를 가져올 때마다 몇 번 연산하는지를 연산 강도(arithmetic intensity)라 한다. GPU 가 낼 수 있는 성능은 연산 장치의 최대 속도 $P_{\text{peak}}$ 와, 메모리 대역폭 $B$ 에 연산 강도 $I$ 를 곱한 값 가운데 낮은 쪽이다. 이를 그래프로 그린 것이 루프라인(roofline) 모델이다(Williams et al., 2009).

$$
I = \frac{\text{FLOPs}}{\text{옮긴 바이트 수}}, \qquad \text{도달 가능 성능} = \min\left(P_{\text{peak}},\ B \times I\right)
$$

### A6000 의 꺾이는 지점

두 상한이 만나는 연산 강도를 꺾이는 지점(ridge point)이라 한다. 이보다 낮은 계산은 메모리에 묶이고(memory-bound), 높은 계산은 연산에 묶인다(compute-bound).

A6000 의 텐서 코어는 FP16 과 BF16 행렬 곱에서 초당 154.8 조 번을 계산한다. 데이터시트의 309.7 TFLOPS 는 가중치 절반이 0 일 때만 나오는 희소성(sparsity) 값이다.

$$
I^{*} = \frac{154.8 \times 10^{12}\ \text{FLOP/s}}{768 \times 10^{9}\ \text{B/s}} \approx 201.6\ \text{FLOP/B}
$$

크기 $n$ 인 정사각 FP16 행렬 둘을 곱하면 결과를 쓰는 것까지 세어 연산 강도가 $n/3$ 이다. $n = 4{,}096$ 이면 1,365 FLOP/B 로 연산에 묶인다.

### 디코드의 연산 강도

토큰을 하나씩 만드는 디코드(decode) 단계에서 요청 하나는 층마다 벡터 하나를 가중치 행렬에 곱한다. BF16 가중치 $d_{in} \times d_{out}$ 이면 연산도 바이트도 $2 d_{in} d_{out}$ 이라 연산 강도가 1 이다. 요청 $b$ 개를 묶으면 가중치를 한 번 읽어 벡터 $b$ 개에 곱하므로 연산만 $b$ 배가 된다.

$$
I_{\text{decode}} = \frac{2 b\, d_{in} d_{out}}{2 d_{in} d_{out} + 2 b\,(d_{in} + d_{out})} \approx b
$$

분모의 둘째 항은 입력 벡터를 읽고 결과 벡터를 쓰는 양이다. 아래 표는 Llama 3.1 8B 의 MLP 행렬 $4{,}096 \times 14{,}336$ 하나로 본 값이다.

| 배치 $b$ | 연산 강도 (FLOP/B) | 도달 가능 성능 (TFLOPS) | 텐서 코어 최대 대비 |
| ---: | ---: | ---: | ---: |
| 1 | 1.0 | 0.77 | 0.5 % |
| 8 | 8.0 | 6.1 | 4.0 % |
| 32 | 31.7 | 24.3 | 15.7 % |
| 128 | 123.1 | 94.5 | 61.1 % |
| 256 | 237.0 | 154.8 | 100 % |

**요청 하나만 처리하면 A6000 의 텐서 코어는 최대 성능의 0.5 % 만 쓴다.** 이 행렬은 배치가 215 쯤 돼야 꺾이는 지점을 넘는다. 그 전까지는 가중치를 읽는 시간이 거의 그대로라 처리량이 배치 크기에 비례해 는다. 다만 어텐션에서 읽는 KV 캐시는 요청마다 따로라 배치로 나눠지지 않으므로, 컨텍스트가 긴 요청이 많으면 실제 처리량은 표보다 낮다.

### 프리필의 연산 강도

입력을 처리하는 프리필(prefill)은 요청 하나라도 입력 토큰 $n$ 개를 한꺼번에 곱한다. 위 식의 $b$ 자리에 $n$ 이 들어가므로 2,048 토큰이면 1,247 FLOP/B 로 꺾이는 지점의 여섯 배가 넘는다. **프리필은 연산에 묶이고 디코드는 메모리에 묶인다.**

![RTX A6000 루프라인](/assets/img/posts/llm-inference-basics/fig1-roofline.svg){: width="860"}
_그림 1. 디코드는 배치를 키울수록 대역폭 한계선을 따라 올라가고, 꺾이는 지점을 지나서야 연산 한계에 닿는다. 프리필은 요청 하나로도 이미 연산 한계에 있다._

사양으로 생성 속도와 첫 토큰 시간을 어림하는 식과 표는 [8장](/posts/ax-air-gapped/) 4절에 있다.

* * *

## 3. 숫자 형식

### 비트 배치

부동소수점 수는 부호, 지수, 가수로 이뤄진다. 지수 비트가 많을수록 범위가 넓고, 가수 비트가 많을수록 가까운 두 값을 구분하는 정밀도가 높다. 정수 형식은 일정한 간격의 값만 나타내므로 실수를 담으려면 스케일을 따로 둔다.

![숫자 형식의 비트 배치](/assets/img/posts/llm-inference-basics/fig2-number-formats.svg){: width="860"}
_그림 2. 같은 16 비트라도 FP16 은 가수에, BF16 은 지수에 비트를 더 줬다. FP8 과 FP4 는 남은 가수가 거의 없어 스케일을 함께 둔다._

표의 머신 엡실론은 1 과 그다음으로 나타낼 수 있는 수의 차이다. 가수가 $M$ 비트면 $2^{-M}$ 이고, 작을수록 정밀하다.

| 형식 | 부호·지수·가수 | 최댓값 | 머신 엡실론 |
| :--- | :--- | ---: | ---: |
| FP32 | 1·8·23 | $3.40 \times 10^{38}$ | $1.19 \times 10^{-7}$ |
| TF32 | 1·8·10 | $3.40 \times 10^{38}$ | $9.77 \times 10^{-4}$ |
| FP16 | 1·5·10 | 65,504 | $9.77 \times 10^{-4}$ |
| BF16 | 1·8·7 | $3.39 \times 10^{38}$ | $7.81 \times 10^{-3}$ |
| FP8 E4M3 | 1·4·3 | 448 | 0.125 |
| FP8 E5M2 | 1·5·2 | 57,344 | 0.25 |
| FP4 E2M1 | 1·2·1 | 6 | 0.5 |
| INT8, INT4 | 정수 8, 4 비트 | 127, 7 | 간격 1 |

FP16 은 정밀도가 높은 대신 65,504 보다 큰 수를 담지 못한다. BF16 은 지수가 FP32 와 같은 8 비트라 범위가 거의 같고, FP32 의 위쪽 16 비트를 남긴 모양이라 변환도 간단하다. TF32 는 Ampere 텐서 코어가 FP32 입력을 받아 내부에서 쓰는 19 비트 형식이다.

FP8 은 두 가지다. E4M3 은 정밀도를 더 남겨 가중치와 활성값에, E5M2 는 범위가 넓어 기울기에 쓴다(Micikevicius et al., 2022). FP4(E2M1)는 양수 쪽에 0.5 부터 6 까지 일곱 값뿐이라 묶음마다 스케일을 붙인다. MXFP4 는 32 개마다, NVFP4 는 16 개마다 8 비트 스케일을 하나씩 둔다. 그래서 NVFP4 는 스케일을 합쳐 값당 4.5 비트다.

### 학습에 BF16 을 쓰는 이유

학습에서는 아주 작은 기울기와 큰 활성값이 함께 나오므로 범위가 중요하다. FP16 에서는 300 × 300 이 최댓값을 넘어 무한대가 되고 $10^{-8}$ 은 0 이 된다. BF16 에서는 둘 다 근삿값으로 남는다. FP16 으로 학습하려면 손실에 큰 수를 곱해 기울기를 표현 범위로 올리는 손실 스케일링(loss scaling)이 필요하지만(Micikevicius et al., 2018), BF16 은 그럴 필요가 없다. 공개 모델의 원본 가중치가 BF16 인 경우가 많은 이유다. 대신 1 에 0.003 을 더해도 1 이 될 만큼 정밀도가 낮아 행렬 곱의 누산은 FP32 로 한다. 학습 과정은 [2장](/posts/neural-network-basics/) 5~6절에 있다.

### 세대별 하드웨어 지원

텐서 코어가 하드웨어로 계산하는 형식은 세대마다 늘었다.

| 세대 | 대표 GPU | 텐서 코어에 새로 들어간 형식 |
| :--- | :--- | :--- |
| Volta | V100 | FP16 |
| Turing | T4 | INT8, INT4 |
| Ampere | A100, RTX A6000 | TF32, BF16 |
| Ada Lovelace, Hopper | RTX 6000 Ada, H100 | FP8 |
| Blackwell | B200, RTX PRO 6000 | FP4 (NVFP4) |
| Rubin | Rubin GPU | 가중치마다 3 비트 번호만 두고 값은 작은 표에서 찾아 쓰는 형식 |

A6000 은 FP8 과 FP4 를 하드웨어로 계산하지 못한다. 가중치만 8 비트나 4 비트로 담아 두고 16 비트로 되돌려 계산하는 것은 된다. FP8 체크포인트를 돌리는 방법과 이 GPU 에서 쓸 형식은 [실습 1장](/posts/llm-server-design/) 2절에 있다.

* * *

## 4. 양자화

### 스케일과 영점

양자화(quantization)는 실수 값을 적은 비트로 나타낼 수 있는 값 가운데 가까운 것으로 바꾸는 것이다. FP8 이나 FP4 로 바꾸기도 하지만, 여기서는 간격이 일정한 정수 격자에 맞추는 방법으로 설명하겠다. 값 $w$ 를 스케일 $s$ 로 나눠 반올림해 정수 $q$ 로 저장하고, 계산할 때 $s$ 를 곱해 되돌린다.

$$
q = \mathrm{clip}\!\left(\mathrm{round}\!\left(\frac{w}{s}\right) + z,\ q_{\min},\ q_{\max}\right), \qquad \hat{w} = s\,(q - z)
$$

영점(zero point) $z$ 를 0 으로 두면 대칭(symmetric), 최솟값과 최댓값에 맞춰 격자를 옮기면 비대칭(asymmetric) 양자화다. 대칭 INT4 는 $s = \max\lvert w \rvert / 7$ 로 −7 에서 7 까지 쓴다. 비대칭은 영점을 더 저장하는 대신 한쪽으로 치우친 값에서 격자를 낭비하지 않는다.

### INT4 양자화 예

표준편차 0.02 인 정규분포에서 뽑은 가중치 8 개를 대칭 INT4 로 양자화한 예다. 최댓값이 0.033 이라 스케일은 0.033 / 7 = 0.00471 이다.

| 원래 값 | −0.016 | 0.005 | −0.033 | 0.013 | 0.023 | −0.009 | 0.009 | 0.005 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 정수 $q$ | −3 | 1 | −7 | 3 | 5 | −2 | 2 | 1 |
| 되돌린 값 | −0.0141 | 0.0047 | −0.0330 | 0.0141 | 0.0236 | −0.0094 | 0.0094 | 0.0047 |

오차는 어디서나 스케일의 절반을 넘지 않고, 이 예에서는 RMS 로 가중치의 5 % 다. 이번에는 0.023 자리에 0.25 를 넣었다. 스케일이 7.6 배로 커지면서 나머지 일곱 개 가운데 여섯 개가 0 이 되고, 그 일곱 개의 상대 오차는 5.5 % 에서 61 % 로 는다.

![INT4 양자화 격자와 오차](/assets/img/posts/llm-inference-basics/fig3-int4-quantization.svg){: width="860"}
_그림 3. 위는 격자가 촘촘해 원래 값과 되돌린 값이 거의 겹친다. 아래는 큰 값 하나가 스케일을 키워 격자가 성겨지고 작은 값 대부분이 0 으로 뭉개진다._

이 영향을 가두는 방법이 묶음(group) 양자화다. 작은 묶음마다 스케일을 따로 두면 큰 값이 있어도 그 묶음만 격자가 성겨진다. 128 개마다 16 비트 스케일을 하나 두면 가중치당 4.125 비트가 되고, 모델별 크기는 [8장](/posts/ax-air-gapped/) 2절에 있다.

### 이상값 문제

LLM 에서 이 문제는 활성값에서 심하다. 은닉 상태의 몇몇 특징 차원에 다른 차원보다 최대 20 배 큰 값이 나타난다. 작은 모델에서는 일부 층에만 보이다가 6.7B 규모부터 모든 층으로 번진다(Dettmers et al., 2022). 이런 값은 특징 차원 여섯 개에 모여 있는데, 이 차원을 0 으로 만들면 예측이 크게 나빠질 만큼 중요하다. 그래서 LLM.int8() 은 큰 값이 있는 차원만 16 비트로 곱하고 나머지 99.9 % 는 8 비트로 곱한다.

### 가중치만 줄이는 방식

디코드는 메모리에 묶이므로 가중치만 줄여도 빨라진다. 곱할 때는 16 비트로 되돌린다.

- **GPTQ** (Frantar et al., 2022) — 가중치를 차례로 양자화하면서, 생긴 오차를 2차 미분 정보로 어림해 아직 양자화하지 않은 가중치에서 보정한다. 175B 모델을 GPU 시간 약 4 시간 만에 3~4 비트로 줄였다
- **AWQ** (Lin et al., 2023) — 활성값이 큰 채널의 가중치 1 % 가 중요하다는 관찰에서 출발해, 그 채널을 미리 키운 뒤 양자화한다. 역전파를 쓰지 않는다
- **GGUF k-quant** (llama.cpp, 2023) — 블록마다 둔 스케일을 상위 블록 단위로 다시 양자화한다. Q4_K 는 32 개짜리 블록 8 개를 묶고 블록마다 6 비트 스케일과 최솟값을 둬 가중치당 4.5 비트다

### 가중치와 활성값을 함께 줄이는 방식

활성값까지 8 비트로 줄이면 INT8 이나 FP8 텐서 코어로 곱하므로 프리필이나 큰 배치처럼 연산에 묶일 때 빨라진다.

- **SmoothQuant** (Xiao et al., 2022) — 활성값의 이상값을 채널별 스케일로 눌러 가중치 쪽으로 옮긴 뒤 둘 다 INT8 로 만든다(W8A8). 최대 1.56 배 빠르고 메모리는 절반이었다
- **FP8** — 가중치와 활성값을 모두 FP8 로 둔다. 연산이 빨라지는 것은 Ada, Hopper 부터다

가중치는 값이 정해져 있어 스케일을 바로 구할 수 있지만, 활성값은 입력마다 다르다. 그래서 실행할 때마다 범위를 재거나(dynamic), 대표 입력 수백 개를 미리 모델에 넣어 잰 범위로 스케일을 정해 둔다(static). 이 대표 입력을 보정(calibration) 데이터라 하고, 서버에 실제로 들어올 글과 비슷한 것으로 고른다. GPTQ 와 AWQ 는 가중치만 줄이지만, 2차 미분 정보를 어림하거나 활성값이 큰 채널을 찾을 때 보정 데이터를 쓴다.

가중치 4 비트, 활성값 16 비트를 W4A16 이라 쓴다. 읽는 바이트가 4 분의 1 이라, 2절의 행렬이면 배치 215 가 아니라 54 에서 꺾이는 지점에 닿는다. 그보다 큰 배치에서는 되돌리는 계산까지 더해져 이점이 줄어든다.

### KV 캐시 양자화

가중치를 줄여도 KV 캐시는 그대로다. KV 캐시를 FP8 로 저장하면 절반이 되어 같은 메모리에 토큰을 더 담는다. vLLM 은 `--kv-cache-dtype fp8` 로 켠다. 보정 데이터로 구한 스케일이 체크포인트에 없으면 1.0 을 쓰므로 품질을 확인해 봐야 한다. llama.cpp 와 Ollama 에서는 `q8_0` 을 고를 수 있다(기본값은 FP16). FP8 로 줄인 메모리 표는 [8장](/posts/ax-air-gapped/) 3절에 있다.

* * *

## 5. 프리필과 디코드

### 두 단계와 지연 지표

프리필은 입력 전체를 한 번에 계산해 KV 캐시를 채우고 첫 토큰을 만든다. 디코드는 그 뒤로 토큰을 하나씩 만들며 매번 가중치 전체와 그 요청의 KV 캐시를 읽는다. 지연 지표도 이를 따라 나뉜다.

- TTFT(time to first token): 요청을 보내고 첫 토큰을 받기까지의 시간. 대기가 없으면 대부분 프리필이다
- TPOT(time per output token): 첫 토큰 뒤 출력 토큰 하나당 평균 시간
- ITL(inter-token latency): 이웃한 두 토큰 사이 시간. 출력이 잠깐 멈추는 것은 평균인 TPOT 이 아니라 여기에 드러난다

### chunked prefill

여러 요청을 함께 처리하면 두 단계가 서로 방해한다. 모델을 한 번 돌리는 것을 반복(iteration)이라 하는데, 긴 프리필이 한 반복에 통째로 들어오면 그동안 다른 요청의 디코드가 멈춘다. 긴 프리필을 잘라 여러 반복에 나눠 넣고 반복마다 디코드와 함께 묶는 방법이 chunked prefill 이다(Agrawal et al., 2024).

![프리필을 통째로 넣을 때와 잘라 넣을 때](/assets/img/posts/llm-inference-basics/fig4-chunked-prefill.svg){: width="860"}
_그림 4. 요청 A 가 답을 만드는 동안 요청 B 의 긴 입력이 들어온 경우다. 통째로 넣으면 A 의 출력이 멈춘다. 잘라 넣으면 A 의 토큰 간격이 고르게 유지되는 대신 B 의 첫 토큰이 늦어진다._

vLLM 은 가능하면 이를 기본으로 켜고, 반복마다 디코드를 먼저 넣은 뒤 남는 토큰 예산을 프리필로 채운다. 예산 `max_num_batched_tokens` 를 작게 잡으면 ITL 이, 크게 잡으면 TTFT 가 좋아진다.

### 프리필·디코드 분리

프리필과 디코드를 서로 다른 GPU 에 맡기고, 프리필이 끝나면 KV 캐시를 디코드 쪽 GPU 로 넘기는 방법도 있다. 이것을 프리필·디코드 분리(prefill-decode disaggregation)라 한다(Zhong et al., 2024). 긴 프리필이 들어와도 다른 요청의 디코드가 멈추지 않고, 단계마다 GPU 수를 따로 정해 TTFT 와 ITL 을 따로 조정할 수 있다. 대신 요청마다 KV 캐시를 옮겨야 하므로 GPU 사이 연결이 빨라야 한다.

이 방법으로 늘어나는 것은 지연 목표를 지키면서 받을 수 있는 요청 수다. vLLM 문서는 처리량 자체가 늘지는 않는다고 적어 두었고, 아직 실험 기능으로 분류한다. GPU 를 많이 묶는 큰 서비스에서 주로 쓴다.

* * *

## 6. 배치와 KV 캐시 관리

### 정적 배치와 연속 배치

정적 배치(static batching)는 요청 몇 개를 묶어 시작하고 가장 긴 요청이 끝나야 다음 묶음을 받는다. 출력이 60, 120, 240, 100 토큰인 요청 넷(그림 5 의 A~D)을 묶으면 240 번 반복하는 동안 먼저 끝난 요청의 자리가 비어, 네 자리의 960 칸 가운데 520 칸(54 %)만 토큰을 만든다.

Orca(Yu et al., OSDI 2022)는 스케줄링 단위를 묶음에서 반복으로 바꿨다(iteration-level scheduling). 반복마다 끝난 요청을 빼고 기다리던 요청을 넣는다. GPT-3 175B 에서 같은 지연으로 NVIDIA 의 FasterTransformer 보다 처리량이 36.9 배였다. 지금은 이를 연속 배치(continuous batching)라 부르며 서빙 엔진의 기본 동작이다.

![정적 배치와 연속 배치](/assets/img/posts/llm-inference-basics/fig5-batching.svg){: width="860"}
_그림 5. 정적 배치는 가장 긴 요청이 끝날 때까지 빈자리가 남는다. 연속 배치는 끝난 자리에 다음 반복부터 새 요청이 들어간다._

### PagedAttention

연속 배치에서 동시에 처리할 요청 수를 정하는 것은 KV 캐시 메모리다. 기존 시스템은 요청마다 최대 길이만큼 연속된 메모리를 미리 잡았다. 아직 만들지 않은 토큰 자리가 예약된 채 비고, 크기가 다른 덩어리 사이에는 틈이 남는다. vLLM 논문(Kwon et al., SOSP 2023)이 잰 기존 시스템은 KV 캐시 메모리의 20.4~38.2 % 만 실제 토큰에 썼다.

PagedAttention 은 운영체제의 페이징처럼 KV 캐시를 고정 크기 블록으로 나눈다. 요청마다 논리 블록을 물리 블록으로 잇는 블록 표를 두고, 블록이 차면 하나를 더 받는다. 버려지는 자리는 요청마다 마지막 블록의 남은 칸뿐이다. 같은 실험에서 vLLM 은 KV 캐시 메모리의 96.3 % 를 실제 토큰에 썼고, 처리량은 FasterTransformer 와 Orca 의 2~4 배였다. 어텐션만 쓰는 일반 모델에서 vLLM 의 기본 블록은 64 토큰이다(0.33 까지는 16 토큰).

![KV 캐시를 담는 두 방식](/assets/img/posts/llm-inference-basics/fig6-kv-blocks.svg){: width="860"}
_그림 6. 같은 메모리에 같은 요청 셋을 담았다. 최대 길이로 붙여서 잡으면 예약한 칸과 틈 때문에 C 가 들어가지 못한다. 블록으로 나누면 셋이 모두 들어가고 블록 하나가 남는다._

미리 예약하지 않으므로 처리 중에 블록이 모자랄 수 있다. 이때 vLLM 은 일부 요청을 밀어내고(preemption), 자리가 나면 그 요청의 KV 캐시를 다시 계산한다. 로그에 이 경고가 잦으면 `max_num_seqs` 로 동시 요청 수를 줄이거나 KV 캐시에 돌아가는 메모리를 늘린다.

블록은 여러 요청이 함께 가리킬 수도 있다. 시스템 프롬프트나 같은 문서처럼 앞부분이 같은 요청은 앞 요청이 계산해 둔 KV 블록을 그대로 쓰고 나머지만 계산한다. 이것이 앞부분 캐시(prefix caching)이고, 엔진별 구현 차이는 [실습 1장](/posts/llm-server-design/) 4절에 있다.

### FlashAttention

어텐션을 식대로 계산하면 $n \times n$ 점수 행렬을 VRAM 에 썼다가 다시 읽는다. 32,768 토큰이면 헤드 하나, 층 하나의 점수 행렬만 FP16 으로 2 GiB 다. FlashAttention(Dao et al., 2022)은 이 행렬을 통째로 만들지 않는다. $Q$, $K$, $V$ 를 블록으로 나눠 SM 안의 공유 메모리에 올리고, 블록마다 점수와 softmax 를 계산해 출력에 더해 간다. 결과는 근사 없이 같고 메모리는 길이에 비례해서만 는다. 논문은 GPT-2(길이 1K) 학습이 3 배 빨라졌다고 보고했다. vLLM 은 A6000 같은 Ampere GPU 에서 FlashAttention 2 를 기본으로 쓴다.

### 투기적 디코딩

디코드에서는 토큰 하나를 만들든 여러 개를 검사하든 가중치를 한 번 읽는 시간이 거의 같다. 투기적 디코딩(speculative decoding)은 작은 초안 모델(draft model)이 다음 토큰 $k$ 개를 추측하고, 본 모델이 한 번의 계산으로 검사해 앞에서부터 맞는 데까지 받아들인다. 처음 거절된 자리에서는 두 모델의 확률 차이로 보정한 분포에서 토큰을 새로 뽑으므로 출력 분포는 본 모델만 쓸 때와 같다.

![보통 디코드와 투기적 디코딩](/assets/img/posts/llm-inference-basics/fig7-speculative.svg){: width="860"}
_그림 7. 본 모델은 초안 토큰 여러 개를 한 번에 검사한다. 처음 거절된 자리는 다시 뽑아 채우므로, 한 번 계산해 토큰을 하나 이상 얻는다._

T5-XXL 에서 2~3 배(Leviathan et al., 2023), Chinchilla 70B 에서 2~2.5 배(Chen et al., 2023) 빨라졌다는 보고가 있다. 토큰마다 수락률 $\alpha$ 가 같다면 본 모델을 한 번 돌려 얻는 토큰 수의 기댓값은 다음과 같다. $k$ 개를 모두 받아들이면 본 모델이 다음 토큰 하나를 더 내므로 지수가 $k+1$ 이다.

$$
E[\text{토큰 수}] = \frac{1 - \alpha^{k+1}}{1 - \alpha}
$$

| 수락률 $\alpha$ | $k = 2$ | $k = 4$ | $k = 8$ |
| ---: | ---: | ---: | ---: |
| 0.6 | 1.96 | 2.31 | 2.47 |
| 0.8 | 2.44 | 3.36 | 4.33 |
| 0.9 | 2.71 | 4.10 | 6.13 |

수락률이 낮으면 $k$ 를 늘려도 기댓값이 거의 늘지 않는다. 초안 모델을 돌리는 시간은 세지 않은 값이라 실제 향상은 이보다 작고, 배치가 커서 이미 연산에 묶여 있으면 이득이 줄어든다. 모델에 붙은 예측 층을 초안으로 쓰는 MTP 방식은 [실습 1장](/posts/llm-server-design/) 2절에 있다.

* * *

## 7. 여러 GPU 로 나누기

### 텐서 병렬과 파이프라인 병렬

텐서 병렬(tensor parallel)은 층 하나의 가중치 행렬을 나눠 담는다. Megatron-LM(Shoeybi et al., 2019)은 MLP 의 첫 행렬을 열 방향, 둘째 행렬을 행 방향으로 나눠 그 사이 통신을 없애고 어텐션은 헤드 단위로 나눴다. 그래도 각 GPU 의 결과는 부분합이라, 모두 더해 똑같이 나눠 갖는 all-reduce 통신이 트랜스포머 층 하나의 순방향마다 두 번 든다. 가중치와 KV 캐시가 장수만큼 나뉘어 한 장이 읽는 양이 줄므로 요청 하나의 디코드가 빨라진다. 대신 층마다 통신하므로 연결이 빨라야 한다.

파이프라인 병렬(pipeline parallel)은 층을 묶음으로 나눠 GPU 마다 한 묶음을 맡긴다. 통신은 경계에서만 생기는 대신 앞 단계를 기다리는 빈 시간, 곧 버블(bubble)이 생긴다(Huang et al., 2019). 단계 수 $K$, 마이크로배치(배치를 나눈 조각) 수 $M$ 이고 단계마다 계산 시간이 같으면 쉬는 비율은 $(K-1)/(M+K-1)$ 이다. 그림 8 의 $K = 4$, $M = 4$ 에서는 43 % 이고 $M$ 을 16 으로 늘리면 16 % 로 준다. 토큰은 층을 차례로 지나야 하므로 요청 하나의 디코드는 빨라지지 않는다. 서버 여러 대처럼 연결이 느린 곳을 사이에 두고 나눌 때 쓴다.

![텐서 병렬과 파이프라인 병렬](/assets/img/posts/llm-inference-basics/fig8-tensor-pipeline-parallel.svg){: width="860"}
_그림 8. 텐서 병렬은 층마다 모든 GPU 가 결과를 합친다. 파이프라인 병렬은 경계에서만 넘기는 대신 앞 단계를 기다리는 빗금 칸이 생긴다._

### 데이터 병렬과 전문가 병렬

데이터 병렬(data parallel)은 모델 전체를 여러 벌 띄우고 요청을 나눠 보낸다. 처리량이 벌 수만큼 늘지만 한 벌이 모델 전체를 담아야 한다. 전문가 병렬(expert parallel)은 MoE 모델의 전문가를 여러 GPU 에 나눠 두고, 토큰을 고른 전문가가 있는 GPU 로 보냈다가 결과를 모으는 all-to-all 통신을 MoE 층마다 두 번 한다(Lepikhin et al., 2020). MoE 의 총 파라미터와 활성 파라미터는 [6장](/posts/scaling-and-open-models/) 5절에 있다.

### 통신 경로

GPU 사이 연결은 VRAM 보다 훨씬 느리다. A6000 두 장을 잇는 NVLink 브리지는 양방향 112.5 GB/s, PCIe 4.0 x16 은 양방향 64 GB/s 로 VRAM 대역폭의 7 분의 1 과 12 분의 1 이다. 다만 디코드에서 합치는 데이터는 요청 하나면 은닉 벡터 하나, 4,096 차원 BF16 으로 8 KiB 뿐이다. 그래서 대역폭보다 한 번 주고받는 지연이 문제가 되고, 층마다 되풀이되므로 가장 느린 연결이 전체 속도를 정한다. A6000 네 장의 소켓·NVLink 배치와 텐서·데이터 병렬 선택은 [실습 1장](/posts/llm-server-design/) 5절에 있다.

* * *

## 8. 실행 도구

### OpenAI 호환 API

실행 도구 대부분은 OpenAI 호환 API(`/v1/chat/completions` 등)를 연다. 그래서 개인 PC 의 Ollama 로 시험하던 채팅 화면, IDE 확장, 스크립트를 주소와 모델 이름, API 키만 바꿔 서버의 vLLM 에 붙일 수 있다. 요청에 적은 모델 이름이 서버에 등록된 이름과 다르면 vLLM 은 404 오류를 돌려준다.

### 도구별 특징

| 도구 | 특징 | 맞는 경우 |
| :--- | :--- | :--- |
| llama.cpp | ggml 위의 C/C++ 엔진. 텐서와 메타데이터를 파일 하나에 담는 GGUF 를 쓴다. VRAM 에 들어가는 만큼 층을 올리고(`-ngl`, 기본값 auto) 나머지는 CPU 로 돌린다. `llama-server` 가 연속 배치를 한다 | 한 사람이 쓰는 서버, VRAM 이 모자란 PC |
| Ollama | 모델 내려받기, 실행, API 를 하나로 묶었다. 127.0.0.1:11434 에서 열린다. 컨텍스트 길이 기본값은 VRAM 이 24 GiB 보다 작으면 4,096 토큰이고 `OLLAMA_CONTEXT_LENGTH` 로 늘린다. Apple Silicon 의 MLX 엔진이 아니면 모델 하나의 동시 요청 수 기본값이 1 이고, 컨텍스트를 넘친 대화는 오래된 메시지부터 오류 없이 빠진다 | 개인 PC, 한 사람이 쓰는 서버 |
| LM Studio | 데스크톱 앱. llama.cpp 엔진과 Apple Silicon 의 MLX 엔진을 쓴다 | 개인 PC |
| vLLM | 연속 배치, 블록 단위 KV 캐시, chunked prefill, 앞부분 캐시, 여러 병렬화 | 여러 사람이 쓰는 서버 |
| SGLang | 연속 배치, 블록 단위 KV 캐시. 요청의 앞부분을 트리로 관리해 재사용한다(RadixAttention) | 여러 사람이 쓰는 서버, 앞부분이 반복되는 에이전트 |
| TensorRT-LLM | NVIDIA 의 PyTorch 기반 엔진. 연속 배치, 블록 단위 KV 캐시. FP8 은 H100 이후, FP4 는 B200 에 최적화됐다 | 최신 데이터센터 GPU |

Hugging Face TGI 는 2026년 3월 저장소가 보관(archived) 처리돼 새로 고르지 않는다.

**여러 사람이 쓰는 서버에는 연속 배치와 블록 단위 KV 캐시를 갖춘 엔진을 쓴다.** A6000 서버를 기준으로 한 엔진 비교는 [실습 1장](/posts/llm-server-design/) 4절에 있다.

* * *

## 9. 정리

| 질문 | 답 |
| :--- | :--- |
| 같은 GPU 에서 무엇이 속도를 정하는가 | 연산 강도다. A6000 은 약 202 FLOP/B 아래면 대역폭에, 위면 연산 속도에 묶인다 |
| 디코드와 프리필은 어디에 묶이는가 | 연산 강도가 배치 크기 정도인 디코드는 메모리에, 입력 토큰 수 정도인 프리필은 연산에 묶인다 |
| FP16 과 BF16 의 차이는 | FP16 은 정밀도를, BF16 은 FP32 와 같은 범위를 택했다. A6000 은 FP8 을 하드웨어로 계산하지 못한다 |
| 양자화는 무엇을 줄이는가 | 가중치만 줄이면 읽을 바이트가 줄어 디코드가 빨라지고, 활성값까지 줄이면 연산도 빨라진다 |
| 큰 값 하나가 왜 문제인가 | 스케일을 키워 나머지를 0 으로 뭉갠다. 묶음 양자화와 이상값 분리로 막는다 |
| 연속 배치와 PagedAttention 은 | 끝난 요청의 빈자리와 KV 캐시의 예약·틈을 없애 더 많은 요청을 함께 처리한다 |
| 텐서 병렬과 파이프라인 병렬은 | 텐서 병렬은 층 안을 나눠 요청 하나를 빠르게 하고 층마다 통신한다. 파이프라인 병렬은 통신이 적은 대신 버블이 생긴다 |
| 실행 도구는 어떻게 고르는가 | 혼자 쓰면 llama.cpp 나 Ollama, 여러 사람이 쓰면 vLLM 이나 SGLang 이다 |

## 참고 자료

- NVIDIA, *NVIDIA Ampere GA102 GPU Architecture*, 백서 — A6000 의 코어 수, 텐서 성능, 메모리 계층, 세대별 텐서 코어 형식
- NVIDIA, *NVIDIA RTX A6000 Datasheet*; *NVIDIA A100 Tensor Core GPU Datasheet* — 메모리·NVLink·PCIe 대역폭, 희소성 각주
- NVIDIA, *CUDA Programming Guide*, CUDA·Volta 발표 자료 — 워프와 SIMT, CUDA 공개 시점, 첫 텐서 코어
- NVIDIA, *NVIDIA Ada Lovelace Architecture*; *Introducing NVFP4 for Efficient and Accurate Low-Precision Inference*; *Inside NVIDIA Rubin GPU Architecture* — FP8 지원, NVFP4·MXFP4 구조, Rubin 의 3 비트 형식
- S. Williams et al., *Roofline: An Insightful Visual Performance Model for Multicore Architectures*, CACM, 2009 — 루프라인과 꺾이는 지점
- P. Micikevicius et al., *FP8 Formats for Deep Learning*, arXiv:2209.05433, 2022 — E4M3·E5M2 정의와 용도
- P. Micikevicius et al., *Mixed Precision Training*, ICLR, 2018 — 손실 스케일링
- T. Dettmers et al., *LLM.int8()*, NeurIPS, 2022 — 이상값 특징과 혼합 정밀도 분해
- E. Frantar et al., *GPTQ*, ICLR, 2023; J. Lin et al., *AWQ*, MLSys, 2024; G. Xiao et al., *SmoothQuant*, ICML, 2023 — 양자화 방법과 결과
- I. Kawrakow, *k-quantizations* (llama.cpp PR #1684), 2023; ggml, *GGUF* 문서 — k-quant 구조와 비트 수, GGUF 형식
- G.-I. Yu et al., *Orca*, OSDI, 2022 — 반복 단위 스케줄링
- W. Kwon et al., *Efficient Memory Management for Large Language Model Serving with PagedAttention*, SOSP, 2023 — KV 메모리 사용률과 블록 할당
- A. Agrawal et al., *Sarathi-Serve*, OSDI, 2024 — chunked prefill
- Y. Zhong et al., *DistServe*, OSDI, 2024; vLLM, *Disaggregated Prefilling* 문서; NVIDIA, *Dynamo Disaggregated Serving* 문서 — 프리필과 디코드를 다른 GPU 로 나누는 방법과 효과의 범위, KV 캐시 전송 조건
- vLLM, *Optimization and Tuning*, *Quantized KV Cache*, *Attention Backend Feature Support*, *OpenAI-Compatible Server* 문서, v0.34.0 릴리스 노트 — chunked prefill, preemption, FP8 KV 캐시, FlashAttention 버전, 블록 크기, 모델 이름 오류와 API 키
- vLLM, *LLM Compressor* 문서 — 활성값 스케일을 정하는 방법과 보정 데이터의 양
- T. Dao et al., *FlashAttention*, NeurIPS, 2022 — 타일 단위 어텐션
- Y. Leviathan et al., *Fast Inference from Transformers via Speculative Decoding*, ICML, 2023; C. Chen et al., *Accelerating Large Language Model Decoding with Speculative Sampling*, arXiv:2302.01318, 2023 — 투기적 디코딩과 기대 토큰 수
- M. Shoeybi et al., *Megatron-LM*, arXiv:1909.08053, 2019 — 텐서 병렬 분할과 all-reduce 횟수
- Y. Huang et al., *GPipe*, NeurIPS, 2019 — 파이프라인 버블
- D. Lepikhin et al., *GShard*, arXiv:2006.16668, 2020 — 전문가 병렬과 all-to-all
- llama.cpp *llama-server* README; Ollama *FAQ*, *Context length* 문서와 소스 코드 `server/prompt.go`; LM Studio, SGLang, TensorRT-LLM 문서; Hugging Face *text-generation-inference* 저장소 — 도구별 기능과 기본값, TGI 보관 시점
