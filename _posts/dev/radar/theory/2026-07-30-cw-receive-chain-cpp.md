---
title: "(Radar) 6-1. CW 수신 체인 구현 — IQ 신호에서 속도와 각도 구하기"
description: "CW 레이다의 IQ 신호에서 속도와 방위각을 뽑는 수신 체인을 구현한다 — DC 제거, I/Q 불균형과 이미지, 창과 누설, 세 점 피크 보간, 검출, 켤레곱 위상차, 그리고 합성 신호로 잰 오차까지."
date: 2026-07-30 10:00:00 +0900
slug: 'cw-receive-chain-cpp'
categories: [Dev, Radar]
series: radar
series_order: 6.1
tags: [radar, radar-theory, cw-radar, cpp, python, fft, dsp, doppler, windowing, signal-processing, radar-sensor]
math: true
---

이번에는 CW 레이다의 IQ 신호에서 표적의 속도와 방위각을 뽑는 수신 체인을 코드로 짜 보겠다. 단계는 여섯이다. DC 제거, I/Q 불균형 보정, 윈도잉, 복소 FFT, 검출, 각도 계산이다. 단계마다 왜 필요한지 그림으로 먼저 보고, 식과 코드로 옮긴다.

구현은 C++17이고, 짧게 보일 수 있는 곳에는 Python을 쓴다. 입력은 [부록](#부록-합성-신호-만들기)에서 만든 합성 신호다. 참값을 알고 있으니 단계마다 오차를 바로 잴 수 있다.

* * *

## 1. 입력과 출력

입력은 세 채널의 복소 IQ 신호고, 출력은 프레임마다 나오는 표적 목록이다. 표적 하나는 시선 속도, SNR, 방위각을 갖는다. IQ 신호가 만들어지는 과정은 [5장](/posts/radar-IQ-signal/) 4절에 있다.

24 GHz ISM 대역의 근거리 센서를 가정하고 값은 아래처럼 두었다. 코드는 `<algorithm>`, `<cmath>`, `<complex>`, `<numeric>`, `<vector>`를 쓴다. `cf`는 `std::complex<double>`, `kPi`는 원주율이다.

```cpp
struct Config {
    double fs     = 50000.0;  // ADC 표본화 주파수 [Hz]
    int    n_fft  = 512;      // 프레임 길이 = FFT 길이
    int    hop    = 128;      // 다음 프레임까지 옮겨 갈 샘플 수 (75% 겹침)
    double lambda = 0.0125;   // 24 GHz 파장 [m], 실제로는 c/f_c 로 계산해 넣는다
    double d_ant  = 0.00625;  // 안테나 간격 [m] (= λ/2)
};
```

나머지 값은 여기서 계산된다. 빈(bin)은 FFT 출력의 한 칸을 말한다.

| 값 | 식 | 결과 |
| :--- | :--- | ---: |
| 코히어런트 관측 시간 $T$ | $N_\mathrm{FFT}/f_s$ | 10.24 ms |
| 빈 폭 | $1/T$ | 97.66 Hz |
| 속도 분해능 $\Delta v$ | $\lambda/2T$ (창이 없을 때) | 0.610 m/s |
| 비모호 속도 | $\lambda f_s/4$ | ±156.25 m/s |
| 프레임 간격 | hop$/f_s$ | 2.56 ms |

$\Delta v = \lambda/2T$는 창(5절)을 씌우지 않았을 때의 값이다. Hann 창을 씌우면 봉우리가 넓어지므로, 두 표적을 가르려면 이 값의 두 배쯤 떨어져 있어야 한다.

프레임을 길게 잡으면 속도 분해능이 좋아지지만, 그동안 표적의 속도가 한 빈 넘게 변하면 봉우리가 번진다. 512 샘플이면 약 60 m/s²까지 한 빈 안에 머물고, 1024 샘플이면 이 한계가 15 m/s²로 내려간다.

체인 전체는 이 순서로 돈다.

![단계마다 달라지는 스펙트럼](/assets/img/posts/cw-receive-chain-cpp/fig1-chain-spectra.svg){: width="860"}
_그림 1. 한 프레임의 스펙트럼이 단계마다 달라지는 모습. DC 제거가 가운데 봉우리를, I/Q 보정이 왼쪽 이미지를, 창이 표적 둘레로 퍼진 누설을 없앤다._

```cpp
const Config cfg{};
const Fft  fft(cfg.n_fft);        // 회전 인자 표를 한 번만 만든다 (부록)
const auto w = hann(cfg.n_fft);

remove_dc(x);                     // 3절: 0 Hz 에 쌓인 클러터를 지운다
apply_iq(x, estimate_iq(x));      // 4절: 찌그러진 궤적을 원으로 되돌린다
apply_window(x, w);               // 5절: 잘린 양 끝을 0 으로 만든다
fft(x);                           // 2절: 복소 FFT 한 번이 곧 도플러 스펙트럼
// 이후: magnitude_db, 검출(7절)과 보간(6절), 채널 위상차(8절)
```

DC 제거는 불균형 추정과 창보다 앞에 와야 한다. 이유는 4절과 5절에 있다.

* * *

## 2. FFT와 빈 번호 읽기

체인의 중심은 복소 FFT다. FFT 출력의 뒤쪽 절반은 음의 주파수를 담는다. 길이가 512면 256번부터 511번까지가 멀어지는 표적의 자리다.

![FFT 출력의 배열 순서와 속도 순서](/assets/img/posts/cw-receive-chain-cpp/fig2-bin-order.svg){: width="860"}
_그림 2. 배열에서는 멀어지는 쪽이 뒤에 온다. 빈 번호를 그대로 속도로 바꾸면 멀어지는 표적이 아주 빠르게 다가오는 표적으로 읽힌다._

```python
X = np.fft.fft(x)          # x 는 길이 512 의 복소 배열

def bin_to_hz(b, n, fs):
    return (b - n if b >= n / 2 else b) * fs / n
```

속도는 도플러 식 $f_d = 2v/\lambda$를 뒤집어 구한다. 다가오는 쪽이 양수다.

$$
v = \frac{f_d\,\lambda}{2}
$$

C++ FFT 구현은 [부록](#부록-c-구현)에 두었다. 프레임마다 같은 길이의 FFT를 되풀이하므로 회전 인자(twiddle factor)와 비트 역순 표는 한 번만 계산해 두고 다시 쓴다.

* * *

## 3. DC·클러터 제거

CW는 거리를 가르지 못하므로 벽, 삼각대, 바닥에서 오는 반사와 송신 누설이 모두 0 Hz에 쌓인다. 0 Hz 성분을 DC라 부르고, 움직이지 않는 물체에서 오는 반사를 정지 클러터(clutter)라 한다.

DC가 섞였는지는 I–Q 평면에 궤적을 그려 보면 바로 보인다. 표적이 하나면 신호는 복소 정현파 하나이고 궤적은 원점을 도는 원이다. 여기에 상수가 더해지면 원의 중심이 밀린다.

![I–Q 궤적으로 보는 결함 두 가지](/assets/img/posts/cw-receive-chain-cpp/fig3-iq-trajectory.svg){: width="860"}
_그림 3. 표적이 하나일 때의 I–Q 궤적. 중심이 밀렸으면 DC가 남은 것이고, 찌그러졌으면 I/Q 불균형이 남은 것이다. 점선은 결함이 없을 때의 원이고, 불균형은 알아보기 쉽게 키워 그렸다._

밀린 만큼, 곧 프레임의 평균을 빼면 된다.

```cpp
inline void remove_dc(std::vector<cf>& x) {
    const cf mean = std::accumulate(x.begin(), x.end(), cf{}) / double(x.size());
    for (auto& s : x) s -= mean;
}
```

평균을 빼면 느린 표적도 함께 깎인다. 표적 하나를 넣고 Hann 창을 씌워, 가장 높은 빈이 DC 제거 전후로 얼마나 달라지는지와 제거한 뒤 읽히는 속도를 재면 이렇다.

| 표적 속도 | 빈 위치 | 손실 | 읽히는 속도 |
| ---: | ---: | ---: | ---: |
| 0.10 m/s | 0.16 | −16.6 dB | 0.64 m/s |
| 0.20 m/s | 0.33 | −9.2 dB | 0.60 m/s |
| 0.30 m/s | 0.49 | −4.3 dB | 0.58 m/s |
| 0.50 m/s | 0.82 | −1.0 dB | 0.58 m/s |
| 0.61 m/s | 1.00 | 0.0 dB | 0.61 m/s |
| 1.20 m/s | 1.97 | 0.0 dB | 1.19 m/s |

손실보다 속도가 더 문제다. 0.5 m/s 이하의 표적은 실제 속도와 상관없이 0.6 m/s 근처로 읽힌다. 0번 빈이 지워지면서 봉우리가 옆 빈으로 옮겨 가기 때문이다. Hann을 쓰면 표적 하나가 봉우리 양옆으로 두 빈씩 걸치므로 **믿을 수 있는 속도는 두 빈, 약 1.2 m/s부터다.** 7절의 검출기는 0 Hz 양옆 두 빈까지 버리므로 1.5 m/s부터 보고한다.

아날로그 고역통과 필터(HPF)가 있으면 그 코너 주파수가 먼저 한계가 된다. 코너가 300 Hz면 최소 측정 속도가 1.875 m/s이고, 거기서 잘린 신호는 디지털에서 되살릴 수 없다.

> **0 Hz 근처에는 가짜 봉우리가 남는다.** 평균을 빼면 상수 클러터는 모두 사라진다. 그런데 강한 표적이 빈 사이에 있으면 그 표적의 프레임 평균도 0이 아니어서 클러터와 함께 빠진다. 이때 더 빠진 상수가 창을 씌운 뒤 0 Hz에 봉우리로 남는다. 9절의 신호에서는 가장 센 표적보다 49 dB쯤 낮은 봉우리가 생기고, 클러터의 크기를 바꿔도 이 값은 그대로다. 실제 장비에서는 흔들리는 클러터까지 여기에 겹친다. 그래서 검출할 때 0 Hz 양옆 두 빈은 보지 않는다.
{: .prompt-warning }

* * *

## 4. I/Q 불균형 보정

궤적의 중심이 원점으로 왔는데도 찌그러져 있다면 I와 Q의 이득이 다르거나, 두 채널의 위상 차이가 정확히 90°가 아닌 것이다. 이때 $-f_d$에 이미지(image)라 부르는 가짜 봉우리가 생긴다. 같은 빠르기로 반대쪽으로 움직이는 표적의 자리라서 값만 보고는 걸러낼 수 없다.

![불균형이 이미지를 만드는 원리](/assets/img/posts/cw-receive-chain-cpp/fig4-imbalance-mechanism.svg){: width="860"}
_그림 4. 타원은 서로 반대 방향으로 도는 두 원의 합이다. 역방향으로 도는 작은 원이 스펙트럼 반대쪽에 이미지로 나타난다._

이미지가 반대쪽에 생기는 이유는 타원을 두 원으로 나눠 보면 알 수 있다. 반축이 $a$, $b$인 타원은 다음과 같이 분해된다.

$$
a\cos\theta + jb\sin\theta = \underbrace{\frac{a+b}{2}e^{j\theta}}_{\text{정방향}} + \underbrace{\frac{a-b}{2}e^{-j\theta}}_{\text{역방향}}
$$

$a = b$면 둘째 항이 0이라 원 하나만 남는다. $a \ne b$면 반대로 도는 작은 원이 생기고, 이 성분이 $-f_d$에 나타난다. 이득이 같아도 위상이 어긋나면 궤적은 비스듬히 기운 타원이 되고, 두 원으로 나뉘는 것은 같다.

보정하려면 어긋난 양부터 알아야 한다. I를 기준으로 삼고, Q 채널의 이득이 $g$배이고 위상이 $\psi$만큼 어긋났다고 두자.

$$
I = \cos\theta, \qquad Q = g\sin(\theta + \psi) = g\,(\sin\theta\cos\psi + \cos\theta\sin\psi)
$$

표적이 여러 바퀴 도는 동안 평균을 내면 $E[I^2] = 1/2$, $E[Q^2] = g^2/2$, $E[IQ] = (g\sin\psi)/2$다. 세 값에서 $g$와 $\sin\psi$가 나오고, 원래의 $\sin\theta$는 $(Q/g - I\sin\psi)/\cos\psi$로 되찾는다. 코드의 `gain`이 $1/g$다.

```cpp
struct IqGain {
    double gain    = 1.0;   // Q 에 곱할 보정 이득 = rms(I) / rms(Q)
    double sin_psi = 0.0;   // 직교 오차 sin ψ
};

inline IqGain estimate_iq(const std::vector<cf>& x) {
    double pii = 0, pqq = 0, piq = 0;
    for (const auto& s : x) {
        pii += s.real() * s.real();
        pqq += s.imag() * s.imag();
        piq += s.real() * s.imag();
    }
    const double n = double(x.size());
    pii /= n; pqq /= n; piq /= n;

    IqGain k;
    if (pqq > 0 && pii > 0) {
        k.gain    = std::sqrt(pii / pqq);
        k.sin_psi = std::clamp(piq / std::sqrt(pii * pqq), -0.9, 0.9);
    }
    return k;
}

inline void apply_iq(std::vector<cf>& x, const IqGain& k) {
    const double norm = std::sqrt(1.0 - k.sin_psi * k.sin_psi);   // cos ψ, 위에서 ±0.9 로 막았다
    for (auto& s : x)
        s = cf{ s.real(), (s.imag() * k.gain - k.sin_psi * s.real()) / norm };
}
```

이 추정은 DC를 제거한 뒤에 해야 한다. DC가 남아 있으면 $E[I^2]$와 $E[IQ]$를 표적이 아니라 클러터가 정한다.

9절의 신호로 보정 전후의 SNR을 재 보았다. 67 m/s의 표적 A와 8 dB 약한 45 m/s의 표적 B가 있고, 불균형은 이득 0.5 dB, 위상 3°다.

| 항목 | 보정 없음 | 보정 적용 |
| :--- | ---: | ---: |
| 표적 A (+67 m/s) | 57.2 dB | 57.2 dB |
| 이미지 (−67 m/s) | 29.3 dB | 검출 안 됨 |
| 이미지 (−45 m/s) | 19.5 dB | 검출 안 됨 |

보정하지 않으면 표적과 이미지의 차이가 $57.2 - 29.3 = 27.9$ dB다. 이득 0.5 dB, 위상 3°에서 계산한 이미지 억압비는 28.1 dB이고(식은 [6장](/posts/cw-fmcw-pw-radar/) 2절에 있다), 남는 차이는 잡음 때문이다. 위 분해식으로 보면 작은 원의 반지름이 큰 원의 4%다.

> **이 추정은 $+f$와 $-f$에 진짜 신호가 함께 있으면 틀린다.** 제자리에서 진동하거나 도는 물체가 그렇다. 추정기는 둘 중 약한 쪽을 이미지로 여겨 지워 버린다. 표적이 없는 프레임에서는 추정값이 잡음을 따라 흔들린다. 그래서 실제 장비에서는 기준 신호를 넣어 한 번 잰 값을 상수로 두고, 온도가 크게 바뀔 때만 다시 잰다.
{: .prompt-warning }

* * *

## 5. 윈도잉

FFT는 잘라 낸 512 샘플이 끝없이 되풀이된다고 본다. 프레임 양 끝의 값이 맞지 않으면 이음매에서 신호가 끊기고, 이 끊김이 스펙트럼 전체로 퍼진다. 이것을 누설(leakage)이라 한다. 양 끝을 0으로 눌러 주는 창을 곱하면 이음매가 이어진다. 아무것도 곱하지 않은 상태는 직사각 창이라 부른다.

주파수가 하나뿐인 신호를 톤(tone)이라 한다. 톤의 스펙트럼에서 가운데 봉우리를 메인로브(mainlobe, 주엽), 그 둘레로 이어지는 작은 봉우리들을 사이드로브(sidelobe, 부엽)라 한다. 누설은 이 사이드로브로 나타난다.

![창이 필요한 이유](/assets/img/posts/cw-receive-chain-cpp/fig5-window-leakage.svg){: width="860"}
_그림 5. 왼쪽은 프레임이 되풀이될 때의 이음매, 오른쪽은 강한 표적 옆에 약한 표적이 있을 때의 스펙트럼이다. 직사각 창에서는 강한 표적의 누설이 약한 표적을 덮고, Hann 창에서는 약한 표적이 따로 선다._

```cpp
inline std::vector<double> hann(size_t n) {
    std::vector<double> w(n);
    for (size_t i = 0; i < n; ++i)
        w[i] = 0.5 - 0.5 * std::cos(2.0 * kPi * double(i) / double(n));
    return w;
}

inline void apply_window(std::vector<cf>& x, const std::vector<double>& w) {
    const double cg = std::accumulate(w.begin(), w.end(), 0.0) / double(w.size());
    for (size_t i = 0; i < x.size(); ++i) x[i] *= w[i] / cg;
}
```

분모를 $N$으로 둔 것이 주기형 Hann이다. 이렇게 하면 창의 DFT가 정확히 세 빈에만 남아 6절의 보간식이 그대로 성립한다. $N-1$로 나누는 대칭형은 필터 설계에 쓰는 것인데, 512점에서는 둘의 차이가 거의 없다. NumPy의 `np.hanning`이 대칭형이라 주기형은 `np.hanning(N + 1)[:-1]`로 만든다. `cg`로 나누는 것은 진폭 보정이다. Hann의 평균이 0.5라서 그냥 곱하면 진폭이 6 dB 낮아진다.

효과는 다음과 같다. 67 m/s 표적 옆에 40 dB 약한 표적을 두고 약한 표적의 빈을 읽었다. 두 성분은 벡터로 더해지므로 상대 위상을 한 바퀴 돌려 읽히는 범위를 적었다.

| 두 표적의 간격 | 직사각 창 | Hann 창 |
| ---: | ---: | ---: |
| 3 빈 | −25.1 ~ −22.6 dB | −51.0 ~ −35.6 dB |
| 6 빈 | −32.3 ~ −27.4 dB | −41.1 ~ −39.5 dB |
| 12 빈 | −42.1 ~ −31.6 dB | −40.4 ~ −40.2 dB |

직사각 창에서 읽히는 값은 약한 표적이 아니라 강한 표적의 누설이다. 12 빈을 떨어뜨려도 누설이 −35 dB라서 −40 dB 표적보다 크다. Hann은 6 빈부터 참값을 1.5 dB 안에서 읽는다. 3 빈에서는 Hann의 사이드로브가 −43 dB로 남아 약한 표적과 크기가 비슷하므로 여전히 믿을 수 없다.

창을 씌우면 두 가지가 나빠진다. 잡음이 들어오는 폭(등가잡음대역폭)이 1.5 빈으로 넓어져 SNR이 1.76 dB 줄고, 메인로브가 넓어져 가까운 두 표적을 가르기 어려워진다. 표적이 빈 사이에 있을 때 봉우리가 낮아지는 스캘롭 손실은 오히려 작아진다. 직사각 창은 최대 3.92 dB, Hann은 최대 1.42 dB다.

**DC 제거는 창보다 먼저 한다.** Hann을 먼저 걸면 DC가 −1, 0, 1번 세 빈으로 퍼지고, 그 뒤에 평균을 빼면 가운데 빈만 지워져 양옆에 6 dB 낮은 봉우리 둘이 남는다.

* * *

## 6. 피크 보간

분해능은 두 표적을 가르는 능력이고, 정밀도는 하나의 위치를 짚는 능력이다. 표적이 하나면 봉우리와 양옆 빈의 크기를 비교해 빈 폭보다 훨씬 잘게 읽을 수 있다. 가장 간단한 방법은 세 빈에 포물선을 맞추고 꼭짓점을 읽는 것이다.

```python
k = np.argmax(db)
d = 0.5*(db[k-1] - db[k+1]) / (db[k-1] - 2*db[k] + db[k+1])
peak_bin = k + d
```

![포물선 보간과 오차](/assets/img/posts/cw-receive-chain-cpp/fig6-interpolation.svg){: width="860"}
_그림 6. 왼쪽은 세 빈에 맞춘 포물선이고, 오른쪽은 표적이 빈 사이 어디에 있느냐에 따른 오차다. 식을 바꾸면 남는 오차가 사라진다._

선형 진폭이 아니라 dB 값에 맞춰야 한다. Hann 창의 메인로브는 dB로 그렸을 때 포물선에 가깝다. 선형 진폭에 맞추면 최대 오차가 0.053 빈으로 세 배가 된다.

복소값을 그대로 쓰는 Jacobsen 추정기도 자주 쓴다. $X_k$는 봉우리가 있는 $k$번 빈의 복소값이고, $\delta$는 참 위치가 거기서 벗어난 양이다.

$$
\delta = -\,\mathrm{Re}\!\left[\frac{X_{k+1} - X_{k-1}}{2X_k - X_{k-1} - X_{k+1}}\right]
$$

톤 하나를 빈 중심에서 −0.5 빈부터 +0.5 빈까지 밀면서 잰 최대 오차는 이렇다.

| 창 + 추정기 | 최대 오차 |
| :--- | ---: |
| Hann + 포물선(dB) | 0.016 빈 |
| Hann + 포물선(선형 진폭) | 0.053 빈 |
| 직사각 + 포물선(dB) | 0.167 빈 |
| Hann + Jacobsen | 0.250 빈 |
| Hann + Jacobsen × 2 | 0.000 빈 |
| Hann + Grandke | 0.000 빈 |

Jacobsen 추정기는 직사각 창에서 유도한 식이라 Hann에 그대로 쓰면 참값의 절반이 나온다. 비율이 일정하므로 2를 곱하면 된다. Grandke는 큰 쪽 이웃과의 크기 비 $\alpha = \lvert X_{k+1}\rvert / \lvert X_k\rvert$에서 $\delta = (2\alpha-1)/(\alpha+1)$을 구한다. 왼쪽 이웃이 크면 $k-1$을 기준으로 같은 식을 쓴다.

dB 포물선에 남는 오차 0.016 빈은 속도로 1 cm/s다. FFT 뒤의 SNR이 30 dB 아래면 잡음이 더 커서 어느 식을 써도 비슷하고, 40 dB를 넘으면 이 편향이 남은 오차의 대부분이 된다. 그때는 표의 아래 두 식으로 바꾼다.

* * *

## 7. 검출

검출은 두 단계로 나눈다. 믹서와 증폭기의 1/f 잡음은 0 Hz에 가까울수록 커지는데, 그 평균 모양은 프레임마다 같다. 그래서 표적이 없을 때 미리 재 둔 바닥으로 나눠 스펙트럼을 평평하게 만든다. 그다음 평평해진 스펙트럼에 적응 문턱을 건다. 아래 코드는 두 번째 단계만 담았다.

적응 문턱은 검사할 빈(검사 셀)마다 둘레의 빈(참조 셀)에서 잡음 전력을 재고, 그보다 일정한 만큼 높은 봉우리만 표적으로 본다. 참조 셀의 평균을 쓰는 이 방식을 CA-CFAR(cell-averaging constant false alarm rate)라 한다.

![참조 셀과 문턱](/assets/img/posts/cw-receive-chain-cpp/fig7-cfar-cells.svg){: width="860"}
_그림 7. 문턱은 참조 셀의 평균보다 일정한 만큼 위에 놓인다. 모든 빈에 되풀이하면 표적 둘만 문턱을 넘는다. 강한 표적이 참조 셀에 들어오는 자리에서는 문턱이 함께 솟는다._

```cpp
struct Detection {
    double bin;        // 보간된 실수 빈 위치
    double velocity;   // [m/s]
    double snr_db;     // 참조 셀 평균 전력 대비
};

// db       : magnitude_db() 출력, 길이 n
// dc_guard : 0 Hz 양옆으로 버리는 빈 수 (Hann 이면 2)
// guard    : 한쪽 보호 셀 수, ref : 한쪽 참조 셀 수
std::vector<Detection> detect(const std::vector<double>& db, const Config& cfg,
                              int dc_guard, int guard, int ref, double threshold_db) {
    std::vector<Detection> out;
    const int n = int(db.size());

    for (int k = 0; k < n; ++k) {
        if (std::min(k, n - k) <= dc_guard) continue;         // 0 Hz 주변은 보지 않는다
        const int km = (k - 1 + n) % n, kp = (k + 1) % n;
        if (!(db[k] > db[km] && db[k] >= db[kp])) continue;   // 국소 최대만

        double sum = 0;
        for (int j = guard + 1; j <= guard + ref; ++j)        // 보호 셀은 건너뛴다
            sum += std::pow(10.0, db[(k - j + n) % n] / 10.0)
                 + std::pow(10.0, db[(k + j) % n] / 10.0);
        const double floor_db = 10.0 * std::log10(sum / (2 * ref));   // 선형 전력 평균
        if (db[k] - floor_db < threshold_db) continue;

        const double denom = db[km] - 2 * db[k] + db[kp];     // 6절 포물선 보간
        const double delta = (std::abs(denom) < 1e-12) ? 0.0
                                                       : 0.5 * (db[km] - db[kp]) / denom;
        const double bin = k + delta;
        const double hz  = (bin >= n / 2.0 ? bin - n : bin) * cfg.fs / n;   // 2절 빈 매핑
        out.push_back({ bin, hz * cfg.lambda / 2.0, db[k] - floor_db });
    }
    return out;
}
```

표적의 메인로브가 참조 셀에 섞이면 문턱이 함께 올라가 표적을 스스로 지운다. 그래서 검사 셀 바로 옆의 몇 빈은 보호 셀로 두고 평균에서 뺀다. Hann의 메인로브가 양옆으로 두 빈씩이고 그 바깥에 사이드로브가 있으므로 여기서는 한쪽에 4개를 두었다. 반대로 강한 표적 옆에 있는 약한 표적은 문턱이 솟아 놓칠 수 있다.

복소 스펙트럼은 원형이라 인덱스를 `% n`으로 순환시킨다. 0번 빈의 왼쪽은 511번, 곧 −1번 빈(−0.61 m/s)이다. 양의 최고 속도인 255번과 음의 최고 속도인 256번도 서로 이웃이다.

> **참조 셀은 dB가 아니라 선형 전력으로 평균한다.** dB로 평균하면 잡음 바닥이 2.5 dB 낮게 잡혀 오경보가 늘어난다. 참조 셀 32개(한쪽 16개)와 문턱 12 dB로 잡음만 넣고 세어 보면 오검출이 프레임당 0.006개에서 0.4개로 뛴다. 문턱을 오경보 확률에서 정하는 식은 [3장](/posts/radar-range-degradation/) 2절에 있다. 그 식은 참조 셀의 잡음이 서로 독립일 때 맞는다. Hann을 씌우면 이웃한 빈의 잡음이 서로 닮아, 32개를 평균해도 독립인 셀 17개를 평균한 것과 비슷하다. 식의 셀 수에는 17을 넣는다.
{: .prompt-warning }

* * *

## 8. 각도 계산

표적이 정면에서 벗어나 있으면 파가 한쪽 안테나에 먼저 닿는다. 그 차이가 채널 사이의 위상차로 나타나고, 위상차를 재면 각도를 거꾸로 구할 수 있다.

![도래각과 위상차](/assets/img/posts/cw-receive-chain-cpp/fig8-arrival-angle.svg){: width="860"}
_그림 8. 표적이 1번 쪽에 있으면 파가 0번까지 $d\sin\theta$만큼 더 간다. 그만큼 1번의 위상이 앞선다._

기준 채널을 0번, 거기서 $d$만큼 떨어진 채널을 1번이라 하자. 표적이 1번 쪽에 있으면 파가 1번에 먼저 닿으므로 1번의 위상이 $\Delta\phi$만큼 앞선다. $\theta$는 정면에서 1번 쪽으로 벗어난 각도를 양수로 센다.

$$
\Delta\phi = \frac{2\pi d\sin\theta}{\lambda} \quad\Longrightarrow\quad \theta = \arcsin\!\left(\frac{\Delta\phi\,\lambda}{2\pi d}\right)
$$

코드에서 $\Delta\phi$는 `phase_diff(ch1, ch0)`이다. 두 인자를 바꾸면 각도의 부호가 뒤집힌다.

```cpp
inline double phase_diff(cf a, cf b) { return std::arg(a * std::conj(b)); }

inline double aoa_rad(double dphi, double lambda, double d) {
    return std::asin(std::clamp(dphi * lambda / (2.0 * kPi * d), -1.0, 1.0));
}
```

**위상차는 `arg(a) - arg(b)`로 빼지 않고 켤레곱 $a\overline{b}$에서 구한다.** 두 위상은 각각 $(-\pi, \pi]$ 안에서만 표현되므로, 그 경계를 사이에 두고 갈리면 뺀 값이 $2\pi$만큼 틀어진다. 켤레곱을 먼저 하고 `arg`를 한 번만 취하면 위상이 저절로 접힌다.

![위상차는 켤레곱으로](/assets/img/posts/cw-receive-chain-cpp/fig9-phase-wrap.svg){: width="860"}
_그림 9. 두 위상이 ±180° 경계의 양쪽에 있으면 뺄셈은 −20°를 +340°로 만든다. 켤레곱에는 이 문제가 없다._

각도가 가끔씩만 튄다면 뺄셈을 쓰고 있을 가능성이 높다. 표적의 절대 위상은 거리와 산란 상태에 따라 고르게 퍼져 있어서, 뺄셈이 틀어질 확률은 $\lvert\Delta\phi\rvert / 2\pi$다. 정면에서는 0이고 옆으로 벗어날수록 자주 일어난다. 안테나 간격이 $\lambda/2$면 틀어진 값은 `clamp`에 걸려 ±90°로 튀므로 각도 이력에서 바로 눈에 띈다.

`clamp`는 잡음이나 보정 오차로 `asin`의 인자가 1을 넘을 때를 막는다. 막지 않으면 NaN이 나와 뒤의 계산으로 퍼진다.

### 세 채널은 같은 빈에서 뽑는다

기준 채널에서 찾은 빈 번호를 세 채널에 똑같이 쓴다. 피크가 빈 사이에 있으면 정수 빈의 위상이 돌아가 있지만, 도는 양이 세 채널에서 같아 위상차에서는 지워진다.

Hann을 씌운 신호는 피크 둘레에서 이웃한 빈의 위상이 180° 뒤집혀 있다. 그래서 채널마다 따로 피크를 찾으면 안 된다. 두 채널이 이웃한 빈을 하나씩 고르면 위상차가 180° 틀어진다. 이웃 빈과 선형 보간해서도 안 된다. 피크가 두 빈의 한가운데 있으면 더한 값이 0이 된다. 부호를 맞춰 더하더라도 SNR 이득은 많아야 0.8 dB라서 정수 빈 값을 그대로 쓴다.

### 캘리브레이션

각도 오차에는 SNR이 오르면 줄어드는 잡음과, 줄어들지 않는 채널 간 고정 위상차가 있다. 뒤쪽은 케이블과 소자 차이에서 생기고 온도에 따라 변하므로, 방위를 아는 기준 표적으로 재서 뺀다.

```cpp
// 오프셋을 뺀 뒤에도 [−π, π] 로 접어야 한다
inline double calibrated_diff(cf a, cf b, double offset) {
    return std::remainder(phase_diff(a, b) - offset, 2.0 * kPi);
}
```

측정을 시작할 때와 한 시간 뒤의 오프셋을 함께 적어 두면 각도 오차를 온도 조건과 묶어 말할 수 있다.

세 채널을 'ㄴ' 자로 놓고 스핀축까지 구하는 방법은 [3채널 레이다 센서로 스핀축 계산하기](/posts/cpp-3-channel-radar-sensor-spin-axis-calculation/)에 있다.

* * *

## 9. 전체 실행 결과

프레임 하나에 표적 A(67 m/s, 방위 +6°)와 A보다 8 dB 약한 표적 B(45 m/s, 방위 −4°)를 넣었다. 여기에 송신 누설과 정지 클러터를 DC로 더하고, 이득 0.5 dB와 위상 3°의 불균형을 주입한 뒤 체인을 돌렸다.

```cpp
// ch : 채널별 IQ 프레임, ch[0] 이 기준.  offset : 8절의 채널 간 고정 위상차 [rad]
std::vector<std::vector<cf>> X;
for (auto x : ch) {
    remove_dc(x);
    apply_iq(x, estimate_iq(x));
    apply_window(x, w);
    fft(x);
    X.push_back(x);
}
for (const auto& t : detect(magnitude_db(X[0]), cfg, 2, 4, 16, 12.0)) {
    const int    k  = int(std::lround(t.bin)) % cfg.n_fft;                // 기준 채널의 빈
    const double az = aoa_rad(calibrated_diff(X[1][k], X[0][k], offset),
                              cfg.lambda, cfg.d_ant);
    // t.velocity, t.snr_db, az 가 표적 하나의 출력이다
}
```

검출은 0 Hz 양옆 2 빈을 버리고, 보호 셀은 한쪽 4개, 참조 셀은 한쪽 16개, 문턱은 12 dB로 했다. 합성 신호에는 채널 오프셋이 없으므로 `offset`은 0이다.

| 표적 | 참 속도 | 추정 속도 | 오차 | SNR | 추정 방위각 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| A | 67.00 m/s | 66.990 m/s | −10 mm/s | 57.2 dB | 5.93° (참 6.0°) |
| B | 45.00 m/s | 44.989 m/s | −11 mm/s | 49.1 dB | −3.89° (참 −4.0°) |

두 표적의 속도 오차가 거의 같다. SNR이 8 dB 차이 나므로 잡음 때문이라면 오차의 크기도 달라야 한다. 이 오차는 6절에서 본 포물선 보간의 편향이다. 잡음을 줄여도 없어지지 않고, Jacobsen × 2나 Grandke로 바꾸면 1~2 mm/s로 줄어든다. 각도는 잡음 때문에 프레임마다 표적 A가 0.04°, B가 0.08°쯤 흔들린다.

**속도는 $\lambda$에 비례하므로 반송파 주파수를 잘못 넣으면 눈금 전체가 어긋난다.** 위 코드는 $\lambda$를 12.5 mm로 반올림했다. 반송파가 정확히 24 GHz라면 0.07%, 67 m/s에서 46 mm/s 차이다. ISM 대역 가운데인 24.125 GHz라면 0.6%로, 0.4 m/s까지 벌어진다. 보간식을 바꾸기 전에 발진 주파수부터 확인한다.

* * *

## 10. 정리

1. I–Q 궤적의 중심이 밀렸으면 DC가, 찌그러졌으면 I/Q 불균형이 남은 것이다
2. DC 제거는 불균형 추정과 창보다 먼저 한다. 제거한 뒤에는 두 빈(1.2 m/s)보다 느린 속도를 믿지 않는다
3. 불균형의 이미지는 $-f_d$에 생긴다. 보정 상수는 기준 신호로 한 번 재서 쓴다
4. 창을 바꾸면 보간식도 바꾼다. Hann에는 dB 포물선이나 Jacobsen × 2를 쓴다
5. 위상차는 세 채널의 같은 빈에서 켤레곱으로 구한다

합성 신호에는 실제 믹서의 1/f 잡음도, 흔들리는 클러터도, 온도에 따라 변하는 채널 오프셋도 없다. 잡음 바닥, 불균형 상수, 채널 간 위상 오프셋은 장비에서 직접 재야 한다.

* * *

## 부록: C++ 구현

FFT는 기수-2 Cooley-Tukey다. 회전 인자와 비트 역순 인덱스를 미리 계산해 두고 프레임마다 다시 쓴다. 길이는 2의 거듭제곱이어야 한다.

```cpp
using cf = std::complex<double>;
constexpr double kPi = 3.14159265358979323846;

class Fft {
public:
    explicit Fft(size_t n) : n_(n), rev_(n), tw_(n / 2) {
        size_t bits = 0;
        while ((size_t{1} << bits) < n) ++bits;
        for (size_t i = 0; i < n; ++i) {
            size_t r = 0;
            for (size_t b = 0; b < bits; ++b)
                if (i & (size_t{1} << b)) r |= size_t{1} << (bits - 1 - b);
            rev_[i] = r;
        }
        for (size_t k = 0; k < n / 2; ++k)
            tw_[k] = std::polar(1.0, -2.0 * kPi * double(k) / double(n));
    }

    void operator()(std::vector<cf>& x) const {
        for (size_t i = 0; i < n_; ++i)
            if (i < rev_[i]) std::swap(x[i], x[rev_[i]]);
        for (size_t len = 2; len <= n_; len <<= 1) {
            const size_t half = len / 2, step = n_ / len;
            for (size_t i = 0; i < n_; i += len)
                for (size_t k = 0; k < half; ++k) {
                    const cf u = x[i + k];
                    const cf t = tw_[k * step] * x[i + k + half];
                    x[i + k]        = u + t;
                    x[i + k + half] = u - t;
                }
        }
    }

private:
    size_t n_;
    std::vector<size_t> rev_;
    std::vector<cf> tw_;
};
```

`M_PI`는 표준이 아니라서 `kPi`를 직접 정의했다. Visual Studio에서는 `_USE_MATH_DEFINES`를 먼저 정의해야 `M_PI`를 쓸 수 있다.

스펙트럼은 길이로 나눈 뒤 dB로 바꾼다. 창의 진폭 보정은 `apply_window`에서 끝났으므로, 진폭이 1인 표적이 빈 중심에 있으면 0 dB로 나온다.

```cpp
inline std::vector<double> magnitude_db(const std::vector<cf>& X) {
    std::vector<double> m(X.size());
    for (size_t i = 0; i < X.size(); ++i)
        m[i] = 20.0 * std::log10(std::max(std::abs(X[i]) / double(X.size()), 1e-20));
    return m;
}
```

* * *

## 부록: 합성 신호 만들기

본문의 표를 직접 재현하려면 참값을 아는 입력 신호가 있어야 한다.

```python
import numpy as np

FS, N, LAM, D = 50_000.0, 512, 0.0125, 0.00625
n = np.arange(N)

def synth(targets, gain_db=0.5, psi_deg=3.0, dc=30.0, noise=0.028, ch=0, seed=0):
    """targets: [(속도[m/s], 진폭, 방위각[deg]), ...],  ch: 채널 번호 (0 이 기준)"""
    rng = np.random.default_rng(seed)
    x = np.zeros(N, dtype=complex)
    for v, amp, az in targets:
        fd   = 2 * v / LAM                                        # 도플러
        dphi = ch * 2 * np.pi * D * np.sin(np.deg2rad(az)) / LAM   # 채널 간 위상차
        x += amp * np.exp(1j * (2 * np.pi * fd * n / FS + dphi))

    x += dc                                                        # 송신 누설 + 정지 클러터
    x += noise * (rng.normal(size=N) + 1j * rng.normal(size=N)) / np.sqrt(2)

    g, psi = 10 ** (gain_db / 20), np.deg2rad(psi_deg)             # I/Q 불균형 주입
    i0, q0 = x.real, x.imag
    return i0 + 1j * g * (q0 * np.cos(psi) + i0 * np.sin(psi))

# 9절의 프레임: 표적 A 67 m/s, +6° / 표적 B 45 m/s, -4° (A 보다 8 dB 약하게)
targets = [(67.0, 1.0, 6.0), (45.0, 10 ** (-8 / 20), -4.0)]
chans   = [synth(targets, ch=c, seed=7 + c) for c in range(3)]   # 채널마다 다른 잡음
```

채널마다 seed를 다르게 주는 것이 중요하다. 같은 seed를 쓰면 세 채널의 잡음이 똑같아져 위상차에서 대부분 지워지고, 각도 오차가 실제보다 작게 나온다.

불균형을 넣는 식 $q = g\,(q_0\cos\psi + i_0\sin\psi)$는 4절 보정식의 역이다. `estimate_iq`가 $1/g$와 $\sin\psi$를 되찾고 `apply_iq`가 $q_0$를 복원하므로, 보정이 제대로 되는지 참값과 비교해 볼 수 있다.

3절의 DC 제거 표는 표적 하나만 넣고 `dc=0`, `noise=0`, `gain_db=0`, `psi_deg=0`으로 두면 나온다. 5절의 누설 표도 잡음과 DC, 불균형 없이 강한 표적을 67 m/s(109.77번 빈), 약한 표적을 3·6·12 빈 위에 놓고 상대 위상을 0°부터 360°까지 돌린 최솟값과 최댓값이다.

* * *

## 참고 자료

- M. A. Richards, *Fundamentals of Radar Signal Processing*, McGraw-Hill — 검출 이론과 CFAR
- F. J. Harris, "On the Use of Windows for Harmonic Analysis with the Discrete Fourier Transform," *Proc. IEEE*, 1978 — 창 함수의 코히어런트 이득, 스캘롭 손실, 사이드로브 정리
- E. Jacobsen, P. Kootsookos, "Fast, Accurate Frequency Estimators," *IEEE Signal Processing Magazine*, 2007 — 세 점 보간 추정기
- T. Grandke, "Interpolation Algorithms for Discrete Fourier Transforms of Weighted Signals," *IEEE Trans. Instrumentation and Measurement*, 1983 — Hann 창에 맞춘 보간식
- B.-K. Park et al., "Arctangent Demodulation With DC Offset Compensation in Quadrature Doppler Radar Receiver Systems," *IEEE Trans. MTT*, 2007 — I/Q 불균형과 DC 오프셋 보상
