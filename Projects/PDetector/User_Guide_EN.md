# PDetector · User guide

## Public source download

PDetector source code is publicly available at https://github.com/ZhenwenWan/PDetector. Download the source ZIP at https://github.com/ZhenwenWan/PDetector/archive/refs/heads/main.zip or clone the repository. No account or access request is required.

## Install Python and dependencies

Use 64-bit Python 3.12. Extract the source ZIP, or run git clone https://github.com/ZhenwenWan/PDetector.git. Open a terminal in the PDetector folder, run py -3.12 -m venv .venv, then .\.venv\Scripts\python.exe -m pip install -r pdetector/requirements.txt. The first dependency installation needs internet and can take several minutes.

## Start the application

Run .\.venv\Scripts\python.exe -m pdetector serve or .\run_PDetector.ps1. Open http://127.0.0.1:8766. Keep the terminal open; Ctrl+C stops the server. On Linux/macOS, activate a Python 3.12 virtual environment, install pdetector/requirements.txt and run python -m pdetector serve.

## Save and update

Cases, jobs and model/campaign checkpoints persist under pdetector/workspace. Export your work before updating. For a cloned installation, run git pull and install requirements again if they changed.

## Simulator

Edit the five-layer thicknesses, doping, illumination, thermal conditions, mesh and reverse-bias sweep. Run simulator, then inspect I–V, convergence and bias-selectable depth fields. Save/export inputs and download full numerical results. Nonconverged points cannot be used as experimental truth.

## PINN surrogate

Select feature bounds and whole-device data splits. Generate or select data, set training controls and train. Review held-out curves, errors and loss plots. Verify current case runs fresh native physics. Import/export numeric model.zip files. Every held-out curve must pass 2% RMS and 5% maximum current error. The delivered domain is n-layer thickness 1.1–1.3 μm and ionization scale 0.9–1.1; other inputs and biases remain fixed.

## Calibrator

Load example measurements, JSON or CSV. CSV columns are voltage_V,current_A,sigma_A; current and positive uncertainty are in amperes. Provide known device conditions, select unknowns, bounds and initial estimates. Fit with the accepted model, then inspect the native recheck, residuals and local identifiability. Local rank does not establish a globally unique solution.

## Inverse designer

Load a target curve and design bounds. Create/open a campaign, run simulator iterations or ingest a completed experiment. Review target overlays, independently verified error, remaining candidate ranges and accepted/rejected model updates. Campaign checkpoints persist under pdetector/workspace. Reopened unfinished jobs are marked interrupted. Experiments here are independent simulator runs; search envelopes are heuristic and do not prove global optimality.

## Model scope

Numerical prototype with no established measured-device validation. The native model is a 1D five-layer all-InP local-avalanche model. Heterojunction offsets, tunneling, nonlocal avalanche, transient/Geiger operation and 2D/3D device physics are outside its scope. The eight holdouts also gate adaptive model updates, so separate final test data are needed.
