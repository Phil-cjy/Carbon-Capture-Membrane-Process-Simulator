# Single-Stage Hollow Fiber Carbon Capture Process Simulator

**Version V1.2.1 · application build dated 27 November 2026**

National University of Singapore · Zhang Sui's Group  
Author: Cheng Jingyue (程劲岳)

A desktop application for steady-state simulation of a single-stage hollow-fiber membrane process. Users can set operating conditions, fiber dimensions, feed composition, and membrane permeance, inspect performance metrics and axial profiles, and export CSV and MAT results.

## Download

Open the fixed [v1.2.1 release page](https://github.com/Phil-cjy/CarbonCaptureSimulator/releases/tag/v1.2.1). Download the ZIP for your platform and `SHA256SUMS.txt` from **Assets**.

| Platform | Download | Required MATLAB Runtime |
| --- | --- | --- |
| Windows x64 | [Download Windows ZIP](https://github.com/Phil-cjy/CarbonCaptureSimulator/releases/download/v1.2.1/CarbonCaptureSimulator_Windows_x64_V1.2.1_R2025b.zip) | R2025b (25.2), Update 6 or a later update within R2025b |
| macOS Apple Silicon | [Download macOS ZIP](https://github.com/Phil-cjy/CarbonCaptureSimulator/releases/download/v1.2.1/CarbonCaptureSimulator_macOS_AppleSilicon_V1.2.1.zip) | R2026b (26.2), Update 1 or a later update within R2026b |

The Runtime installer is a separate download from the [official MathWorks MATLAB Runtime page](https://www.mathworks.com/products/compiler/matlab-runtime.html). Choose the release and architecture shown above. A MATLAB license is not required to run the compiled application. These packages do not support Intel Macs or Linux.

This repository distributes compiled applications and user documentation. The MATLAB project source and Simulink model are not distributed. GitHub's automatically generated **Source code (zip)** and **Source code (tar.gz)** downloads contain the public repository documentation; use the named application ZIPs to install the software.

## Install and run

1. Install the matching MATLAB Runtime for your platform.
2. Extract the application ZIP into a local folder outside OneDrive or another cloud-synced folder. Keep all extracted files together.
3. On Windows, open `CarbonCaptureSimulator.exe`. On macOS, open `CarbonCaptureSimulator.app`.
4. Select **Run Simulation**. Change inputs as needed and run again.
5. Select **Export Results...** to save the parameters, performance, stream data, axial profiles, and MAT results in a new folder.

The ZIP includes a platform-specific `README.txt`. On macOS, if double-clicking does not launch the application, open Terminal in the extracted folder and run:

```sh
./run_CarbonCaptureSimulator.sh /Applications/MATLAB/MATLAB_Runtime/R2026b
```

The macOS package has an ad-hoc signature and is not Apple Developer ID signed or notarized. macOS may require explicit approval to open it. A previous extraction into OneDrive omitted required app resources; extract locally and preserve the complete `.app` bundle.

## Default numerical check

Run the application without changing its initial inputs. The following values are approximate checks, rather than requirements for identical last digits across platforms.

| Quantity | Expected value |
| --- | ---: |
| CO2 permeate purity | 11.290168% |
| CO2 recovery | 77.126088% |
| Stage cut | 24.592540% |
| Retentate flow | 0.754074604 mol/s |
| Permeate flow | 0.245925396 mol/s |

The default feed is 1 mol/s at 2 bar and 298.15 K, with a permeate outlet pressure of 0.2 bar. Feed mole fractions are CO2 0.036, N2 0.774, H2O 0.090, O2 0.100, and zero CH4, H2, and CO.

Exported `performance.csv` stores purity, recovery, stage cut, and relative mass-balance error as fractions. Multiply those values by 100 to express them as percentages. Component mass-balance residuals in `streams.csv` are in mol/s.

## Scope and verification limits

The compiled application solves one steady operating point directly; it does not run a Simulink model internally. It does not implement a multistage process or a transient simulation.

Both platform builds were checked on their respective development systems. The Windows build passed default and 2.1 bar feed-pressure runs, UI checks, and export checks. The macOS compiled default self-test and local launch checks passed. Neither package has yet been verified on a clean machine with only MATLAB Runtime installed.

Some parameter combinations can fail numerical convergence. A separate Windows R2025b check at 2.2 bar feed pressure and 0.16 mol/s feed flow, using a reference operating configuration, did not converge. A failed run should not be interpreted as a valid simulation result. Numerical checks do not establish experimental validation or a validated operating range.

## Verify a download

On macOS, place both ZIP files and `SHA256SUMS.txt` in one folder, open Terminal there, and run:

```sh
shasum -a 256 -c SHA256SUMS.txt
```

On Windows, use PowerShell and compare the output with the corresponding line in `SHA256SUMS.txt`:

```powershell
Get-FileHash .\CarbonCaptureSimulator_Windows_x64_V1.2.1_R2025b.zip -Algorithm SHA256
```

## Research citation

When reporting results, identify version **V1.2.1**, the platform, and the MATLAB Runtime release, and retain the exported parameters with the results. Cite the fixed **v1.2.1** release URL rather than a moving latest-release URL. Software citation metadata is provided in `CITATION.cff`.

Cheng, Jingyue. *Single-Stage Hollow Fiber Carbon Capture Process Simulator*, version V1.2.1. https://github.com/Phil-cjy/CarbonCaptureSimulator/releases/tag/v1.2.1

Model literature: Pan, C. Y. Gas separation by high-flux, asymmetric hollow-fiber membrane. *AIChE Journal* **32**, 2020–2027 (1986).
