<div align="center">

<img src="assets/app-icon.png" width="96" alt="NUS application icon">

<h1>Carbon Capture Membrane Process Simulator</h1>

<p><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>

<p><strong>Single-stage hollow-fiber membrane simulation</strong></p>

<p>Set the conditions · Run the simulation · Inspect the profiles · Export the results</p>

<p>
<img src="https://img.shields.io/badge/version-v1.2.1-003D7C" alt="Version v1.2.1">
<img src="https://img.shields.io/badge/Windows-x64-0078D4" alt="Windows x64">
<img src="https://img.shields.io/badge/macOS-Apple_Silicon-555555" alt="macOS Apple Silicon">
<img src="https://img.shields.io/badge/interface-English-EF7C00" alt="English application interface">
</p>

<p>
<a href="#downloads">Download</a> ·
<a href="#quick-start">Quick start</a> ·
<a href="#results">Results</a> ·
<a href="#citation">Citation</a>
</p>

<p>National University of Singapore · Sui Zhang's Group<br>
Authors: Jingyue Cheng, Sui Zhang</p>

</div>

---

A desktop application for exploring steady-state carbon capture in a single-stage hollow-fiber membrane process. Adjust the operating conditions, fiber geometry, feed composition, and membrane permeance; inspect performance and axial profiles; export the results for further analysis.

The application interface is in English. A separate [Chinese user guide](README.zh-CN.md) is available.

<p align="center">
<img src="assets/application-interface.png" width="1320" alt="V1.2.1 application interface showing the default simulation results">
<br><sub>Application interface with default simulation results (V1.2.1).</sub>
</p>

<a id="downloads"></a>
## Download

**[Open release v1.2.1](https://github.com/Phil-cjy/Carbon-Capture-Membrane-Process-Simulator/releases/tag/v1.2.1)**  
Application build date: **27 November 2026**

| Platform | Application | Required MATLAB Runtime |
| --- | --- | --- |
| Windows x64 | [Download Windows ZIP](https://github.com/Phil-cjy/Carbon-Capture-Membrane-Process-Simulator/releases/download/v1.2.1/CarbonCaptureSimulator_Windows_x64_V1.2.1_R2025b.zip) | **R2025b (25.2), Update 6 or later within R2025b** |
| macOS Apple Silicon | [Download macOS ZIP](https://github.com/Phil-cjy/Carbon-Capture-Membrane-Process-Simulator/releases/download/v1.2.1/CarbonCaptureSimulator_macOS_AppleSilicon_V1.2.1.zip) | **R2026b (26.2), Update 1 or later within R2026b** |

[SHA-256 checksums](https://github.com/Phil-cjy/Carbon-Capture-Membrane-Process-Simulator/releases/download/v1.2.1/SHA256SUMS.txt) · [Supplementary software information](https://github.com/Phil-cjy/Carbon-Capture-Membrane-Process-Simulator/releases/download/v1.2.1/SI_Software_Readme.txt)

Install the matching Runtime from the **[official MathWorks download page](https://www.mathworks.com/products/compiler/matlab-runtime.html)**. Runtime is downloaded separately; a MATLAB license is not required to run these compiled applications. The supplied builds support Windows x64 and Apple Silicon Macs; no Intel Mac or Linux build is provided.

> Download the named **application ZIP** from Release Assets. GitHub's automatically generated **Source code** archives contain only the public repository documentation and image assets.

<a id="quick-start"></a>
## Quick start

1. Install the matching MATLAB Runtime listed above.
2. Extract the application ZIP into a local folder outside OneDrive or other cloud-synced folders. Keep all extracted files together.
3. Open `CarbonCaptureSimulator.exe` on Windows or `CarbonCaptureSimulator.app` on macOS.
4. Select **Run Simulation**, inspect the results, then change inputs and repeat as needed.
5. Select **Export Results...** to save the inputs and results in a new folder.

Each ZIP includes a platform-specific `README.txt`. If double-clicking does not launch the macOS application, open Terminal in the extracted folder and run:

```sh
./run_CarbonCaptureSimulator.sh /Applications/MATLAB/MATLAB_Runtime/R2026b
```

The macOS package is ad-hoc signed and is not Apple Developer ID signed or notarized; macOS may require approval to open it. A previous OneDrive extraction omitted required app resources, so extract locally and preserve the complete `.app` bundle.

<a id="results"></a>
## Default result check

Run without changing the initial inputs. Small differences in the final digits can occur across platforms.

| Quantity | Approximate result |
| --- | ---: |
| CO2 permeate purity | **11.290168%** |
| CO2 recovery | **77.126088%** |
| Stage cut | **24.592540%** |
| Retentate flow | 0.754074604 mol/s |
| Permeate flow | 0.245925396 mol/s |

Default feed: **1 mol/s, 2 bar, 298.15 K**; permeate outlet pressure: **0.2 bar**. Feed mole fractions: CO2 0.036, N2 0.774, H2O 0.090, O2 0.100; CH4, H2, and CO are zero.

### Exported files

| File | Contents |
| --- | --- |
| `result.mat` | Inputs and full numerical results |
| `parameters.csv` | Operating and fiber inputs with units |
| `performance.csv` | Performance metrics |
| `streams.csv` | Component stream quantities and mass-balance residuals |
| `profiles.csv` | Axial profiles: length in m, pressure in Pa, flow in mol/s |

**Units:** purity, recovery, stage cut, and relative mass-balance error in `performance.csv` are stored as **fractions**; multiply by 100 for percentages. Component residuals in `streams.csv` are in mol/s.

## Verification scope

- **Native-platform checks:** both applications were checked on their respective development systems. Windows passed default and 2.1 bar feed-pressure runs, UI checks, and export checks. The macOS default compiled self-test and local launch checks passed.
- **Runtime-only machines:** neither package has yet been tested on a clean computer with only MATLAB Runtime installed.
- **Convergence:** some input combinations may fail. A separate Windows R2025b check at 2.2 bar feed pressure and 0.16 mol/s feed flow, using a reference operating configuration, did not converge. A failed solve is not a valid result.
- **Model scope:** one steady-state stage; multistage and transient simulations are not implemented. Numerical checks do not establish experimental validation or a validated operating range.

## Verify a download

**macOS:** put both ZIPs and `SHA256SUMS.txt` in one folder and run the following command there:

```sh
shasum -a 256 -c SHA256SUMS.txt
```

**Windows PowerShell:** compare the hash below with the Windows line in `SHA256SUMS.txt`:

```powershell
Get-FileHash .\CarbonCaptureSimulator_Windows_x64_V1.2.1_R2025b.zip -Algorithm SHA256
```

## Source availability

The downloads contain compiled applications and user documentation. The editable MATLAB project source, original reference scripts, and Simulink model are not distributed. The standalone applications solve the steady-state problem directly; they do not run Simulink internally.

<a id="citation"></a>
## Citation and supplementary information

Use the fixed **v1.2.1** release URL when citing this version. Report the platform and MATLAB Runtime version, and retain the exported inputs alongside simulation results. Citation metadata is provided in [CITATION.cff](CITATION.cff).

> Jingyue Cheng, Sui Zhang. *Carbon Capture Membrane Process Simulator*, version V1.2.1.  
> https://github.com/Phil-cjy/Carbon-Capture-Membrane-Process-Simulator/releases/tag/v1.2.1

**Suggested SI wording:**

> The compiled Carbon Capture Membrane Process Simulator (V1.2.1) is available for Windows x64 and macOS Apple Silicon at the version-specific release link above. Installation requirements, a default numerical check, and file checksums accompany the software. Editable source code is not included.

Model literature: Pan, C. Y. Gas separation by high-flux, asymmetric hollow-fiber membrane. *AIChE Journal* **32**, 2020–2027 (1986).
