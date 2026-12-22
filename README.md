# Figure scripts for longitudinal spin–cavity coupling

This package contains the Python scripts used to calculate and draw Figures 1–12. Each script generates a complete figure from its built-in model and parameters. Figures 8 and 9 can also use previously computed numerical results, as described below.

## Requirements and usage

The pinned dependencies in `requirements.txt` correspond to Python 3.11. From the package directory, install them and run a script, for example:

```powershell
python -m pip install -r requirements.txt
python fig06_50p1ns.py
```

The space in the Figure 5 script name requires quoting:

```powershell
python "fig05_discrete closure .py"
```

To run every current figure script from PowerShell:

```powershell
Get-ChildItem -File -Filter '*.py' | Sort-Object Name | ForEach-Object {
    python $_.FullName
}
```

The scripts save PDF and PNG figures in `figures/`, creating it if necessary. PNG resolution is 300 dpi except for Figure 12, which uses 360 dpi. Running a script overwrites its existing outputs. Most numerical tables and checks are written to `data/`; Figure 12 writes `fig12_detuning.csv` and `fig12_errors.csv` in the package directory. Some data filenames retain earlier figure numbers, so they do not necessarily match the current figure number.

The scripts use Matplotlib and SciencePlots; styles and plot settings are specified in the individual scripts. No LaTeX installation is required.

## Scripts

| Figure | Script | Content |
| --- | --- | --- |
| 1 | `fig01_setup.py` | Schematics of the single- and two-qubit spin–cavity setup. |
| 2 | `fig02_readout.py` | Auxiliary trajectory, physical drive, and accumulated homodyne readout signal-to-noise ratio (SNR). |
| 3 | `fig03_readout_optimization.py` | Fixed-time readout SNR optimization using a tenth-order Legendre expansion, compared with a reference pulse. |
| 4 | `fig04_two_qubit_sta.py` | Two-qubit shortcut-to-adiabaticity (STA) pulses, Ising phase, gate time, and cavity trajectory. |
| 5 | `fig05_discrete closure .py` | Final conditional cavity displacement versus gate time for conventional and STA modulation in the lossless model. |
| 6 | `fig06_50p1ns.py` | Pulse amplitudes and accumulated Ising phases for a reference gate and 40 ns and 50.1 ns STA gates. |
| 7 | `fig07_direct_ising.py` | Effect of direct Ising coupling on the pulse and accumulated two-qubit phase. |
| 8 | `Fig08.py` | Cavity-loss and dephasing errors for single- and two-qubit gates, including numerical validation points. |
| 9 | `Fig09.py` | Gate infidelity versus residual transverse coupling for single- and two-qubit gates. |
| 10 | `Fig10.py` | Two-qubit cavity-loss, dephasing, and combined error across cavity quality factor and coherence time. |
| 11 | `fig11_double_quantum_dot.py` | Double-quantum-dot coupling strengths and energy splitting versus interdot detuning. |
| 12 | `fig12.py` | Detuning waveforms and control infidelity under a finite detuning range in the lossless model. |

## Numerical calculations

Figure 3 solves its readout optimization when run. Figure 6 computes the 50.1 ns alternative pulse and checks the peak amplitude, accumulated phase, and final cavity displacement; it also writes the results to `data/fig06_check.json`.

Figures 8 and 9 reuse their existing validation or CZ data in `data/` when available, and compute them if the relevant files are absent. To force those calculations to run again, use:

```powershell
python Fig08.py --compute
python Fig09.py --compute
```

Figure 12 uses the pulse coefficients embedded in the script and does not reoptimize them. The numerical models and pulse parameters used by Figures 9 and 10 are also embedded in their respective scripts and need not be identical to those used by Figure 6.
