# Welcome to repository 'policy'

- BEHAVIOR: https://behavior.stanford.edu/

## BEHAVIOR-1K / OmniGibson

### 처음이라면 이 순서로

1. [[OmniGibson Setup]]
   - 사전 준비(NVIDIA 드라이버, git, tmux)를 합니다.
   - `setup/install_behavior.sh`로 설치합니다. 데이터셋을 포함해 30분~수 시간 걸립니다.
2. `bash setup/check_env.sh --sim`으로 설치를 확인합니다.
3. [[Running OmniGibson]]을 따라 SSH + tmux 환경에서 헤드리스로 실행합니다.
4. 막히면 [[Troubleshooting]]을 봅니다.

### 페이지

| 페이지 | 내용 |
|---|---|
| [[OmniGibson Setup]] | 요구 사양, 사전 준비, 자동 설치 스크립트, 수동 설치 절차, 설치 확인 |
| [[Running OmniGibson]] | SSH/헤드리스 실행, 공식 예제, 직접 스크립트 작성, BEHAVIOR 태스크, 챌린지 평가 |
| [[Dataset Download]] | BEHAVIOR 데이터셋 구성, 따로 받는 방법, 필요한 디스크 공간, 라이선스 |
| [[Resource Usage]] | RAM, VRAM, CPU, GPU 사용량 실측 결과 (RTX 3060 12 GB) |
| [[Troubleshooting]] | 자주 겪는 문제와 해결 방법 |

설치 스크립트와 예제 코드는 레포 [main 브랜치](https://github.com/inner-king/policy)에 있습니다. 명령만 빨리 보려면 [README의 빠른 시작](https://github.com/inner-king/policy#빠른-시작)을 보세요.

- 기준 버전: BEHAVIOR-1K `v3.9.2`, Isaac Sim `5.1.0`, Python `3.11`
- 검증 환경: Ubuntu 24.04, RTX 3060 12 GB, RAM 32 GB
