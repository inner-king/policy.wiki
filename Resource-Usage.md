# 자원 사용량 (실측)

OmniGibson을 시나리오별로 헤드리스 실행하면서 RAM, VRAM, CPU, GPU를 0.5초 간격으로 기록한 결과입니다.
- 측정 도구와 원본 데이터: 레포의 [`benchmark/`](https://github.com/inner-king/policy/tree/main/benchmark)
- 측정 환경: RTX 3060 12 GB, i9-12900K (16C/24T), RAM 32 GB, Ubuntu 24.04, driver 580.178, BEHAVIOR-1K v3.9.2, Isaac Sim 5.1.0
- 측정일: 2026-09-21

## 요약

| 시나리오 | RAM | VRAM | CPU (바쁜 코어) | 속도 (steps/s) | 로딩 |
|---|---|---|---|---|---|
| 빈 씬 | 4.8 GB | 2.4 GB | 4.5 | 50 | 15초 |
| Rs_int (작은 집, 객체 80개) | 5.3 GB | 4.4 GB | 12 | 33 | 45초 |
| Rs_int + R1Pro (카메라 3대 RGB-D 128px) | 5.9 GB | 4.6 GB | 14 | 23 | 57–65초 |
| BEHAVIOR 데모 설정 (house_double_floor_lower의 거실+부엌, 태스크) | 6.0 GB | 7.9 GB | 13 | 18 | 53초 (첫 로드 118초) |
| house_double_floor_lower 전체 (객체 261개) + R1Pro | 6.3 GB | 7.7 GB | 12 | 13 | 120초 (첫 로드) |
| 공식 챌린지 평가, DefaultWrapper (RGB 224²) | 6.0 GB | 7.9 GB | 11 | 13 | 90초 |
| 공식 챌린지 평가, RGBDFullResWrapper (RGB-D 720²/480²) | 6.3 GB | 8.0 GB | 10 | 11 | 90초 |
| VectorEnvironment ×1 / ×4 (Franka, 작은 씬, 뷰어 끔) | 5.2–5.4 GB | 3.5 / 3.7 GB | 12–16 | 89 / 172 (전체) | 20 / 39초 |

- 측정 조건: 헤드리스, 300 step, 텍스처·셰이더 캐시가 대부분 채워진 상태.
- RAM은 실행 전 대비 늘어난 시스템 사용량입니다. 프로세스 기준(PSS)으로는 약 1 GB가 더 많습니다. 스왑 사용은 없었습니다.
- 속도는 로봇 제어 30 Hz 기준입니다. 13 steps/s면 실시간의 약 0.44배입니다.
  - 공식 문서의 RTX 4090 평가 속도: RGB 224²는 24.6 FPS, RGB-D 720²/480²는 13.5 FPS.
- 평가의 속도와 로딩 시간은 eval 로그의 타임스탬프에서 계산했습니다. 로그는 레포에 포함하지 않았습니다. 측정 구간이 GPU가 완전히 돌기 전부터 시작해서 실제보다 약간 낮은 하한값이고, 보정하면 각각 13.4–13.8, 11.3–11.6입니다.
- 재현성: 두 시나리오(S2, S6)를 다시 돌려 봤습니다.
  - VRAM과 속도: 1.5% 이내로 같았습니다.
  - RAM: 최대 5% 달랐습니다(5.97 vs 5.67 GB).
  - 로딩 시간: 캐시 상태에 따라 최대 약 14% 달랐습니다(65.5초 vs 57.2초).

## 해석

### VRAM이 병목

- 큰 씬이나 평가에서는 **약 8 GB**를 씁니다. 12 GB GPU에서 같은 GPU에 정책 모델을 올리면 약 4 GB만 남습니다.
- VRAM은 로딩 직후보다 step을 도는 동안 계속 늘어나 약 8 GB에서 멈춥니다. 카메라 해상도(224² vs 720²)와는 거의 상관이 없었습니다.
  - 텍스처 스트리밍 예산(RTX 기본값: GPU 메모리의 60%) 때문으로 추정합니다. 설정값을 직접 확인하지는 못했습니다.
  - VRAM이 더 큰 GPU에서는 같은 씬에서도 더 많이 쓸 수 있습니다.

### GPU는 거의 항상 100%

- 빈 씬에서도 GPU 사용률이 90% 이상이고 110–120 W를 씁니다. `gm.RENDER_VIEWER_CAMERA=True`(기본값)라서 헤드리스에서도 1280×720 뷰어 카메라를 매 step 렌더링하기 때문입니다.
- 뷰어가 필요 없으면 `og.Environment` 생성 전에 끕니다.
  ```python
  from omnigibson.macros import gm
  gm.RENDER_VIEWER_CAMERA = False
  ```
  Rs_int + R1Pro 기준으로 23 → 28 steps/s, GPU 100% → 약 40%, 117 W → 53 W가 됐습니다(별도 확인 실행, 원본 데이터 미포함).
  - 단, `enable_viewer_camera_teleoperation()`을 부르는 공식 예제(behavior_env_demo, navigation_env_demo)는 이 설정에서 AssertionError가 납니다.
  - `omnigibson.eval.eval`에는 끄는 옵션이 없습니다.

### CPU 수치는 부풀려져 있음

- step 중에는 10–15코어가 바쁘게 표시됩니다. 그러나 스레드별로 샘플링해 보면 메인 스레드는 약 0.5코어만 쓰고, 나머지는 대기하며 도는 작업 스레드(carb.tasking, tbb 등)입니다(원본 데이터 미포함).
- 병목은 GPU이므로, 코어 수가 적은 장비에서도 속도가 코어 수에 비례해 떨어지지는 않을 것으로 봅니다(미검증).

### 첫 로드와 디스크

- 새 씬을 처음 로드하면 텍스처 캐시(`OmniGibson/appdata/global/cache/texturecache`)를 만듭니다. 그래서 로딩이 약 2배 걸리고(53초 vs 118초) 디스크도 씁니다. house_double_floor_lower 하나에 약 10 GB가 늘었습니다.
- 실행할 때마다 Kit 로그(약 3 MB)가 쌓이고, 비정상 종료하면 `/tmp`에 복호화된 USD 폴더가 남습니다.

### 여러 환경 (VectorEnvironment)

- 작은 씬(객체 21개/env)에서는 1개 → 4개로 늘려도 VRAM이 약 0.2 GB만 늘었습니다. 전체 처리량은 약 1.9배가 되고, 환경 하나당 속도는 절반이 됩니다.
- 풀 씬으로 여러 환경을 띄우면 VRAM이 더 필요합니다. 업스트림 [PR #2152](https://github.com/StanfordVL/BEHAVIOR-1K/pull/2152)의 RTX 5090(32 GB) 측정에서는 렌더링을 끈 BEHAVIOR 태스크 환경이 1개일 때 18.2 GB, 10개일 때 21.3 GB였습니다.

## 측정 방법

```bash
source scripts/og_env.sh
cd benchmark
python monitor.py --out results --name my_run -- python scenario.py --scene Rs_int --robot R1Pro --cam 128 --steps 300
```

- `monitor.py`가 기록하는 값:
  - `sys_used_delta_mb`: 시스템 RAM 사용 증가분 (주 지표)
  - `pss_mb`: 프로세스 트리 PSS
  - `gpu_mem_delta_mb`: GPU 메모리 증가분
  - `cpu_cores`: 바쁜 코어 수
  - `gpu_util`, `gpu_power_w`
- `rss_mb`는 자식 프로세스 약 27개의 공유 메모리를 중복 합산하므로 쓰지 마세요.
- 구간 정의:
  - 정상 상태: `scenario.py`의 `warmup_done → steps_done` 구간
  - 로딩 시간: 실행 시작부터 `warmup_done`까지
