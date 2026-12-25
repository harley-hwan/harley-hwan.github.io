---
title: "(AI) 1. AI 의 흐름 — 규칙 기반 AI, 두 번의 겨울, 통계적 학습, 딥러닝, 트랜스포머, 가중치 공개 모델"
description: "1943년부터 2026년까지 AI 연구가 시기마다 어디서 막혔고 알고리즘, 데이터, 연산 장치 가운데 무엇이 그것을 풀었는지 따라간다 — 신경세포 모형과 다트머스 회의, 퍼셉트론의 한계, 전문가 시스템과 두 번의 겨울, 역전파와 통계적 학습, GPU 와 ImageNet 이 연 딥러닝, word2vec 에서 ChatGPT 까지의 언어 모델, LLaMA 이후의 가중치 공개 모델과 로컬 실행 도구, 그리고 학습용 GPU 의 세대 변화까지."
date: 2026-12-10 10:00:00 +0900
slug: 'ai-history'
categories: [Dev, AI]
series: ai
series_order: 1
tags: [ai, ai-theory, ax, llm, ai-history, expert-system, neural-network, deep-learning, imagenet, gpu, transformer, open-weight]
---

이번 장에서는 1940년대부터 2026년까지 AI 연구의 흐름을 다루겠다. 시기마다 무엇이 막혔고 무엇이 그것을 풀었는지를 중심으로 본다. 푼 것은 대개 알고리즘, 데이터, 연산 장치 가운데 하나였고, 셋이 함께 갖춰졌을 때 큰 변화가 왔다. Local LLM 서버를 세우면서 알고 싶은 것은 세 가지다. 신경망은 왜 다른 방법들을 이겼는가, 학습과 추론(inference, 학습이 끝난 모델로 답을 내는 일)은 왜 GPU 에서 하는가, 2023년부터는 왜 로컬에서 쓸 만한 모델을 돌릴 수 있게 됐는가.

흐름은 여섯 단계로 나눌 수 있다.

1. **기호 AI**(1950~70년대) — 사람이 규칙을 적고, 가능한 경우를 탐색해 답을 찾는다
2. **전문가 시스템**(1980년대) — 한 분야의 규칙만 모아 실제 일에 쓴다
3. **통계적 학습**(1990~2000년대) — 특징(feature, 판단에 쓰려고 입력에서 뽑은 값)은 사람이 고르고, 가중치는 데이터로 맞춘다
4. **딥러닝**(2010년대) — 특징까지 데이터에서 배운다
5. **LLM**(2010년대 말부터) — 대량의 글로 한 번 학습하고, 지시문으로 일을 바꾼다
6. **가중치 공개**(2023년부터) — 학습이 끝난 모델을 내려받아 로컬에서 돌린다

![알고리즘, 데이터, 연산 장치가 갖춰진 때](/assets/img/posts/ai-history/fig1-timeline.svg){: width="860"}
_그림 1. 알고리즘, 데이터, 연산 장치가 갖춰진 때가 서로 다르다. 역전파는 1986년에 널리 알려졌지만 신경망이 앞선 것은 데이터와 GPU 가 모인 2012년이다. 회색 띠는 AI 겨울로 흔히 인용되는 구간이고, 끝난 해는 자료마다 다르다._

* * *

## 1. 신경세포 모형, 튜링, 다트머스 회의

1943년 McCulloch 와 Pitts 는 신경세포를 단순한 계산 단위로 모형화했다. 입력 신호의 합이 문턱을 넘으면 1, 넘지 못하면 0 을 내는 단위다. 이런 단위를 이으면 AND, OR, NOT 같은 논리 연산을 만들 수 있다. 지금 신경망의 뉴런과 같은 생각이다. 다만 연결의 세기를 데이터에서 배우는 방법은 없었고, 어떤 단위를 어떻게 잇고 문턱을 얼마로 할지는 사람이 회로를 설계하듯 정했다.

1950년 Turing 은 「Computing Machinery and Intelligence」에서 '기계가 생각할 수 있는가' 를 '대화만으로 사람과 기계를 가려낼 수 있는가' 로 바꿔 묻자고 제안했다. 흔히 튜링 테스트라 부르는 흉내 게임(imitation game)이다.

'인공지능(artificial intelligence)' 이라는 이름은 1955년 다트머스 여름 연구 제안서에서 처음 쓰였다. McCarthy, Minsky, Rochester, Shannon 이 1956년 여름 다트머스 대학에서 함께 연구하자고 낸 문서다. 학습을 비롯한 지능의 모든 면은 원리적으로 정확히 기술할 수 있고, 그러면 기계가 흉내 낼 수 있다는 추측에서 출발했다.

이 무렵의 연구는 기호를 다루는 규칙과, 가능한 경우를 하나씩 따져 보는 탐색으로 지능을 만들려고 했다. 이것을 기호 AI(symbolic AI)라 부른다. Newell, Shaw, Simon 의 Logic Theorist 는 『Principia Mathematica』 2장의 앞쪽 정리 52 개 가운데 38 개를 증명했다. 같은 팀은 1957년 목표와 현재 상태의 차이를 하나씩 줄여 가는 범용 문제 풀이 프로그램 GPS(General Problem Solver)도 만들었다. McCarthy 가 1958년에 만든 언어 LISP 는 이후 수십 년 동안 AI 연구의 표준 언어였다.

정리 증명이나 퍼즐처럼 규칙이 분명하고 작은 문제에서는 잘 됐다. 문제가 커지면 따져 볼 경우의 수가 지수적으로 늘어나는 조합 폭발(combinatorial explosion)에 막혔다.

* * *

## 2. 퍼셉트론과 단층의 한계

규칙을 적는 대신 예시에서 배우게 하려는 시도도 같은 시기에 있었다. 1958년 Rosenblatt 가 발표한 퍼셉트론(perceptron)이다. McCulloch–Pitts 단위와 비슷하지만, 틀린 답을 낼 때마다 가중치를 조금씩 고치는 학습 규칙이 붙어 있다.

1969년 Minsky 와 Papert 는 『Perceptrons』에서 학습하는 층이 하나뿐인 퍼셉트론의 한계를 수학으로 정리했다. 이런 퍼셉트론은 입력 공간을 직선(고차원에서는 평면) 하나로 가르는 일만 할 수 있어서, 두 입력이 다를 때만 1 인 XOR 도 배우지 못한다. 그 수학은 [2장](/posts/neural-network-basics/) 3절에 있다. 층을 여러 개 쌓으면 이 한계는 풀리지만, 당시에는 중간 층의 가중치를 학습시키는 실용적인 방법이 없었다.

이후 1970년대 내내 신경망 연구는 주변으로 밀려났고, 남은 관심과 연구비는 기호 AI 쪽으로 갔다. 막힌 것은 여러 층을 학습시키는 알고리즘이었다.

* * *

## 3. 두 번의 겨울

AI 에 대한 기대가 꺾여 연구비와 관심이 크게 줄어든 시기를 AI 겨울(AI winter)이라 부른다. 흔히 1970년대 중반에서 1980년까지, 1987년에서 1990년대까지를 두 번의 겨울로 꼽는다.

### 첫 번째 겨울

1973년 영국 과학연구위원회(Science Research Council)의 의뢰로 Lighthill 이 쓴 보고서는 AI 연구가 약속한 성과를 내지 못했다고 평가했다. 작은 문제에서 통하는 기법이 현실 크기의 문제로 넘어가면 조합 폭발에 막힌다는 지적이었다. 영국 정부는 이 보고서를 근거로 대부분의 대학에서 AI 연구 지원을 끊었다.

### 전문가 시스템

1980년대의 회복은 범위를 좁힌 쪽에서 왔다. 전문가 시스템(expert system)은 한 분야 전문가의 지식을 '조건이면 결론' 꼴의 규칙으로 옮겨 적고, 규칙을 이어 붙여 결론을 낸다. 1970년대 스탠퍼드의 MYCIN 은 혈액 감염의 원인균을 추정하고 항생제를 권했다. 카네기멜런 대학의 McDermott 가 컴퓨터 제조사 DEC 를 위해 만든 R1(뒤에 XCON)은 주문받은 VAX 컴퓨터의 부품 구성을 맞췄다. 1980년 1월부터 실제 주문에 쓰여 그해 6월까지 500 건 넘는 주문을 구성했고, 6월의 규칙은 772 개였다. 이런 사례를 보고 1980년대에 전문가 시스템이 상업적으로 퍼졌다.

1982년 일본 통상산업성은 논리 프로그래밍 언어 Prolog 를 바탕으로 대규모 병렬 추론 컴퓨터를 만들겠다는 10년 계획, 제5세대 컴퓨터(Fifth Generation Computer Systems)를 시작했다.

### 두 번째 겨울

1987년 LISP 전용 하드웨어 시장이 무너졌다. LISP 머신은 비싼 전용 장비였는데, 범용 워크스테이션과 PC 가 빨라지면서 같은 LISP 프로그램과 규칙 엔진을 더 싸게 돌릴 수 있게 됐다. 전문가 시스템에 대한 기대도 함께 꺾였고, 제5세대 계획은 1992년 상업적 성과 없이 끝났다.

### 막힌 이유

- **지식 획득** — 전문가를 인터뷰해 판단을 규칙으로 하나씩 옮겨 적어야 했고, 전문가도 말로 다 설명하지 못하는 판단이 많았다. 이것을 지식 획득 병목(knowledge acquisition bottleneck)이라 불렀다
- **취약성** — 규칙이 예상한 범위를 조금만 벗어나도 엉뚱한 답을 냈고, 모르는 경우라는 것도 알아채지 못했다
- **유지보수** — 규칙이 서로 얽혀 있어서 하나를 고치면 다른 결론이 바뀌었다
- **연산 장치** — 전용 하드웨어가 범용 프로세서의 발전 속도를 따라가지 못했다

**두 겨울에 공통된 원인은 작은 문제에서 통하던 방법이 현실 크기의 문제로 넓어지지 않았다는 점이다.** 첫 번째에는 탐색이 조합 폭발에 막혔고, 두 번째에는 사람이 규칙을 적고 고치는 일이 따라가지 못했다.

* * *

## 4. 통계적 학습

### 역전파와 신경망

1986년 Rumelhart, Hinton, Williams 는 Nature 에 역전파(backpropagation)로 여러 층 신경망을 학습시키는 방법을 실었다. 출력의 오차를 미분의 연쇄 법칙으로 뒤쪽 층부터 거꾸로 나눠 주어 중간 층의 가중치도 고친다. 비슷한 계산법은 그 전에도 있었지만, 중간 층이 쓸모 있는 내부 표현을 스스로 만든다는 것을 실험으로 보이면서 널리 퍼졌다. 1969년에 지적된 단층의 한계가 알고리즘 쪽에서 풀렸다. 계산 과정은 [2장](/posts/neural-network-basics/) 6절에 있다.

LeCun 등은 1989년 역전파로 학습한 합성곱 신경망(convolutional neural network, CNN)으로 미국 우편번호 손글씨를 읽었다. 이미지의 작은 영역마다 같은 필터를 옮겨 가며 적용하는 구조라, 위치가 달라도 같은 모양을 같은 특징으로 잡는다. 1998년 논문의 LeNet-5 를 쓴 수표 인식 시스템은 상업적으로 쓰이며 하루 수백만 장의 수표를 읽었다.

글이나 음성처럼 순서가 있는 데이터는 앞에서부터 하나씩 읽으며 상태를 넘겨주는 순환 신경망(recurrent neural network, RNN)으로 다뤘는데, 학습 신호가 멀리 앞쪽 입력까지 전달되지 못했다. 1997년 Hochreiter 와 Schmidhuber 가 이 문제를 게이트로 줄인 LSTM(long short-term memory)을 내놓았다. 두 구조는 [3장](/posts/language-model-lineage/) 4절에 있다.

### 주류는 특징 설계와 분류기

1990년대와 2000년대의 주류는 신경망이 아니었다. 사람이 특징을 고르고 기계가 가중치를 맞추는 방식이 표준이었다. 영상이면 SIFT(밝기 변화의 방향을 모은 국소 특징), 음성이면 MFCC(사람 귀의 주파수 감도에 맞춘 음성 특징), 글이면 단어 빈도와 n-gram(이어진 단어 n 개의 묶음)을 뽑고, 그 위에 SVM, 로지스틱 회귀, 은닉 마르코프 모델(HMM)을 학습시켰다.

대표적인 분류기가 1995년 Cortes 와 Vapnik 이 발표한 SVM(support vector machine)이다. 두 부류 사이의 여백을 가장 넓게 두는 경계를 찾는다. 학습이 볼록 최적화(convex optimization) 문제라 답이 하나로 정해지고 이론도 단단했다. 이에 비해 신경망은 학습 결과가 초기값에 따라 달라지고, 정할 설정값이 많고, 당시 CPU 로는 느렸다.

### 번역과 체스

1990년 IBM 의 Brown 등은 번역 규칙을 언어학자가 쓰는 대신 확률을 데이터에서 추정하는 통계적 기계 번역을 내놓았다. 재료는 영어와 프랑스어로 함께 기록되는 캐나다 의회 의사록(Hansard)이었다. 영어만 약 1억 단어를 모았지만, 첫 실험의 번역 모델은 그 가운데 문장 4만 쌍으로 추정했다.

1997년 5월 IBM 의 Deep Blue 는 체스 세계 챔피언 Kasparov 를 3.5 대 2.5 로 이겼다. 초당 2억 개의 국면을 평가하는 탐색이었고, 국면을 평가하는 함수는 사람이 체스 지식으로 짜 넣었다. 학습이 아니라 전용 칩의 탐색 속도로 이긴 결과다.

### 웹이 만든 데이터

웹이 커지면서 글이 쌓였다. Banko 와 Brill 은 2001년 문맥에 맞는 단어를 고르는 문제에서, 그때까지 100만 단어 이하로 비교되던 학습 데이터를 10억 단어까지 늘렸고 정확도는 계속 올랐다. 이 문제는 정답이 글 안에 이미 있어서 라벨을 따로 붙이지 않아도 된다. 다음 토큰(token, 글을 자른 조각)을 맞히는 언어 모델의 사전학습도 같은 성질에 기댄다.

이 시기에 막혀 있던 것은 데이터와 연산 장치였다. 깊은 신경망이 사람이 설계한 특징을 이기려면 훨씬 많은 데이터와 계산이 필요했다.

* * *

## 5. 딥러닝

### 깊은 신경망의 학습

2006년 Hinton, Osindero, Teh 는 층을 하나씩 라벨 없이 먼저 학습시킨 뒤 전체를 파인튜닝하는 심층 신뢰망(deep belief network)을 발표했다. 파인튜닝(fine-tuning)은 이미 학습한 가중치에서 출발해 목적에 맞는 데이터로 조금 더 학습시키는 일이다. 깊은 신경망도 학습시킬 수 있다는 것을 보였고, 이후 깊은 신경망 연구를 딥러닝이라 부르는 흐름이 이어졌다.

### GPU 와 CUDA

신경망 학습의 계산은 대부분 큰 행렬 곱이다. 같은 곱셈과 덧셈을 서로 독립인 수많은 숫자에 되풀이한다. GPU 는 화면의 수많은 픽셀을 동시에 칠하려고 단순한 연산기를 많이 넣고 메모리 대역폭을 넓힌 칩이라 이런 계산에 맞는다. 다만 원래는 그래픽 API 를 거쳐야 해서 일반 계산에 쓰기 번거로웠다.

2007년 6월 NVIDIA 가 CUDA 1.0 을 공개하면서 C 언어에 가까운 문법으로 GPU 에서 일반 계산을 돌릴 수 있게 됐다. 2009년 Raina, Madhavan, Ng 는 파라미터 1억 개짜리 4층 신경망의 학습 시간을 GPU 로 몇 주에서 하루 정도로 줄였다.

### ImageNet

같은 2009년 Deng, Fei-Fei Li 등이 ImageNet 을 발표했다. 낱말을 뜻의 위아래 관계로 묶은 사전 WordNet 의 명사마다 웹에서 이미지를 모으고, 라벨 확인은 크라우드소싱으로 여러 사람에게 나눠 맡겼다. 여기서 1,000 개 부류를 뽑아 2010년부터 분류 대회 ILSVRC 를 열었다. 학습 이미지는 약 128만 장이다. 웹이 이미지를, 크라우드소싱이 라벨을 공급하면서 데이터 쪽의 막힘이 풀렸다.

### AlexNet

2012년 Krizhevsky, Sutskever, Hinton 의 AlexNet 은 파라미터 6,000만 개짜리 CNN 이다. ILSVRC-2012 에서 top-5 오류율 15.3 % 로 1위를 했고 2위는 26.2 % 였다. top-5 오류율은 모델이 내놓은 후보 다섯 개 안에 정답이 없는 비율이다. 15.3 % 는 더 큰 ImageNet 전체로 먼저 학습한 모델을 섞은 값이고, 대회 데이터만 쓰면 16.4 % 였다.

학습은 GTX 580 두 장으로 닷새에서 엿새 걸렸다. 한 장의 메모리 3 GB 에 신경망이 다 들어가지 않아 층마다 커널을 반씩 나눠 두 장에 올렸다. 학습을 빠르게 하는 ReLU 활성화 함수와, 학습 중에 뉴런 일부를 무작위로 꺼서 과적합을 줄이는 드롭아웃(dropout)을 함께 썼다.

**AlexNet 에서 새로 나온 알고리즘은 많지 않았다.** 1980년대의 역전파와 CNN 에 ReLU 와 드롭아웃을 더한 정도다. 달라진 것은 128만 장의 라벨 데이터와 그것을 일주일 안에 학습시키는 GPU 두 장이었다. 논문도 더 빠른 GPU 와 더 큰 데이터셋을 기다리기만 해도 결과가 좋아질 것이라고 적었다.

![ILSVRC 분류 부문 1위의 top-5 오류율](/assets/img/posts/ai-history/fig2-imagenet-error.svg){: width="860"}
_그림 2. CNN 이 1위를 한 2012년부터 오류율이 해마다 크게 떨어져 2015년에 사람 판정자 추정치 아래로 내려갔다. 2012년은 대회 데이터만 쓴 16.4 % 로 그렸다._

이후 2014년 GoogLeNet 이 6.66 %, 2015년 He 등의 ResNet 이 3.57 % 를 냈다. 훈련받은 사람 한 명이 1,500 장으로 잰 오류율은 5.1 % 였다. ResNet 은 층의 입력을 출력에 그대로 더하는 잔차 연결(residual connection)로 152 층까지 쌓았고, 트랜스포머의 층도 이 연결을 쓴다.

### AlphaGo

2016년 3월 서울에서 DeepMind 의 AlphaGo 가 이세돌 9단을 4 대 1 로 이겼다. 바둑은 수가 너무 많아 탐색만으로는 감당할 수 없다. AlphaGo 는 다음 수를 고르는 정책망(policy network)과 국면의 승률을 매기는 가치망(value network)을 사람 기보와 자기 대국으로 학습하고, 이것을 몬테카를로 트리 탐색에 붙였다. Deep Blue 에서 사람이 짜 넣던 평가 함수를 신경망이 데이터에서 배운 것이다.

이 시기에 푼 것은 데이터(ImageNet)와 연산 장치(GPU, CUDA)였다. **신경망이 이긴 것은 데이터와 계산을 늘리는 만큼 성능이 계속 오르는 방법이었기 때문이다.** 사람이 설계한 특징은 설계하는 사람의 능력에서 성능이 멈추지만, 특징까지 배우는 신경망은 그 상한이 데이터와 계산 쪽으로 옮겨 간다. 다만 행과 열로 된 표 데이터에서는 달랐다. 2022년에 1만 건 안팎의 데이터셋 45 개로 비교했을 때도 결정 트리를 여러 개 합친 모델이 신경망보다 정확했다(Grinsztajn et al., 2022). 인공으로 만든 표 데이터를 대량으로 먼저 학습한 신경망 TabPFN 이 1만 건 이하에서 트리 모델을 앞섰다는 보고는 2025년에 나왔다(Hollmann et al., 2025).

* * *

## 6. 언어 모델과 트랜스포머

글에서도 사람이 특징을 설계하는 대신 신경망이 데이터에서 배우는 쪽으로 옮겨 갔다. 2013년 Mikolov 등의 word2vec 은 주변에 함께 나오는 단어로 단어마다 벡터를 학습했다. 2014년 Sutskever 등은 LSTM 두 개를 입력을 읽는 인코더와 출력을 쓰는 디코더로 이은 seq2seq 를 내놓았고, 같은 해 Bahdanau 등은 디코더가 단어를 낼 때마다 입력 문장의 어느 위치를 볼지 정하는 어텐션(attention)을 붙였다. 통계적 방식으로 돌던 구글 번역도 2016년 9월부터 이 계열의 신경망 번역으로 바뀌기 시작했다.

순환 신경망에는 연산 장치 쪽 제약이 있었다. 토큰을 첫 토큰부터 차례로 처리해야 해서 학습할 때도 한 문장 안의 계산을 병렬로 돌리기 어렵고, GPU 의 연산기를 다 쓰지 못한다. 2017년 Vaswani 등의 트랜스포머(Transformer)는 순환 구조를 빼고, 위치 사이의 정보를 어텐션만으로 주고받게 했다. 학습할 때 문장의 모든 위치를 한꺼번에 계산할 수 있어 GPU 에 맞는다.

그다음은 규모를 키우는 일이었다. 2018년 GPT 와 BERT 는 라벨 없는 대량의 글로 먼저 학습한 뒤 작업마다 파인튜닝하는 방식을 보였다. GPT 는 다음 단어를 맞히는 디코더, BERT 는 가린 단어를 맞히는 인코더다. 2019년의 GPT-2 는 파라미터 15.6억 개였고, 2020년의 GPT-3 은 1,750억 개로 키웠다. GPT-3 은 따로 학습하지 않아도 입력에 예시 몇 개를 넣으면 새 작업을 해냈다. 가중치는 공개되지 않았고 API 로만 쓸 수 있었다. 이렇게 대량의 글로 학습한 큰 언어 모델을 LLM(large language model, 대규모 언어 모델)이라 부른다.

남은 문제는 모델이 사람의 지시를 따르게 하는 일이었다. 2022년 InstructGPT 는 먼저 사람이 쓴 모범 답으로 파인튜닝했다. 이것을 지시 튜닝(instruction tuning)이라 한다. 그다음 사람이 어느 답을 더 낫다고 고르는지를 배운 보상 모델(reward model)을 따로 만들고, 이 모델이 매긴 점수가 높아지는 쪽으로 가중치를 고치는 강화학습(reinforcement learning)을 했다. 사람의 선호를 보상으로 쓰는 이 방법을 RLHF(reinforcement learning from human feedback)라 한다. 사람 평가에서 파라미터 13억 개인 InstructGPT 의 답이 1,750억 개인 GPT-3 의 답보다 선호됐다. 같은 방식으로 만든 ChatGPT 가 2022년 11월 30일 공개됐다.

계보는 [3장](/posts/language-model-lineage/), 토큰과 어텐션과 학습 단계는 [4장](/posts/llm-basics/) 2~5절, 모델과 데이터를 키울 때 성능이 오르는 규칙은 [6장](/posts/scaling-and-open-models/) 2절에 있다. 규칙을 누가 만드는가로 지금까지를 묶으면 그림 3 과 같다.

![규칙을 누가 만드는가](/assets/img/posts/ai-history/fig3-who-writes-rules.svg){: width="860"}
_그림 3. 주황은 사람이 만드는 부분, 파랑은 데이터에서 배우는 부분이다. 딥러닝까지 오면서 주황이 모두 파랑으로 바뀌었다. 마지막 줄에서는 작업을 바꿀 때 사람이 새로 쓰는 것이 지시문뿐이고, 모델은 다시 학습하지 않는다._

* * *

## 7. 가중치 공개 모델과 로컬 실행

### 2023년

가중치 공개 모델(open-weight model)은 학습이 끝난 가중치 파일을 내려받아 자기 장비에서 돌릴 수 있는 모델이다. 2022년까지 쓸 만한 대형 언어 모델은 대부분 공급자의 서버 안에 있었다. 2022년에 OPT-175B(신청한 연구자에게만)와 BLOOM-176B 의 가중치가 공개됐지만, 숫자 하나를 16 비트로 담는 FP16 으로 350 GB 안팎이라 GPU 한두 장으로는 돌릴 수 없었다.

이것이 바뀐 것은 2023년 2월 Meta 의 LLaMA 부터다. 7B(파라미터 70억 개)부터 65B 까지 네 가지 크기였고, 논문은 13B 모델이 대부분의 벤치마크에서 GPT-3(175B)보다 낫다고 보고했다. 가중치는 신청한 연구자에게만 비상업 라이선스로 줬는데, 3월 초 토렌트로 유출돼 퍼졌다. 그해 안에 로컬 실행에 필요한 것들이 잇달아 나왔다.

| 2023년 | 나온 것 | 로컬 실행에 보탠 것 |
| :--- | :--- | :--- |
| 3월 | llama.cpp | 의존성 없는 C/C++ 추론. 가중치를 4 비트로 줄여 노트북에서도 돌렸다 |
| 5월 | QLoRA | 4 비트로 줄인 65B 모델을 48 GB GPU 한 장에서 파인튜닝 |
| 6월 | vLLM | KV 캐시(앞 토큰의 계산 결과를 담아 두는 메모리)의 낭비를 60~80 % 에서 4 % 미만으로 줄인 서빙 엔진 |
| 7월 | Ollama | 명령 하나로 모델을 내려받아 실행 |
| 7월 | Llama 2 | 7B, 13B, 70B. 상업적 이용을 허용하는 라이선스 |
| 8월 | GGUF | 가중치, 토크나이저, 메타데이터를 파일 하나에 담는 형식 |
| 9월 | Mistral 7B | 상업적 이용과 수정, 재배포를 폭넓게 허용하는 Apache 2.0 라이선스 |
| 12월 | Mixtral 8x7B | Apache 2.0. 467억 개 가운데 토큰마다 129억 개만 계산한다 |

QLoRA 의 바탕인 LoRA 는 [5장](/posts/llm-integration/) 4절, KV 캐시는 [4장](/posts/llm-basics/) 6절, vLLM 이 KV 캐시를 블록 단위로 관리하는 방법은 [7장](/posts/llm-inference-basics/) 6절에 있다.

### 2023년에 무엇이 모였나

2023년에 로컬 실행이 가능해진 데는 네 가지가 함께 작용했다.

1. 가중치가 풀렸다. LLaMA 는 연구용이었지만, Llama 2 와 Mistral 7B 가 상업적 이용을 허용하면서 실제 서비스에 쓸 수 있게 됐다
2. 작은 모델이 쓸 만해졌다. LLaMA 는 학습이 빨리 끝나는 큰 모델보다 추론이 싼 작은 모델에 토큰을 더 많이 넣는 쪽을 골랐다. 자세한 비교는 [6장](/posts/scaling-and-open-models/) 3절에 있다
3. 가중치를 더 적은 비트로 담는 양자화(quantization)로 크기를 줄였다. 7B 모델의 가중치는 FP16 으로 14 GB 지만 4 비트로 줄이면 묶음마다 붙는 배율(scale)을 더해도 4 GB 안팎이라 노트북 메모리에 들어간다. 65B 도 130 GB 에서 40 GB 안팎으로 줄어 48 GB GPU 한 장에 올라간다
4. 실행 도구가 나왔다. 개인 PC 에는 llama.cpp 와 Ollama 가, 여러 사람이 함께 쓰는 서버에는 vLLM 이 자리를 잡았다

### 2024~2026년

토큰마다 모든 파라미터를 계산하는 구조를 Dense, 전문가(expert)라 부르는 여러 묶음 가운데 일부만 골라 계산하는 구조를 MoE(mixture of experts)라 한다. 표의 활성은 토큰 하나를 만들 때 실제로 계산하는 파라미터다. MoE 의 동작은 [6장](/posts/scaling-and-open-models/) 5절에 있다. Qwen4 에 따로 적은 n-gram 임베딩은 이어진 토큰 두세 개의 묶음마다 벡터를 찾아 쓰는 표다.

| 공개 | 모델 | 구조 | 전체 | 활성 | 라이선스 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2024.04 | Llama 3 | Dense | 8B, 70B | 전부 | Llama 3 커뮤니티 |
| 2024.09 | Qwen2.5 | Dense | 0.5B~72B | 전부 | 3B, 72B 를 빼고 Apache 2.0 |
| 2024.12 | DeepSeek-V3 | MoE | 671B | 37B | DeepSeek 모델 라이선스 |
| 2025.04 | Llama 4 | MoE | 109B, 400B | 17B | Llama 4 커뮤니티 |
| 2025.04 | Qwen3 | Dense, MoE | Dense 0.6B~32B, MoE 30B·235B | MoE 3B·22B | Apache 2.0 |
| 2025.08 | gpt-oss | MoE | 21B, 117B | 3.6B, 5.1B | Apache 2.0 |
| 2026.04 | Gemma 4 | Dense, MoE | Dense 31B 등, MoE 26B | MoE 4B | Apache 2.0 |
| 2026.04 | DeepSeek-V4 | MoE | 284B, 1.6T | 13B, 49B | MIT |
| 2026.07 | Kimi K3 | MoE | 2.8T | 104B | Kimi K3 라이선스 |
| 2026.08 | Qwen3.8 | Dense, MoE | Dense 27B, MoE 2.4T | MoE 95B | 27B 는 Apache 2.0, 2.4T 는 별도 |
| 2026.10 | Muse Spark Open | MoE | 816B | 42B | Muse 모델 라이선스 |
| 2026.12 | Qwen4-35B-A3B | MoE | 35B, n-gram 임베딩 20B 별도 | 3B | Apache 2.0 |

2024년 말부터는 전체는 크고 활성은 작은 MoE 가 늘었다. 표의 MoE 모델은 활성 파라미터가 전체의 3~17 % 다. 요청 하나를 처리할 때 생성 속도는 토큰마다 읽는 가중치 바이트 수에 묶이므로, 메모리에 다 올릴 수만 있으면 전체 크기에 비해 빠르다. 그 상한을 구하는 식은 [8장](/posts/ax-air-gapped/) 4절에 있다.

모델이 답하는 방식도 달라졌다. 2024년 9월 OpenAI 의 o1-preview 와 2025년 1월 DeepSeek-R1 은 답하기 전에 풀이 과정을 길게 쓰도록 학습한 추론 모델(reasoning model)이다. 여기서 추론은 단계를 밟아 따지는 것(reasoning)이고, 모델을 돌려 답을 내는 추론(inference)과는 다른 말이다. DeepSeek-R1 은 수학과 코드처럼 답을 자동으로 채점할 수 있는 문제로 강화학습하는 방법을 가중치와 함께 공개했다. 추론 모델의 이점과 늘어나는 시간은 [4장](/posts/llm-basics/) 5절에 있다.

라이선스는 Apache 2.0 과 MIT 가 늘었지만, 2026년에 나온 가장 큰 모델 가운데 Kimi K3, Qwen3.8 2.4T, Muse Spark Open 은 별도 라이선스다. 망분리 환경에서 가중치 공개 모델만이 선택지인 이유는 [8장](/posts/ax-air-gapped/) 1절에 있다.

실행 도구 쪽에서는 2024년 1월 또 다른 서빙 엔진인 SGLang, 2025년 1월 구조를 새로 짠 vLLM V1, 2026년 11월 llama.cpp 1.0 이 나왔다.

![2023~2026 가중치 공개 모델과 로컬 실행 도구](/assets/img/posts/ai-history/fig4-open-models-2023-2026.svg){: width="860"}
_그림 4. 회색으로 칠한 2023년에 가중치 공개, 토큰을 많이 넣은 작은 모델, 4 비트 양자화, 실행 도구가 모였다. 그 뒤로는 그 위에서 돌릴 모델이 해마다 바뀌었고, 2024년 말부터는 전체 크기에 비해 적게 계산하는 MoE(주황)가 여러 계열로 퍼졌다._

* * *

## 8. 연산 장치

AlexNet 이 쓴 GTX 580 은 게임용 그래픽 카드였다. 그 뒤 NVIDIA 는 데이터센터 GPU 에 행렬 곱 전용 연산기를 넣고, 그 연산기가 다루는 숫자 형식을 세대마다 늘렸다. 형식은 FP16 에서 FP8, FP4 로 작아졌고, 그 사이의 BF16 은 FP16 과 같은 16 비트로 더 넓은 범위를 담는다. 숫자 하나의 비트가 줄면 같은 메모리 대역폭으로 더 많은 숫자를 옮길 수 있다.

| 발표 | 세대 | 대표 제품 | 새로 들어간 것 |
| :--- | :--- | :--- | :--- |
| 2017.05 | Volta | V100 | 행렬 곱 전용 연산기인 텐서 코어 640 개. FP16 입력 |
| 2020.05 | Ampere | A100 | 텐서 코어에서 BF16, 그리고 32 비트 숫자를 19 비트로 줄여 계산하는 TF32 |
| 2020.10 | Ampere | RTX A6000 | A100 과 같은 세대. 48 GB GDDR6, 768 GB/s |
| 2022.03 | Hopper | H100 | FP8 을 쓰는 Transformer Engine |
| 2024.03 | Blackwell | B200 | FP4. 다이 두 개를 묶은 칩 |
| 2026.01 | Rubin | Rubin GPU | 가중치마다 3 비트 번호만 두고 값은 작은 표에서 찾아 쓰는 형식. HBM4 메모리를 써서 대역폭이 Blackwell 의 8 TB/s 에서 최대 22 TB/s 로 늘었다 |

**서버에 쓸 RTX A6000 은 A100 과 같은 Ampere 세대라서 BF16 텐서 코어는 있지만 FP8 과 FP4 연산기는 없다.** 가중치만 작은 형식으로 담아 두고 16 비트로 되돌려 계산하는 것은 된다. 이 GPU 에서 쓸 수 있는 형식은 [실습 1장](/posts/llm-server-design/) 2절에 있다. LLM 의 답을 한 토큰씩 만드는 단계는 연산량보다 메모리 대역폭에 묶이는 경우가 많은데, 그 이유와 숫자 형식, 양자화는 [7장](/posts/llm-inference-basics/) 2~4절에 있다.

* * *

## 9. 막힌 것과 푼 것

| 시기 | 막힌 것 | 푼 것 | 종류 |
| :--- | :--- | :--- | :--- |
| 1960~70년대 | 문제가 커지면 탐색할 경우의 수가 폭발한다 | 한 분야로 범위를 좁힌 전문가 시스템 | 알고리즘 |
| 1960~70년대 | 여러 층을 학습시킬 방법이 없다 | 역전파(1986) | 알고리즘 |
| 1970~80년대 | 규칙을 사람이 다 적을 수 없고, 범위를 벗어나면 깨진다 | 데이터에서 배우는 통계적 학습 | 알고리즘, 데이터 |
| 1990~2000년대 | 깊은 신경망을 학습시킬 데이터와 계산이 없다 | 웹, ImageNet, GPU 와 CUDA | 데이터, 연산 장치 |
| 2010년대 중반 | 순환 신경망은 GPU 에서 병렬로 학습하기 어렵다 | 트랜스포머 | 알고리즘 |
| 2020~2022년 | 큰 모델이 지시를 따르지 않는다 | 지시 튜닝과 RLHF | 알고리즘, 데이터 |
| 2022년까지 | 쓸 만한 모델이 공급자 서버에만 있다 | 가중치 공개, 토큰을 많이 넣은 작은 모델, 4 비트 양자화, 실행 도구 | 공개 방식, 데이터, 알고리즘 |
| 2023~2024년 | 여러 단계를 거치는 문제에서 자주 틀린다 | 자동 채점한 답을 보상으로 쓰는 강화학습 | 알고리즘 |

* * *

## 10. 정리

| 질문 | 답 |
| :--- | :--- |
| 단층 퍼셉트론의 한계는 | 직선 하나로 가를 수 있는 문제만 배운다. 여러 층을 학습시키는 방법은 1986년 역전파로 퍼졌다 |
| 두 번의 겨울은 왜 왔나 | 작은 문제의 방법이 현실 크기로 넓어지지 않았다. 첫 번째는 탐색이, 두 번째는 사람이 적은 규칙이 막혔다 |
| AlexNet 에서 달라진 것은 | 알고리즘보다 128만 장의 라벨 데이터와 GPU 두 장의 계산이다. 오류율이 2위보다 10 %p 넘게 낮았다 |
| 신경망은 왜 이겼나 | 데이터와 계산을 늘린 만큼 성능이 계속 올랐다. 사람이 특징을 설계하는 방법은 그러지 못했다 |
| 왜 GPU 인가 | 신경망 계산의 대부분이 행렬 곱이고, GPU 는 이것을 동시에 처리하는 연산기와 메모리 대역폭을 갖췄다 |
| 2023년에 로컬 실행이 가능해진 이유는 | 가중치 공개, 토큰을 많이 넣은 작은 모델, 4 비트 양자화, 실행 도구가 한 해에 모였다 |
| 2024~2026년의 흐름은 | 활성 파라미터가 적은 MoE 와 추론 모델이 늘었고, Apache 2.0 과 MIT 로 공개하는 모델이 많아졌다. 가장 큰 모델 일부는 별도 라이선스다 |

## 참고 자료

- W. S. McCulloch, W. Pitts, "A Logical Calculus of the Ideas Immanent in Nervous Activity", *Bulletin of Mathematical Biophysics*, 1943 — 신경세포 모형
- A. M. Turing, "Computing Machinery and Intelligence", *Mind*, 1950 — 흉내 게임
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
- R. Raina, A. Madhavan, A. Y. Ng, "Large-Scale Deep Unsupervised Learning Using Graphics Processors", *ICML*, 2009 — GPU 학습 시간
- J. Deng et al., "ImageNet: A Large-Scale Hierarchical Image Database", *CVPR*, 2009 — ImageNet 을 모은 방법
- O. Russakovsky et al., "ImageNet Large Scale Visual Recognition Challenge", *IJCV*, 2015 — 2010~2014년 기록, 사람 오류율
- A. Krizhevsky, I. Sutskever, G. E. Hinton, "ImageNet Classification with Deep Convolutional Neural Networks", *NeurIPS*, 2012 — AlexNet
- K. He et al., "Deep Residual Learning for Image Recognition", *CVPR*, 2016 — ResNet
- J. Hu et al., "Squeeze-and-Excitation Networks", *CVPR*, 2018 — 2016~2017년 기록
- L. Grinsztajn, E. Oyallon, G. Varoquaux, "Why Do Tree-Based Models Still Outperform Deep Learning on Tabular Data?", arXiv:2207.08815, 2022 — 표 데이터에서 트리 모델과 신경망의 비교
- N. Hollmann et al., "Accurate Predictions on Small Data with a Tabular Foundation Model", *Nature*, 2025 — TabPFN
- D. Silver et al., "Mastering the Game of Go with Deep Neural Networks and Tree Search", *Nature*, 2016 — AlphaGo
- T. Mikolov et al., 2013, I. Sutskever et al., 2014, D. Bahdanau et al., 2015 — word2vec, seq2seq, 어텐션
- A. Vaswani et al., "Attention Is All You Need", *NeurIPS*, 2017 — 트랜스포머
- T. Brown et al., "Language Models are Few-Shot Learners", *NeurIPS*, 2020 — GPT-3
- L. Ouyang et al., "Training Language Models to Follow Instructions with Human Feedback", *NeurIPS*, 2022 — InstructGPT
- S. Zhang et al., OPT(arXiv:2205.01068)와 BigScience Workshop, BLOOM(arXiv:2211.05100), 2022 — LLaMA 보다 먼저 가중치가 공개된 모델
- H. Touvron et al., LLaMA(arXiv:2302.13971)와 Llama 2(arXiv:2307.09288), 2023 — 크기, 작은 모델을 오래 학습하는 이유, 라이선스
- T. Dettmers et al., *QLoRA*; vLLM 블로그, 2023 — 파인튜닝 메모리, 메모리 낭비
- DeepSeek-AI, "DeepSeek-R1", arXiv:2501.12948, 2025 — 추론 모델의 강화학습
- IBM, Google, OpenAI, Meta, Mistral AI, Qwen Team, DeepSeek, Moonshot AI 의 공식 블로그와 모델 카드 — Deep Blue, 신경망 번역, GPT-2, o1-preview, 2023~2026년 공개 모델의 날짜, 구조, 라이선스
- ggml-org, [*llama.cpp v1.0.0*](https://github.com/ggml-org/llama.cpp/releases/tag/v1.0.0), GitHub, 2026 — 1.0 의 날짜와 바뀐 점
- NVIDIA, CUDA 1.0 릴리스 노트와 V100, A100, RTX A6000, H100, Blackwell, Rubin 발표 자료, Rubin 구조를 설명한 기술 블로그 — 발표 시점, 숫자 형식, 메모리 대역폭
