# STRIDE: Physics-Informed Hybrid Digital Twin for Decoupling Multi-Source Degradation in Marine Propulsion Systems

[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.enconman.2026.121589-blue)](https://doi.org/10.1016/j.enconman.2026.121589)
[![Journal](https://img.shields.io/badge/Journal-Energy%20Conversion%20and%20Management-0072B2)](https://doi.org/10.1016/j.enconman.2026.121589)
[![Volume](https://img.shields.io/badge/Volume-363%20(2026)%20121589-teal)](https://doi.org/10.1016/j.enconman.2026.121589)

> **Official Research Overview & Citation Companion** for the peer-reviewed article published in *Energy Conversion and Management* (Vol. 363, 2026, Article 121589).  
> **Authors:** Weiyang Shao, Long Liu, Xiaodong Qu, Gang Shen, Yangqian Meng, and Dai Liu\*  
> **Official Publication Link:** https://doi.org/10.1016/j.enconman.2026.121589

![STRIDE Overview](assets/stride_overview.svg)

---

## 1. What We Did (English Research Summary)

### Core Scientific Bottleneck: Structural Equifinality & Onboard Real-Time Latency
In multi-cylinder marine diesel propulsion systems equipped with limited standard sensors, concurrent deterioration in gas-exchange components (intake/exhaust valve lash and cam phasing) and fuel-injection components (injection timing and cyclic fuel delivery) produces nearly indistinguishable shifts in macroscopic performance outputs such as brake power and exhaust pressure. Consequently, direct six-parameter inverse estimation under normal firing operation suffers from **structural equifinality (non-uniqueness / ill-conditioning)**:
- Population-based metaheuristics (such as NSGA-III) and Bayesian Optimization incur seconds-to-hours of latency (`323 s` to `5,546 s` per 100 cases) and remain trapped in equifinal local optima along cam-phasing dimensions;
- Probabilistic inference methods (Metropolis-Hastings MCMC and Unscented Kalman Filter) exhibit diffuse, uninformative posteriors (`95%` credible intervals spanning `84%–95%` of physical bounds) when combustion fluctuations mask subtle gas-exchange signatures.

### Proposed Methodology: STRIDE
We developed **STRIDE (Sequential Two-stage Reconstruction for Inverse Degradation Estimation)** on a 16-cylinder V-type high-pressure common-rail four-stroke marine diesel engine (`270 mm` bore, `330 mm` stroke, `1000 rpm`, `1600 bar` rail pressure) without adding extra physical sensors:

1. **Hybrid Two-Stage RSM-RBF Digital Twin Kernel:**  
   Trained on `1,024` scrambled Sobol design points generated from an experimentally calibrated 16-cylinder thermodynamic benchmark (validated across 10%–110% rated load), the surrogate superimposes a **Ridge-regularized second-order polynomial global layer** ($\lambda_{\mathrm{poly}} = 10^{-4}$) with a **K-Means-clustered local Radial Basis Function residual compensation layer** ($K = 150$, $\sigma_{\mathrm{factor}} = 1.5$), mapping 6 degradation inputs to 6 macroscopic outputs (Brake Power, Cyl-1 AFR, $\mathrm{NO_x}$, turbocharger compressor speed, Cyl-1 exhaust pressure, and Cyl-1 intake pressure) with smooth analytical gradients.
2. **Stage I — Single-Cylinder Motoring Air-Path Isolation:**  
   During a brief steady-state window of a few seconds, fuel injection is temporarily suspended in the target cylinder while the remaining 15 cylinders sustain engine speed and manifold boundary conditions. Physically removing combustion isolates the 4-parameter air-path subproblem (intake/exhaust valve lash and cam phase), which is solved via Trust-Region-Reflective nonlinear least squares.
3. **Stage II — Tikhonov-Regularized Firing Fuel-Path Reconstruction:**  
   Normal firing is restored, and the Stage I air-path estimates $\hat{\mathbf{d}}_{\mathrm{air}}$ are embedded as a **Tikhonov regularization penalty** ($\lambda_{\mathrm{opt}} \approx 5.0 \times 10^{-5}$ determined via the L-curve criterion) when solving for cyclic injection mass and injection timing. Gauss-Newton Hessian block analysis confirms strict penalization of air-path drift (inter-stage deviation `< 2.2e-3`), leaving a locally well-conditioned two-parameter fuel-path inversion.

### Key Published Findings
- **High-Precision Multi-Source Decoupling (100 Independent LHS Cases):**  
  - Effective valve flow area RMSE: **`0.916%`** (intake) and **`0.804%`** (exhaust);  
  - Cam phase offset RMSE: **`0.288 °CA`** (intake) and **`0.367 °CA`** (exhaust);  
  - Fuel injection timing RMSE: **`0.011 °CA`** (`95%` prediction interval `-0.02` to `+0.02 °CA`);  
  - Cyclic fuel injection mass RMSE: **`1.771 mg/cyc`** (`~0.08%` of nominal `2206.6 mg/cyc`).
- **Comprehensive Benchmarking & Missing-Sensor Tolerance:**  
  STRIDE outperformed NSGA-III, Bayesian-regularized neural networks, Bayesian Optimization, MCMC, and UKF across coupled dimensions, remained operational under all six single-sensor-missing ablation scenarios, and reproduced ground-truth thermodynamic responses when fed back into the high-fidelity 16-cylinder model.
- **Real-Time Hardware-in-the-Loop (HIL) Verification:**  
  Deployed on a Xenomai real-time Linux HIL simulator (`Intel Xeon W-11865MRE`, `2.60 GHz`), a complete two-stage STRIDE cycle executes in **`~15 ms`** (`2.8 s` total for 100 desktop batch cases).

---

## 2. 研究内容简介（中文概述）

针对多缸船用中速柴油机（`16V270`，额定转速 `1000 rpm`、高压共轨 `1600 bar`）在受限常规传感器条件下，配气机构退化（进/排气门间隙与凸轮相位偏移）与喷油系统退化（喷油正时与循环供油量偏移）产生高度近似的宏观性能漂移、从而导致逆向辨识陷入**结构等效性（Structural Equifinality / 多解病态性）**与高耗时瓶颈，本研究提出了**物理信息引导的两阶段序贯退化解耦框架（STRIDE）**：

1. **全局二次多项式叠加局部 RBF 的混合数字孪生（Hybrid RSM-RBF）**：基于经 10%–110% 负荷试验标定的 16 缸整机热力学基准与 `1,024` 组扰动 Sobol 采样，融合全局岭回归二次多项式（捕捉低频热力趋势）与 K-Means 聚类局部径向基残差网络（$K=150$，补偿局部强非线性），兼顾高精度正向映射与解析梯度光滑性。
2. **阶段 I 单缸断油倒拖气路物理隔离**：在数秒级准稳态窗口内对目标气缸实施短暂断油倒拖（其余 15 缸正常发火维持转速与增压边界），从物理源头切断燃烧放热耦合干扰，独立精确反演 4 项配气参数（进/排气有效流通面积 RMSE 分别为 `0.916%` 与 `0.804%`，凸轮相位 RMSE 分别为 `0.288 °CA` 与 `0.367 °CA`）。
3. **阶段 II Tikhonov 正则化先验发火油路重构**：恢复正常发火后，将阶段 I 气路估计值作为 Tikhonov 正则化先验（由 L-Curve 准则确定最优正则化系数 $\lambda_{\mathrm{opt}} \approx 5.0 \times 10^{-5}$），抑制两阶段间信息串扰（跨阶段气路漂移 `< 2.2e-3`）。在 100 组独立拉丁超立方（LHS）六参数并发退化算例上实现**喷油正时 RMSE `0.011 °CA`、循环油量 RMSE `1.771 mg/cyc`**，全面优于 NSGA-III、神经网络、贝叶斯优化、MCMC 与 UKF，并在实时 HIL 硬件平台上实现单次完整反演周期约 **`15 ms`**。

---

## 3. Related Studies in Our Marine Engine Digital Twin Sequence

1. **Combustion Physics Foundation (*Int. J. Engine Res.*, 2025):**  
   Weiyang Shao, Long Liu, Qian Xia, Yuchao Li, Dai Liu\*. *Phenomenological combustion modeling with swirl effects of a two-stroke marine engine for digital twins*. DOI: [10.1177/14680874251364576](https://doi.org/10.1177/14680874251364576)
2. **Adaptive Degradation Identification Foundation (*Energy Convers. Manage.*, 2025):**  
   Long Liu, Weiyang Shao, Yusheng Yan, Dai Liu\*, Jian Zhang. *Intelligent self-adaption of marine engine degradation based on a digital-twin model*. DOI: [10.1016/j.enconman.2025.119995](https://doi.org/10.1016/j.enconman.2025.119995)
3. **Real-Time Sequential Decoupling of 6-Parameter Equifinality (*Energy Convers. Manage.*, 2026 — This Work):**  
   Weiyang Shao, Long Liu, Xiaodong Qu, Gang Shen, Yangqian Meng, Dai Liu\*. *Physics-informed hybrid Digital Twin for decoupling multi-source degradation in marine propulsion systems*. DOI: [10.1016/j.enconman.2026.121589](https://doi.org/10.1016/j.enconman.2026.121589)

---

## 4. Citation (BibTeX)

If STRIDE or our analysis of structural equifinality in propulsion digital twins is relevant to your research, please cite:

```bibtex
@article{Shao2026STRIDE,
  title   = {Physics-informed hybrid Digital Twin for decoupling multi-source degradation in marine propulsion systems},
  author  = {Shao, Weiyang and Liu, Long and Qu, Xiaodong and Shen, Gang and Meng, Yangqian and Liu, Dai},
  journal = {Energy Conversion and Management},
  volume  = {363},
  pages   = {121589},
  year    = {2026},
  doi     = {10.1016/j.enconman.2026.121589}
}
```
