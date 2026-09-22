# OmniGibson 설치

BEHAVIOR-1K v3.9.2(OmniGibson + Isaac Sim 5.1.0)를 Ubuntu에 설치하는 방법입니다. 레포의 `setup/install_behavior.sh`로 한 번에 설치할 수 있고, 같은 절차를 [수동 설치](#3-수동-설치-스크립트가-하는-일)에 명령 단위로 적어 두었습니다.

## 1. 요구 사양

| 항목 | BEHAVIOR 공식 요구 사양 | Isaac Sim 5.1 최소 사양 | 검증 환경 |
|---|---|---|---|
| OS | Ubuntu 22.04+ / Windows 10+ | Ubuntu 22.04/24.04 | Ubuntu 24.04 |
| GPU | NVIDIA RTX 2070+ | RTX 4080 | RTX 3060 |
| VRAM | 8 GB+ | 16 GB | 12 GB |
| RAM | 32 GB+ | 32 GB | 32 GB |
| 디스크 | 명시 없음 | SSD 50 GB | 설치 후 약 75 GB 사용 |
| 드라이버 | 명시 없음 | 580.65.06에서 테스트됨 | 580.178 |

- **RT 코어가 있는 RTX GPU가 필수입니다.** RT 코어가 없는 A100, H100 등은 지원하지 않습니다. L40, A10, A40처럼 RT 코어가 있는 데이터센터 GPU는 해당하지 않습니다.
- RTX 3060 12 GB에서도 큰 씬과 공식 평가가 모두 돌아갑니다(VRAM 약 8 GB). 자세한 수치는 [[Resource Usage]]에 있습니다.
- **디스크:** **여유 100 GB 이상을 권장합니다.**

  | 항목 | 크기 |
  |---|---|
  | conda 환경 (Isaac Sim 11 GB 포함) | 약 26 GB |
  | 데이터셋 | 약 36 GB. 받는 동안 zip 29 GB가 임시로 추가됨 |
  | 텍스처·셰이더 캐시 | 씬을 로드할수록 증가, 약 12 GB+ |
- 시스템 CUDA는 필요 없습니다. PyTorch는 자체 CUDA 런타임을 쓰고, CuRobo 빌드용 CUDA 12.8 toolkit은 conda 환경 안에 설치합니다.

## 2. 자동 설치 (권장)

### 2.1 사전 준비 (새 Ubuntu 머신에서 한 번만)

```bash
# NVIDIA 드라이버 580 이상 (nvidia-smi가 이미 되면 건너뜀)
sudo ubuntu-drivers list                  # 설치 가능한 버전 확인
sudo apt install -y nvidia-driver-580     # nvidia-headless-580은 Vulkan 드라이버(libnvidia-gl)가 없어 렌더링이 안 됨
sudo reboot                               # Secure Boot가 켜져 있으면 재부팅 때 MOK 화면에서 Enroll MOK
nvidia-smi                                # GPU 이름과 드라이버 버전이 나오면 OK

sudo apt install -y git curl tmux
sudo apt install -y openssh-server        # 이 머신에 SSH로 접속할 경우 (Ubuntu Desktop에는 기본으로 없음)
```

- CUDA toolkit, gcc, Python은 따로 설치하지 않습니다. 설치 스크립트가 conda 환경 안에 넣습니다.
- 이후 명령은 모두 `sudo` 없이 일반 사용자로 실행합니다.
- SSH는 비밀번호 대신 키로 접속하세요. 내 PC에서 `ssh-copy-id <user>@<server>`를 실행하면 됩니다.

### 2.2 설치

```bash
tmux new -A -s install      # SSH로 설치하면 필수: 끊겨도 계속 진행 (다시 붙기: tmux attach -t install)
git clone https://github.com/inner-king/policy.git ~/policy && cd ~/policy

bash setup/install_behavior.sh --dry-run                                   # 실행할 명령만 확인
bash setup/install_behavior.sh --accept-nvidia-eula --accept-dataset-tos   # 전체 설치
```

설치 후 디렉터리:

| 경로 | 내용 |
|---|---|
| `~/policy` | 이 레포. 위키의 `setup/…`, `scripts/…` 명령은 모두 여기서 실행 |
| `~/BEHAVIOR-1K` | 설치 스크립트가 clone. OmniGibson 소스, `datasets/`, 캐시 `OmniGibson/appdata/` 포함. 직접 받을 필요 없음 |
| `~/miniforge3` | conda. 환경 이름은 `behavior` |

- **입력이 필요한 곳:** 두 `--accept-*` 플래그를 붙이면 끝날 때까지 아무것도 묻지 않습니다.
  - 플래그를 빼면 공식 `setup.sh`가 약관 전문을 보여 주고 `Do you accept ALL of the above terms? (y/N)`를 **한 번** 묻습니다. 시점은 conda 환경, CUDA 설치, clone이 끝난 뒤(시작 후 몇 분)이고, 답할 때까지 멈춰 있습니다.
  - 약관을 처음 본다면 플래그 없이 실행해서 읽고 `y`를 입력하세요.
- **단계별 소요 시간:** 검증 환경 기준 총 약 30분이고, 대부분 네트워크 속도에 비례합니다.

  | 단계 | 시간 |
  |---|---|
  | 사전 점검, Miniforge, conda 환경, CUDA 12.8, BEHAVIOR-1K clone | 수 분 |
  | PyTorch 2.7.0 | 약 2분 |
  | OmniGibson + CuRobo 빌드 | 약 7분 |
  | Isaac Sim 5.1 휠 (다운로드 약 5 GB) | 약 4분 |
  | 데이터셋 (zip 약 32 GB 다운로드 + 압축 해제) | 약 15분 |

| 옵션 | 설명 |
|---|---|
| `--accept-nvidia-eula` | [NVIDIA Isaac Sim EULA](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement)에 동의 |
| `--accept-dataset-tos` | BEHAVIOR Data Bundle EULA(비상업적 학술 연구 전용)에 동의 |
| `--no-dataset` | 데이터셋 생략. 나중에 `setup/download_datasets.sh`로 받습니다 ([[Dataset Download]]) |
| `--no-primitives` | CuRobo(모션 플래닝) 생략. CUDA toolkit 설치도 생략됩니다 |
| `--no-joylo`, `--no-eval` | 텔레오퍼레이션 / 평가 의존성 생략. `--no-joylo`는 `--no-eval`도 적용합니다(공식 평가에 JoyLo가 필요) |
| `--env NAME` | conda 환경 이름 (기본 `behavior`) |
| `--b1k-dir DIR` | BEHAVIOR-1K clone 위치 (기본 `~/BEHAVIOR-1K`) |
| `--conda-dir DIR` | conda가 없을 때 Miniforge 설치 위치 (기본 `~/miniforge3`) |
| `--tag TAG` | BEHAVIOR-1K 버전 태그 (기본 `v3.9.2`) |
| `--skip-checks` | GPU·디스크 사전 점검 실패를 무시 |

- 이미 있는 conda, conda 환경, clone은 재사용합니다.
- `--env`나 `--conda-dir`를 바꿨다면 활성화할 때도 같은 값을 주세요.
  ```bash
  CONDA_DIR=<conda 경로> OG_ENV=<환경 이름> source scripts/og_env.sh
  ```

### 2.3 설치가 중간에 실패했을 때

- 로그는 화면에 나옵니다. 공식 `setup.sh` 부분은 `~/BEHAVIOR-1K/setup-install.log`에도 남습니다(실행할 때마다 덮어씀).
- 원인을 고친 뒤 **같은 명령을 다시 실행**하면 이어서 진행합니다.
  - Miniforge, conda 환경, CUDA 12.8, BEHAVIOR-1K clone: 있으면 재사용
  - PyTorch, OmniGibson, CuRobo: pip가 다시 확인하고 빠진 것만 설치
  - Isaac Sim: `import isaacsim`이 되면 건너뜀
  - 데이터셋: 폴더가 있으면 건너뜀. **받다가 끊겼다면** 불완전한 폴더와 `/tmp/tmp*/`에 남은 zip을 먼저 지우세요([[Dataset Download]] 5장).
- 데이터셋 단계만 실패했다면 `source scripts/og_env.sh && bash setup/download_datasets.sh --accept-dataset-tos`만 다시 실행해도 됩니다.
- 처음부터 다시 하려면 [5. 제거](#5-제거)를 한 뒤 설치합니다.

## 3. 수동 설치 (스크립트가 하는 일)

### 3.1 Miniforge

Anaconda 기본 채널의 ToS 동의가 필요 없도록 conda-forge 기반 Miniforge를 씁니다. 이미 conda가 있으면 건너뛰세요.

```bash
curl -fsSL -o /tmp/Miniforge3.sh https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
bash /tmp/Miniforge3.sh -b -p ~/miniforge3
source ~/miniforge3/etc/profile.d/conda.sh
```

### 3.2 conda 환경

```bash
conda create -n behavior python=3.11 pip "setuptools>=71,<81" wheel -c conda-forge --override-channels -y
conda activate behavior
```

`--override-channels`는 기존 Anaconda/Miniconda의 defaults 채널을 쓰지 않게 해서 ToS 오류를 피합니다.

### 3.3 CUDA 12.8 toolkit (CuRobo / `--primitives`용)

공식 `setup.sh --primitives`는 PATH에 CUDA 12.8 `nvcc`가 있어야 진행됩니다. 시스템 CUDA를 건드리지 않도록 conda 환경 안에 설치합니다.

```bash
conda install cuda-compiler=12.8 cuda-toolkit=12.8 -c conda-forge --override-channels -y
```

CuRobo를 빌드하고 JIT 컴파일할 때 헤더와 라이브러리를 찾도록, 환경을 활성화할 때 실행되는 훅을 만듭니다. 이 훅은 bash와 zsh에서 모두 동작합니다.

```bash
mkdir -p $CONDA_PREFIX/etc/conda/activate.d $CONDA_PREFIX/etc/conda/deactivate.d
cat > $CONDA_PREFIX/etc/conda/activate.d/zz_behavior.sh <<'EOF'
for _behavior_v in CUDA_HOME CUDACXX CUDA_PATH CPATH LIBRARY_PATH LD_LIBRARY_PATH OMNI_KIT_ACCEPT_EULA; do
  eval "_BEHAVIOR_OLD_${_behavior_v}=\"\${${_behavior_v}-}\"; export _BEHAVIOR_OLD_${_behavior_v}"
done
unset _behavior_v
export CUDA_HOME="$CONDA_PREFIX"
export CUDACXX="$CONDA_PREFIX/bin/nvcc"
export CUDA_PATH="$CUDA_HOME"
export CPATH="$CONDA_PREFIX/targets/x86_64-linux/include${CPATH:+:$CPATH}"
export LIBRARY_PATH="$CONDA_PREFIX/targets/x86_64-linux/lib${LIBRARY_PATH:+:$LIBRARY_PATH}"
export LD_LIBRARY_PATH="$CONDA_PREFIX/targets/x86_64-linux/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export OMNI_KIT_ACCEPT_EULA=YES   # Isaac Sim EULA에 동의한 경우에만
EOF
cat > $CONDA_PREFIX/etc/conda/deactivate.d/zz_behavior.sh <<'EOF'
for _behavior_v in CUDA_HOME CUDACXX CUDA_PATH CPATH LIBRARY_PATH LD_LIBRARY_PATH OMNI_KIT_ACCEPT_EULA; do
  eval "_behavior_old=\"\${_BEHAVIOR_OLD_${_behavior_v}-}\""
  if [ -n "$_behavior_old" ]; then eval "export ${_behavior_v}=\"\$_behavior_old\""; else unset "$_behavior_v"; fi
  unset "_BEHAVIOR_OLD_${_behavior_v}"
done
unset _behavior_old _behavior_v
EOF
conda deactivate && conda activate behavior
nvcc -V | tail -2          # release 12.8 확인
```

`OMNI_KIT_ACCEPT_EULA=YES`가 없으면 `isaacsim`을 직접 import할 때 EULA 동의를 묻느라 멈춥니다. OmniGibson은 시뮬레이터를 띄울 때 이 값을 스스로 설정합니다.

### 3.4 BEHAVIOR-1K 설치

```bash
git clone --depth 1 --branch v3.9.2 https://github.com/StanfordVL/BEHAVIOR-1K.git ~/BEHAVIOR-1K
cd ~/BEHAVIOR-1K
./setup.sh --omnigibson --bddl --joylo --eval --primitives --dataset \
           --accept-nvidia-eula --accept-dataset-tos 2>&1 | tee setup-install.log
```

`setup.sh`는 다음을 설치합니다.
- PyTorch 2.7.0 (cu128)과 `numpy<2`
- BDDL, OmniGibson (editable)
- Isaac Sim 5.1.0: pypi.nvidia.com의 휠 26개 (다운로드 약 4.8 GB, 설치 후 약 11 GB)
- JoyLo, `torch-cluster`(eval), CuRobo(primitives)
- 데이터셋

`--new-env`를 쓰지 않았으므로 **이미 활성화된 conda 환경**에 설치합니다.

## 4. 설치 확인

```bash
cd ~/policy
source scripts/og_env.sh           # conda activate behavior + OMNIGIBSON_HEADLESS=1
bash setup/check_env.sh            # GPU, python, 패키지, 데이터셋, 디스크 점검 (수 초)
bash setup/check_env.sh --sim      # 빈 씬을 헤드리스로 띄워 20 step 실행
```

- 정상이면 모든 항목이 `[OK]`로 나오고, `--sim` 결과에 `load+20steps=...s`가 표시됩니다.
- **첫 실행은 셰이더 컴파일 때문에 수 분 걸릴 수 있습니다.** 이후에는 약 30초입니다.
- `pip check`에 Isaac Sim이 버전을 고정한 패키지 충돌이 몇 개 나오는데, 공식 설치에서도 생기는 현상이며 동작에는 문제가 없었습니다.
- `[FAIL]`이 있으면 [[Troubleshooting]]의 '설치' 절을 보세요.
- 다음 단계: [[Running OmniGibson]]

## 5. 제거

```bash
conda deactivate
conda env remove -n behavior
rm -rf ~/BEHAVIOR-1K           # 저장소 + 데이터셋 + 캐시(OmniGibson/appdata)
```
