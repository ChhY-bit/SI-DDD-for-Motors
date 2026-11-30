# 电机控制基础

## 系统模型

- 输入：电机力矩 $\tau(t)$，由集成驱动实施电流闭环；
- 输出：电机位置 $q(t)$、电机速度 $\Omega(t)$，由编码器可测；
- 标称模型：
    - 物理方程： $$J \ddot{q}(t) + \mu \dot{q}(t) + kq(t) = \tau(t) + \tau_\text{d}(t). $$
    - 输入输出模型： $$G_0(s) = \dfrac{\hat{q}(s)}{\hat{\tau}(s)} = \dfrac{b_0}{s^2 + a_1 s + a_0},\quad G_\text{d}(s) = \dfrac{\hat{q}(s)}{\hat{\tau}_{\text{d}}(s)} = \dfrac{b_0}{s^2 + a_1 s + a_0},$$ 其中 $$\quad b_0 := {1}/{J},\quad a_0 := k/J,\quad a_1:= \mu/J. $$
    - 状态空间模型：设系统状态 $x_1(t) = q(t),\;x_2(t) = \dot{q}(t)$，输入 $u(t) = \tau(t)$，输出 $y_1(t) = q(t),\;y_2(t) = \Omega(t)$，则有 $$\begin{bmatrix} \dot{x}_1 \\ \dot{x}_2 \end{bmatrix} = \begin{bmatrix} 0 & 1 \\ -a_0 & -a_1 \end{bmatrix}\begin{bmatrix} x_1 \\ x_2 \end{bmatrix} + \begin{bmatrix} 0 \\ b_0 \end{bmatrix}u + \begin{bmatrix} 0 \\ b_0 \end{bmatrix}\tau_{\text{d}}$$