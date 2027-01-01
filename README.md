# NVIDIA 알파마요·알파심 스터디 노트

NVIDIA **Alpamayo(알파마요)** 오픈 플랫폼의 추론 기반 자율주행 VLA 모델과, 그 모델을 학습·평가하는 시뮬레이터 **AlpaSim(알파심)**·강화학습 프레임워크 **AlpaGym(알파짐)**, 데이터셋·평가 도구를 공식 GitHub 저장소, Hugging Face 모델 카드, NVIDIA 문서를 따라가며 정리한 한국어 학습 노트입니다.
공개된 자료만 근거로 작성했으며, 개인 또는 회사 내부 정보는 담지 않습니다.

## 기준 스냅샷

| 항목 | 값 |
| --- | --- |
| 조회 시점 | 2027-01-01 KST |
| 대상 모델 | Alpamayo 1(구 Alpamayo-R1-10B), Alpamayo 1.5, Alpamayo 2 Super, Alpamayo 2 Edge, Alpamayo 2 Edge for Robotics |
| 대상 프레임워크 | NVlabs/alpasim, NVlabs/alpagym |
| 주요 저장소 (기준 커밋) | [`NVlabs/alpasim`](https://github.com/NVlabs/alpasim) `main` [`8f5b894`](https://github.com/NVlabs/alpasim/commit/8f5b8941db56cf3aaaa6bfdb5f5a565ed35fc90d) (2026-12-15, 최신 릴리스 [`v2026.12`](https://github.com/NVlabs/alpasim/releases/tag/v2026.12) 2026-12-10) · [`NVlabs/alpamayo-recipes`](https://github.com/NVlabs/alpamayo-recipes) `3676cab` (2026-12-29) · [`NVlabs/alpagym`](https://github.com/NVlabs/alpagym) `7f761d7` (2026-11-18) |
| 라이선스 요약 | 코드 **Apache-2.0** · 모델 가중치 **OpenMDW-1.1**(Alpamayo 2 Edge for Robotics만 NVIDIA OneWay Noncommercial) · 데이터 **NVIDIA AV Dataset License** |

> 라이선스 주의: Alpamayo 1.5의 VLM 백본은 `nvidia/Cosmos-Reason2-8B`(NVIDIA Open Model License)여서 고지·Cosmos 표시 의무의 중첩 여부를 확인해야 합니다. 각 모델 저장소의 Disclaimer에는 "research, experimentation, and evaluation purposes" 문구도 함께 있습니다. 자세한 내용은 [docs/06-보안-이슈.md](docs/06-보안-이슈.md).
| 계열의 중심 문서 | [`NVlabs/alpamayo-recipes`](https://github.com/NVlabs/alpamayo-recipes) (Developer Hub) · [NVIDIA Alpamayo 제품 페이지](https://www.nvidia.com/en-us/solutions/autonomous-vehicles/alpamayo/) |

> 커밋 해시·별·다운로드 수는 조회 시점 값이라 계속 변합니다. 파일 경로와 수치는 각 문서에 적은 기준 커밋의 저장소와 Hugging Face API에서 확인한 결과입니다.

## 한 줄 정의

**Alpamayo는 "운전 결정의 이유를 말하는" 추론 기반 VLA(vision-language-action) 모델군과, 그 모델을 학습·평가하는 오픈 도구 상자(AlpaSim 시뮬레이터 · AlpaGym RL · Physical AI AV 데이터셋 · CoC 오토라벨러 · AlpaJudge · 학습 레시피)를 합친 NVIDIA의 개방형 자율주행 플랫폼입니다.**

- **모델**: 카메라 영상과 ego 모션 이력(그리고 1.5 이후는 자연어 주행 지시)을 입력받아, 6.4초 미래 궤적(10 Hz, 64 웨이포인트)과 **Chain-of-Causation(CoC)** 추론 텍스트를 함께 내놓는 VLM 백본 + 디퓨전 액션 전문가 구조입니다. (차량용 모델 기준이며, 로봇용 Alpamayo 2 Edge for Robotics는 8개 웨이포인트를 출력합니다.)
- **시뮬레이터(AlpaSim)**: 실제 주행 로그를 뉴럴 재구성(NuRec)으로 3D 장면으로 바꾸고, 렌더러·차량 모델·물리·교통·드라이버를 gRPC 마이크로서비스로 묶어 **폐루프(closed-loop)**로 시험합니다.
- **학습(AlpaGym)**: AlpaSim 안에서 정책이 주행한 결과에 보상(진행·안전)을 매겨 GRPO로 업데이트하는 폐루프 강화학습 프레임워크입니다(Cosmos-RL 사용).
- **데이터**: Physical AI Autonomous Vehicles(약 1,727시간, 300,000+ 클립, 25개국), 그 뉴럴 재구성판 NuRec, 추론 라벨(CoC), Foundation4D, CASCADE 등이 Hugging Face에 있습니다. 이들은 약관 동의·승인이 필요한 **gated 데이터셋**이며 NVIDIA AV Dataset License(일부 CC-BY-4.0)가 적용됩니다.

자세한 정의와 "무엇이 아닌지"는 [docs/01-개요.md](docs/01-개요.md)를 보세요.

## 문서 목차

| 문서 | 내용 |
| --- | --- |
| [README.md](README.md) | 저장소 소개, 기준 스냅샷, 한눈에 보는 구조, 스터디 질문 목차 |
| [docs/01-개요.md](docs/01-개요.md) | 알파마요·알파심이 무엇이고 무엇이 아닌지, 계보와 버전 연혁, 구성 요소 지도 |
| [docs/02-아키텍처.md](docs/02-아키텍처.md) | VLA 모델 구조(백본·디퓨전 액션 전문가·CoC·궤적), AlpaSim 마이크로서비스 구조와 시뮬레이션 루프, AlpaGym·학습 도구 구조 |
| [docs/03-모델-계열.md](docs/03-모델-계열.md) | Alpamayo 1 / 1.5 / 2 Super / 2 Edge / 2 Edge for Robotics와 AlpaJudge의 입력·출력·규모·벤치마크·라이선스 비교 |
| [docs/04-실행-환경.md](docs/04-실행-환경.md) | 모델 단독 추론·AlpaSim·AlpaGym·학습 레시피별 GPU/VRAM/CUDA/도커/디스크/네트워크 요구사항과 실행 명령, macOS에서 안 되는 이유 |
| [docs/05-시뮬레이션-데이터.md](docs/05-시뮬레이션-데이터.md) | 실도로 재현 3경로(로그 리플레이 / NuRec 뉴럴 재구성 / 월드 모델), 장면(USDZ) 데이터 형식, PhysicalAI AV 데이터셋, 내 주행 로그로 도심 재현하기 |
| [docs/06-보안-이슈.md](docs/06-보안-이슈.md) | 라이선스·상업 이용·외부 배포 조건, 모델·컨테이너 내려받기 경로와 출처 검증, 도커 컨테이너 권한·격리, 시크릿·토큰, 영상 데이터 개인정보, 안전·오용 리스크, 알려진 이슈와 한계 |
| [docs/07-용어와-참고-링크.md](docs/07-용어와-참고-링크.md) | 용어집과 1차 출처 URL 목록(부록) |

## 한눈에 보는 구조

![한눈에 보는 구조 — Alpamayo VLA 모델, 학습·평가 도구, AlpaSim, 데이터의 관계](assets/architecture-overview.png)

<details>
<summary>Mermaid 원본 코드 보기</summary>

```mermaid
flowchart TB
    subgraph MODELS["Alpamayo VLA 모델 (Hugging Face nvidia/*)"]
        direction LR
        A1["Alpamayo 1<br/>10B · Cosmos-Reason"]
        A15["Alpamayo 1.5<br/>10B · Cosmos-Reason2"]
        A2S["Alpamayo 2 Super<br/>34B · Cosmos 3"]
        A2E["Alpamayo 2 Edge<br/>2B · Cosmos 3 Edge"]
        A2R["Alpamayo 2 Edge for Robotics<br/>2.6B · 비상업"]
    end

    subgraph TOOLS["학습·평가 도구 (GitHub NVlabs/*)"]
        REC["alpamayo-recipes<br/>SFT · RL(GRPO) · 증류 · 양자화 · 배포"]
        LAB["alpamayo-coc-autolabeler<br/>CoC · RSG 자동 라벨"]
        JDG["alpajudge<br/>추론 품질 평가(RB/RF)"]
    end

    subgraph SIM["AlpaSim (폐루프 시뮬레이터)"]
        direction LR
        WZ["wizard<br/>Hydra 설정·실행"]
        RT["runtime<br/>세계 상태·gRPC 허브·로그"]
        DRV["driver 서비스<br/>정책 추론"]
        RND["renderer 서비스<br/>NuRec · OmniDreams · Cosmos3 Sim-Auto"]
        CTRL["controller<br/>MPC 차량 모델"]
        TRAF["trafficsim<br/>비-ego 교통 참여자"]
        PHY["physics<br/>지면 제약"]
        EVAL["eval<br/>지표·영상"]
    end

    subgraph DATA["데이터 (Hugging Face datasets nvidia/*)"]
        PAI["PhysicalAI-Autonomous-Vehicles<br/>1,727h · 300K+ 클립"]
        NUREC["PhysicalAI-Autonomous-Vehicles-NuRec<br/>뉴럴 재구성 장면(USDZ)"]
        F4D["...-Foundation4D · CASCADE"]
    end

    GYM["AlpaGym<br/>폐루프 RL(Cosmos-RL, GRPO)"]

    MODELS --> DRV
    PAI -->|"학습 데이터 · CoC 라벨"| TOOLS
    PAI --> NUREC
    NUREC -->|"장면(USDZ)"| RND
    WZ --> RT
    RT <-->|"gRPC"| DRV
    RT <-->|"gRPC"| RND
    RT <-->|"gRPC"| CTRL
    RT <-->|"gRPC"| TRAF
    RT <-->|"gRPC"| PHY
    RT -->|"rollout.asl 로그"| EVAL
    GYM -->|"AlpaSim 에피소드 실행"| SIM
    GYM -->|"GRPO 업데이트 (현재 공개 지원: Alpamayo 1.5)"| A15
    LAB -->|"추론 라벨"| PAI
    JDG -->|"보상·필터링"| GYM
```

</details>

- **입력**: 다중 카메라 RGB 영상(+ 촬영 타임스탬프), ego 모션 이력(위치·회전, 10 Hz), 1.5 이후는 자연어 내비게이션 지시. **라이다·레이더는 VLA 모델의 입력이 아닙니다**(데이터셋에는 LiDAR·레이더가 포함).
- **출력**: ego 좌표계 기준 미래 궤적(6.4초, 10 Hz 64 웨이포인트; 로봇용 Robotics는 8 웨이포인트) + CoC 추론 텍스트. 2 Super는 Meta-Action, VQA, 2D 그라운딩, 오토라벨링 출력도 냅니다. **조향·제동 액추에이터 명령과 안전 감시 계층은 모델 밖의 일입니다.**
- **평가**: AlpaSim 폐루프 롤아웃 → `rollout.asl` 로그 → `eval` 모듈의 지표(`metrics.parquet`, `metrics_results.txt`)와 위반 유형별 영상.

## 빠르게 훑어보기 (AlpaSim 튜토리얼 명령)

공식 튜토리얼([docs/TUTORIAL.md](https://github.com/NVlabs/alpasim/blob/main/docs/TUTORIAL.md))의 최소 흐름입니다. 자세한 사전 요구 사항은 [docs/04-실행-환경.md](docs/04-실행-환경.md)를 보세요.

```bash
# 0) 사전 준비: Docker/Compose, CUDA 12.8+, NVIDIA 드라이버 R580+, NVIDIA Container Toolkit, uv 0.9.17+, Rust
source setup_local_env.sh                    # proto 컴파일, 예제 driver 모델 다운로드, HF 토큰 확인, alpasim_wizard 설치
export HF_TOKEN="<your_hf_token>"            # Hugging Face 읽기 토큰(gated 데이터셋 접근 승인 필요)
bash data/download_vavam_assets.sh --model vavam-b

# 1) 기본 시뮬레이션(VaVAM 정책, GPU 1장, NuRec 렌더러)
uv run alpasim_wizard deploy=local topology=1gpu driver=vavam wizard.log_dir=$PWD/tutorial

# 2) Alpamayo 1로 돌리기 (가중치 선다운로드 권장; 약 40 GB VRAM 필요)
uv run hf download nvidia/Alpamayo-R1-10B
uv run alpasim_wizard deploy=local topology=1gpu driver=alpamayo1 wizard.log_dir=$PWD/tutorial_alpamayo1
```

결과는 `tutorial/` 아래에 `rollouts/`, `aggregate/`, `prometheus/`, `metrics_plot.png` 등으로 떨어집니다. 출력 구조는 [docs/02-아키텍처.md](docs/02-아키텍처.md)에 정리했습니다.

## 스터디 질문 목차

공부하면서 남긴 질문을 일반적인 형태로 정리한 것으로, 각 답은 해당 문서에 있습니다.

| 질문 | 짧은 답 | 더 보기 |
| --- | --- | --- |
| 알파마요 오픈소스 모델로 실제 차를 바로 운전시킬 수 있나? | 아니다. 카메라 기반 VLA로 궤적과 추론만 내고, 액추에이터 제어·안전 감시·자동차급 검증이 없다. NVIDIA도 "교사 모델(teacher model)"로 소개한다. | [01](docs/01-개요.md), [03](docs/03-모델-계열.md) |
| 알파마요는 라이다를 쓰나? | VLA 모델 입력은 카메라 RGB + ego 모션(+텍스트)이다. 데이터셋에는 LiDAR·레이더가 있으나 모델 입력이 아니다. | [02](docs/02-아키텍처.md) |
| 시뮬레이터는 GPU가 꼭 있어야 하나? | 있다. NVIDIA GPU + CUDA + Docker(또는 SLURM 배포)가 전제다. AlpaSim `1gpu` 토폴로지에서 10B Alpamayo 드라이버만 약 40 GB VRAM이 필요하고, 렌더러·물리·교통이 같은 GPU를 나눠 쓴다. 단독 추론은 모델·조건에 따라 16 GB(2 Edge 권장)부터다. | [04](docs/04-실행-환경.md) |
| 맥북(M2/M4 Max)에서 양자화해 돌릴 수 있나? | 공식 경로는 NVIDIA GPU + CUDA + Linux만 지원한다. 양자화 레시피도 NVIDIA GPU·DRIVE AGX Thor 대상이라 macOS는 지원되지 않는다. | [04](docs/04-실행-환경.md) |
| 실제 도로 주행 영상과 같은 화면을 시뮬레이션으로 만들 수 있나? | 다중 카메라·캘리브레이션·ego 자세·타임스탬프가 맞는 로그면 NuRec 3D 재구성으로 가능하다. 전방 단안 카메라만 있으면 로그 리플레이·영상 월드 모델 수준이다. | [05](docs/05-시뮬레이션-데이터.md) |
| 서울 도심 주행도 돌릴 수 있나? | 장면 데이터만 있으면 장소 제한은 없다. 다만 공개 데이터셋에 한국/서울 클립이 들어 있는지는 공개 목록으로 확인하지 못했다. | [05](docs/05-시뮬레이션-데이터.md) |
| 상업적으로 써도 되나? | 가중치는 OpenMDW-1.1(상업 허용), 코드는 Apache-2.0이지만, 데이터셋은 12개월 만료·재배포 금지 등 강한 제약이 있고 Robotics 변형은 비상업이다. 연구 전용 문구와의 관계는 원문 확인이 필요하다. | [06](docs/06-보안-이슈.md) |

## 참고 자료 (1차 출처)

- NVIDIA Alpamayo 제품 페이지: <https://www.nvidia.com/en-us/solutions/autonomous-vehicles/alpamayo/>
- Alpamayo Developer Hub(레시피): <https://github.com/NVlabs/alpamayo-recipes>
- AlpaSim: <https://github.com/NVlabs/alpasim> · AlpaGym: <https://github.com/NVlabs/alpagym>
- Hugging Face 모델: <https://huggingface.co/nvidia/Alpamayo-R1-10B> · <https://huggingface.co/nvidia/Alpamayo-1.5-10B> · <https://huggingface.co/nvidia/Alpamayo2-Super> · <https://huggingface.co/nvidia/Alpamayo2-Edge>
- Hugging Face 데이터셋: <https://huggingface.co/datasets/nvidia/PhysicalAI-Autonomous-Vehicles> · <https://huggingface.co/datasets/nvidia/PhysicalAI-Autonomous-Vehicles-NuRec>
- 기술 논문(Alpamayo-R1): <https://arxiv.org/abs/2511.00088>
- 전체 출처 목록: [docs/07-용어와-참고-링크.md](docs/07-용어와-참고-링크.md)
