HyperFusion-OncoTwin simulation code and results (pre-silicon concept study)

STATUS: All parameters are assumed or illustrative. All patients are synthetic. No silicon, device
or patient data were used. Research use only.

Contents
  code/    Python scripts and two shell drivers used for the three studies
  results/ Summary CSVs (SPICE validation, IR-drop scaling, classifier Monte Carlo, twin summaries)
           and per-patient twin outputs for the five arms

Studies and scripts
  1. SPICE crossbar validation and IR-drop scaling: 01_spice_crossbar.py, 01b_ir_scaling.py, 01c_spice_large.py
     (needs ngspice on the PATH; the shared solver is crossbar.py)
  2. ctDNA classifier Monte Carlo (6-bit differential pairs): 02_ctdna_classifier_mc.py, ctdna_data.py, run_mc_all.sh
  3. Virtual patients and ensemble-Kalman-filter twin: twin_model.py, 03_digital_twin.py, run_twin_all.sh,
     05_twin_analysis.py, 06_twin_extra.py
  Figures: 04_figs_spice_mc.py

Dependencies: Python 3, numpy, scipy, pandas, scikit-learn, matplotlib, ngspice (for studies 1).

Caveats
  - The shell drivers and some scripts use the working directory /home/sandbox/sim from the original
    run. Change these paths to your own folder before running. The package has not been re-run from a clean
    install.
  - The N = 256 SPICE case was not validated against ngspice (validated for N = 8-128).
  - Please cite the site and do not present these results as hardware measurements.
