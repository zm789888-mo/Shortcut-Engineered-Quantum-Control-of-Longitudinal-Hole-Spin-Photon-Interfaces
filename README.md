# 纵向自旋–腔耦合论文 · 图 1–11 的绘图程序

每个 `.py` 文件对应论文中的一幅整图，包含该图各子图的计算与绘制代码。可单独复制任一脚本到空目录运行。数值图会从方程或内置参数生成数据。

## 运行

以下命令在解压目录执行。依赖版本对应核验使用的 Python 3.11 环境。

```bash
python -m pip install -r requirements.txt
python fig07_cz_50ns.py
```

脚本将矢量 PDF 和 300 dpi PNG 写入脚本同目录的 `figures/`，将曲线数据、参数和检验结果写入 `data/`。压缩包已附本次生成的图片。使用 Python 环境中的 SciencePlots，选取 `science` 与 `no-latex` 样式，文本为 STIXGeneral，数学字体为 Computer Modern。坐标标签及刻度字号为 15 pt，所有曲线及参考线宽为 2 pt。

| 图 | 独立脚本 | 计算内容 |
|---|---|---|
| 1 | `fig01_setup.py` | 单、双量子点自旋–腔装置示意图 |
| 2 | `fig02_single_qubit_noise.py` | 单比特门的腔损耗和 1/f 退相干，含 Lindblad 与抽样检验 |
| 3 | `fig03_transverse_coupling.py` | 剩余横向耦合导致的非保真度及末态腔场 Wigner 函数 |
| 4 | `fig04_readout.py` | 辅助轨迹、物理脉冲及共振框架下的累积读出 SNR |
| 5 | `fig05_readout_optimization.py` | 用十阶移位 Legendre 展开优化固定时间读出 SNR |
| 6 | `fig06_two_qubit_sta.py` | 双比特 STA 脉冲、Ising 相位、门时及腔轨迹 |
| 7 | `fig07_cz_50ns.py` | 参考脉冲和两组系数有界的 CZ 门时间优化解 |
| 8 | `fig08_cavity_closure.py` | STA 轨迹闭合以及常规调制的残余位移 |
| 9 | `fig09_direct_ising.py` | 直接 Ising 耦合对脉冲峰值和总相位的影响 |
| 10 | `fig10_two_qubit_noise.py` | 双比特门的腔损耗和 1/f 退相干，含 Lindblad 与抽样检验 |
| 11 | `fig11_double_quantum_dot.py` | 双量子点能谱、纵向和横向耦合 |

## 图 7 的两种运行方式

默认运行使用已选定的全精度系数，重新计算物理脉冲、累积相位及条件腔位移。添加 `--optimize` 则从搜索初值重新运行差分进化、约束局部优化和峰值检验。两个入口向相同文件名写入本次结果。

```bash
python fig07_cz_50ns.py --optimize
```

三条曲线采用相同的物理峰值限制 $\max_t |\lambda_z(t)|/(2\pi)\leq100$ MHz。八个展开系数在归一化包络 $64s^3(1-s)^3$ 的约定下，多项式基取 $|c_k|\leq30$，正弦基取 $|c_k|\leq30/64$。辅助振幅范围为 $1\leq G_0/(2\pi)\leq200$ MHz。参考、多项式与正弦结果的门时间分别为 91.643929、50.982536 和 51.921890 ns。两路同号耦合给出 $\Phi_{ZZ}(T)=-\pi/4$。图 7(b) 的纵轴为 $-\Phi_{ZZ}(t)$，CSV 同时保留带符号的相位。

## 读出参数

图 4 和图 5 在驱动旋转框架中均取 $\Delta_r=\omega_r-\omega_d=0$，采用固定本振相位 $\varphi=\pi/2$。由辅助轨迹重建有效驱动时，逆工程式中的裸腔频率为 $\omega_r/(2\pi)=5$ GHz。

- **图 4**沿用旧包络标定，$T=0.720$ ns，$\kappa/(2\pi)=13.8889$ MHz，辅助包络积分为 0.1894967835 rad。常数参考取 $\lambda/(2\pi)=41.8880$ MHz。
- **图 5**沿用优化程序的标定，$T=3.571429$ ns，$\kappa/(2\pi)=14$ MHz，参考和优化包络均按 100 MHz 物理峰值比较。脚本每次运行都会求解优化问题，并用独立的运动方程核验终点 SNR。

