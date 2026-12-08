<img src="https://capsule-render.vercel.app/api?type=waving&height=200&text=dhcndals2&desc=Robot%20Learning%20for%20Locomotion%20%26%20Manipulation&descAlignY=62&fontAlign=80&fontAlignY=38&descAlign=68&color=gradient" width="100%">

### 👋 About

강화학습과 비전으로 로봇이 **걷고(Locomotion) 다루게(Manipulation)** 만들고, 시뮬레이션에서 실제 로봇으로 옮기는 일을 합니다.

| 🦿 Locomotion | 🦾 Manipulation |
|---|---|
| IsaacLab 4족·이륜 다리 로봇 보행 RL | 로봇 손 in-hand 큐브 재배치 RL |
| 지연·접촉 랜덤화로 sim-to-real, 실기 배포 | 컨베이어 위 움직이는 물체 동적 파지 |
| ROS 2 Nav2·VSLAM waypoint 자율주행 | RealSense·OpenCV·YOLO 기반 인식과 파지 |

**공통:** IsaacLab / Isaac Sim 학습 → MuJoCo·Newton sim2sim 검증 → 실기 배포

<br>

### 🚀 Projects

#### 🦿 Locomotion

| | 프로젝트 | 내용 | 기술 |
|:-:|---|---|---|
| 🐕 | **Quadruped MoE-CTS Locomotion** <sub>(회사, 비공개)</sub> | 52 kg 4족 로봇 MoE-CTS 보행 정책, 실기 배포. 지연·접촉 랜덤화로 sim-to-real 차이 해결 | IsaacLab · MuJoCo · Rust |
| 🛞 | [**Wheel-Legged Balance RL**](https://github.com/dhcndals2/wheel-legged-balance-rl) | 이륜 다리 밸런싱 로봇 균형·주행 RL, MuJoCo 검증, Jetson 배포 스펙 | IsaacLab · MuJoCo · Jetson |
| 🐾 | [**SpotMicro: RL → Classic Control**](https://github.com/dhcndals2/spotmicro-rl-to-classic-control) | 소형 4족 로봇 RL 보행 시도와 전통 제어로의 전환 | IsaacLab · RSL-RL |

#### 🦾 Manipulation

| | 프로젝트 | 내용 | 기술 |
|:-:|---|---|---|
| 🖐 | **Dexterous Hand Cube Reorientation** <sub>(회사, 비공개)</sub> | Robotis HX5 로봇 손 in-hand 큐브 재배치 RL, Newton·MuJoCo sim2sim, 실기 시연 | IsaacLab · Newton · MuJoCo |
| 📦 | [**Conveyor Dynamic Grasping**](https://github.com/dhcndals2/conveyor-dynamic-grasping-dobot) | 움직이는 컨베이어 위 물체를 위치 예측으로 동적 파지, 색·높이 분류 적재, TurtleBot 물류 연동 | RealSense · OpenCV · YOLO · ROS 2 |

#### 🦿 + 🦾 Mobile Manipulation

| | 프로젝트 | 내용 | 기술 |
|:-:|---|---|---|
| 🏭 | [**Pipe Inspection: Spot Navigation**](https://github.com/dhcndals2/pipe-inspection-spot-navigation) | 4족 로봇 공장 정찰·point-to-point 자율주행, 부서진 파이프 감지 후 로봇팔이 맞는 파이프를 카메라로 인식해 파지 | Isaac Sim · Nav2 · VSLAM · OpenCV |

#### 📚 Study

| | 프로젝트 | 내용 | 기술 |
|:-:|---|---|---|
| 🧩 | [**SSAFY Algorithm**](https://github.com/dhcndals2/ssafy-algorithm) | SW 역량테스트 모의·그래프·시뮬레이션 문제 풀이 | C++ |
| 📚 | [**SSAFY Coursework**](https://github.com/dhcndals2/ssafy-coursework) | 로봇 수학, ROS 2, Vue/Node 과제 | MATLAB · ROS 2 · Vue |

<br>

### 🛠 Tech Stack

**Languages**<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white">
<img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white">

**Robot Learning & Simulation**<br>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white">
<img src="https://img.shields.io/badge/Isaac%20Sim%20%2F%20IsaacLab-76B900?style=for-the-badge&logo=nvidia&logoColor=white">
<img src="https://img.shields.io/badge/MuJoCo-2D6FB7?style=for-the-badge&logo=&logoColor=white">
<img src="https://img.shields.io/badge/Newton-76B900?style=for-the-badge&logo=nvidia&logoColor=white">
<img src="https://img.shields.io/badge/Gymnasium-0081A5?style=for-the-badge&logo=&logoColor=white">

**Robotics & Vision**<br>
<img src="https://img.shields.io/badge/ROS%202-22314E?style=for-the-badge&logo=ros&logoColor=white">
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white">
<img src="https://img.shields.io/badge/YOLO-111F68?style=for-the-badge&logo=&logoColor=white">
<img src="https://img.shields.io/badge/Intel%20RealSense-0071C5?style=for-the-badge&logo=intel&logoColor=white">

**Hardware**<br>
<img src="https://img.shields.io/badge/Jetson-76B900?style=for-the-badge&logo=nvidia&logoColor=white">
<img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white">
<img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white">

**Tools**<br>
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=white">
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white">

