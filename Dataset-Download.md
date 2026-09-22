# BEHAVIOR 데이터셋 다운로드

OmniGibson은 BEHAVIOR 데이터셋(씬, 객체, 로봇 에셋)이 있어야 시뮬레이션을 돌릴 수 있습니다. 모든 데이터는 Hugging Face의 [`behavior-1k/zipped-datasets`](https://huggingface.co/datasets/behavior-1k/zipped-datasets)에서 받습니다.

## 1. 구성과 크기 (v3.9.2 기준)

| 데이터 | 내용 | zip 크기 | 압축 해제 후 |
|---|---|---|---|
| `behavior-1k-assets` (v3.9.0) | 씬 51개, 객체 카테고리 1829개, 입자/유체 시스템 996개 | 31.5 GB (29.3 GiB) | 약 35 GB (33 GiB) |
| `omnigibson-robot-assets` (v3.8.2) | 로봇 모델 14종 (a1, fetch, franka, r1, r1pro, tiago, turtlebot 등) | 0.64 GB | 약 3 GB (2.8 GiB) |
| `2026-challenge-task-instances` | 2026 BEHAVIOR Challenge 태스크 인스턴스 (씬 7개, 태스크 100개) | 0.11 GB | 약 0.65 GB (620 MiB) |
| `omnigibson.key` | 에셋 복호화 키 (라이선스에 동의하면 자동 설치) | | |

- 전체를 풀면 약 39 GB(36 GiB)입니다. 이 문서의 GB는 10진 단위이고, `du -h`는 GiB 단위로 표시합니다.
- **받는 동안 필요한 공간:**
  - zip은 임시 디렉터리(`TMPDIR`, 기본 `/tmp`)에 받은 뒤 압축을 풀고 지웁니다.
  - 따라서 임시 디렉터리에 **35 GB 이상**, 데이터 경로에 **40 GB 이상**의 여유가 필요합니다.
  - 둘이 같은 디스크라면 데이터셋에만 약 70 GB가 필요합니다. conda 환경 약 26 GB는 별도이며, 전체 권장 여유 100 GB는 [[OmniGibson Setup]]에 있습니다.
- 데모 데이터(학습용 궤적, 원본 1.44 TB / LeRobot 형식 3.27 TB)는 선택 사항이며 시뮬레이터 실행에는 필요 없습니다. 자세한 내용은 [공식 문서](https://behavior.stanford.edu/challenge/dataset.html)를 참고하세요.

## 2. 저장 위치

- 기본 위치는 `<BEHAVIOR-1K 저장소>/datasets`입니다(예: `~/BEHAVIOR-1K/datasets`). OmniGibson이 `omnigibson/macros.py`의 `determine_data_path()`에서 이 경로를 찾습니다.
- 다른 곳에 두려면 **폴더를 먼저 만들고**, 다운로드와 실행 모두 같은 값으로 환경 변수를 지정하세요. 폴더가 없으면 `import omnigibson`부터 실패합니다.
  ```bash
  mkdir -p /data/behavior-datasets
  export OMNIGIBSON_DATA_PATH=/data/behavior-datasets      # 설치·다운로드하는 셸에서 (install_behavior.sh도 이 위치에 받음)
  # 설치가 끝난 뒤 한 번 실행하면, 이후 conda activate(og_env.sh)할 때마다 자동으로 적용됨
  conda env config vars set -n behavior OMNIGIBSON_DATA_PATH=/data/behavior-datasets
  ```
- 경로가 틀리면 `import omnigibson`에서 곧바로 `AssertionError: Data path ... does not exist!`가 납니다.

설치 후 구조:

```
datasets/
├── behavior-1k-assets/
│   ├── scenes/        # Rs_int, Beechwood_0_int, house_single_floor, house_double_floor_lower, ...
│   ├── objects/
│   ├── systems/
│   └── metadata/
├── omnigibson-robot-assets/models/     # 로봇 14종: a1 fetch franka freight husky kinova locobot r1 r1pro stretch tiago turtlebot ur5e vx300s
│                                       #   (+ background, behavior_robot 폴더)
├── 2026-challenge-task-instances/
│   ├── scenes/<씬>/json/               # 미리 샘플링된 태스크 인스턴스 (train)
│   ├── scene_test/public/              # 평가용 인스턴스 (eval --mode public_test)
│   └── metadata/                       # available_tasks.yaml, B100_task_misc.csv, task.jsonl, task_custom_lists.json
└── omnigibson.key
```

## 3. 다운로드 방법

모든 방법은 OmniGibson이 설치된 conda 환경에서 실행합니다([[OmniGibson Setup]] 참고). **이미 받은 항목은 자동으로 건너뜁니다.**

### 방법 A. 설치할 때 같이 받기 (권장)

```bash
bash setup/install_behavior.sh --accept-nvidia-eula --accept-dataset-tos
```

- 내부적으로 공식 `setup.sh --dataset`을 실행합니다.
- `--accept-dataset-tos`를 빼면 라이선스 전문을 보여 주고 동의 여부를 묻습니다.

### 방법 B. 데이터셋만 따로 받기

```bash
source scripts/og_env.sh
bash setup/download_datasets.sh --accept-dataset-tos
mkdir -p /data/tmp && TMPDIR=/data/tmp bash setup/download_datasets.sh --accept-dataset-tos   # /tmp 공간이 부족할 때
bash setup/download_datasets.sh --only robot,challenge                     # 일부만 받기
```

이 스크립트는 받기 전에 여유 공간을 확인하고, 끝나면 설치된 데이터 목록을 보여 줍니다.

### 방법 C. 공식 명령 직접 사용

```bash
python -m omnigibson.utils.asset_utils --download_omnigibson_robot_assets
python -m omnigibson.utils.asset_utils --download_behavior_1k_assets --accept_license
python -m omnigibson.utils.asset_utils --download_2026_challenge_task_instances
python -m omnigibson.utils.asset_utils --update_omnigibson_robot_assets    # 로봇 에셋이 구버전일 때 재설치
```

## 4. 확인

```bash
bash setup/check_env.sh              # 데이터셋 3종 + 복호화 키 + 버전 확인
ls ~/BEHAVIOR-1K/datasets/behavior-1k-assets/scenes | wc -l    # 51
cat ~/BEHAVIOR-1K/datasets/behavior-1k-assets/VERSION          # 3.9.0
```

## 5. 주의사항

- **라이선스 (BEHAVIOR Data Bundle EULA):**
  - **비상업적 학술 연구**에만 쓸 수 있습니다.
  - OmniGibson 안에서만 써야 하고, 데이터를 추출하거나 리버스 엔지니어링하면 안 됩니다.
  - 데이터와 `omnigibson.key`는 **재배포할 수 없습니다**. git에 커밋하지 마세요. 레포의 `.gitignore`가 막아 둡니다.
- **다운로드가 중간에 끊겼다면:** 폴더가 이미 있으면 설치된 것으로 보고 건너뜁니다. 불완전한 폴더(예: `datasets/behavior-1k-assets`)를 지운 뒤 다시 받으세요. 임시 디렉터리에 남은 zip(`/tmp/tmpXXXXXXXX/`)도 지우세요.
- **새 씬을 처음 로드하면 디스크를 더 씁니다.** 텍스처 캐시(`OmniGibson/appdata/global/cache/texturecache`)가 생성되어, 큰 집 씬 하나에 약 10 GB가 늘었습니다.
