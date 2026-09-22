# OmniGibson 실행

[[OmniGibson Setup]]을 마친 뒤 시뮬레이션을 실행하는 방법입니다. 서버에 SSH로 접속해 **헤드리스**로 돌리는 경우를 기준으로 합니다.

## 1. 환경 준비 (접속할 때마다)

```bash
ssh <user>@<server>
tmux new -A -s og                 # og 세션이 있으면 붙고, 없으면 새로 만듦 (분리: Ctrl-b d, 새 창: Ctrl-b c)
cd ~/policy
source scripts/og_env.sh          # conda activate behavior + export OMNIGIBSON_HEADLESS=1
nvidia-smi                        # Processes에 python이 없으면 GPU가 비어 있음
```

- **tmux 안에서 실행하세요.** SSH가 끊겨도 시뮬레이션이 계속 돕니다.
- `og_env.sh` 없이 직접 활성화하려면 다음 세 줄을 실행합니다. `~/.bashrc`에 conda init이 없으면 매번 필요합니다.
  ```bash
  source ~/miniforge3/etc/profile.d/conda.sh
  conda activate behavior
  export OMNIGIBSON_HEADLESS=1
  ```
- `python: command not found`나 `No module named 'omnigibson'`이 나오면 그 창에서 conda 환경이 활성화되지 않은 것입니다. 새 tmux 창을 열 때마다 다시 활성화해야 합니다.
- **`OMNIGIBSON_HEADLESS=1`은 필수입니다.** SSH에는 디스플레이가 없어서, 이 값이 없으면 창을 띄우려다 실패합니다.
- **GPU 하나에 시뮬레이터는 하나만** 돌리세요. 큰 씬 하나가 VRAM을 약 8 GB 씁니다.

| 환경 변수 | 의미 |
|---|---|
| `OMNIGIBSON_HEADLESS=1` | 창 없이 실행 |
| `OMNIGIBSON_DATA_PATH` | 데이터셋 루트 (기본 `~/BEHAVIOR-1K/datasets`) |
| `OMNIGIBSON_APPDATA_PATH` | 캐시·로그 위치 (기본 `~/BEHAVIOR-1K/OmniGibson/appdata`) |
| `OMNIGIBSON_GPU_ID` | 사용할 GPU 번호 |
| `OMNIGIBSON_NO_OMNI_LOGS=1` | Kit 로그를 error 수준만 출력 |

이 문서의 경로는 기본 설치(`~/policy`, `~/BEHAVIOR-1K`) 기준입니다. `--b1k-dir`나 `OMNIGIBSON_DATA_PATH`를 바꿨다면 그 경로로 바꿔 읽으세요.

## 2. 공식 예제

```bash
python -m omnigibson.examples.environments.behavior_env_demo      # R1Pro + BEHAVIOR 태스크, 약 2분 뒤 스스로 끝남
python -m omnigibson.examples.environments.navigation_env_demo    # 스스로 끝남
python -m omnigibson.examples.environments.vector_env_demo        # 여러 환경 동시 실행, 스스로 끝남
python -m omnigibson.examples.scenes.scene_selector               # 끝나지 않음 → Ctrl+C
python -m omnigibson.examples.robots.robot_control_example        # control mode는 1(random). 끝나지 않음 → Ctrl+C
```

- **번호 입력:** 예제는 시작할 때 번호 선택을 묻습니다(`choose_from_options`).
  - behavior_env_demo는 `Choose a online object sampling (enter a number from 1 to 2):`에서 **1**을 입력합니다(미리 샘플링된 캐시 사용, Enter만 쳐도 1).
  - 입력 없이 돌리려면 답을 파이프로 넘깁니다. 예: `printf '17\n2\n' | python -m omnigibson.examples.scenes.scene_selector` (Rs_int, 전체 로드)
  - scene_selector의 씬 번호는 `ls` 순서가 아니라 대문자로 시작하는 이름이 먼저 오는 순서입니다. `Rs_int`는 17번입니다.
- **종료:** `Press ESC to quit`가 나와도 SSH에서는 ESC가 동작하지 않습니다. **Ctrl+C**로 끝내세요. 약 2초 안에 정상 정리되고 종료됩니다.
- 키보드로 카메라나 로봇을 조작하는 기능(CameraMover, teleop)은 헤드리스에서 쓸 수 없습니다.
- 예제 목록: BEHAVIOR-1K의 `docs/getting_started/examples.md`

## 3. 최소 스크립트: `scripts/quickstart.py`

씬과 로봇을 띄워 랜덤 행동을 한 뒤 카메라 이미지를 PNG로 저장합니다. Rs_int 기준 약 1분 걸립니다.

```bash
python -u scripts/quickstart.py                                   # Rs_int + r1pro, 100 step
python -u scripts/quickstart.py --scene Beechwood_0_int --steps 300
python -u scripts/quickstart.py --scene house_double_floor_lower --rooms kitchen living_room
python -u scripts/quickstart.py --robot fetch --cam 256 --out /tmp/og
python -u scripts/quickstart.py --no-viewer                       # 뷰어 카메라 끄기 (Rs_int + R1Pro에서 약 20% 빠름)
```

- 결과(각 `--cam` 해상도):
  - 헤드 카메라: `~/og_outputs/robot0_zed_link_Camera_0.png`
  - 손목 카메라: `robot0_left_realsense_link_Camera_0.png`, `robot0_right_realsense_link_Camera_0.png`

핵심 코드:

```python
import os
os.environ.setdefault("OMNIGIBSON_HEADLESS", "1")   # omnigibson import 전에 설정
import torch as th
import omnigibson as og

cfg = {
    "scene": {"type": "InteractiveTraversableScene", "scene_model": "Rs_int"},   # 빈 씬: {"type": "Scene"}
    "robots": [{
        "model": "r1pro",        # 소문자 모델 ID. "type": "R1Pro"는 deprecated 경고
        "name": "robot0",        # 고정하지 않으면 robot_<랜덤6자>가 되어 obs 키가 매번 달라짐
        "obs_modalities": ["rgb", "depth"],
        "action_normalize": True,
        "action_type": "continuous",
    }],
    "task": {"type": "DummyTask"},
}
env = og.Environment(configs=cfg)
obs, info = env.reset()
robot = env.robots[0]
# obs[robot.name][센서 이름][modality], 예: obs["robot0"]["robot0:zed_link:Camera:0"]["rgb"] -> (128, 128, 4) uint8
print(robot.controller_order, robot.action_dim)   # ['base','trunk','arm_left','gripper_left','arm_right','gripper_right'] 21
for i in range(100):
    obs, reward, terminated, truncated, info = env.step(th.as_tensor(robot.action_space.sample(), dtype=th.float32) * 0.1)
og.shutdown()   # 반드시 마지막에 호출. 프로세스가 여기서 끝나므로 결과 저장은 그 전에
```

설정 바꾸기:

| 바꿀 것 | 방법 |
|---|---|
| 씬 | `scene_model`. 목록: `ls ~/BEHAVIOR-1K/datasets/behavior-1k-assets/scenes` |
| 일부 방만 로드 | scene에 `"load_room_types": ["kitchen", "living_room"]`. 로딩이 빨라지고 메모리도 덜 씀 |
| 로봇 | `model`에 로봇 폴더 이름: a1 fetch franka freight husky kinova locobot r1 r1pro stretch tiago turtlebot ur5e vx300s |
| 카메라 해상도 | 로봇 설정에 `"sensor_config": {"VisionSensor": {"sensor_kwargs": {"image_height": 256, "image_width": 256}}}` (기본 128) |
| 뷰어 카메라 끄기 | `og.Environment` 생성 전에 `from omnigibson.macros import gm; gm.RENDER_VIEWER_CAMERA = False` |

## 4. BEHAVIOR 태스크: `scripts/behavior_task_demo.py`

OmniGibson의 `configs/r1pro_behavior.yaml`을 불러옵니다. 이 설정은 house_double_floor_lower 씬에서 living_room과 kitchen만 로드하고, R1Pro 로봇과 BehaviorTask를 씁니다.

```bash
python -u scripts/behavior_task_demo.py --list                              # 이 씬에서 가능한 활동 목록 (32개)
python -u scripts/behavior_task_demo.py                                     # picking_up_trash
python -u scripts/behavior_task_demo.py --activity make_microwave_popcorn
python -u scripts/behavior_task_demo.py --scene house_single_floor --activity <활동> --all-rooms
```

- **바로 로드되는 활동:** 미리 샘플링된 인스턴스가 있는 활동만 됩니다.
  - 위치: `~/BEHAVIOR-1K/datasets/2026-challenge-task-instances/scenes/<씬>/json/<씬>_task_<활동>_0_0_template.json`
  - 다른 활동은 그 활동이 있는 씬으로 `--scene`을 바꿔야 합니다.
- **방 제한 해제:** 기본 설정은 방 두 개만 로드합니다. 태스크 물체가 다른 방에 있으면 `--all-rooms`를 붙입니다.

## 5. 2026 챌린지 공식 평가: `scripts/run_eval_smoke.sh`

BEHAVIOR-1K의 `omnigibson.eval.eval`을 zero-action 정책(`--policy local`)으로 돌려 평가 파이프라인을 확인합니다.

```bash
bash scripts/run_eval_smoke.sh                                   # turning_on_radio, 300 step, 영상 저장
TASK=make_microwave_popcorn STEPS=100 bash scripts/run_eval_smoke.sh
FULLRES=1 bash scripts/run_eval_smoke.sh                         # 헤드 720² + 손목 480² RGB-D
```

같은 동작을 직접 실행하는 명령:

```bash
python -u -m omnigibson.eval.eval --task-name turning_on_radio --policy local --max-steps 300 \
    --output-dir ~/b1k_eval --write-video
```

- **소요 시간:** 로딩 약 90초, 300 step에 약 25초. 기본으로 헤드리스입니다.
- **정책 옵션:**
  - `--policy local`은 모든 행동이 0이므로 `success=False q_score=0.0`이 정상입니다.
  - `--policy`를 빼면 기본값 websocket이 되어, 정책 서버(`--host 127.0.0.1 --port 8000`)를 기다립니다.
- **결과 위치:** 마지막에 `Result: ... -> <json 경로>`가 나오면 끝난 것입니다.
  - 결과 JSON: `~/b1k_eval/json/<task>_<instance>_<rollout>.json`
  - 영상: `~/b1k_eval/videos/`
- **태스크 목록(100개):** `grep -E '^[^ ].*:$' ~/BEHAVIOR-1K/datasets/2026-challenge-task-instances/metadata/available_tasks.yaml | tr -d ':'`
- 자세한 내용: [BEHAVIOR Challenge 평가 문서](https://behavior.stanford.edu/challenge/evaluation.html)

## 6. 로그, 진행 확인, 중단, 결과 받기

- **로그 남기기:** `python -u script.py 2>&1 | tee run.log` 형태로 실행합니다. 모듈이면 `python -u -m ...`입니다.
  - `-u`가 없으면 `print()` 출력이 버퍼에 남은 채 `og.shutdown()`에서 프로세스가 끝나 로그에서 사라집니다.
- **멈춘 건지 확인하기:** 정상이라면 로그가 이 순서로 나옵니다.
  1. `Welcome to OmniGibson!` (약 10초)
  2. `Imported scene 0.` (작은 씬 30–45초, 큰 집 1–2분. **처음 로드하는 씬은 출력 없이 몇 분** 걸릴 수 있음)
  3. step 중에는 출력이 거의 없음

  다른 tmux 창에서 다음으로 확인합니다.
  - `nvidia-smi`: 초기화 중 0%, 로드와 step 중 100%
  - 첫 로드 중에는 `du -sh ~/BEHAVIOR-1K/OmniGibson/appdata/global/cache/texturecache`가 계속 늘어남
  - Kit 로그: `tail -f $(ls -t ~/BEHAVIOR-1K/OmniGibson/appdata/local/logs/Kit/OmniGibson/3.9/kit_*.log | head -1)`
- **중단하기:** 실행 중인 창에서 **Ctrl+C**를 누르면 약 2초 안에 정리되고 끝납니다.
  - 다른 창에서 끝내려면 먼저 `pgrep -af "python .*<스크립트>"`로 대상을 확인하고, `pkill -INT -f "python .*<스크립트>"`를 보냅니다.
  - 그래도 남아 있으면 `kill -9 <PID>`를 씁니다.
  - SIGTERM이나 `kill -9`로 끝내면 `/tmp`에 복호화된 USD 폴더가 남습니다([[Troubleshooting]] 참고).
  - `nvidia-smi`에는 프로세스 이름이 `python`으로만 나옵니다. 어떤 스크립트인지는 `ps -o pid,args -p <PID>`로 확인합니다.
- **결과 받기:** OmniGibson의 원격 스트리밍 옵션(`OMNIGIBSON_REMOTE_STREAMING`)은 Isaac Sim 5.1 pip 설치에서 동작하지 않습니다. OmniGibson이 켜려는 `omni.services.streamclient.webrtc`, `omni.kit.livestream.native` 확장이 없기 때문입니다. 그래서 이미지나 영상으로 저장해서 내 PC로 받습니다.
  ```bash
  # 내 PC에서 실행. 원격 경로에 *가 있으면 따옴표로 감쌈
  scp '<user>@<server>:~/og_outputs/*.png' .
  scp -r <user>@<server>:~/b1k_eval/videos .
  ```
