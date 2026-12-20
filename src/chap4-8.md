# 4.8 List of autosr Keywords
There are quite a few keywords that do the same or similar thing here as in `automr`, as follows

`readrhf`, `readuhf`, `Cart`, `DKH2`, `X2C`, `charge`

Search them in [Section 4.4](./chap4-4.md) for their usage. Note that the keyword `ist` cannot be used here.

## 4.8.1 HF_prog
The quantum chemistry program for RHF/ROHF/UHF calculations. Supported programs are Gaussian/PySCF/ORCA/PSI4. The default option is to detect which program exists on the given machine/node. If Gaussian is found, it will be called, otherwise PySCF will be detected, and so on.

## 4.8.2 MP2_prog
The quantum chemistry program for second-order Møller–Plesset perturbation theory (MP2) calculations. Supported programs are ORCA/Molpro/Gaussian/GAMESS/PySCF/Dalton/QChem/CFOUR.

## 4.8.3 CC_prog
The quantum chemistry program for calculations using the coupled-cluster (CC) theory. Supported programs are PySCF/Molpro/CFOUR/ORCA/PSI4/Gaussian/GAMESS/Dalton/QChem/MRCC/OpenMolcas.

## 4.8.4 ADC_prog
The quantum chemistry program for ADC(2)/ADC(3) calculations. Supported programs are MRCC/Turbomole/QChem/ORCA/PSI4/PySCF.

## 4.8.5 EOM_prog
The quantum chemistry program for (EE-)EOM-CCSD, IP-EOM-CCSD, and EA-EOM-CCSD calculations. Supported programs are Molpro/CFOUR/ORCA/Gaussian/GAMESS/PySCF/QChem.

## 4.8.6 Nstates
The number of excited states. `Nstates=1` means the ground state plus the first excited state.

## 4.8.7 RI settings
The resolution-of-identity (RI) technique is turned on by default in `autosr`. RI is also called density-fitting (DF).

### 4.8.7.1 NoRI
Request to turn off the RI acceleration technique.

### 4.8.7.2 RIJK_bas
Specify the RI-JK auxiliary basis set.

### 4.8.7.3 RIC_bas
Specify the RI-C auxiliary basis set.

## 4.8.8 F12
To be documented.

## 4.8.9 F12_cabs
To be documented.

## 4.8.10 DLPNO
Request to turn on the DLPNO local correlation approximation in MP2/CCSD/CCSD(T) calculations. Note that currently only ORCA/PSI4 support the DLPNO technique.

## 4.8.11 NO
This keyword requests to generate Natural Orbitals(NOs) in a post-HF calculation. The NOs will be stored in a file like `xxx_NO.fch`, which can be visualzied using GaussView/Multiwfn/Qbics-Molstar, etc. By default, NOs will not be generated. If you want NOs, do not write `mokit{NO=True}` but simply write `mokit{NO}`. See the next keyword for using relaxed or unrelaxed density to generate NOs.

## 4.8.12 RelaxedDM
Generate NOs using the relaxed density. If this keyword is not specified, unrelaxed density will be calculated and used by default.

## 4.8.13 Force
This keyword requests the calculation of analytical nuclear gradients.

## 4.8.14 FC
Control the number of frozen core orbitals in a post-HF calculation. By default, the number of frozen core orbitals is equal to settings in ORCA manual `9.11 Frozen Core Options`. For example, if we perform a post-HF calculation for a water molecule, `FC=1` will be automatically set and the user does not need to take care of this. If you want no frozen core, write `mokit{FC=0}`.

