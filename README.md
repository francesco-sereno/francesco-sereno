# Francesco Urbano Sereno

I'm an **MSc student in Automation and Control Engineering** at Politecnico di Milano, focused on the design, implementation and experimental validation of control algorithms for robotic and mechatronic systems.

My main interests include model predictive control, motion control and numerical optimization.

[LinkedIn](https://www.linkedin.com/in/francesco-sereno-a57857235)

## Technical background

- **Control & Optimization:** MPC, Adaptive MPC, LQR/LQI, Kalman filtering, system identification, numerical optimization
- **Robotics:** ROS, SLAM, localization, motion planning, vehicle kinematics
- **Programming & Tools:** MATLAB, Simulink, C++, Python, PyTorch, Fusion 360

## Selected projects

### [Trajectory tracking on a 2-DOF CNC pantograph](https://github.com/francesco-sereno/cnc-pantograph-control)

I performed system identification, implemented a Kalman filter and developed an adaptive MPC controller for a 2-DOF Quanser pantograph. Our team experimentally evaluated four control strategies. On a complex drawing trajectory, adaptive MPC reduced RMS tracking error by 58% compared with linear MPC.

MATLAB · System Identification · Kalman Filtering · Adaptive MPC

### [Multi-UAV Area Coverage with Distributed MPC](https://github.com/francesco-sereno/multi-UAVs-trajectory-optimization)

I designed the offline planning architecture, including waypoint generation, Voronoi-based task allocation and TSP-based trajectory sequencing. I also co-developed the distributed MPC controller. Across 20 simulated maps, we were able to reach over 99% mean coverage.

MATLAB · Distributed MPC · Numerical Optimization · Multi-Robot Planning

### [2D LiDAR SLAM and Autonomous Navigation for a Mobile Robot](https://github.com/francesco-sereno/mobile-robot-slam-navigation)

I led the implementation and integration of a ROS 1 mobile robotics system combining dual-LiDAR mapping, localization and autonomous navigation. Custom C++ nodes were ingtegrated with SLAM Toolbox, AMCL and move_base to support occupancy-grid mapping and sequential waypoint navigation in Stage.

*ROS 1 · C++ · SLAM · AMCL · RViz*

## Additional projects

| Project | Description |
|---|---|
| [**Vehicle Odometry & GPS Trajectory Reconstruction**](https://github.com/francesco-sereno/ros-vehicle-odometry) | Vehicle trajectory reconstruction from recorded speed, steering and GPS measurements using a kinematic bicycle model and geodetic coordinate transformations. <br><br> *ROS 1 · C++ · RViz* |
| [**Mask-Guided Histopathology Classification**](https://github.com/francesco-sereno/mask-guided-pathology-classification) | Developed the image preprocessing and generative augmentation pipelines, including artifact removal, mask-guided patch extraction, Macenko normalization and Pix2Pix. <br><br> *Python · PyTorch · Computer Vision · GANs* |
| [**Multivariate Time Series Classification**](https://github.com/francesco-sereno/bilstm-time-series-classification) | Evaluated recurrent neural networks for imbalanced multivariate sensor data, achieving a **95.95% test F1 score** with a bidirectional LSTM. <br><br> *Python · PyTorch · BiLSTM* |
| [**4-Axis CNC Process Planning & CAM Simulation**](https://github.com/francesco-sereno/fusion360-cam-4axis-machining) | Planned 43 machining operations across three setups, accounting for spindle power, geometric tolerances and surface roughness requirements. <br><br> *Autodesk Fusion 360 · CAD/CAM · GD&T* |

## In development

- [**Autonomous driving scenario simulator**](https://github.com/veneziaandrea/SE4A_AndreaVenezia_FrancescoSereno_NicolaSarcone) — A collaborative software engineering project for defining, executing and replaying autonomous driving scenarios, with a focus on modular architecture, event-driven interactions and reproducible simulations.
- **Choir Practice App** — A personal Android application for choir singers, featuring interactive MusicXML scores, synchronized audio playback and individual voice-part practice. Currently under private development.


