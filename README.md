# Quadrotor Closed-Loop PD Control Simulation (MATLAB / Simulink)

A 3D position and attitude closed-loop control simulation for an X-configuration quadrotor UAV built in **MATLAB / Simulink**, covering $SE(3)$ coordinate transformations, rotor thrust/torque allocation (`motorMixer`), translational & rotational dynamics, and 3D attitude animation.

- **Detailed Modeling & Derivation Notes**: [chipeng0412.github.io/projects/quadrotor](https://chipeng0412.github.io/projects/quadrotor/)
- **Personal Website**: [chipeng0412.github.io](https://chipeng0412.github.io)

![3D Quadrotor Closed-Loop Simulation Animation](assets/drone_animation.gif)

---

## 1. System Overview

Because all four rotors generate thrust along the body $z_u$-axis, a quadrotor cannot produce horizontal thrust directly—it tilts its total thrust vector through Roll and Pitch attitude changes to accelerate horizontally in the World Frame $\{W\}$. This simulation uses a cascaded **outer-loop position + inner-loop attitude PD control** structure:

![Cascade Closed-Loop Control Structure](assets/fig1-1-cascade-loop.png)

- **Coordinate Transformation Subsystem**: Converts body Roll-Pitch-Yaw (RPY) angles (via equivalent $Z\text{-}Y\text{-}X$ Euler rotations) into the rotation matrix ${}^{w}_{u}R$ and homogeneous transformation ${}^{w}_{u}T$.
- **Motor Mixing (`motorMixer`)**: Allocates total thrust command $T_{\text{cmd}}$ and three-axis attitude commands $(R_{\text{cmd}}, P_{\text{cmd}}, Y_{\text{cmd}})$ across the four rotors ($M_{fl}, M_{fr}, M_{bl}, M_{br}$).
- **Translational & Rotational Dynamics**: Integrates world-frame translational equations $m\ddot{p} = {}^{w}_{u}R [0, 0, F_u]^T - [0, 0, mg]^T$ alongside small-angle rotational dynamics to feed real-time position and attitude back into the controller.

![Full Simulink Closed-Loop Diagram](assets/fig3-1-full-closed-loop.png)

![Z-Axis Step Position Response](assets/fig4-2-2-z-response.png)

---

## 2. How to Run

### Requirements
- MATLAB with **Simulink** and **Robotics System Toolbox**

### Steps
1. Place `PD_UAV.slx` and `uav.m` in the same working directory and open that folder in MATLAB.
2. Open `PD_UAV.slx`. In Simulink (**Modeling → Model Settings → Data Import/Export**), uncheck *Single simulation output* and set the output format to **`Dataset` (`timeseries`)**:

   ![Simulink Data Export Configuration](image-1.png)

3. Run the Simulink model `PD_UAV.slx`.
4. After the simulation finishes, run `uav.m` in MATLAB to render the 3D quadrotor frame animation and plot the position step response.

---

## License

MIT License · [Zhipeng Huang](https://chipeng0412.github.io)
