# 문제 해결

## 설치

| 증상 | 원인 / 해결 |
|---|---|
| `setup.sh`가 `Primitives support requires CUDA Toolkit 12.8 and a matching 'nvcc'`로 멈춤 | PATH에 CUDA 12.8 `nvcc`가 없음. conda 환경 안에 `conda install cuda-compiler=12.8 cuda-toolkit=12.8 -c conda-forge --override-channels -y` 실행 ([[OmniGibson Setup]] 3.3) |
| CuRobo 빌드나 JIT에서 `cuda_runtime.h` 등을 찾지 못함 | `CUDA_HOME`, `CPATH`, `LIBRARY_PATH`가 설정되지 않음. activate.d 훅을 만든 뒤 `conda deactivate && conda activate behavior` |
| `import isaacsim`에서 EULA 동의를 묻느라 멈춤 | `export OMNI_KIT_ACCEPT_EULA=YES` (EULA에 동의한 경우) |
| `ERROR: Found existing Isaac Sim environment variables` | `unset EXP_PATH CARB_APP_PATH ISAAC_PATH` 후 새 셸에서 다시 실행 |
| `pip check`에 버전 충돌 몇 개 | Isaac Sim 패키지의 버전 고정 때문. 공식 설치에서도 생기며 동작에는 문제 없음 |
| `nvidia-smi`가 `NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver` | 드라이버 설치 후 재부팅하지 않았거나 Secure Boot MOK 등록을 건너뜀. `sudo reboot` 후 MOK 화면에서 Enroll MOK |
| `CondaToSNonInteractiveError` / `Terms of Service have not been accepted` | 기존 Anaconda/Miniconda의 defaults 채널 약관 때문. conda 명령에 `-c conda-forge --override-channels`를 붙이기(설치 스크립트는 이미 붙임) |
| `install_behavior.sh`가 `공식 setup.sh가 실패했습니다`로 끝남 | 로그 `~/BEHAVIOR-1K/setup-install.log`에서 원인을 확인하고, 고친 뒤 같은 명령을 다시 실행 ([[OmniGibson Setup]] 2.3) |
| `HydraEngine rtx failed creating scene renderer`에서 멈춤 | 지원하지 않는 GPU(기본값 0번)가 선택됨. `nvidia-smi`로 RTX GPU 번호를 확인해 `export OMNIGIBSON_GPU_ID=<번호>` |

## 데이터셋

| 증상 | 원인 / 해결 |
|---|---|
| `AssertionError: Data path ... does not exist!` | `OMNIGIBSON_DATA_PATH`가 틀렸거나 데이터셋이 없음 → [[Dataset Download]] |
| 다운로드 중 `No space left on device` | zip(31.5 GB)을 `/tmp`에 받기 때문. `mkdir -p /큰/디스크/tmp && TMPDIR=/큰/디스크/tmp bash setup/download_datasets.sh ...` |
| 다운로드가 끊긴 뒤 "already installed"라며 건너뜀 | 불완전한 폴더(예: `datasets/behavior-1k-assets`)를 지우고 다시 받기 |
| `OmniGibson robot assets version ... is older than the minimum` | `python -m omnigibson.utils.asset_utils --update_omnigibson_robot_assets` |

## 실행

| 증상 | 원인 / 해결 |
|---|---|
| 창을 띄우려다 실패하고 종료됨 | 디스플레이가 없는 SSH 환경. `export OMNIGIBSON_HEADLESS=1`. 헤드리스에서도 `[Warning] ... GLFW initialization failed.` 줄은 매번 몇 개 나오므로, 그 뒤로 계속 진행되면 정상 |
| `python: command not found` / `No module named 'omnigibson'` | 이 창에서 conda 환경이 활성화되지 않음 → `source scripts/og_env.sh` |
| 로딩이 몇 분째 출력 없이 멈춘 것 같음 | 처음 로드하는 씬은 셰이더 컴파일과 텍스처 캐시 생성으로 수 분 걸림. `nvidia-smi`, texturecache 크기, Kit 로그로 확인 ([[Running OmniGibson]] 6장) |
| 예제가 끝나지 않음 | scene_selector, robot_control_example은 무한 루프이고 ESC는 헤드리스에서 동작하지 않음 → Ctrl+C |
| `Robot config key 'type' is deprecated; use 'model' instead` | 로봇 설정을 `"type": "R1Pro"` 대신 `"model": "r1pro"`로 |
| 로봇 이름과 obs 키가 매번 달라짐 (`robot_abcdef`) | 로봇 설정에 `"name": "robot0"`처럼 이름을 고정 |
| BehaviorTask 로드 실패 (template 파일 없음) | 그 씬에 미리 샘플링된 활동이 아님. `python -u scripts/behavior_task_demo.py --scene <씬> --list`로 확인 |
| `AssertionError` in `enable_viewer_camera_teleoperation` | `gm.RENDER_VIEWER_CAMERA=False`로 둔 상태에서 뷰어를 쓰는 예제를 실행함 |
| `tee`로 남긴 로그에 `print` 출력이 없음 | 출력 버퍼링. `python -u`로 실행하거나 `print(..., flush=True)` |
| `CUDA out of memory` / VRAM 부족 | 다른 시뮬레이터나 모델이 GPU를 쓰고 있음. 한 GPU에 시뮬레이터는 하나만. 큰 씬은 약 8 GB 사용 |
| 로그에 `[Warning]`·`[Error]`가 많이 나옴 | 대부분 무시해도 됨: `deprecated`, `audio device is misconfigured`, `DLSS increasing input dimensions`, `RigidContactAPI cannot compute contacts`, `[py stderr] ... Casting input x to numpy array`. 실제 실패는 Python `Traceback` 후 셸로 돌아오는 경우 |
| 원격 화면 스트리밍(`OMNIGIBSON_REMOTE_STREAMING=webrtc` 또는 `native`)이 안 됨 | OmniGibson이 켜려는 확장(`omni.services.streamclient.webrtc`, `omni.kit.livestream.native`)이 Isaac Sim 5.1 pip 설치에 없음. Isaac Sim 자체의 `omni.kit.livestream.webrtc`는 설치돼 있지만 OmniGibson과의 연동은 검증하지 않음. 이미지나 영상으로 저장해서 확인 |

## 알려진 문제 (RTX 3060 12 GB에서 확인)

- **GPU dynamics와 R1Pro를 함께 쓰면 크래시가 납니다.**
  - `gm.USE_GPU_DYNAMICS=True` 상태로 Rs_int에서 R1Pro를 쓰면 첫 step에서 `PhysX Internal CUDA error ... Error code 700`(illegal memory access) 후 세그폴트가 났습니다(2회 재현). VRAM은 5.6 GB라 메모리 부족은 아닙니다.
  - 같은 씬에서 로봇 없이 켜면 정상이었습니다.
  - 유체·천 태스크는 GPU dynamics가 필요하므로 영향을 받을 수 있습니다.
  - BEHAVIOR-1K의 `tests/conftest.py`도 GPU dynamics를 켜므로, R1Pro를 쓰는 테스트가 같은 문제를 겪을 수 있습니다.
- **CuRobo(모션 플래닝)는 한 프로세스에 로봇 하나씩만 쓰세요.**
  - 로봇 하나당 최대 9.4–9.7 GB를 써서, 한 프로세스에서 여러 로봇을 연달아 쓰면 12 GB에서 OOM이 납니다.
  - Tiago는 `CuRoboMotionGenerator(..., use_default_embodiment_only=True)`(6.0 GB) 또는 `use_cuda_graph=False`(11.4 GB)가 필요합니다.
  - `StarterSemanticActionPrimitives`는 이 옵션을 넘기지 않으므로 Tiago primitives는 코드 수정이 필요합니다.
- **pytest 종료 코드가 항상 0입니다.** conftest가 끝에서 `og.shutdown()`으로 프로세스를 끝내기 때문입니다.
  - 결과는 마지막 줄의 `N failed, M passed`로 판단하세요.
  - 파이프로 보낼 때는 `PYTHONUNBUFFERED=1`이 있어야 요약 줄이 남습니다.

## 정리

```bash
# 시뮬레이터가 하나도 돌지 않을 때만 (nvidia-smi에 python 없음)
# 비정상 종료로 /tmp에 남은 복호화 USD 폴더
find /tmp -maxdepth 2 -user "$USER" -path '/tmp/tmp*/*.usd' -printf '%h\n' 2>/dev/null | sort -u | xargs -r du -sh   # 확인
find /tmp -maxdepth 2 -user "$USER" -path '/tmp/tmp*/*.usd' -printf '%h\n' 2>/dev/null | sort -u | xargs -r rm -rf   # 삭제

# import omnigibson / og.shutdown()마다 남는 빈 임시 폴더와 torch 임시 폴더 (각 수십 KB)
find /tmp -maxdepth 1 -user "$USER" -name 'tmp*' -type d -empty -delete 2>/dev/null
find /tmp -maxdepth 2 -user "$USER" -path '/tmp/tmp*/_remote_module_non_scriptable.py' -printf '%h\n' 2>/dev/null | xargs -r rm -rf

# 텍스처 캐시 (지우면 다음 로딩이 다시 느려짐)
du -sh ~/BEHAVIOR-1K/OmniGibson/appdata/global/cache/texturecache
```
