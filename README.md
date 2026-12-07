# Physics-informed hybrid Digital Twin for decoupling multi-source degradation in marine propulsion systems

[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.enconman.2026.121589-blue)](https://doi.org/10.1016/j.enconman.2026.121589)
[![Journal](https://img.shields.io/badge/Energy%20Conversion%20and%20Management-Vol.%20363%20(2026)%20121589-0072B2)](https://doi.org/10.1016/j.enconman.2026.121589)

**Authors:** Weiyang Shao, Long Liu, Xiaodong Qu, Gang Shen, Yangqian Meng, Dai Liu\*  
**Journal:** *Energy Conversion and Management*, Vol. 363, 2026, Article 121589  
**DOI:** https://doi.org/10.1016/j.enconman.2026.121589  
**Open Access Technical Note (Zenodo):** https://zenodo.org/records/24923019 (DOI: https://doi.org/10.5281/zenodo.24923019)

![STRIDE Overview](assets/stride_overview.svg)

## Overview

In multi-cylinder marine diesel propulsion systems monitored by limited shipboard sensors, concurrent gas-exchange degradation (intake and exhaust valve lash wear, cam phasing drift) and fuel-injection degradation (injection timing shift, cyclic fuel-mass drift) often produce nearly indistinguishable shifts in macroscopic engine outputs. Estimating all six parameters simultaneously under normal firing conditions leads to structural equifinality (non-uniqueness and ill-conditioned Jacobians). Under this coupling, evolutionary search methods such as NSGA-III (`323 s` per 100 cases) and Bayesian Optimization (`5,546 s`) incur high computational latency while leaving large errors on cam-phasing dimensions, whereas Metropolis-Hastings MCMC and Unscented Kalman Filtering yield wide, weakly informative posterior intervals across coupled channels.

To break structural equifinality without adding physical sensors, we developed Sequential Two-stage Reconstruction for Inverse Degradation Estimation (STRIDE) on a 16-cylinder V-type high-pressure common-rail marine diesel engine (`270 mm` bore, `330 mm` stroke, `1000 rpm`, `1600 bar` rail pressure). Using 1,024 scrambled Sobol samples generated from an experimentally calibrated 16-cylinder thermodynamic model across 10% to 110% rated load, a hybrid Digital Twin superimposes a Ridge-regularized quadratic polynomial layer ($\lambda_{\mathrm{poly}} = 10^{-4}$) with a 150-centroid K-Means Radial Basis Function residual network ($\sigma_{\mathrm{factor}} = 1.5$), mapping the six degradation parameters to brake power, Cylinder-1 air-fuel ratio, NOx, turbocharger compressor speed, Cylinder-1 exhaust pressure, and Cylinder-1 intake pressure.

During Stage I, fuel injection is briefly suspended in the diagnosed cylinder over a steady window of a few seconds while the remaining 15 firing cylinders maintain engine speed and manifold boundaries. Removing combustion physically isolates a four-parameter air-path subproblem solved by Trust-Region-Reflective nonlinear least squares. During Stage II, normal firing is restored and the Stage I air-path estimate is incorporated as a Tikhonov regularization prior ($\lambda_{\mathrm{opt}} \approx 5.0 \times 10^{-5}$ selected via the L-curve criterion), which limits inter-stage air-path drift below $2.2 \times 10^{-3}$ and leaves a well-conditioned two-parameter fuel-path problem. Across 100 independent Latin Hypercube Sampling concurrent-degradation cases, STRIDE achieved effective valve flow area RMSEs of 0.916% (intake) and 0.804% (exhaust), cam phase RMSEs of $0.288\ ^\circ\mathrm{CA}$ and $0.367\ ^\circ\mathrm{CA}$, injection timing RMSE of $0.011\ ^\circ\mathrm{CA}$, and cyclic fuel mass RMSE of $1.771\ \mathrm{mg/cyc}$. Deployed on a Xenomai real-time Linux Hardware-in-the-Loop simulator (`Intel Xeon W-11865MRE`), a complete two-stage evaluation runs in approximately `15 ms`.

## 中文简介

针对 16 缸船用高压共轨中速柴油机（`16V270`，额定转速 `1000 rpm`）在常规受限传感器条件下，气路退化（进/排气门间隙与凸轮相位偏移）与油路退化（喷油正时与循环油量偏移）产生相近宏观响应而引发逆问题结构等效性（多解病态性）的问题，本文提出了物理信息引导的两阶段序贯退化解耦方法（STRIDE）。研究首先基于经 10% 至 110% 负荷试验标定的整机热力学基准与 1,024 组扰动 Sobol 样本，建立全局岭回归二次多项式叠加局部 K-Means 径向基网络（$K=150$）的混合数字孪生模型。

在反演阶段，阶段 I 利用数秒级准稳态窗口对目标缸实施短暂断油倒拖（其余 15 缸正常发火维持转速与歧管边界），从物理上消除燃烧放热干扰并独立求解 4 项气路退化参数；阶段 II 恢复正常发火，将阶段 I 气路估计值构造为 L-Curve 优选的 Tikhonov 正则化先验（$\lambda_{\mathrm{opt}} \approx 5.0 \times 10^{-5}$），阻断跨阶段信息串扰（气路重整偏移小于 $2.2 \times 10^{-3}$）并精确反演喷油参数。在 100 组独立拉丁超立方六参数并发退化算例中，进/排气有效流通面积 RMSE 分别为 0.916% 与 0.804%，凸轮相位 RMSE 分别为 `0.288 °CA` 与 `0.367 °CA`，喷油正时与循环油量 RMSE 分别达到 `0.011 °CA` 与 `1.771 mg/cyc`，辨识精度与计算效率均显著优于 NSGA-III、神经网络、贝叶斯优化、MCMC 与 UKF，且在实时 HIL 硬件平台上的单次执行耗时约为 `15 ms`。

## Related Publications

1. W. Shao, L. Liu, Q. Xia, Y. Li, D. Liu\*, "Phenomenological combustion modeling with swirl effects of a two-stroke marine engine for digital twins," *International Journal of Engine Research*, vol. 27, no. 3, pp. 323-336, 2025. https://doi.org/10.1177/14680874251364576
2. L. Liu, W. Shao, Y. Yan, D. Liu\*, J. Zhang, "Intelligent self-adaption of marine engine degradation based on a digital-twin model," *Energy Conversion and Management*, vol. 341, p. 119995, 2025. https://doi.org/10.1016/j.enconman.2025.119995
3. W. Shao, L. Liu, X. Qu, G. Shen, Y. Meng, D. Liu\*, "Physics-informed hybrid Digital Twin for decoupling multi-source degradation in marine propulsion systems," *Energy Conversion and Management*, vol. 363, p. 121589, 2026. https://doi.org/10.1016/j.enconman.2026.121589

## Citation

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
