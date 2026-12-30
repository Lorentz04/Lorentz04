<img src="assets/banner.gif" alt="Lorenzo Di Palma, written in pixel letters over an animated pixel art room at night: someone in a red hoodie and headphones sleeps on the desk until the light of a satellite passing behind the blinds disturbs them and they lift their head, next to BB-8, a switched-off Pepper and a tokamak poster" width="100%" />

<h3 align="center">I stop things from falling, spinning and exploding. In that order.</h3>

<p align="center">I design control systems for fusion plasmas, aircraft, robots and shepherd satellites for active debris removal.<br>Master's student in Automation and Robotics Engineering at the University of Naples Federico II.</p>

## Current projects

<p align="center">
  <img src="assets/project-argo.svg" alt="ARGO, in progress: control of four shepherd satellites for active debris removal. They slow down tumbling debris with ion beams, so that a fifth spacecraft can capture it. ROS 2, Gazebo, C++, LiDAR, Kalman filters." width="49%" />
  <img src="assets/project-kapitza.svg" alt="Kapitza theory, in progress: extending Kapitza's result to infinite-dimensional systems, and controlling them in feedback. Paper in preparation." width="49%" />
</p>

<p align="center">
  <img src="assets/project-boeing.svg" alt="Boeing 747, in progress: autopilot and robust control of a large airliner in cruise, tested on a nonlinear model and flown in Unreal Engine. MATLAB, Simulink, LPV H-infinity." width="49%" />
  <img src="assets/project-antigone.svg" alt="ANTIGONE, in progress: a Pepper robot guides a person with a visual impairment and asks the people around when its cameras are not enough. Python, YOLO pose, PyBullet." width="49%" />
</p>

<details>
<summary><b>More about these projects</b></summary>
<br>

- **ARGO.** Control of a team of shepherd satellites for active debris removal (ADR). Four shepherds fly around the debris and slow its rotation with ion beams, then a fifth spacecraft captures it. They observe it with LiDAR, map its surface and estimate its motion with ICP and Kalman filters, without markers. In two full simulated missions the debris slowed from 8°/s to about 0.2°/s before capture. The next step is to remove the exact positions the satellites still receive from the simulator.
- **Kapitza theory.** Kapitza showed that an inverted pendulum can stand upright if its pivot vibrates fast enough. I work on the infinite-dimensional extension of that result and on the feedback control of this class of systems. A paper is in preparation.
- **Boeing 747.** A nonlinear model in cruise at 40,000 ft and Mach 0.9, with nested autopilot loops. I compare an LQI controller with Kalman filtering, a fixed H∞ controller and an LPV-H∞ controller scheduled on the aircraft's mass.
- **ANTIGONE.** Named after the daughter who guided the blind Oedipus. When the robot cannot tell whether people are queuing, it asks them. Developed with Francesco Maria Sgambati; it works in simulation, and tests on the real Pepper are next.

</details>

## Neural networks for fusion

<p align="center">
  <img src="assets/thesis.svg" alt="Eddy currents, my bachelor's thesis: custom neural networks that estimate the currents induced in the metal around a tokamak plasma. Signals go through causal convolutions, then LSTM cells, and come out as currents." width="100%" />
</p>

I design network architectures around the physics of the problem: custom LSTM and causal convolutional models for my thesis, and a residual policy trained with reinforcement learning for Rolly.

## Completed projects

<p align="center">
  <img src="assets/project-rolly.svg" alt="Rolly, completed: a ball-shaped robot chases a moving target and avoids obstacles, with an MPCC and Residual Reinforcement Learning. Python, C++, PyTorch." width="49%" />
  <img src="assets/project-tokamak.svg" alt="Plasma shape, completed: robust control that keeps the plasma of the DTT tokamak in shape while its profiles change. MATLAB, LPV H-infinity." width="49%" />
</p>

<p align="center">
  <img src="assets/project-uptoyou.svg" alt="Up To You, completed: a two-player co-op platformer where each hero has its own gravity, with real-time network play and physics written from scratch. Angular, TypeScript, Node.js, Socket.IO." width="49%" />
  <img src="assets/project-arm.svg" alt="3R robot arm, completed: inverse kinematics and trajectory tracking for a 3-joint arm, comparing three controllers under a 1 kg load. MATLAB." width="49%" />
</p>

*Up To You* is inspired by *ibb & obb* and was built for the Computer Networks exam, without a game engine.

## Expertise

| Area | Topics |
|---|---|
| **Control** | H∞ and LPV control, predictive, optimal and nonlinear control |
| **Machine learning** | Custom LSTM and causal convolutional networks, residual reinforcement learning |
| **Robotics** | Kinematics and dynamics, motion planning, state estimation, multi-robot simulation, human-robot interaction |
| **Nuclear fusion** | Plasma shape control, plasma-circuit models, eddy-current estimation |
| **Mathematics** | Dynamical systems, nonlinear systems, stability theory, convex optimization, proofs, Lean |
| **Embedded** | Real-time C/C++, RTOS, STM32 |

## Tools

<p align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/matlab/matlab-original.svg" alt="MATLAB" title="MATLAB" width="44" height="44" />&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/cplusplus/cplusplus-original.svg" alt="C++" title="C++" width="44" height="44" />&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="Python" title="Python" width="44" height="44" />&nbsp;
  <img src="https://cdn.simpleicons.org/ros/3A7EBF" alt="ROS 2" title="ROS 2" width="44" height="44" />&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pytorch/pytorch-original.svg" alt="PyTorch" title="PyTorch" width="44" height="44" />&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/tensorflow/tensorflow-original.svg" alt="TensorFlow" title="TensorFlow" width="44" height="44" />&nbsp;
  <a href="https://lean-lang.org"><picture><source media="(prefers-color-scheme: light)" srcset="assets/logo-lean-black.svg" /><img src="assets/logo-lean-white.svg" alt="Lean" title="Lean" height="44" /></picture></a>&nbsp;
  <a href="https://www.overleaf.com"><img src="assets/logo-overleaf.svg" alt="Overleaf" title="Overleaf" height="44" /></a>&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" alt="Linux" title="Linux" width="44" height="44" />&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" alt="Git" title="Git" width="44" height="44" />&nbsp;
</p>

<p align="center">Simulink · Gazebo · PyBullet · Unreal Engine · YALMIP · Docker · LaTeX<br>TypeScript · Angular · Node.js · JavaScript · Java · HTML · CSS</p>

## Education

- **MSc in Automation and Robotics Engineering**, University of Naples Federico II, in progress
- **Advanced Course on Plasma Control & CODAC**, joint PhD program in Fusion Science and Engineering, Universities of Padua and Naples Federico II, 2026
- **BSc in Automation Engineering**, 110/110 cum laude

<p align="center"><sub>Banner modelled in Blender and rendered as pixel art with Python. Layout started from a <a href="https://www.gitskins.com/readme-generator?template=community-creative-dev-rt3x">GitSkins template</a> by <a href="https://www.gitskins.com/creators/himanshu201031">@himanshu201031</a>.</sub></p>
