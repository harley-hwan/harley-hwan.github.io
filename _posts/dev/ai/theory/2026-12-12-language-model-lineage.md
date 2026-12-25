---
title: "(AI) 3. 언어 모델의 계보 — n-gram, 단어 벡터, RNN 과 LSTM, seq2seq 와 어텐션, 트랜스포머"
description: "앞 단어들로 다음 단어의 확률을 매기는 같은 문제를 세대마다 어떻게 풀었는지 따라간다 — Shannon 의 예측 실험과 perplexity, 횟수를 세는 n-gram 의 희소성과 평활화, 단어를 벡터로 바꾼 신경망 언어 모델과 word2vec, 은닉 상태를 잇는 RNN 과 기울기 소실을 줄인 LSTM, 고정 길이 벡터의 병목을 푼 어텐션, 순환을 없앤 트랜스포머와 위치 정보, 선형 어텐션을 섞은 하이브리드 모델, 그리고 인코더·디코더 세 갈래가 지금의 생성 모델과 임베딩·재순위 모델로 이어지는 과정까지."
date: 2026-12-12 10:00:00 +0900
slug: 'language-model-lineage'
categories: [Dev, AI]
series: ai
series_order: 3
tags: [ai, ai-theory, ax, llm, language-model, n-gram, word2vec, rnn, lstm, seq2seq, attention, transformer, bert]
math: true
---

이번 장에서는 언어 모델이 트랜스포머에 이르기까지 거쳐 온 계보를 다루겠다. 풀려는 문제는 처음부터 같다. 앞에 나온 단어들을 보고 다음 단어에 확률을 매기는 것이다. 세대마다 달라진 것은 앞 문맥을 어떤 형태로 들고 있느냐다.

Local LLM 서버에 올리는 모델도 이 계보의 끝에서 갈린다. 답을 만드는 생성 모델은 디코더이고, 문서 검색에 쓰는 임베딩 모델과 재순위 모델은 대개 인코더다. 두 구조가 왜 다른지까지 정리해 두겠다.

* * *

## 1. 언어 모델

### 다음 단어의 확률

언어 모델(language model)은 단어열에 확률을 매기는 모델이다. 확률의 연쇄 법칙(chain rule)으로 문장 전체의 확률을 다음 단어의 조건부 확률들의 곱으로 나눈다.

$$
P(w_1, \dots, w_n) = \prod_{t=1}^{n} P(w_t \mid w_1, \dots, w_{t-1})
$$

이 식은 근사가 아니라 항등식이다. 문제는 오른쪽의 조건부 확률을 어떻게 근사하느냐이고, 그 방식은 그림 1 의 네 가지로 나뉜다. LLM 이 이 확률로 토큰을 하나씩 뽑는 과정은 [4장](/posts/llm-basics/) 1절에 있다.

![앞 문맥을 들고 있는 네 가지 방식](/assets/img/posts/language-model-lineage/fig1-context-forms.svg){: width="860"}
_그림 1. 다음 단어를 맞힐 때 앞 문맥을 들고 있는 방식. n-gram 과 신경망 언어 모델은 정해진 창만 보고, RNN 은 전체를 벡터 하나로 줄이고, 트랜스포머는 위치마다 벡터를 남겨 두고 골라 섞는다. 주황 선의 굵기는 섞는 비율이다._

### Shannon 의 실험

정보 이론을 세운 C. E. Shannon 은 이 문제를 일찍부터 숫자로 다뤘다. 1948년 논문에서는 글자나 단어를 확률대로 뽑아 영어를 흉내 내는 글을 만들었는데, 앞을 길게 보고 뽑을수록 영어처럼 읽혔다.

1951년 논문에서는 사람을 예측기로 썼다. 피험자가 글을 앞에서부터 보며 다음 글자를 맞힐 때까지 추측하게 하고, 몇 번째 추측에서 맞혔는지로 다음 글자에 남은 불확실성, 곧 엔트로피(entropy)의 범위를 계산했다.

| 다음 글자를 고를 때 쓰는 정보 | 글자당 엔트로피 (비트) | 글자당 perplexity |
| :--- | ---: | ---: |
| 없음 (26 글자와 공백을 같은 확률로) | 4.75 | 27 |
| 글자 빈도 | 4.03 | 16.3 |
| 앞 1 글자 | 3.32 | 10.0 |
| 앞 2 글자 | 3.1 | 8.6 |
| 앞 100 글자 (사람의 예측) | 0.6 ~ 1.3 | 1.5 ~ 2.5 |

문맥을 많이 볼수록 다음 글자의 후보가 좁아져, 앞 100 글자를 본 사람에게는 평균 1 비트 안팎의 불확실성만 남는다. 기계 언어 모델도 같은 기준으로 평가한다.

### perplexity

perplexity 는 모델이 토큰마다 후보 몇 개를 놓고 헷갈리는지를 나타내는 값이다. 정답에 늘 0.25 를 주면 4, 어휘 5만 개에 같은 확률을 주면 50,000 이다. 모델이 시험 글의 정답 토큰들에 준 확률을 $p_1, \dots, p_N$ 이라 하면, 평균 교차 엔트로피(cross-entropy) $H$ 는 $-\ln p_i$ 의 평균이고 perplexity 는 그 지수다.

$$
H = -\frac{1}{N}\sum_{i=1}^{N} \ln p_i, \qquad \mathrm{PPL} = e^{H}
$$

네 토큰에 0.2, 0.5, 0.1, 0.6 을 줬다면 $-\ln p$ 는 1.609, 0.693, 2.303, 0.511 이고 $H = 1.279$, perplexity 는 $e^{1.279} = 3.59$ 다. 정답에 확률 0 을 준 토큰이 하나라도 있으면 perplexity 는 무한대가 된다. 학습 손실도 이 $-\ln p$ 의 평균이며 [4장](/posts/llm-basics/) 5절에 있다.

로그의 밑을 2 로 쓰면 perplexity 는 $2^H$ 이고, 위 표의 오른쪽 열이 이 값이다. perplexity 는 토큰을 무엇으로 자르느냐에 따라 달라지므로 어휘와 시험 글이 같은 모델끼리만 비교한다.

* * *

## 2. n-gram

### 세어서 확률을 매긴다

앞 단어 전체를 조건으로 두면 같은 문맥이 학습 글에 다시 나올 일이 거의 없다. n-gram 모델은 다음 단어가 바로 앞 $n-1$ 개 단어에만 달려 있다고 가정한다. 이것을 마르코프 가정(Markov assumption)이라 한다. trigram($n=3$)이면 확률은 횟수의 비가 된다.

$$
P(w_t \mid w_{<t}) \approx \frac{C(w_{t-2}, w_{t-1}, w_t)}{C(w_{t-2}, w_{t-1})}
$$

'표적 속도를 잰다', '표적 거리를 잰다', '표적 속도를 추정한다' 세 문장으로 바로 앞 한 단어만 보는 bigram($n=2$) 확률을 구하면 $P(\text{속도를} \mid \text{표적}) = 2/3$, $P(\text{거리를} \mid \text{표적}) = 1/3$ 이다. '표적 방위를 잰다' 는 멀쩡한 문장이지만 '표적 방위를' 을 센 적이 없으므로 확률이 0 이다.

### 희소성

어휘가 $V$ 개면 가능한 n-gram 은 $V^n$ 개다. 어휘 5만 개면 bigram 이 25억 개, trigram 이 125조 개다.

![어휘 5만 개일 때 가능한 n-gram 수](/assets/img/posts/language-model-lineage/fig2-ngram-sparsity.svg){: width="860"}
_그림 2. n 이 하나 늘 때마다 조합 수가 5만 배가 된다. trigram 부터는 2조 토큰짜리 학습 글로도 칸을 다 채울 수 없다._

2007년 Brants 등은 기계 번역용 n-gram 모델을 최대 2조 토큰으로 학습했다. 그 글의 trigram 이 전부 서로 다르다고 쳐도 어휘 5만 개의 trigram 칸 가운데 1.6 % 만 채운다. **시험 글에는 학습 글에 없던 단어열이 늘 나오고, 그대로 두면 확률 0 이 perplexity 를 무한대로 만든다.**

### 평활화와 백오프

본 단어열의 확률을 조금씩 깎아 본 적 없는 단어열에 나눠 주는 것을 평활화(smoothing)라 한다. 많이 쓰인 백오프(backoff)는 trigram 을 본 적이 없으면 bigram 으로, 그것도 없으면 앞을 보지 않고 단어의 빈도만 쓰는 unigram($n=1$)으로 물러난다.

Kneser 와 Ney(1995)는 물러날 때 쓰는 확률을 단어가 나온 횟수가 아니라 몇 가지 서로 다른 단어 뒤에 나왔는지로 매겼다. 영어의 Francisco 는 자주 나오지만 거의 San 뒤에만 나오므로, 처음 보는 문맥 뒤에서는 낮은 확률을 받아야 한다. 이를 고친 modified Kneser–Ney 는 Chen 과 Goodman(1998)의 비교에서 다른 평활화 방법들보다 좋았고 n-gram 의 기본 설정이 됐다.

n-gram 은 음성 인식과 통계적 번역에서 여러 후보 가운데 문장으로 자연스러운 쪽을 고르는 데 쓰였고, 휴대폰 자판의 다음 단어 제안에도 들어갔다. 구글 자판의 서버에 모인 입력 기록으로 비교한 결과를 보면 첫 제안이 맞은 비율은 n-gram 이 13.0 %, 신경망(LSTM 변형)이 16.5 % 였다(Hard et al., 2018).

### 한계

첫째, 창이 짧다. 5-gram 도 앞 네 단어만 보므로 '만약' 과 몇 단어 뒤의 '~다면' 처럼 멀리 떨어진 짝을 잇지 못한다. $n$ 을 늘리면 희소성이 더 심해진다.

둘째, 비슷한 단어끼리 통계를 나누지 못한다. '표적 속도를 잰다' 를 천 번 봐도 '목표물 속도를 잰다' 의 횟수는 늘지 않는다. n-gram 에게 '표적' 과 '목표물' 은 서로 다른 번호일 뿐이고, 번호 사이에는 가깝고 먼 것이 없다.

* * *

## 3. 신경망 언어 모델과 단어 벡터

### Bengio et al. (2003)

Bengio 등은 단어마다 학습되는 실수 벡터를 두고, 앞 $n-1$ 개 단어의 벡터를 이어 붙여 은닉층과 softmax 로 다음 단어의 확률을 냈다. 단어 벡터와 확률 함수를 함께 학습한다. 비슷하게 쓰이는 단어는 가까운 벡터가 되므로, '목표물' 이 '표적' 과 가깝게 학습되면 '표적 속도를 잰다' 에서 배운 것이 '목표물 속도를 잰다' 로 옮겨 간다.

| 모델 (시험 perplexity) | Brown | AP News |
| :--- | ---: | ---: |
| 보간 trigram (짧은 n-gram 의 확률과 섞음) | 336 | 132 |
| Kneser–Ney 백오프 | 321 | 117 |
| 클래스 기반 백오프 (단어를 묶어서 셈) | 312 | - |
| 신경망 | 276 | - |
| 신경망과 보간 trigram 을 반씩 섞음 | 252 | 109 |

설정은 검증 데이터로 골랐다. 가장 좋은 n-gram 도 신경망과 trigram 을 섞은 모델보다 perplexity 가 Brown 에서 24 %, AP News 에서 7 % 높았다. 다만 신경망은 단어 하나를 예측할 때마다 어휘 전체에 점수를 매겨야 해서 계산이 무거웠다. 약 1,400만 단어인 AP News 를 다섯 번 도는 데 CPU 40 개로 3 주쯤 걸렸다. 앞 단어를 정해진 개수만 보는 것도 n-gram 과 같았다.

### word2vec 과 GloVe

Mikolov 등(2013)은 언어 모델보다 단어 벡터를 얻는 데 목적을 두고 비선형 은닉층을 뺐다. 이것이 word2vec 이다. CBOW 는 주변 단어들로 가운데 단어를 맞히고, skip-gram 은 가운데 단어로 주변 단어들을 맞힌다. 16억 단어짜리 글에서 벡터를 얻는 데 하루가 걸리지 않았고, 단어 사이의 관계가 벡터의 방향으로 남았다.

$$
\vec{v}_{\text{king}} - \vec{v}_{\text{man}} + \vec{v}_{\text{woman}} \approx \vec{v}_{\text{queen}}
$$

계산한 자리에서, 식에 쓴 세 단어를 빼고 가장 가까운 단어 벡터가 queen 이라는 뜻이다.

GloVe(Pennington et al., 2014)는 말뭉치 전체에서 두 단어가 함께 나온 횟수를 센 공기 행렬(co-occurrence matrix)로 같은 종류의 벡터를 학습했다.

### 단어 하나에 벡터 하나

이 벡터들은 문맥과 상관없이 단어 하나에 하나다. '배가 아프다', '배를 타다', '배를 깎다' 의 '배' 는 뜻이 셋인데 같은 벡터를 받는다. 학습 중에 세 뜻의 문맥이 한 벡터를 서로 다른 쪽으로 당기므로 결과는 세 뜻이 섞인 위치가 된다. 문맥마다 다른 단어 벡터는 2018년 LSTM 으로 만든 ELMo(Peters et al., 2018)와 BERT(7절)에서 자리 잡았다. 문장 전체를 벡터 하나로 바꿔 쓰는 임베딩 검색은 [5장](/posts/llm-integration/) 3절에 있다.

* * *

## 4. RNN 과 LSTM

### 은닉 상태를 잇는다

정해진 창을 없애려면 앞 문맥 전체를 요약한 벡터를 두고 단어가 들어올 때마다 갱신하면 된다. 순환 신경망(recurrent neural network, RNN)은 은닉 상태(hidden state) $h_t$ 를 직전 상태와 새 단어로 만든다.

$$
h_t = \tanh(W h_{t-1} + U x_t + b), \qquad P(w_{t+1} \mid w_{\le t}) = \mathrm{softmax}(S h_t)
$$

$x_t$ 는 $t$ 번째 단어의 벡터이고, $W$, $U$, $S$ 는 모든 시점이 함께 쓴다. Mikolov 등(2010)은 RNN 언어 모델 여러 개를 섞어 백오프 n-gram 보다 perplexity 를 약 50 % 낮췄다.

$h_t$ 를 계산하려면 $h_{t-1}$ 이 먼저 있어야 하므로, 길이 $n$ 인 문장은 학습 때도 $n$ 번을 차례로 계산한다. GPU 는 큰 행렬 곱을 수천 개 코어에 나눠 빠르게 하지만 RNN 은 시간축으로 일을 나눌 수 없어서, 여러 문장을 묶어도 학습 단계 하나가 문장 길이에 비례해 길어진다.

### 기울기 소실과 폭발

RNN 은 시간축을 펼쳐 놓고 역전파한다. 역전파 자체는 [2장](/posts/neural-network-basics/) 6절에 있다. 기울기가 $t$ 단계 앞의 상태까지 가려면 단계마다 $\partial h_k / \partial h_{k-1}$ 을 곱해야 하고, 그 크기가 1 보다 조금만 작거나 커도 기울기는 지수적으로 줄거나 커진다. 스칼라로 단순화하면, 0.9 는 백 번 곱했을 때 약 3만 8천분의 1 로 줄고 1.1 은 약 1만 4천 배로 커진다. 줄어드는 쪽을 기울기 소실(vanishing gradient), 커지는 쪽을 기울기 폭발(exploding gradient)이라 하고, Bengio 등(1994)이 이 문제를 분석했다.

![같은 값을 거듭 곱할 때 기울기의 크기](/assets/img/posts/language-model-lineage/fig3-gradient-scale.svg){: width="860"}
_그림 3. 세로축이 로그 눈금이라 직선은 지수적인 변화를 뜻한다. 곱하는 값이 1 에서 10 % 만 벗어나도 단계가 쌓이면 기울기가 폭발하거나 사라진다._

**RNN 은 구조상 과거 전체를 담을 수 있지만, 기울기가 소실되면 실제로는 가까운 과거만 학습한다.** 폭발은 기울기 크기가 정해 둔 값을 넘으면 줄이는 기울기 자르기(gradient clipping)로 막는다(Pascanu et al., 2013). 소실은 구조를 바꿔야 했다.

### LSTM 과 GRU

LSTM(long short-term memory, Hochreiter & Schmidhuber 1997)은 은닉 상태와 따로 셀 상태(cell state) $c_t$ 를 두고 덧셈으로 갱신한다.

$$
c_t = f_t \odot c_{t-1} + i_t \odot \tilde c_t, \qquad h_t = o_t \odot \tanh(c_t)
$$

$\tilde c_t$ 는 새로 쓸 후보 내용이고 $\odot$ 는 원소별 곱이다. $i_t$, $f_t$, $o_t$ 는 0 과 1 사이 값을 내는 게이트(gate)다. $i_t$ 는 새 내용을 얼마나 쓸지, $f_t$ 는 이전 셀 상태를 얼마나 남길지, $o_t$ 는 얼마나 밖으로 내보낼지를 정한다.

RNN 은 단계마다 상태에 행렬을 곱하고 $\tanh$ 를 씌우지만, 셀 상태는 $f_t$ 를 곱하고 새 내용을 더할 뿐이다. $f_t$ 가 1 에 가까우면 $c_{t-1}$ 이 거의 그대로 넘어가고, 기울기도 이 경로로는 크게 줄지 않고 거슬러 올라간다.

![RNN 과 LSTM 에서 상태와 기울기가 지나는 경로](/assets/img/posts/language-model-lineage/fig4-lstm-path.svg){: width="860"}
_그림 4. 파란 선은 상태가 넘어가는 경로, 주황 점선은 기울기가 거슬러 가는 경로다. 점선이 옅을수록 기울기가 작아진 것이다. LSTM 은 망각 게이트가 1 에 가까울 때의 모습이다._

1997년 논문은 인공적인 시험에서 1,000 단계가 넘는 간격을 학습했다고 보고했다. 망각 게이트 $f_t$ 는 원래 구조에 없었고 Gers 등(2000)이 더했다.

GRU(gated recurrent unit, Cho et al. 2014)는 셀 상태를 따로 두지 않고 재설정 게이트와 갱신 게이트 두 개로 은닉 상태를 섞는 더 단순한 구조다. **LSTM 과 GRU 는 기울기 소실을 줄였지만 순차 계산은 그대로다.**

* * *

## 5. seq2seq 와 어텐션

### 인코더–디코더

번역처럼 입력과 출력의 길이가 다른 문제에는 RNN 두 개를 이었다. 인코더(encoder)가 입력 문장을 끝까지 읽고 마지막 상태를 고정 길이 벡터로 넘기면, 디코더(decoder)가 그 벡터에서 시작해 출력 문장을 한 단어씩 만든다. 2014년 Cho 등과 Sutskever 등이 이 구조를 냈고, seq2seq 라는 이름은 Sutskever 등의 논문 제목에서 왔다.

Sutskever 등은 셀 1,000 개짜리 LSTM 을 네 층 쌓아 문장 하나를 실수 8,000 개로 나타냈다. 번역 품질은 사람 번역과 단어열이 얼마나 겹치는지를 100 점 만점으로 매기는 BLEU 로 잰다. 기계 번역 대회 WMT'14 의 영어–프랑스어 시험에서 모델 하나의 BLEU 는 30.6 으로, 구절마다 번역 확률을 세는 기존의 구절 기반 통계적 번역(33.3)보다 낮았다. 따로 학습한 모델 다섯 개의 예측을 합치는 앙상블(ensemble)로는 34.8 을 냈고, 큰 번역 시험에서 신경망만으로 통계적 번역을 넘은 첫 결과였다.

### 고정 길이 벡터의 병목

입력이 다섯 단어든 쉰 단어든 디코더가 받는 것은 같은 크기의 벡터 하나다. Bahdanau 등(2014)은 고정 길이 벡터를 병목(bottleneck)으로 보고 어텐션을 제안했다.

| WMT'14 영어–프랑스어, 시험 BLEU | 전체 문장 | 모르는 단어가 없는 문장 |
| :--- | ---: | ---: |
| 인코더–디코더 | 17.82 | 26.71 |
| 어텐션 | 26.75 | 34.16 |
| 어텐션 (더 오래 학습) | 28.45 | 36.15 |
| Moses (구절 기반 통계적 번역) | 33.30 | 35.63 |

두 구조 모두 50 단어까지의 문장으로 학습했다. 인코더–디코더는 문장이 길수록 BLEU 가 크게 떨어졌고, 어텐션 모델은 50 단어가 넘는 문장에서도 떨어지지 않았다. 더 오래 학습한 어텐션 모델은 모르는 단어가 없는 문장에서 Moses 를 넘었다. Moses 는 단일 언어 글 4억 1,800만 단어를 더 쓴 결과다.

이 표의 신경망은 은닉 단위가 1,000 개이고 언어마다 자주 나오는 3만 단어만 안다. 나머지 단어는 모두 같은 기호로 바뀌므로, 모르는 단어가 없는 문장을 따로 쟀다. Sutskever 등의 LSTM 은 네 층에 어휘가 입력 16만, 출력 8만 단어라서, 시험 글이 같아도 모델 하나의 30.6 을 이 표와 바로 비교할 수는 없다. 그 LSTM 은 입력을 거꾸로 넣었을 때 35 단어가 안 되는 문장에서 점수가 떨어지지 않아, 고정 길이 벡터로도 어느 정도 버티는 것을 보였다.

### 어텐션

어텐션(attention)은 디코더가 단어를 하나 만들 때마다 인코더의 모든 상태 $h_j$ 를 다시 본다. 디코더의 직전 상태와 각 $h_j$ 를 비교해 점수를 매기고, softmax 로 합이 1 인 가중치 $\alpha_{tj}$ 를 만들어 문맥 벡터(context vector)를 계산한다.

$$
c_t = \sum_{j} \alpha_{tj}\, h_j
$$

문맥 벡터를 출력 단계마다 새로 만들므로 입력 전체를 벡터 하나에 담을 필요가 없다. 가중치는 정렬을 따로 가르치지 않아도 번역과 함께 학습된다. 'European Economic Area' 를 형용사와 명사 순서가 다른 프랑스어로 옮길 때는 가중치도 바뀐 어순을 따라갔다.

![고정 길이 벡터와 어텐션](/assets/img/posts/language-model-lineage/fig5-seq2seq-attention.svg){: width="860"}
_그림 5. 위에서는 입력 전체가 벡터 c 하나를 지나야 디코더에 닿는다. 아래에서는 디코더가 출력 단계마다 인코더의 모든 상태를 다시 가중합해 가져간다. 선이 굵을수록 가중치가 크다._

Luong 등(2015)은 점수를 매기는 식과 한 번에 참고하는 범위를 바꿔 가며 비교했다. WMT'14 영어–독일어에서 가장 좋은 조합은 어텐션이 없는 모델보다 BLEU 가 5.0 점 높았다. 다만 인코더와 디코더 자체는 여전히 RNN 이라 순차 계산이 남았다.

* * *

## 6. 트랜스포머

### 순환을 없앴다

2017년 Vaswani 등의 「Attention Is All You Need」는 RNN 을 빼고 어텐션만으로 인코더와 디코더를 만들었다. 이것이 트랜스포머(Transformer)다. 한 문장 안의 위치끼리 하는 어텐션을 셀프 어텐션(self-attention)이라 한다. 위치마다 무엇을 찾는지를 나타내는 질의(query), 자신이 무엇인지를 나타내는 키(key), 넘겨줄 내용인 값(value) 벡터를 만든다. 한 위치의 질의를 각 위치의 키와 내적해 점수를 매기고, softmax 로 합이 1 인 비율로 바꿔 값을 섞는다. 이 계산을 여러 벌 나란히 돌리며, 그 한 벌을 헤드(head)라 한다. 식과 층 구성은 [4장](/posts/llm-basics/) 3절에 있다.

논문은 층 종류를 이렇게 비교했다. $n$ 은 문장 길이, $d$ 는 벡터 차원이다.

| 층 종류 | 층당 계산량 | 차례로 해야 하는 연산 수 | 두 위치 사이 최대 경로 길이 |
| :--- | :--- | :--- | :--- |
| 셀프 어텐션 | $O(n^2 \cdot d)$ | $O(1)$ | $O(1)$ |
| 순환 (RNN) | $O(n \cdot d^2)$ | $O(n)$ | $O(n)$ |

RNN 에서 첫 단어의 정보는 사이의 상태들을 차례로 거쳐 $n$ 번째 위치에 닿지만, 셀프 어텐션에서는 한 층 안에서 바로 닿는다. 경로가 짧을수록 먼 위치 사이의 관계를 학습하기 쉽고, 기울기도 거리만큼 거듭 곱해지지 않는다.

![RNN 과 셀프 어텐션에서 정보가 지나는 경로](/assets/img/posts/language-model-lineage/fig6-rnn-vs-transformer.svg){: width="860"}
_그림 6. 빨간 선은 첫 단어의 정보가 마지막 위치에 닿는 경로다. 디코더라면 자기보다 뒤에 있는 위치와 이어진 선을 인과 마스크(causal mask)로 끊는다._

### 학습을 병렬로 한다

차례로 해야 하는 연산이 $O(1)$ 이므로 학습 때 모든 위치를 한 번에 계산한다. 디코더도 인과 마스크로 뒤 위치를 가리면 정답 문장 전체의 다음 단어 예측을 동시에 계산하고, 계산이 큰 행렬 곱으로 바뀌어 GPU 에 잘 맞는다. 생성은 여전히 한 토큰씩이며, 앞 위치의 키와 값을 저장해 다시 쓰는 KV 캐시는 [4장](/posts/llm-basics/) 6절에 있다.

| 모델 | 학습 | WMT'14 영어–독일어 BLEU | WMT'14 영어–프랑스어 BLEU |
| :--- | :--- | ---: | ---: |
| Transformer base | P100 GPU 8 장, 10만 단계, 12 시간 | 27.3 | 38.1 |
| Transformer big | P100 GPU 8 장, 30만 단계, 3.5 일 | 28.4 | 41.8 |

영어–독일어 28.4 는 앙상블을 포함한 이전 최고 기록보다 2 점 넘게 높았다. **순환을 없애 학습을 병렬로 돌린 결과, 영어–독일어에서는 작은 base 모델도 앙상블을 포함한 이전 모델들을 넘었고 학습 연산은 그중 가장 적었다.** 모델과 데이터를 키울 때의 법칙은 [6장](/posts/scaling-and-open-models/) 2절에 있다.

### 위치 정보

어텐션은 위치들을 가중합할 뿐이라, 식 안에 몇 번째 단어인지가 들어 있지 않다. 마스크가 없으면 입력 순서를 섞어도 각 위치의 결과는 자리만 바뀐다. '철수가 영희를 본다' 와 '영희가 철수를 본다' 가 철수, 가, 영희, 를, 본다 로 잘린다면 둘을 구별할 근거가 없다. 인과 마스크를 건 디코더는 위치마다 보이는 토큰 수가 달라 순서를 어느 정도 짐작하지만(Haviv et al., 2022), 두 단어가 얼마나 떨어져 있는지는 바로 알지 못한다. 그래서 위치를 따로 넣는다.

- **사인파 위치 인코딩** — 원 논문의 방식으로, 위치마다 주파수가 다른 사인과 코사인 값을 단어 벡터에 더한다
- **학습된 위치 임베딩** — 위치 번호마다 벡터를 학습한다. 원 논문의 시험에서는 사인파 방식과 결과가 거의 같았다. GPT 와 BERT 는 512 개, GPT-2 는 1,024 개 위치를 썼고 그보다 긴 입력은 받지 못한다
- **RoPE** — Su 등(2021)의 회전 위치 임베딩(rotary position embedding)이다. 질의와 키 벡터를 위치에 비례하는 각도로 돌린다

RoPE 로 위치 $m$ 의 질의와 위치 $n$ 의 키를 돌려 내적하면 이렇게 된다.

$$
(R_{m\theta}\, q)^\top (R_{n\theta}\, k) = q^\top R_{(n-m)\theta}\, k
$$

$R_{m\theta}$ 는 각도 $m\theta$ 만큼 돌리는 회전 행렬이다. 점수는 질의와 키의 내용, 그리고 두 위치의 차로 정해지고, 문장의 몇 번째인지는 남지 않는다.

![RoPE 로 돌린 질의와 키](/assets/img/posts/language-model-lineage/fig7-rope.svg){: width="860"}
_그림 7. 점선은 돌리기 전 방향이다. 질의 q 와 키 k 를 각자 위치만큼 돌리므로, 두 토큰이 함께 뒤로 밀려도 초록색으로 칠한 사이각은 그대로다._

실제로는 벡터의 성분을 두 개씩 짝지어 짝마다 다른 $\theta$ 로 돌린다. $\theta$ 가 큰 짝은 가까운 거리의 차이를, 작은 짝은 먼 거리의 차이를 구별한다. 2023년의 LLaMA 가 RoPE 를 썼고, 지금의 Llama 와 Qwen 계열도 같다.

학습 때보다 긴 입력을 넣으면 모델이 본 적 없는 위치 차이가 나온다. 위치 번호를 줄여 학습한 범위 안에 넣는 위치 보간(Chen et al., 2023)과 주파수 대역마다 보간을 달리하는 YaRN(Peng et al., 2023)은 짧은 추가 학습으로 쓸 수 있는 길이를 늘린다. 2025년 4월에 나온 Qwen3-8B 는 기본 32,768 토큰이고 YaRN 으로 131,072 토큰까지 쓴다. 모델 카드는 짧은 입력의 성능이 떨어질 수 있으니 필요할 때만 켜라고 적고 있다. 그 뒤로는 처음부터 길게 학습한 모델이 많아져, Qwen3.8-27B 는 기본이 262,144 토큰이다.

### 길이의 제곱

모든 위치가 모든 위치를 보므로 어텐션 점수 행렬은 $n \times n$ 이고, 길이가 두 배면 점수 계산은 네 배다. 헤드 하나, 층 하나의 점수 행렬을 FP16 으로 그대로 저장하면 4,096 토큰에서 34 MB 지만 131,072 토큰에서는 34.4 GB 다. FlashAttention(Dao et al., 2022)은 행렬을 조각으로 나눠 계산해 이 메모리를 쓰지 않지만, 곱셈 횟수는 여전히 $n^2$ 에 비례한다. 계산 방법은 [7장](/posts/llm-inference-basics/) 6절에 있다.

그래서 일부 층을 길이에 비례하는 연산으로 바꾼 하이브리드 모델이 나왔다. 선형 어텐션(linear attention)과 Mamba 같은 상태 공간 모델(state space model)은 RNN 처럼 지나간 토큰을 크기가 정해진 상태에 담지만, 학습할 때 여러 위치를 병렬로 계산할 수 있다. 대신 앞에 나온 내용을 그대로 찾아오는 일에는 어텐션보다 약해서(Yang et al., 2025), 어텐션 층을 사이사이에 섞는다. Qwen3.8-27B 는 네 층 가운데 세 층이 선형 어텐션이고, 그 구조와 KV 캐시 계산은 [실습 1장](/posts/llm-server-design/) 3절에 있다.

* * *

## 7. 세 갈래

원 트랜스포머는 번역용 인코더–디코더였고, 2018년부터 한쪽만 떼어 쓰는 모델이 나오면서 세 갈래가 됐다. 갈래는 각 위치가 어느 위치를 볼 수 있느냐, 곧 어텐션 마스크로 갈린다.

![세 갈래의 어텐션 마스크](/assets/img/posts/language-model-lineage/fig8-attention-masks.svg){: width="860"}
_그림 8. 인코더는 앞뒤를 다 보고, 디코더는 자기와 앞만 본다. 교차 어텐션(cross-attention)에서는 디코더의 각 위치가 입력 전체를 본다. 인코더–디코더의 디코더는 교차 어텐션과 인과 마스크를 건 셀프 어텐션을 함께 쓴다._

### 인코더 전용

BERT(Devlin et al., 2018)는 인코더만 쌓았다. 양방향 어텐션에서는 맞힐 단어가 입력에 보이므로 다음 단어 예측으로 학습할 수 없다. 그래서 입력 토큰의 15 % 를 가리고 원래 토큰을 맞히게 했다. 이것을 마스크 언어 모델(masked language model, MLM)이라 한다. 큰 쪽인 BERT-large 가 24 층 3.4억 파라미터이고, 11 개 자연어 처리 작업에서 당시 최고 기록을 냈다.

양방향으로 만든 벡터는 문장 전체를 보고 판단하는 일에 강하지만 왼쪽부터 이어 쓰는 생성에는 맞지 않는다. 지금 인코더 전용 모델은 주로 문서를 찾아 함께 넣는 RAG 의 임베딩과 재순위에 쓰인다. 임베딩 모델은 문장마다 벡터를 미리 계산해 두고 코사인 유사도로 비교한다. 재순위 모델은 질문과 문서를 한 입력으로 넣어 서로의 토큰을 직접 보게 하고 점수 하나를 낸다. 이 구조를 cross-encoder 라 하며, 더 정확하지만 문서마다 다시 계산해야 하므로 후보를 좁힌 뒤에 쓴다.

bge-m3 는 다국어 BERT 계열 인코더인 XLM-RoBERTa large 의 위치 길이를 8,192 로 늘려 더 학습한 임베딩 모델이고, bge-reranker-v2-m3 는 bge-m3 를 바탕으로 만든 cross-encoder 다. 두 모델을 서버에 띄우는 구성은 [실습 2장](/posts/llm-server-build/) 5절에 있다. 디코더로 만든 것도 있다. Qwen3-Embedding 은 디코더에 글을 한 번 통과시켜 마지막 토큰의 벡터를 쓰고, Qwen3-Reranker 는 질문과 문서를 넣은 뒤 다음 토큰이 yes 와 no 가운데 yes 일 확률을 점수로 쓴다.

### 디코더 전용

GPT(Radford et al., 2018)는 디코더만 쌓았다. 원 디코더에서 교차 어텐션을 빼고 인과 마스크를 건 셀프 어텐션만 남긴 12 층 모델로, 학습 목표는 1절의 다음 단어 예측 그대로다. 인과 마스크 아래에서는 모든 위치가 학습 신호가 된다. 512 토큰짜리 글 하나에서 디코더는 511 곳의 손실을 얻고, 15 % 만 가리는 MLM 은 약 77 곳의 손실을 얻는다. GPT-2(2019)는 거의 같은 구조를 15.6억 파라미터까지 키웠다. GPT-3 가 지시문과 예시만으로 작업을 바꾼 이야기는 [0장](/posts/ai-and-ax/) 2절에 있다.

### 인코더–디코더

원 트랜스포머처럼 인코더가 입력을 양방향으로 읽고, 디코더가 교차 어텐션으로 인코더의 모든 위치를 보며 출력을 만든다. T5(Raffel et al., 2019)는 번역, 요약, 분류를 모두 글을 넣으면 글이 나오는 문제로 바꿔 이 구조 하나로 학습했다. 입력의 일부 구간을 지우고 디코더가 그 구간을 써 내게 하는 방식으로 사전학습했고, 이 논문의 비교에서는 인코더–디코더가 디코더 전용보다 좋았다.

### 생성 모델이 디코더 전용으로 모인 이유

그런데도 Llama, Qwen 같은 지금의 공개 생성 모델은 디코더 전용이다.

- **학습 목표가 생성과 같다** — 사전학습도 생성도 다음 토큰 예측이고, 번역, 요약, 질의응답, 코드 작성이 모두 앞 글에 이어 쓰기로 표현된다
- **학습 신호가 많다** — 위에서 계산한 대로 모든 위치가 예측을 하나씩 낸다
- **구조가 단순하다** — 같은 층과 인과 마스크 하나로 끝나고, 대화가 이어지면 앞부분의 KV 캐시를 그대로 다시 쓴다
- **사전학습만으로 쓰기 좋다** — Wang 등(2022)이 디코더 전용 48억, 인코더–디코더 110억 파라미터 모델을 같은 1,680억 토큰으로 학습해 비교했다. 사전학습만 한 상태에서 처음 보는 작업은 디코더 전용이 가장 잘 풀었다. 여러 작업으로 추가 학습한 뒤에는 MLM 으로 학습한 인코더–디코더가 앞섰다

Local LLM 서버에서도 맡는 일에 따라 갈래가 나뉜다.

| 서버에서 맡는 일 | 갈래 | 예 | 요청 하나의 처리 |
| :--- | :--- | :--- | :--- |
| 답 생성 | 디코더 전용 | Llama, Qwen 계열 | 답 길이만큼 토큰을 하나씩 만들고 KV 캐시가 쌓인다 |
| 임베딩 | 인코더 전용 (대개) | bge-m3 | 입력을 한 번 통과시켜 벡터 하나를 낸다 |
| 재순위 | 인코더 전용 (대개) | bge-reranker-v2-m3 | 질문과 문서를 한 번 통과시켜 점수 하나를 낸다 |

**임베딩과 재순위는 생성 반복이 없어 입력을 한 번 통과하면 끝난다.** KV 캐시가 답 길이만큼 쌓이지 않으므로 메인 생성 모델이 남긴 GPU 메모리에 함께 올려도 자리를 적게 차지한다.

* * *

## 8. 정리

| 질문 | 답 |
| :--- | :--- |
| perplexity 는 무엇인가 | 정답 토큰 확률의 $-\ln$ 평균을 지수로 올린 값이다. 같은 토큰화끼리만 비교한다 |
| n-gram 의 한계는 | 조합 수가 $V^n$ 이라 대부분의 단어열을 본 적이 없고, 창이 짧고, 비슷한 단어끼리 통계를 나누지 못한다 |
| RNN 의 문제는 | 차례로 계산해 학습을 병렬로 돌리기 어렵고, 기울기 소실로 먼 과거를 배우기 어렵다 |
| 어텐션은 무엇을 고쳤나 | 입력을 고정 길이 벡터 하나에 담지 않고 출력 단계마다 모든 위치를 가중합해 가져온다 |
| 트랜스포머가 RNN 을 대신한 이유는 | 어느 두 위치든 한 단계로 닿고, 학습 때 모든 위치를 한 번에 계산해 GPU 에 맞는다 |
| 트랜스포머의 약점은 | 어텐션 계산이 길이의 제곱에 비례한다. 그래서 일부 층을 선형 어텐션으로 바꾼 모델도 나왔다. 위치 정보도 따로 넣어야 하고, 지금은 주로 RoPE 를 쓴다 |
| 생성 모델은 왜 디코더 전용인가 | 학습 목표가 생성과 같고, 모든 위치가 학습 신호를 내고, 구조가 단순하다 |
| 임베딩·재순위 모델은 왜 대개 인코더인가 | 입력 전체를 양방향으로 보고 벡터나 점수 하나만 내면 되는 일이다. bge-m3 와 bge-reranker-v2-m3 는 XLM-RoBERTa 바탕이다 |

## 참고 자료

- C. E. Shannon, "A Mathematical Theory of Communication", *Bell System Technical Journal* 27, 1948 — 영어 근사 글
- C. E. Shannon, "Prediction and Entropy of Printed English", *Bell System Technical Journal* 30, 1951 — 예측 실험과 글자당 엔트로피
- R. Kneser, H. Ney, "Improved Backing-off for M-gram Language Modeling", *ICASSP*, 1995 — Kneser–Ney 평활화
- S. F. Chen, J. Goodman, "An Empirical Study of Smoothing Techniques for Language Modeling", Harvard TR-10-98, 1998 — modified Kneser–Ney
- T. Brants et al., "Large Language Models in Machine Translation", *EMNLP-CoNLL*, 2007 — 2조 토큰 n-gram 모델
- A. Hard et al., "Federated Learning for Mobile Keyboard Prediction", arXiv:1811.03604, 2018 — 자판의 n-gram 모델과 비교
- Y. Bengio et al., "A Neural Probabilistic Language Model", *JMLR* 3, 2003 — 신경망 언어 모델과 perplexity 비교
- T. Mikolov et al., "Efficient Estimation of Word Representations in Vector Space", arXiv:1301.3781, 2013 — word2vec
- J. Pennington et al., "GloVe: Global Vectors for Word Representation", *EMNLP*, 2014 — GloVe
- M. E. Peters et al., "Deep Contextualized Word Representations", *NAACL*, 2018 — ELMo
- T. Mikolov et al., "Recurrent Neural Network Based Language Model", *Interspeech*, 2010 — RNN 언어 모델
- Y. Bengio et al., "Learning Long-Term Dependencies with Gradient Descent is Difficult", *IEEE Trans. Neural Networks* 5(2), 1994 — 기울기 소실
- R. Pascanu et al., "On the Difficulty of Training Recurrent Neural Networks", *ICML*, 2013 — 기울기 자르기
- S. Hochreiter, J. Schmidhuber, "Long Short-Term Memory", *Neural Computation* 9(8), 1997 — LSTM
- F. A. Gers et al., "Learning to Forget: Continual Prediction with LSTM", *Neural Computation* 12(10), 2000 — 망각 게이트
- K. Cho et al., "Learning Phrase Representations using RNN Encoder–Decoder for Statistical Machine Translation", *EMNLP*, 2014 — 인코더–디코더와 GRU
- I. Sutskever et al., "Sequence to Sequence Learning with Neural Networks", *NeurIPS*, 2014 — seq2seq, 모델 하나와 앙상블의 BLEU
- D. Bahdanau et al., "Neural Machine Translation by Jointly Learning to Align and Translate", *ICLR*, 2015 — 어텐션과 길이별 BLEU
- M.-T. Luong et al., "Effective Approaches to Attention-based Neural Machine Translation", *EMNLP*, 2015 — 점수 식과 참고 범위 비교
- A. Vaswani et al., "Attention Is All You Need", *NeurIPS*, 2017 (arXiv:1706.03762) — 경로 길이, 학습 시간, BLEU, 위치 인코딩
- T. Dao et al., "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness", *NeurIPS*, 2022 — 나눠 계산하는 어텐션
- A. Gu, T. Dao, "Mamba: Linear-Time Sequence Modeling with Selective State Spaces", arXiv:2312.00752, 2023 — 상태 공간 모델
- S. Yang, J. Kautz, A. Hatamizadeh, "Gated Delta Networks: Improving Mamba2 with Delta Rule", *ICLR*, 2025 — 선형 어텐션과 하이브리드 구조
- A. Haviv et al., "Transformer Language Models without Positional Encodings Still Learn Positional Information", *Findings of EMNLP*, 2022 — 위치 정보를 넣지 않은 디코더
- J. Su et al., "RoFormer: Enhanced Transformer with Rotary Position Embedding", arXiv:2104.09864, 2021 — RoPE
- H. Touvron et al., "LLaMA: Open and Efficient Foundation Language Models", arXiv:2302.13971, 2023 — RoPE 채택
- S. Chen et al., "Extending Context Window of Large Language Models via Positional Interpolation", arXiv:2306.15595, 2023 — 위치 보간
- B. Peng et al., "YaRN: Efficient Context Window Extension of Large Language Models", arXiv:2309.00071, 2023 — YaRN
- Qwen, Qwen3-8B 와 Qwen3.8-27B 모델 카드, Hugging Face — 기본 문맥 길이와 YaRN 설정, 층 구성
- Y. Zhang et al., "Qwen3 Embedding: Advancing Text Embedding and Reranking Through Foundation Models", arXiv:2506.05176, 2025 — 디코더로 만든 임베딩·재순위 모델
- A. Radford et al., "Improving Language Understanding by Generative Pre-Training", OpenAI, 2018 — GPT
- A. Radford et al., "Language Models are Unsupervised Multitask Learners", OpenAI, 2019 — GPT-2. 파라미터 수는 논문의 1,542M 이 아니라 OpenAI 가 GitHub 저장소에서 바로잡은 1,558M 을 썼다
- J. Devlin et al., "BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding", *NAACL*, 2019 — MLM 과 모델 크기
- J. Chen et al., "BGE M3-Embedding", arXiv:2402.03216, 2024 — bge-m3 의 바탕 모델
- BAAI, bge-m3 와 bge-reranker-v2-m3 모델 카드, Hugging Face — 위치 길이와 재순위 모델의 바탕 모델
- C. Raffel et al., "Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer", *JMLR* 21, 2020 — T5 와 구조 비교
- T. Wang et al., "What Language Model Architecture and Pretraining Objective Work Best for Zero-Shot Generalization?", *ICML*, 2022 — 구조별 제로샷 성능
