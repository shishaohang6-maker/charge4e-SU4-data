# Data for High-temperature charge-4e superconductivity in SU(4) interacting fermions

This repository contains the numerical data supporting the manuscript
"High-temperature charge-4e superconductivity in SU(4) interacting fermions"
by Shao-Hang Shi, Zhengzhi Wu, Jiangping Hu, and Zi-Xiang Li.

The data are plain-text, whitespace-delimited tables. Files intentionally retain
the names used in the numerical-analysis workflow and do not have filename
extensions. Column definitions are documented in [DATA_DICTIONARY.md](DATA_DICTIONARY.md).

## Repository structure

```text
finite_temperature/
  SAC_spectrum/   Single-particle spectral functions A(omega)
  stiffness/      Finite-temperature superfluid stiffness
zero_temperature/
  Data_by_J/      Observables as functions of interaction strength J
  Data_by_L/      Structure factors as functions of system size L
```

Directory names encode the simulation parameters, including the number of
flavors (`SU4`), linear system size (`L`), interaction strength (`J`), inverse
temperature (`beta`), and hole doping (`doping`).

## Contents

- `zero_temperature/Data_by_J`: charge-2e and charge-4e correlation ratios and
  superfluid stiffness versus interaction strength.
- `zero_temperature/Data_by_L`: charge-2e and charge-4e structure factors used
  for finite-size extrapolations.
- `finite_temperature/stiffness`: superfluid stiffness versus temperature for
  the system sizes and interaction strengths indicated by the directory names.
- `finite_temperature/SAC_spectrum`: spectra obtained by stochastic analytic
  continuation for the parameters indicated by the directory names.

## Reuse and citation

If you use these data, please cite the associated manuscript and the archived
dataset release. A dataset DOI will be added after the first release is archived.
Citation metadata are provided in [CITATION.cff](CITATION.cff).

## License

The dataset is available under the
[Creative Commons Attribution 4.0 International License](LICENSE).

## Contact

- Jiangping Hu: jphu@iphy.ac.cn
- Zi-Xiang Li: zixiangli@iphy.ac.cn
