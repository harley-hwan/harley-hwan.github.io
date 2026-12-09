---
title: "(AI) 1. AI 의 흐름 — 규칙 기반 AI, 두 번의 겨울, 통계적 학습, 딥러닝, 트랜스포머, 가중치 공개 모델"
description: "1943년부터 2026년까지 AI 연구가 시기마다 어디서 막혔고 알고리즘, 데이터, 연산 장치 가운데 무엇이 그것을 풀었는지 따라간다 — 신경세포 모형과 다트머스 회의, 퍼셉트론의 한계, 전문가 시스템과 두 번의 겨울, 역전파와 통계적 학습, GPU 와 ImageNet 이 연 딥러닝, word2vec 에서 ChatGPT 까지의 언어 모델, LLaMA 이후의 가중치 공개 모델과 로컬 실행 도구, 그리고 학습용 GPU 의 세대 변화까지."
date: 2026-12-10 10:00:00 +0900
slug: 'ai-history'
categories: [Dev, AI]
series: ai
series_order: 1
tags: [ai, ax, llm, ai-history, expert-system, neural-network, deep-learning, imagenet, gpu, transformer, open-weight]
---

이번 장에서는 1940년대부터 2026년까지 AI 연구의 흐름을 다루겠다. 사건을 늘어놓기보다 시기마다 무엇이 막혔고 무엇이 그것을 풀었는지를 보려고 한다. 푼 것은 대개 알고리즘, 데이터, 연산 장치 가운데 하나였고, 셋이 한꺼번에 갖춰졌을 때 큰 변화가 왔다. Local LLM 서버를 세우는 입장에서 끝까지 들고 갈 질문은 세 가지다. 신경망은 왜 다른 방법들을 이겼는가, 학습과 추론은 왜 GPU 에서 하는가, 2023년부터는 왜 로컬에서 쓸 만한 모델을 돌릴 수 있게 됐는가.

![1943~2026 AI 연구의 흐름](/assets/img/posts/ai-history/fig1-timeline.svg){: width="860"}
_그림 1. 위 줄은 1940~2005년, 아래 줄은 2006~2026년이고 아래 줄은 가로 축척을 늘렸다. 회색 띠는 흔히 인용되는 두 번의 겨울 구간이다. 끝난 해는 자료마다 조금씩 다르다._

* * *

## 1. 신경세포 모형, 튜링, 다트머스 회의

1943년 McCulloch 와 Pitts 는 신경세포를 단순한 계산 단위로 모형화했다. 입력 신호의 합이 문턱을 넘으면 1, 넘지 못하면 0 을 내는 단위다. 이런 단위를 이으면 AND, OR, NOT 같은 논리 연산을 만들 수 있다는 것을 보였다. 지금 신경망의 뉴런과 같은 생각이지만, 연결의 세기를 데이터에서 배우는 방법은 없었다. 가중치는 사람이 회로를 설계하듯 정했다.

1950년 Turing 은 「Computing Machinery and Intelligence」에서 '기계가 생각할 수 있는가' 를 '대화만으로 사람과 기계를 가려낼 수 있는가' 로 바꿔 묻자고 제안했다. 흔히 튜링 테스트라 부르는 흉내 게임(imitation game)이다. 같은 논문에서 아이의 마음을 흉내 낸 기계를 만들어 가르치자는 생각도 내놓았다.

'인공지능(artificial intelligence)' 이라는 이름은 1955년 8월 31일자 다트머스 여름 연구 제안서에서 처음 쓰였다. McCarthy, Minsky, Rochester, Shannon 이 1956년 여름 다트머스 대학에서 열 명이 두 달 동안 연구하자고 낸 문서다. 학습을 비롯한 지능의 모든 면은 원리적으로 정확히 기술할 수 있고, 그러면 기계가 흉내 낼 수 있다는 추측에서 출발했다.

이 시기의 성과는 기호를 다루고 탐색하는 프로그램이다. Newell, Shaw, Simon 의 Logic Theorist 는 『Principia Mathematica』 2장의 앞쪽 정리 52 개 가운데 38 개를 증명했다. 같은 팀이 1957년에 만든 GPS(General Problem Solver)는 목표와 현재 상태의 차이를 줄이는 연산을 골라 가는 수단-목표 분석(means-ends analysis)을 일반 문제 풀이법으로 내세웠다. McCarthy 는 1958년 MIT 에서 기호 목록을 다루는 언어 LISP 를 만들었고, LISP 는 이후 수십 년 동안 AI 연구의 표준 언어였다.

이 무렵의 전제는 지능이 기호 조작과 탐색이라는 것이었다. 정리 증명이나 퍼즐처럼 규칙이 분명하고 작은 문제에서는 잘 됐지만, 문제가 커지면 따져 볼 경우의 수가 지수적으로 늘어나는 조합 폭발(combinatorial explosion)에 막혔다.

* * *

## 2. 퍼셉트론과 단층의 한계

1958년 Rosenblatt 는 퍼셉트론(perceptron)을 발표했다. McCulloch–Pitts 단위와 비슷하지만, 틀린 답을 낼 때마다 가중치를 조금씩 고치는 학습 규칙이 붙어 있다. 규칙을 사람이 쓰지 않고 예시에서 배우는 기계였다. 하드웨어로 만든 Mark I Perceptron 은 20×20, 곧 400 개의 광센서로 그림을 받았다.

1969년 Minsky 와 Papert 는 『Perceptrons』에서 학습하는 층이 하나뿐인 퍼셉트론의 한계를 수학으로 정리했다. 이런 퍼셉트론은 입력 공간을 직선(고차원에서는 평면) 하나로 가르는 일만 할 수 있어서, 두 입력이 다를 때만 1 인 XOR 도 배우지 못한다. 그 수학은 [2장](/posts/neural-network-basics/) 에 있다. 층을 여러 개 쌓으면 이 한계는 풀리지만, 당시에는 중간 층의 가중치를 학습시키는 실용적인 방법이 없었다.

이후 1970년대 내내 신경망 연구는 주변으로 밀려났고 관심과 연구비는 기호 AI 쪽에 몰렸다. 막힌 것은 여러 층을 학습시키는 알고리즘이었다.

* * *

## 3. 두 번의 겨울

### 첫 번째 겨울

1973년 영국 과학연구위원회(Science Research Council)의 의뢰로 Lighthill 이 쓴 보고서는 AI 연구가 약속한 성과를 내지 못했다고 평가했다. 작은 문제에서 통하는 기법이 현실 크기의 문제로 넘어가면 조합 폭발에 막힌다는 지적이었다. 영국 정부는 이 보고서를 근거로 대부분의 대학에서 AI 연구 지원을 끊었다.

### 전문가 시스템

1980년대의 회복은 범위를 좁힌 쪽에서 왔다. 전문가 시스템(expert system)은 한 분야 전문가의 지식을 '조건이면 결론' 꼴의 규칙으로 옮겨 적고, 규칙을 이어 붙여 결론을 낸다. 1970년대 스탠퍼드의 MYCIN 은 혈액 감염의 원인균을 추정하고 항생제를 권했다. 카네기멜런 대학의 McDermott 가 컴퓨터 제조사 DEC 를 위해 만든 R1(뒤에 XCON)은 주문받은 VAX 컴퓨터의 부품 구성을 맞췄다. 1980년 1월부터 실제 주문에 쓰였고, 그때 규칙은 772 개였다. 이런 사례를 보고 1980년대에 전문가 시스템이 상업적으로 퍼졌다.

1982년 일본 통상산업성은 제5세대 컴퓨터(Fifth Generation Computer Systems) 계획을 시작했다. 논리 프로그래밍 언어 Prolog 를 바탕으로 대규모 병렬 추론 컴퓨터를 만들어 AI 에 쓰겠다는 10년 계획이었고, 이를 맡을 연구소 ICOT 를 세웠다.

### 두 번째 겨울

1987년 LISP 전용 하드웨어 시장이 무너졌다. Symbolics, LMI 같은 업체의 LISP 머신은 비싼 전용 장비였는데, Sun 같은 범용 워크스테이션과 PC 가 빨라지면서 같은 LISP 프로그램과 규칙 엔진을 더 싸게 돌릴 수 있게 됐다. LMI 는 그해 파산했다. 전문가 시스템에 대한 기대도 함께 꺾였고, 제5세대 계획은 1992년 상업적 성과 없이 끝났다.

### 막힌 이유

- **지식 획득** — 전문가를 인터뷰해 판단을 규칙으로 하나씩 옮겨 적어야 했고, 전문가도 말로 다 설명하지 못하는 판단이 많았다. 이것을 지식 획득 병목(knowledge acquisition bottleneck)이라 불렀다
- **취약성** — 규칙이 예상한 범위를 조금만 벗어나도 엉뚱한 답을 냈고, 모르는 경우라는 것도 알아채지 못했다
- **유지보수** — 규칙이 서로 얽혀 있어서 하나를 고치면 다른 결론이 바뀌었다. 규칙이 늘수록 고치는 일이 빠르게 커졌다
- **연산 장치** — 전용 하드웨어가 범용 프로세서의 발전 속도를 따라가지 못했다

**두 겨울에 공통된 원인은 지식을 사람이 규칙으로 적어 넣는 방식이 문제의 크기를 따라가지 못했다는 점이다.**

* * *

## 4. 통계적 학습

### 역전파와 신경망

1986년 Rumelhart, Hinton, Williams 는 Nature 에 역전파(backpropagation)로 여러 층 신경망을 학습시키는 방법을 실었다. 출력의 오차를 미분의 연쇄 법칙으로 뒤쪽 층부터 거꾸로 나눠 주어 중간 층의 가중치도 고친다. 비슷한 계산법은 그 전에도 있었지만, 중간 층이 쓸모 있는 내부 표현을 스스로 만든다는 것을 실험으로 보이면서 널리 퍼졌다. 1969년에 지적된 단층의 한계가 알고리즘 쪽에서 풀렸다. 계산 과정은 [2장](/posts/neural-network-basics/) 에 있다.

LeCun 등은 1989년 역전파로 학습한 합성곱 신경망(convolutional neural network, CNN)으로 미국 우편번호 손글씨를 읽었다. 이미지의 작은 영역마다 같은 필터를 옮겨 가며 적용하는 구조라, 위치가 달라도 같은 모양을 같은 특징으로 잡는다. 1998년 논문의 LeNet-5 를 쓴 수표 인식 시스템은 상업적으로 쓰이며 하루 수백만 장의 수표를 읽었다. 1997년 Hochreiter 와 Schmidhuber 는 긴 순서 데이터에서 학습 신호가 멀리 앞쪽 입력까지 전달되지 못하는 문제를 게이트로 줄인 LSTM(long short-term memory)을 내놓았다. 순환 신경망과 LSTM 의 구조는 [3장](/posts/language-model-lineage/) 에 있다.

### 주류는 특징 설계와 분류기

1990년대와 2000년대의 주류는 신경망이 아니었다. 1995년 Cortes 와 Vapnik 이 발표한 SVM(support vector machine)은 두 부류 사이의 여백을 가장 넓게 두는 경계를 찾는다. 학습이 볼록 최적화(convex optimization) 문제라 답이 하나로 정해지고 이론도 단단했다. 신경망은 학습 결과가 초기값에 따라 달라지고, 정할 설정값이 많고, 당시 CPU 로는 느렸다.

그래서 이 시기의 표준은 사람이 특징을 고르고 기계가 가중치를 맞추는 방식이었다. 영상이면 SIFT 같은 국소 특징, 음성이면 MFCC, 글이면 단어 빈도와 n-gram 을 사람이 설계해 뽑고, 그 위에 SVM, 로지스틱 회귀, 은닉 마르코프 모델(HMM)을 학습시켰다. 성능은 특징을 얼마나 잘 설계하느냐에 크게 달렸다.

### 번역과 체스

1990년 IBM 의 Brown 등은 번역 규칙을 언어학자가 쓰는 대신 확률을 데이터에서 추정하는 통계적 기계 번역을 내놓았다. 학습에는 영어와 프랑스어로 함께 기록되는 캐나다 의회 의사록(Hansard)에서 영어 약 1억 단어와 그 프랑스어 쪽을 썼다. 구글 번역도 이 계열의 통계적 방식으로 돌다가 2016년 9월부터 신경망 번역으로 바꿨다.

1997년 5월 IBM 의 Deep Blue 는 체스 세계 챔피언 Kasparov 를 3.5 대 2.5 로 이겼다. 초당 2억 개의 국면을 평가하는 탐색이었고, 국면을 평가하는 함수는 사람이 체스 지식으로 짜 넣었다. 학습이 아니라 연산 장치의 힘으로 탐색을 끝까지 밀어붙인 결과다.

### 웹이 만든 데이터

웹이 커지면서 글이 쌓였다. Banko 와 Brill 은 2001년 문맥에 맞는 단어를 고르는 문제에서, 그때까지 100만 단어 이하로 비교되던 학습 데이터를 10억 단어까지 늘렸고 정확도는 계속 올랐다. 이 문제는 정답이 글 안에 이미 있어서 라벨을 따로 붙일 필요가 없었다. 다음 토큰을 맞히는 언어 모델의 사전학습도 같은 성질에 기댄다.

이 시기에 막혀 있던 것은 데이터와 연산 장치였다. 깊은 신경망이 사람이 설계한 특징을 이기려면 훨씬 많은 데이터와 계산이 필요했다.

* * *

## 5. 딥러닝

### 깊은 신경망의 학습

2006년 Hinton, Osindero, Teh 는 층을 하나씩 먼저 비지도 학습으로 맞춘 뒤 전체를 미세 조정하는 심층 신뢰망(deep belief network)을 발표했다. 깊은 신경망도 학습시킬 수 있다는 것을 보였고, 이후 깊은 신경망 연구를 딥러닝이라 부르는 흐름이 이어졌다.

### GPU 와 CUDA

신경망 학습의 계산은 대부분 큰 행렬 곱이다. 같은 곱셈과 덧셈을 서로 독립인 수많은 숫자에 되풀이한다. GPU 는 화면의 픽셀 수백만 개를 동시에 칠하려고 단순한 연산기 수천 개와 넓은 메모리 대역폭을 갖춘 칩이라 이런 계산에 맞는다. 다만 원래는 그래픽 API 를 거쳐야 해서 일반 계산에 쓰기 번거로웠다.

NVIDIA 는 2006년 11월 G80 칩을 쓴 GeForce 8800 GTX 를 내고 2007년 6월 CUDA 1.0 을 공개했다. C 언어에 가까운 문법으로 GPU 에서 일반 계산을 돌릴 수 있게 됐다. 2009년 Raina, Madhavan, Ng 는 GPU 로 심층 신뢰망 학습을 듀얼 코어 CPU 구현보다 최대 70 배 빠르게 돌렸다. 파라미터 1억 개짜리 4층 신경망의 학습 시간이 몇 주에서 하루 남짓으로 줄었다.

### ImageNet

같은 2009년 Deng, Fei-Fei Li 등이 ImageNet 을 발표했다. WordNet 의 명사 체계를 따라 개념마다 웹에서 이미지를 모으고, 라벨 확인은 Amazon Mechanical Turk 로 여러 사람에게 나눠 맡겼다. 발표 당시 5,247 개 개념에 320만 장이었다. 2010년부터 열린 대회 ILSVRC 는 1,000 개 부류에 학습 이미지 약 128만 장을 썼다. 웹이 이미지를, 크라우드소싱이 라벨을 공급하면서 데이터 쪽의 막힘이 풀렸다.

### AlexNet

2012년 Krizhevsky, Sutskever, Hinton 의 AlexNet 은 합성곱 층 5 개와 완전 연결 층 3 개, 파라미터 6,000만 개로 된 CNN 이다. GTX 580 3 GB 두 장으로 닷새에서 엿새 동안 학습했다. GPU 한 장의 3 GB 에 신경망이 다 들어가지 않아 각 층의 커널을 반씩 나눠 두 장에 올렸다. ReLU 활성화 함수로 학습을 빠르게 하고, 학습 중에 뉴런 일부를 무작위로 끄는 드롭아웃(dropout)으로 과적합을 줄였다.

ILSVRC-2012 에서 AlexNet 은 top-5 오류율 15.3 % 로 1위를 했고 2위는 26.2 % 였다. top-5 오류율은 모델이 내놓은 후보 다섯 개 안에 정답이 없는 비율이다. 2위보다 틀리는 비율이 42 % 적다. 15.3 % 는 ImageNet 2011년 가을 판 전체(1,500만 장, 2만 2천 개 부류)로 먼저 학습한 모델을 섞은 값이고, 대회 데이터만 쓴 모델 다섯 개의 예측을 평균하면 16.4 % 였다.

**AlexNet 에서 새로 나온 알고리즘은 많지 않았다.** 1980년대의 역전파와 CNN 에 ReLU 와 드롭아웃을 더한 정도다. 달라진 것은 128만 장의 라벨 데이터와 그것을 일주일 안에 학습시키는 GPU 두 장이었다. 논문도 더 빠른 GPU 와 더 큰 데이터셋을 기다리기만 해도 결과가 좋아질 것이라고 적었다.

![ILSVRC 분류 부문 1위의 top-5 오류율](/assets/img/posts/ai-history/fig2-imagenet-error.svg){: width="860"}
_그림 2. CNN 이 1위를 한 2012년부터 오류율이 해마다 크게 떨어져 2015년에 사람 판정자 추정치 아래로 내려갔다. 2012년은 대회 데이터만 쓴 16.4 % 로 그렸다._

이후 2014년 GoogLeNet 이 6.66 %, 2015년 He 등의 ResNet 이 3.57 % 를 냈다. 2010년의 28.2 % 에서 5년 만에 8분의 1 남짓이 됐다. 훈련받은 사람 판정자 한 명이 1,500 장으로 잰 top-5 오류율은 5.1 % 였다. ResNet 은 층의 입력을 출력에 그대로 더하는 잔차 연결(residual connection)로 152 층까지 쌓았다. 잔차 연결은 지금의 트랜스포머 층에도 그대로 들어 있다.

### AlphaGo

2016년 3월 서울에서 DeepMind 의 AlphaGo 가 이세돌 9단을 4 대 1 로 이겼다. 바둑은 수가 너무 많아 탐색만으로는 감당할 수 없다. AlphaGo 는 다음 수를 고르는 정책망(policy network)과 국면의 승률을 매기는 가치망(value network)을 사람 기보와 자기 대국으로 학습하고, 이것을 몬테카를로 트리 탐색에 붙였다. Deep Blue 에서 사람이 짜 넣던 평가 함수를 신경망이 데이터에서 배운 것이다.

이 시기에 푼 것은 데이터(ImageNet)와 연산 장치(GPU, CUDA)였다. **신경망이 이긴 것은 데이터와 계산을 늘리는 만큼 성능이 계속 오르는 방법이었기 때문이다.** 사람이 설계한 특징은 설계하는 사람의 능력에서 성능이 멈추지만, 특징까지 배우는 신경망은 그 상한이 데이터와 계산 쪽으로 옮겨 간다.

* * *

## 6. 언어 모델과 트랜스포머

글에서도 같은 일이 일어났다. 2013년 Mikolov 등의 word2vec 은 주변에 함께 나오는 단어로 단어마다 벡터를 학습했다. 2014년 Sutskever 등은 LSTM 두 개를 인코더와 디코더로 이어 문장을 문장으로 바꾸는 seq2seq 를 내놓았고, 같은 해 Bahdanau 등은 디코더가 단어를 낼 때마다 입력 문장의 어느 위치를 볼지 정하는 어텐션(attention)을 붙였다. 2016년 구글 번역이 바꾼 신경망 번역이 이 계열이다.

순환 신경망에는 연산 장치 쪽 제약이 있었다. 토큰을 첫 토큰부터 차례로 처리해야 해서 학습할 때도 한 문장 안의 계산을 병렬로 돌리기 어렵고, GPU 의 연산기를 다 쓰지 못한다. 2017년 Vaswani 등의 트랜스포머(Transformer)는 순환 구조를 빼고 어텐션만으로 층을 쌓았다. 학습할 때 문장의 모든 위치를 한꺼번에 계산할 수 있어 GPU 에 맞는다. 논문의 큰 모델은 P100 GPU 8 장으로 3.5 일 학습했다.

그다음은 규모를 키우는 일이었다. 2018년 GPT 와 BERT 는 라벨 없는 대량의 글로 먼저 학습한 뒤 작업마다 미세 조정하는 방식을 보였다. GPT 는 다음 단어를 맞히는 디코더, BERT 는 가린 단어를 맞히는 인코더다. 2019년 2월 발표된 GPT-2 는 파라미터 15억 개였고, OpenAI 는 악용을 우려해 작은 모델부터 단계적으로 공개했다. 2020년 GPT-3 은 1,750억 개로 키웠고, 따로 학습하지 않아도 입력에 예시 몇 개를 넣으면 새 작업을 해냈다. GPT-3 의 가중치는 공개되지 않았고 API 로만 쓸 수 있었다.

남은 문제는 모델이 사람의 지시를 따르게 하는 일이었다. 2022년 InstructGPT 는 사람이 쓴 모범 답으로 지시 튜닝을 하고, 사람이 고른 선호로 강화학습(RLHF)을 했다. 사람 평가에서 파라미터 13억 개인 InstructGPT 의 답이 1,750억 개인 GPT-3 의 답보다 선호됐다. 100분의 1 도 안 되는 크기다. 같은 방식으로 만든 ChatGPT 가 2022년 11월 30일 공개됐다.

계보는 [3장](/posts/language-model-lineage/), 토큰과 어텐션 식과 학습 단계는 [4장](/posts/llm-basics/), 모델과 데이터를 키울 때 성능이 오르는 규칙은 [6장](/posts/scaling-and-open-models/) 에 있다. 여기까지를 규칙을 누가 만드는가로 묶으면 그림 3 이 된다.

![규칙을 누가 만드는가](/assets/img/posts/ai-history/fig3-who-writes-rules.svg){: width="860"}
_그림 3. 아래로 갈수록 사람이 만드는 부분이 줄어든다. 마지막 줄에서 사람이 쓰는 것은 입력에 붙는 지시문뿐이고, 작업이 바뀌어도 모델을 다시 학습하지 않는다._

* * *

## 7. 가중치 공개 모델과 로컬 실행

### 2023년

2022년까지 쓸 만한 대형 언어 모델은 대부분 공급자의 서버 안에 있었다. 이것이 바뀐 것은 2023년 2월 24일 Meta 의 LLaMA 부터다. 7B 부터 65B 까지 네 가지 크기를 공개 데이터 1조~1.4조 토큰으로 학습했고, 논문은 LLaMA-13B 가 대부분의 벤치마크에서 GPT-3(175B)보다 낫다고 보고했다. 파라미터가 13분의 1 이 안 되는 모델이다. 가중치는 신청한 연구자에게만 비상업 라이선스로 줬는데, 3월 3일 4chan 에 토렌트로 퍼졌다.

그 뒤 몇 달 사이에 로컬 실행에 필요한 것들이 잇달아 나왔다.

- **llama.cpp(3월 10일)** — 의존성 없는 C/C++ 로 LLaMA 추론을 구현했다. 가중치를 4 비트로 줄여 노트북에서도 돌렸다
- **Alpaca(3월 13일)** — 스탠퍼드가 LLaMA 7B 를 지시와 응답 예시 5만 2천 개로 미세 조정했다. 데이터 생성과 학습을 합쳐 600 달러가 안 들었다
- **QLoRA(5월)** — 4 비트로 줄인 모델 위에 작은 LoRA 가중치만 학습해 65B 모델을 48 GB GPU 한 장에서 미세 조정했다. RTX A6000 한 장의 메모리다
- **vLLM(6월 20일)** — 기존 서빙 시스템이 KV 캐시 메모리의 60~80 % 를 낭비하던 것을 블록 단위로 관리하는 PagedAttention 으로 4 % 미만까지 줄였다. 내부 구조는 [7장](/posts/llm-inference-basics/) 에 있다
- **Ollama(7월)** — llama.cpp 를 감싸 명령 하나로 모델을 내려받고 실행하게 했다
- **Llama 2(7월 18일)** — 7B, 13B, 70B 를 2조 토큰으로 학습해 상업적 이용을 허용하는 라이선스로 공개했다
- **Qwen-7B(8월 3일)** — 알리바바가 처음 공개한 Qwen 모델이다
- **GGUF(8월)** — 가중치, 토크나이저, 메타데이터를 파일 하나에 담는 llama.cpp 의 새 형식이다
- **Mistral 7B(9월 27일)** — 7.3B 모델을 Apache 2.0 으로 공개했다
- **Mixtral 8x7B(12월 11일)** — 층마다 전문가(expert) 8 개 가운데 토큰마다 2 개만 고르는 MoE(mixture of experts) 모델이다. 전체 467억 개 가운데 토큰마다 129억 개만 계산한다. MoE 는 [6장](/posts/scaling-and-open-models/) 에 있다

### 2024~2026년

| 공개 | 모델 | 구조와 규모 | 비고 |
| :--- | :--- | :--- | :--- |
| 2024.04 | Llama 3 | Dense 8B, 70B | 15조 토큰 넘게 학습 |
| 2024.09 | Qwen2.5 | Dense 0.5B~72B | 최대 18조 토큰. 3B, 72B 를 뺀 모델은 Apache 2.0 |
| 2024.12 | DeepSeek-V3 | MoE, 전체 671B 중 37B 활성 | 14.8조 토큰, 학습에 H800 GPU 278.8만 시간 |
| 2025.01 | DeepSeek-R1 | V3 와 같은 크기의 추론 모델 | MIT. 작은 모델로 증류한 판도 공개 |
| 2025.04 | Llama 4 | MoE, Scout 109B 와 Maverick 400B, 둘 다 17B 활성 | Llama 4 커뮤니티 라이선스 |
| 2025.04 | Qwen3 | Dense 0.6B~32B, MoE 30B-A3B 와 235B-A22B | 약 36조 토큰. 모두 Apache 2.0 |
| 2025.08 | gpt-oss | MoE, 120b 는 117B 중 5.1B 활성, 20b 는 21B 중 3.6B 활성 | Apache 2.0. 120b 는 80 GB, 20b 는 16 GB 메모리에 들어간다 |
| 2026.02 | Qwen3.5 | MoE 397B-A17B 등 | Apache 2.0 |
| 2026.04 | Gemma 4 | E2B, E4B, MoE 26B, Dense 31B | Gemma 계열 처음으로 Apache 2.0 |
| 2026.04 | DeepSeek-V4 | MoE, Pro 는 1.6T 중 49B 활성, Flash 는 284B 중 13B 활성 | MIT. 컨텍스트 100만 토큰 |
| 2026.08 | Qwen3.8 | Dense 27B, MoE 2.4T-A95B | 27B 는 Apache 2.0 |
| 2026.12 | Qwen4-35B-A3B | MoE, 토큰마다 3B 활성 | Apache 2.0. 컨텍스트 1,048,576 토큰 |

실행 도구 쪽에서는 2024년 1월 SGLang, 2025년 1월 구조를 새로 짠 vLLM V1 이 나왔고, llama.cpp 를 만든 ggml 팀이 2026년 2월 Hugging Face 에 합류한 뒤 11월에 llama.cpp 1.0 이 나왔다.

![2023~2026 가중치 공개 모델과 로컬 실행 도구](/assets/img/posts/ai-history/fig4-open-models-2023-2026.svg){: width="860"}
_그림 4. 실행 도구는 대부분 2023년 한 해에 나왔고, 그 뒤로는 그 위에서 돌릴 모델이 꾸준히 바뀌었다._

### 2023년에 무엇이 모였나

2023년에 로컬 실행이 가능해진 데는 네 가지가 함께 작용했다.

1. 가중치가 풀렸다. LLaMA 는 연구용이었지만 유출로 퍼졌고, Llama 2 와 Mistral 7B 가 상업적 이용을 허용하면서 실제 서비스에 쓸 수 있게 됐다
2. 작은 모델이 쓸 만해졌다. LLaMA 는 학습이 빨리 끝나는 큰 모델보다 추론이 싼 작은 모델에 토큰을 더 많이 넣는 쪽을 골라, 7B~13B 모델에 1조 토큰을 넣었다. 데이터 쪽의 변화다
3. 가중치를 줄였다. 7B 모델의 가중치는 FP16 으로 14 GB 지만 4 비트로 줄이면 3.5 GB 라서 노트북 메모리에 들어간다. 65B 도 FP16 의 130 GB 가 4 비트로 32.5 GB 가 된다
4. 실행 도구가 나왔다. 개인 PC 에는 llama.cpp, GGUF, Ollama 가, 여러 사람이 함께 쓰는 서버에는 vLLM 이 자리를 잡았다

2024년부터는 MoE 가 늘었다. 토큰마다 계산하는 활성 파라미터가 전체의 DeepSeek-V3 는 5.5 %, gpt-oss-120b 는 4.4 %, Qwen4-35B-A3B 는 8.6 % 다. 생성 속도는 토큰마다 읽는 가중치 바이트 수에 묶이므로, 메모리에 다 올릴 수만 있으면 전체 크기에 비해 빠르다. 그 상한을 구하는 식은 [8장](/posts/ax-air-gapped/) 4절에 있다. 라이선스도 Apache 2.0 과 MIT 가 늘었다. 망분리 환경에서 가중치 공개 모델만이 선택지인 이유는 [8장](/posts/ax-air-gapped/) 1절에 있다.

* * *

## 8. 연산 장치

AlexNet 이 쓴 GTX 580 은 게임용 그래픽 카드였다. 그 뒤 NVIDIA 의 데이터센터 GPU 는 세대마다 행렬 곱 전용 연산기에 더 작은 숫자 형식을 넣었다. 같은 칩 면적과 메모리 대역폭으로 더 많은 곱셈을 하려는 것이다.

| 발표 | 세대 | 대표 제품 | 새로 들어간 것 |
| :--- | :--- | :--- | :--- |
| 2017.05 | Volta | V100 | 행렬 곱 전용 연산기인 텐서 코어 640 개. FP16 입력 |
| 2020.05 | Ampere | A100 | 텐서 코어에서 BF16, TF32 |
| 2020.10 | Ampere | RTX A6000 | A100 과 같은 세대. 48 GB GDDR6, 768 GB/s |
| 2022.03 | Hopper | H100 | FP8 을 쓰는 Transformer Engine. 트랜지스터 800억 개 |
| 2024.03 | Blackwell | B200 | FP4. 다이 두 개를 묶어 트랜지스터 2,080억 개 |

**RTX A6000 은 A100 과 같은 Ampere 세대라서 BF16 텐서 코어는 있지만 FP8 과 FP4 연산기는 없다.** 이 서버에서 쓸 수 있는 형식은 [11장](/posts/llm-server-build/) 2절에 있다. LLM 의 답을 한 토큰씩 만드는 단계는 연산량보다 메모리 대역폭에 묶이는 경우가 많은데, 그 이유와 숫자 형식, 양자화는 [7장](/posts/llm-inference-basics/) 에 있다.

* * *

## 9. 막힌 것과 푼 것

| 시기 | 막힌 것 | 푼 것 | 종류 |
| :--- | :--- | :--- | :--- |
| 1960~70년대 | 여러 층을 학습시킬 방법이 없다 | 역전파(1986) | 알고리즘 |
| 1970~80년대 | 규칙을 사람이 다 적을 수 없고, 범위를 벗어나면 깨진다 | 데이터에서 배우는 통계적 학습 | 알고리즘, 데이터 |
| 1990~2000년대 | 깊은 신경망을 학습시킬 데이터와 계산이 없다 | 웹, ImageNet, GPU 와 CUDA | 데이터, 연산 장치 |
| 2010년대 중반 | 순환 신경망은 GPU 에서 병렬로 학습하기 어렵다 | 트랜스포머 | 알고리즘 |
| 2020~2022년 | 큰 모델이 지시를 따르지 않는다 | 지시 튜닝과 RLHF | 알고리즘, 데이터 |
| 2022년까지 | 쓸 만한 모델이 공급자 서버에만 있다 | 가중치 공개, 양자화, 실행 도구, MoE | 공개 방식, 알고리즘 |

알고리즘이 먼저 나오고 데이터와 연산 장치가 뒤따라온 경우가 많았다. 역전파는 1986년에 나왔지만 깊은 신경망이 이긴 것은 2012년이다.

* * *

## 10. 정리

| 질문 | 답 |
| :--- | :--- |
| 단층 퍼셉트론의 한계는 | 직선 하나로 가를 수 있는 문제만 배운다. 여러 층을 학습시키는 방법은 1986년 역전파로 퍼졌다 |
| 두 번의 겨울은 왜 왔나 | 작은 문제의 기법이 현실 크기에서 조합 폭발에 막혔고, 사람이 적은 규칙은 범위를 벗어나면 깨지고 고치기 어려웠다 |
| AlexNet 에서 달라진 것은 | 알고리즘보다 128만 장의 라벨 데이터와 GPU 두 장의 계산이다. top-5 오류율 15.3 % 로 2위의 26.2 % 를 앞섰다 |
| 신경망은 왜 이겼나 | 데이터와 계산을 늘린 만큼 성능이 계속 올랐다. 사람이 특징을 설계하는 방법은 그러지 못했다 |
| 왜 GPU 인가 | 신경망 계산의 대부분이 행렬 곱이고, GPU 는 이것을 동시에 처리하는 연산기와 메모리 대역폭을 갖췄다 |
| 2023년에 로컬 실행이 가능해진 이유는 | 가중치 공개, 토큰을 많이 넣은 작은 모델, 4 비트 양자화, 실행 도구가 한 해에 모였다 |
| 2024~2026년의 흐름은 | 활성 파라미터가 적은 MoE 가 늘고, Apache 2.0 과 MIT 로 공개하는 모델이 많아졌다 |
| RTX A6000 은 어느 세대인가 | A100 과 같은 2020년 Ampere 다. BF16 텐서 코어는 있지만 FP8, FP4 연산기는 없다 |

## 참고 자료

- W. S. McCulloch, W. Pitts, "A Logical Calculus of the Ideas Immanent in Nervous Activity", *Bulletin of Mathematical Biophysics*, 1943 — 신경세포 모형
- A. M. Turing, "Computing Machinery and Intelligence", *Mind*, 1950 — 흉내 게임과 학습하는 기계
- J. McCarthy et al., "A Proposal for the Dartmouth Summer Research Project on Artificial Intelligence", 1955 — 이름과 제안의 전제
- F. Rosenblatt, "The Perceptron", *Psychological Review*, 1958 — 퍼셉트론
- M. Minsky, S. Papert, *Perceptrons*, MIT Press, 1969 — 단층 퍼셉트론의 한계
- J. Lighthill, "Artificial Intelligence: A General Survey", Science Research Council, 1973 — 조합 폭발 지적
- J. McDermott, "R1: An Expert in the Computer Systems Domain", *AAAI*, 1980 — R1 의 용도와 규칙 수
- B. G. Buchanan, E. H. Shortliffe, *Rule-Based Expert Systems*, Addison-Wesley, 1984 — MYCIN
- D. E. Rumelhart, G. E. Hinton, R. J. Williams, "Learning Representations by Back-Propagating Errors", *Nature*, 1986 — 역전파
- Y. LeCun et al., "Gradient-Based Learning Applied to Document Recognition", *Proc. IEEE*, 1998 — LeNet-5 와 수표 인식
- S. Hochreiter, J. Schmidhuber, "Long Short-Term Memory", *Neural Computation*, 1997 — LSTM
- C. Cortes, V. Vapnik, "Support-Vector Networks", *Machine Learning*, 1995 — SVM
- P. F. Brown et al., "A Statistical Approach to Machine Translation", *Computational Linguistics*, 1990 — 통계적 번역과 Hansard 데이터
- M. Banko, E. Brill, "Scaling to Very Very Large Corpora for Natural Language Disambiguation", *ACL*, 2001 — 학습 데이터 크기와 정확도
- G. E. Hinton, S. Osindero, Y.-W. Teh, "A Fast Learning Algorithm for Deep Belief Nets", *Neural Computation*, 2006 — 심층 신뢰망
- R. Raina, A. Madhavan, A. Y. Ng, "Large-Scale Deep Unsupervised Learning Using Graphics Processors", *ICML*, 2009 — GPU 학습 속도
- J. Deng et al., "ImageNet: A Large-Scale Hierarchical Image Database", *CVPR*, 2009 — ImageNet 의 구성
- O. Russakovsky et al., "ImageNet Large Scale Visual Recognition Challenge", *IJCV*, 2015 — 2010~2014년 기록, 사람 오류율
- A. Krizhevsky, I. Sutskever, G. E. Hinton, "ImageNet Classification with Deep Convolutional Neural Networks", *NeurIPS*, 2012 — AlexNet
- K. He et al., "Deep Residual Learning for Image Recognition", *CVPR*, 2016 — ResNet
- J. Hu et al., "Squeeze-and-Excitation Networks", *CVPR*, 2018 — 2016~2017년 기록
- D. Silver et al., "Mastering the Game of Go with Deep Neural Networks and Tree Search", *Nature*, 2016 — AlphaGo
- T. Mikolov et al., 2013, I. Sutskever et al., 2014, D. Bahdanau et al., 2015 — word2vec, seq2seq, 어텐션
- A. Vaswani et al., "Attention Is All You Need", *NeurIPS*, 2017 — 트랜스포머와 학습 장비
- T. Brown et al., "Language Models are Few-Shot Learners", *NeurIPS*, 2020 — GPT-3
- L. Ouyang et al., "Training Language Models to Follow Instructions with Human Feedback", *NeurIPS*, 2022 — InstructGPT
- H. Touvron et al., LLaMA(arXiv:2302.13971)와 Llama 2(arXiv:2307.09288), 2023 — 크기, 학습 토큰, 라이선스
- Stanford CRFM, *Alpaca*; T. Dettmers et al., *QLoRA*; vLLM 블로그, 2023 — 비용, 미세 조정 메모리, 메모리 낭비
- IBM, Google, OpenAI, Meta, Mistral AI, Qwen Team, DeepSeek 의 공식 블로그와 모델 카드 — Deep Blue, 신경망 번역, GPT-2, 2023~2026년 공개 모델의 날짜, 구조, 라이선스
- DeepLearning.AI, "llama.cpp Makes It Official", *The Batch*, 2026 — llama.cpp 1.0 과 ggml 팀의 Hugging Face 합류
- NVIDIA, CUDA 1.0 릴리스 노트와 V100, A100, RTX A6000, H100, Blackwell 발표 자료 — 발표 시점과 숫자 형식
