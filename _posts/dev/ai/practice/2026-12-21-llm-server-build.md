---
title: "(AI 실습) 2. Local LLM 서버 설치 — RHEL, 드라이버, Podman, vLLM 등록, 벤치마크"
description: "RHEL 서버에 Local LLM 서비스를 설치하는 과정을 순서대로 정리한다 — 단계마다 확인할 명령, BIOS 와 디스크 설정, NVIDIA 드라이버, Podman 과 CDI, 분리망으로 모델과 이미지를 옮기는 방법, Quadlet 으로 vLLM 을 서비스로 등록하는 설정과 옵션을 정한 이유, 임베딩·재순위 모델과 Open WebUI 연결, Nginx, 기동하지 않을 때 볼 곳, 엔진과 배치를 비교하는 벤치마크까지."
date: 2026-12-21 10:00:00 +0900
slug: 'llm-server-build'
categories: [Dev, AI]
series: ai-practice
series_order: 2
tags: [ai, ai-practice, llm, local-llm, on-premise, vllm, sglang, rhel, podman, quadlet, nginx, open-webui, benchmark]
---

이번 장에서는 RTX A6000 네 장을 꽂은 RHEL 서버에 Local LLM 서비스를 설치하는 과정을 다루겠다. 드라이버와 컨테이너를 설치하고, vLLM 을 systemd 서비스로 등록해 채팅 화면까지 연결한 다음, 벤치마크로 엔진과 GPU 배치를 비교하는 데까지 순서대로 적어 두겠다. 모델은 Qwen3.8-27B, 서빙 엔진은 vLLM 이고 서버는 인터넷과 분리된 망에 둔다. 모델과 엔진을 고른 근거와 메모리 계산은 [실습 1장](/posts/llm-server-design/)에 있다. 소프트웨어 버전은 2026년 12월 하순 기준이다.

* * *

## 1. 설치 순서

아래에서 위로 쌓는 순서다. 위층의 오류는 대개 아래층에서 온 것이라, 한 단계를 확인하고 나서 다음으로 넘어가야 원인을 찾기 쉽다.

![설치 순서와 확인 방법](/assets/img/posts/llm-server-build/fig1-install-layers.svg){: width="860"}
_그림 1. 아래층부터 설치하고 층마다 확인한다. 채팅 화면에서 답이 안 나오면 맨 위가 아니라 아래층의 확인 명령부터 다시 돌려 본다._

| 단계 | 하는 일 | 다음으로 넘어가는 기준 |
| ---: | :--- | :--- |
| 1 | BIOS, RHEL, 데이터 디스크 (2절) | `/data` 가 붙어 있고 컨테이너 저장 위치가 그 아래다 |
| 2 | NVIDIA 드라이버 (2절) | `nvidia-smi` 에 GPU 네 장과 580 이상의 드라이버가 나온다 |
| 3 | Podman, CDI, 모델과 이미지 반입 (3절) | 컨테이너 안에서 GPU 네 장이 보이고 해시가 맞는다 |
| 4 | vLLM 서비스 (4절) | `/health` 가 200 이고 짧은 질문에 답이 온다 (명령은 7절) |
| 5 | 임베딩, 재순위, 채팅 화면 (5절) | 화면에서 문서를 올리고 질문해 답을 받는다 |
| 6 | Nginx, 방화벽 (6절) | 다른 PC 에서 443 으로만 접속된다 |

* * *

## 2. BIOS, RHEL, 드라이버

이 장의 패키지 설치 명령은 저장소에 연결된 상태를 기준으로 적었다. 분리망에서는 그대로 실패하므로, 서버를 분리망에 넣기 전에 패키지 설치까지 마쳐 둔다. 그럴 수 없으면 인터넷이 되는 같은 버전의 RHEL 에서 `dnf reposync --download-metadata` 로 저장소를 받아 옮기고, `/etc/yum.repos.d/` 에 `baseurl=file:///...` 로 등록한 뒤 같은 `dnf install` 을 실행한다.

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

## 3. Podman 과 반입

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

모델과 이미지는 인터넷이 되는 PC 에서 받아 해시를 기록하고, 해시 파일은 따로 옮긴다. 반입 절차와 공급망 점검 항목은 [이론 8장](/posts/ax-air-gapped/) 5절에 있다. 모델 폴더는 서버의 `/data/models` 에 둔다.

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

이미지는 `latest` 대신 시험을 마친 버전 태그로 고정한다(예: `v0.35.0`). bge-m3 의 공식 저장소에는 safetensors 가 없고 `pytorch_model.bin` 만 있다. vLLM 은 이 파일을 텐서 같은 데이터만 읽는 방식(`weights_only=True`)으로 연다. 이 방식에서도 조작한 파일로 코드를 실행할 수 있는 취약점이 PyTorch 2.10 에서 고쳐졌으므로, 반입한 이미지의 PyTorch 가 그 이상인지 확인한다. 다만 2.14 에는 조작한 파일로 서버의 텍스트 파일을 읽을 수 있는 다른 취약점이 있고, 이것은 2.15 에서 고쳐졌다. vLLM v0.35.0 은 PyTorch 2.14.0 을 쓰므로, `pytorch_model.bin` 은 공식 저장소에서 받아 해시를 확인한 것만 연다.

```bash
sudo podman run --rm --entrypoint python3 docker.io/vllm/vllm-openai:<버전 태그> \
  -c 'import torch; print(torch.__version__)'
```

* * *

## 4. vLLM 서비스 등록

Quadlet 은 systemd 유닛 파일 형식으로 적어 둔 컨테이너 설정을 Podman 이 systemd 서비스로 만들어 주는 기능이다. 서버가 재부팅되면 같이 올라오고, 죽으면 다시 띄우고, 로그는 `journalctl` 로 본다.

먼저 컨테이너끼리 이름으로 통신할 네트워크와 공용 환경 파일을 만든다. 환경 파일은 `/etc/llm` 폴더를 만들어 두고, 키가 들어 있으므로 권한을 600 으로 한다. `HF_HUB_OFFLINE` 은 모델을 내려받으려는 접속을, `VLLM_NO_USAGE_STATS` 는 사용 통계 전송을 끈다.

```text
# /etc/containers/systemd/llm.network
[Network]
NetworkName=llm
```

```text
# /etc/llm/llm.env
VLLM_API_KEY=<openssl rand -hex 32 로 만든 값>
HF_HUB_OFFLINE=1
VLLM_NO_USAGE_STATS=1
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
- `--mm-encoder-tp-mode data` 는 이미지 인코더를 GPU 마다 통째로 두고 이미지를 나눠 처리한다. 가중치가 [실습 1장](/posts/llm-server-design/) 5절의 표보다 장당 0.6 GiB 늘어난다
- `--speculative-config` 는 MTP 투기적 디코딩을 켠다. 원리는 [실습 1장](/posts/llm-server-design/) 2절에 있다. Ampere 에서 기동 중 오류가 나면 이 줄을 빼고 다시 띄운다
- `--override-generation-config` 는 요청에 값이 없을 때 쓸 온도와 top_p 다. 모델 폴더에 든 기본값(1.0, 0.95)은 생각 모드용이라, 생각 모드를 끌 때의 모델 카드 권장값으로 바꾼다. 카드는 이때 `presence_penalty` 도 1.5 로 권하지만, 높이면 여러 언어가 섞여 나올 수 있다고 함께 적고 있어 서버 기본값으로는 넣지 않았다. 같은 말을 되풀이하는 업무에서만 요청에 따로 적는다. 깊은 추론용 프리셋에는 1.0 과 0.95 를 따로 적는다
- 이미지 입력을 쓰지 않는다면 `--mm-encoder-tp-mode data` 대신 `--language-model-only` 를 넣어 이미지 인코더 몫의 메모리를 KV 캐시로 돌린다. vLLM 레시피는 두 옵션을 함께 쓰지 않도록 적고 있다
- API 키는 `VLLM_API_KEY` 환경 변수로 넘긴다. 명령줄에 적지 않아야 `ps` 나 로그에 남지 않는다
- `SecurityLabelDisable=true` 는 이 컨테이너에만 SELinux 라벨 분리를 끈다. GPU 장치와 `/data/models` 를 라벨을 고치지 않고 쓰기 위해서다
- `--ipc=host` 는 GPU 를 나눠 맡은 프로세스들이 공유 메모리로 데이터를 주고받게 하고, `CAP_SYS_NICE` 는 vLLM 이 GPU 와 가까운 소켓의 CPU 와 메모리를 쓰게 한다

* * *

## 5. 임베딩, 재순위, 채팅 화면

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

같은 `llm` 네트워크 안에서는 컨테이너 이름이 그대로 주소가 된다. 재순위 모델은 임베딩 검색과 키워드 검색을 함께 쓰는 하이브리드 검색을 켜야 쓰이고, `OFFLINE_MODE` 는 업데이트 확인과 모델 내려받기를 막는다. 주소와 키, 검색 설정은 처음 기동할 때 데이터베이스에 저장되므로, 나중에 바꿀 때는 이 파일이 아니라 관리자 설정에서 고친다.

AnythingLLM 도 `llm` 네트워크에 컨테이너로 띄웠다면 LLM 공급자와 임베딩 공급자를 모두 Generic OpenAI 로 고르고 같은 주소와 키를 넣는다. 사용자 PC 에 설치하는 AnythingLLM Desktop 은 이 주소에 닿지 못하고, vLLM 키는 서버 밖으로 내보내지 않는다. Desktop 의 LLM 공급자에는 6절에서 여는 LiteLLM 주소와 사람마다 발급한 키를 넣는다.

HWP 는 대부분의 문서 검색 도구가 읽지 못한다. 색인할 문서에 HWP 가 있다면 그 전에 PDF 나 DOCX 로 바꾸는 단계를 따로 둔다.

* * *

## 6. Nginx 와 방화벽

```bash
sudo dnf install -y nginx
sudo setsebool -P httpd_can_network_connect 1
sudo firewall-cmd --add-service=https                 # 지금 설정과 영구 설정에 한 번씩 연다
sudo firewall-cmd --permanent --add-service=https
```

`httpd_can_network_connect` 를 켜지 않으면 SELinux 가 Nginx 의 연결을 막아 502 오류가 난다. `firewall-cmd --reload` 는 Podman 이 만든 방화벽 규칙까지 지워 컨테이너 포트를 끊으므로 쓰지 않는다. 이미 했다면 `sudo podman network reload --all` 로 되살린다. 아래 설정의 `llm.crt` 와 `llm.key` 는 서버 인증서와 개인키다. 이 파일이 없으면 Nginx 가 뜨지 않으므로 먼저 만들어 둔다. 만드는 방법은 [실습 3장](/posts/llm-server-access/) 5절에 있다.

```text
# /etc/nginx/conf.d/llm.conf
map $http_upgrade $connection_upgrade { default upgrade; '' close; }

server {
    listen 443 ssl;
    server_name <서버 주소>;
    ssl_certificate     /etc/pki/tls/certs/llm.crt;
    ssl_certificate_key /etc/pki/tls/private/llm.key;
    client_max_body_size 100m;

    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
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

Open WebUI 화면은 답을 WebSocket 으로 받으므로 `Upgrade` 헤더를 넘긴다. `map` 은 WebSocket 으로 바꾸자는 요청에만 `Connection: upgrade` 를 붙이려고 둔 것이다. API 를 직접 부르는 스크립트는 HTTP 스트림으로 받으므로, Nginx 가 응답을 모았다가 보내지 않도록 `proxy_buffering` 을 끈다. 긴 답변이 끊기지 않게 읽기 시간 제한도 늘린다.

개발자가 쓸 API 는 채팅 화면을 거치지 않게 한다. LiteLLM 컨테이너를 같은 `llm` 네트워크에 올리고 `PublishPort=127.0.0.1:4000:4000` 으로 연 다음, Nginx 에서는 쓰는 경로(`/v1/models`, `/v1/chat/completions`)만 하나씩 4000번 포트로 넘긴다. 프록시 설정은 `server` 블록에 적어 두었으므로 여기에도 그대로 적용된다. 사람마다 키를 발급하고 회수하는 기능은 PostgreSQL 이 있어야 동작하므로 데이터베이스 컨테이너도 함께 둔다. 경로를 여는 Nginx 설정은 [실습 3장](/posts/llm-server-access/) 2절에, LiteLLM 설정과 키 발급은 3절에 있다.

* * *

## 7. 동작 확인

```bash
curl -i http://127.0.0.1:8000/health          # 첫 줄에 200 이 나와야 한다

VLLM_API_KEY=$(sudo grep '^VLLM_API_KEY=' /etc/llm/llm.env | cut -d= -f2)
curl http://127.0.0.1:8000/v1/chat/completions \
  -H "Authorization: Bearer $VLLM_API_KEY" -H "Content-Type: application/json" \
  -d '{"model": "qwen3.8-27b",
       "messages": [{"role": "user", "content": "리눅스에서 디스크 사용량을 확인하는 명령을 알려줘"}]}'
```

기동 로그에서 `GPU KV cache size` 를 찾아 [실습 1장](/posts/llm-server-design/) 5절의 예산과 맞는지 본다. `Maximum concurrency` 는 모든 요청이 `--max-model-len` 을 끝까지 채운다고 본 수라 실제로 받을 수 있는 요청 수보다 훨씬 작게 나온다.

### 기동하지 않을 때

`systemctl status vllm-main` 이 실패로 나오면 `journalctl -u vllm-main -n 100` 에서 마지막 오류부터 본다. 이 구성에서 걸리기 쉬운 것은 아래와 같다.

| 보이는 것 | 원인 | 조치 |
| :--- | :--- | :--- |
| 컨테이너 안에서 GPU 가 안 보인다 | CDI 정의 파일이 없거나 드라이버를 바꾼 뒤 갱신되지 않았다 | `nvidia-ctk cdi list` 로 확인하고 `nvidia-cdi-refresh` 서비스를 다시 돌린다 |
| CUDA 버전이 맞지 않는다는 오류 | 이미지는 CUDA 13 인데 드라이버가 580 보다 낮다 | 드라이버를 올린다 |
| 기동 중 GPU 메모리 부족 | 같은 GPU 를 다른 서비스가 먼저 쓰고 있다 | `nvidia-smi` 로 확인하고 메인 모델을 먼저 띄운다 |
| 어텐션이나 투기적 디코딩 커널 오류 | Ampere 에서 확인되지 않은 옵션이다 | `--speculative-config` 줄을 빼고 다시 띄운다 |
| 브라우저로 접속하면 502 가 나온다 | SELinux 가 Nginx 의 연결을 막았다 | `httpd_can_network_connect` 를 켠다 |
| 답이 한참 뒤에 한꺼번에 나온다 | 중간에서 응답을 모으고 있다 | `proxy_buffering off` 가 적용됐는지 본다 |
| 답 앞에 긴 추론 과정이 붙는다 | 생각 모드가 켜져 있다 | `--default-chat-template-kwargs` 를 확인한다 |

* * *

## 8. 벤치마크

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

Qwen3.8-27B 는 KV 캐시와 별도로, 대화 길이와 관계없이 크기가 정해진 상태를 요청마다 여러 벌 잡는다([실습 1장](/posts/llm-server-design/) 3절). `--mamba-full-memory-ratio` 는 이 고정 상태와 KV 캐시에 메모리를 나누는 비율이다. 기본값 0.9 로는 짧은 요청에서 상태 자리가 먼저 차서 동시 요청 수가 조용히 줄어든다. SGLang 은 투기적 디코딩을 꺼도 요청마다 상태를 다섯 벌 잡으므로, 길이 4,500 토큰이면 상태가 KV 캐시의 2.6 배다. 로그의 `max_running_requests` 가 재려는 동시 요청 수보다 작으면 이 값을 올린다. 어텐션 커널 오류가 나면 `--attention-backend triton` 으로 바꿔 본다.

결과가 비슷하면 vLLM 을 그대로 둔다. 앞부분이 겹치는 요청에서 SGLang 의 첫 토큰 시간이 뚜렷이 짧으면 SGLang 으로 바꾼다. DP=2 × TP=2 는 요청 하나의 속도 상한이 TP=4 의 절반이다. 동시 16명 이상에서 처리량이 뚜렷이 높고, 한 명일 때의 속도도 읽는 속도보다 빠르면 이쪽으로 옮긴다.

* * *

## 9. 정리

| 질문 | 답 |
| :--- | :--- |
| 설치 순서는 | 드라이버, 컨테이너, 서빙 엔진, 화면, 프록시 순으로 쌓고 단계마다 확인한다 |
| RHEL 에서 GPU 컨테이너는 | Podman 과 CDI 로 넘기고 Quadlet 으로 systemd 서비스에 등록한다 |
| 분리망에서는 | 패키지는 저장소째, 모델과 이미지는 파일로 옮기고 해시를 확인한다 |
| 같은 GPU 에 여러 모델을 올릴 때는 | 메인 모델이 응답한 뒤에 나머지를 띄운다. vLLM 은 기동이 끝날 때 남은 메모리를 재기 때문이다 |
| 엔진과 배치는 어떻게 고르는가 | 같은 도구, 같은 입력으로 첫 토큰 시간, 토큰당 시간, 전체 처리량을 잰다 |
| 자주 막히는 곳은 | 드라이버와 CUDA 버전, 같은 GPU 를 먼저 쓰는 서비스, SELinux 의 Nginx 차단, 생각 모드 기본값, SGLang 에서 고정 상태가 차지하는 메모리다 |

## 참고 자료

- vLLM, [*Qwen3.8-27B 레시피*](https://recipes.vllm.ai/Qwen/Qwen3.8-27B) — 실행 옵션, 최소 버전, 체크포인트 종류
- Qwen Team, [*Qwen3.8-27B* 모델 카드](https://huggingface.co/Qwen/Qwen3.8-27B), Hugging Face — 온도 권장값, 생각 모드
- vLLM, [*Optimization and Tuning*](https://docs.vllm.ai/en/latest/configuration/optimization/) — KV 캐시 크기를 정하는 방식, 소켓에 맞춘 CPU 와 메모리 배치
- SGLang, [*Qwen3.8-27B 쿡북*](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen3.8-27B), [*Qwen4-35B-A3B 쿡북*](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B), [*Install*](https://docs.sglang.io/get_started/install.html) — 고정 상태 크기와 메모리 비율 계산, FP8 인덱서 요구 조건, CUDA 13 이미지
- NVIDIA, [*Driver Installation Guide: Red Hat Enterprise Linux*](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/red-hat-enterprise-linux.html) — 저장소, 오픈 커널 모듈, RHEL 10 사전 컴파일 드라이버
- Red Hat, [*Introducing a new and simplified AI accelerator driver experience on RHEL*](https://www.redhat.com/en/blog/introducing-new-and-simplified-ai-accelerator-driver-experience-rhel) — RHEL 10.1 의 드라이버 저장소와 EPEL
- NVIDIA, [*Container Toolkit Install Guide*](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html), [*CDI Support*](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/cdi-support.html) — CDI 정의 파일 생성과 자동 갱신, Podman 실행 옵션
- Docker, [*Install Docker Engine on RHEL*](https://docs.docker.com/engine/install/rhel/) — 지원 RHEL 버전과 충돌 패키지
- Podman, [*podman-systemd.unit(5)*](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html), [*podman-network-reload(1)*](https://docs.podman.io/en/latest/markdown/podman-network-reload.1.html) — Quadlet 유닛 파일의 키, 방화벽 규칙 되살리기
- Open WebUI, [*Reverse Proxy Requirements*](https://docs.openwebui.com/getting-started/advanced-topics/https/requirements) — WebSocket 헤더, 응답 버퍼링, 시간 제한
- LiteLLM, [*Virtual Keys*](https://docs.litellm.ai/docs/proxy/virtual_keys) — 사용자별 키 발급과 데이터베이스 요구 조건
