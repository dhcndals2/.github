<p align="center"><img src="https://raw.githubusercontent.com/dhcndals2/.github/main/profile/banner.svg" width="100%" alt="Chungmin Oh (@dhcndals2) — Robot Learning for Locomotion & Manipulation"></p>

<p align="center">
강화학습과 비전으로 로봇이 <b>걷고</b>(Locomotion) <b>다루게</b>(Manipulation) 만들고,<br>
시뮬레이션에서 학습한 정책을 실제 로봇으로 옮기는 일을 합니다.
</p>

<p align="center"><code>IsaacLab 학습</code> → <code>MuJoCo · Newton sim2sim</code> → <code>실기 배포</code></p>

## 🚀 Featured Projects

<table>
<tr>
<td colspan="2" valign="top">

### 🐕 [Quadruped MoE-CTS Locomotion (52 kg, 실기 배포)](https://github.com/dhcndals2/quadruped_moe_cts_showcase)

<a href="https://github.com/dhcndals2/quadruped_moe_cts_showcase"><img src="https://raw.githubusercontent.com/dhcndals2/quadruped_moe_cts_showcase/main/media/s92d_real.gif" height="200" alt="52 kg quadruped real-robot walking (S92d)"></a> <a href="https://github.com/dhcndals2/quadruped_moe_cts_showcase"><img src="https://raw.githubusercontent.com/dhcndals2/quadruped_moe_cts_showcase/main/media/sim2sim.gif" height="200" alt="MuJoCo sim2sim"></a>

52 kg 자작 4족 로봇 강화학습 보행 정책 단독 개발. 실기 로그로 제어 지연(실기 약 60 ms)을 Sim-to-Real Gap 주원인으로 규명하고, 지연·접촉 랜덤화로 실기 발 미끄러짐 해소 (최종 S92d 실기 배포)

`IsaacLab` `MoE-CTS` `PPO` `MuJoCo sim2sim`

▶ [실기 보행 영상](https://github.com/dhcndals2/quadruped_moe_cts_showcase/blob/main/video/s92d_real.mp4) · [sim2sim 영상](https://github.com/dhcndals2/quadruped_moe_cts_showcase/blob/main/video/sim2sim.mp4)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛞 [X-STRIX: Wheel-Legged Patrol RL](https://github.com/dhcndals2/wheel-legged-balance-rl)

<a href="https://github.com/dhcndals2/wheel-legged-balance-rl"><img src="https://raw.githubusercontent.com/dhcndals2/wheel-legged-balance-rl/main/media/final_run.gif" height="170" alt="Wheel-legged final run"></a>

순찰용 이륜 다리 로봇 균형·주행 강화학습, System ID·Domain Randomization으로 실기 적용 (경사 15°, 계단 8 cm)

`IsaacLab` `VLA` `Jetson`

▶ [최종 주행 영상](https://youtu.be/F-gNUBWQmbg)

</td>
<td width="50%" valign="top">

### 📦 [Conveyor Dynamic Grasping](https://github.com/dhcndals2/conveyor-dynamic-grasping-dobot)

<a href="https://github.com/dhcndals2/conveyor-dynamic-grasping-dobot"><img src="https://raw.githubusercontent.com/dhcndals2/conveyor-dynamic-grasping-dobot/main/media/dynamic_pick_top.gif" height="170" alt="Conveyor dynamic picking"></a>

움직이는 컨베이어 위 물체를 위치 예측으로 동적 파지, TurtleBot 물류 연동

`RealSense` `OpenCV` `YOLO` `ROS 2`

▶ [동적 파지 시연 영상](https://youtu.be/Z0qvafFUvIA)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏭 [Pipe Inspection Robot](https://github.com/dhcndals2/pipe-inspection-spot-navigation)

<a href="https://github.com/dhcndals2/pipe-inspection-spot-navigation"><img src="https://raw.githubusercontent.com/dhcndals2/pipe-inspection-spot-navigation/main/media/arm_pipe_grasp.gif" height="170" alt="Vision pipe grasping"></a>

4족 로봇 공장 정찰·자율주행 + 로봇팔 카메라 기반 파이프 파지

`Isaac Sim` `Nav2` `VSLAM` `OpenCV`

▶ [로봇팔 파지](https://youtu.be/NwCqFhz5wDg) · [Spot 주행](https://youtu.be/TTipvfklD_Y)

</td>
<td width="50%" valign="top">

### 🐾 [SpotMicro: RL → Classic Control](https://github.com/dhcndals2/spotmicro-rl-to-classic-control)

<a href="https://github.com/dhcndals2/spotmicro-rl-to-classic-control"><img src="https://raw.githubusercontent.com/dhcndals2/spotmicro-rl-to-classic-control/main/media/card.gif" height="170" alt="SpotMicro rhythm gait and RL sim2real"></a>

소형 4족 로봇 RL 보행 시도와 전통 제어로의 전환

`IsaacLab` `RSL-RL`

▶ [리듬 보행 영상](https://youtu.be/OLqVP53Pvm0)

</td>
</tr>
</table>

<p align="center"><a href="https://www.youtube.com/@%EA%B4%91%EC%A3%BC_3%EB%B0%98_%EC%98%A4%EC%B6%A9%EB%AF%BC"><img src="https://img.shields.io/badge/YouTube-프로젝트%20시연%20영상-FF0000?style=flat-square&logo=youtube&logoColor=white" height="24"></a></p>

## 🏢 Industry Work <sub>(company)</sub>

- 🐕 **Quadruped Locomotion** — 52 kg 4족 로봇 MoE-CTS 보행 정책, 지연·접촉 랜덤화로 sim-to-real 해결, 실기 배포 ([과정·결과 공개](https://github.com/dhcndals2/quadruped_moe_cts_showcase))
- 🦾 **Industrial Arm Reach RL** — 6축 로봇팔 목표 자세 도달 RL, 식별된 물리 파라미터 기반 sim2real, 실기 구동 확인 (개발 단계, private)
- 🗺 **Quadruped Autonomy** — 자체 보행 정책 위 3D LiDAR·뎁스 카메라 SLAM과 클릭 목표 자율주행, 실기 테스트 (개발 단계, private)
- 🖐 **Dexterous Hand Manipulation (보조)** — 타 인원이 학습한 로봇 손 큐브 재배치 정책의 MuJoCo 검증 및 실기 제어기 연동 (private)

## 📚 Study

[SSAFY Algorithm](https://github.com/dhcndals2/ssafy-algorithm) (C++) · [SSAFY Coursework](https://github.com/dhcndals2/ssafy-coursework) (MATLAB · ROS 2 · Vue)

## 🛠 Tech Stack

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" height="22"> <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" height="22"> <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" height="22"> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" height="22"> 
<img src="https://img.shields.io/badge/Isaac%20Sim%20%7C%20IsaacLab-76B900?style=flat-square&logo=nvidia&logoColor=white" height="22"> <img src="https://img.shields.io/badge/Newton-76B900?style=flat-square&logo=nvidia&logoColor=white" height="22"> <img src="https://img.shields.io/badge/MuJoCo-2D6FB7?style=flat-square&logo=&logoColor=white" height="22"> <img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white" height="22"> 
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" height="22"> <img src="https://img.shields.io/badge/YOLO-111F68?style=flat-square&logo=&logoColor=white" height="22"> <img src="https://img.shields.io/badge/RealSense-0071C5?style=flat-square&logo=intel&logoColor=white" height="22"> 
<img src="https://img.shields.io/badge/Jetson-76B900?style=flat-square&logo=nvidia&logoColor=white" height="22"> <img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" height="22"> <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white" height="22"> <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=white" height="22"> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" height="22"> 
</p>
