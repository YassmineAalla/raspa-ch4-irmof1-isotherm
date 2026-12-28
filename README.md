# Methane adsorption in IRMOF-1 with RASPA2

Grand canonical Monte Carlo (GCMC) simulation of how much methane the metal-organic framework IRMOF-1 (also called MOF-5) stores at 298 K, from 5 to 50 bar.

**Main result:** at 35 bar, the simulated absolute uptake is **151.3 ± 1.5 cm³(STP)/cm³**. Published measurements of total uptake near 35 bar range from 138 to 168.

![Simulated methane isotherm of IRMOF-1 with published measurements](results/isotherm.png)

## Results

| Pressure (bar) | Absolute uptake | Excess uptake |
|---:|---:|---:|
| 5 | 26.6 ± 0.5 | 22.9 ± 0.5 |
| 10 | 51.0 ± 1.2 | 43.6 ± 1.2 |
| 20 | 97.5 ± 0.8 | 82.3 ± 0.8 |
| 35 | 151.3 ± 1.5 | 123.7 ± 1.5 |
| 50 | 187.2 ± 1.2 | 146.6 ± 1.2 |

Units are cm³(STP) of CH₄ per cm³ of framework. The error bars are the ones RASPA prints; they cover sampling noise, not the choice of force field.

- **Helium void fraction:** 0.8065 ± 0.0006, so about 81% of the crystal is pore space.
- **Working capacity from 35 to 5 bar:** 124.7 ± 1.6 cm³(STP)/cm³ (absolute), which is 82% of the uptake at 35 bar.
- **Shape of the curve:** uptake is almost linear up to 20 bar, then starts to bend. It is still rising at 50 bar, so the pores are not saturated.

*Absolute* uptake counts all the methane in the pores. *Excess* uptake subtracts the gas that would fill the same space without adsorption.

## Comparison with experiment

Mason, Veenstra and Long (2014) list four measurements of total uptake in Table 2. Total uptake is the experimental quantity closest to absolute uptake.

| Source | Pressure (bar) | T (°C) | cm³(STP)/cm³ | cm³(STP)/g |
|---|---:|---:|---:|---:|
| **This simulation** | 35 | 25 | **151.3** | **254.9** |
| Mason et al., their own measurement | 35 | 25 | 150 | 241 |
| Ref. 23a in Mason et al. | 36.5 | 25 | 168 | 271 |
| Ref. 39 in Mason et al. | 36 | 27 | 143 | 230 |
| Ref. 46d in Mason et al. | 35 | 25 | 138 | 223 |

Per volume, the simulation is within 1% of the measurement by Mason et al. Per gram, it is about 6% higher. The two differ because the simulated crystal has a density of 0.593 g/cm³, while the paper uses 0.621 g/cm³.

## Method

| Setting | Value |
|---|---|
| Code | RASPA2 |
| Framework | `IRMOF-1.cif` supplied with RASPA2, 1 × 1 × 1 cubic cell, a = 25.832 Å |
| Framework parameters | DREIDING (O, C, H) and UFF (Zn), from `ExampleMOFsForceField` |
| Methane | One united-atom site, ε/k = 158.5 K, σ = 3.72 Å |
| Mixing rules | Lorentz-Berthelot |
| Van der Waals cutoff | 12.8 Å, shifted, no tail corrections |
| Charges | None (this methane model has no charge) |
| Cycles per pressure | 10,000 initialization + 20,000 production |
| Void fraction | Helium Widom insertion, 20,000 cycles; 0.806 used in the CH₄ runs |

## Run it yourself

You need a working [RASPA2](https://github.com/iRASPA/RASPA2) installation that includes `ExampleMOFsForceField` and `ExampleDefinitions`.

```bash
export RASPA_DIR=/path/to/RASPA2_install
bash scripts/run_all.sh
bash scripts/extract_results.sh > my_isotherm.csv
```

To redraw the figure from the saved results:

```bash
pip install -r requirements.txt
python scripts/plot_isotherm.py
```

GCMC uses random numbers, so expect small differences from the table.

## Files

- `inputs/`: RASPA input files for helium and methane
- `scripts/`: run, extract and plot
- `results/`: isotherm, published values, figure, and the lines copied from the RASPA output

## Limits

- One MOF, one temperature, one force field and one run per pressure.
- The framework is a rigid, perfect, empty crystal. Real samples can contain defects or leftover solvent.
- Agreement at 35 bar does not validate the whole curve, because the other pressures are not compared with experiment here.

## References

- J. A. Mason, M. Veenstra, J. R. Long, "Evaluating metal-organic frameworks for natural gas storage", *Chem. Sci.* 2014, 5, 32. [doi:10.1039/C3SC52633J](https://doi.org/10.1039/C3SC52633J)
- D. Dubbeldam, S. Calero, D. E. Ellis, R. Q. Snurr, "RASPA: molecular simulation software for adsorption and diffusion in flexible nanoporous materials", *Mol. Simul.* 2016, 42, 81. [doi:10.1080/08927022.2015.1010082](https://doi.org/10.1080/08927022.2015.1010082)

## Author

Yassmine Aalla, engineering student at EMINES, Mohammed VI Polytechnic University. I ran the simulations on my own computer as a learning project. The input files, scripts and this README were prepared with help from Claude (Anthropic).
