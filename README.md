<div align="center">

<img src="assets/app-icon.png" width="96" alt="NUS application icon / NUS 应用图标">

<h1>CarbonCaptureSimulator</h1>

<p><strong>Single-Stage Hollow Fiber Carbon Capture Process Simulator</strong><br>
<strong>单级中空纤维膜碳捕集过程模拟器</strong></p>

<p>Set the conditions · Run the simulation · Inspect the profiles · Export the results<br>
设置工况 · 运行模拟 · 查看分布 · 导出结果</p>

<p>
<img src="https://img.shields.io/badge/version-v1.2.1-003D7C" alt="Version v1.2.1">
<img src="https://img.shields.io/badge/Windows-x64-0078D4" alt="Windows x64">
<img src="https://img.shields.io/badge/macOS-Apple_Silicon-555555" alt="macOS Apple Silicon">
<img src="https://img.shields.io/badge/interface-English-EF7C00" alt="English application interface">
</p>

<p>
<a href="#downloads">Download / 下载</a> ·
<a href="#quick-start">Quick start / 快速开始</a> ·
<a href="#results">Results / 结果核对</a> ·
<a href="#citation">Citation / 论文引用</a>
</p>

<p>National University of Singapore · Zhang Sui's Group<br>
新加坡国立大学 · Zhang Sui 课题组<br>
Author / 作者: Cheng Jingyue (程劲岳)</p>

</div>

---

A desktop application for exploring steady-state carbon capture in a single-stage hollow-fiber membrane process. Adjust the operating conditions, fiber geometry, feed composition, and membrane permeance; inspect performance and axial profiles; export the results for further analysis.

本软件用于单级中空纤维膜碳捕集过程的稳态模拟。用户可调整操作条件、纤维尺寸、进料组成和膜渗透系数，查看性能指标及轴向分布，并导出结果进行后续分析。

**The application interface is in English; this download and user guide is bilingual.**  
**软件界面为英文，本下载页面和使用说明提供中英对照。**

<a id="downloads"></a>
## Download / 软件下载

**[Open release v1.2.1 / 打开 v1.2.1 发布页](https://github.com/Phil-cjy/CarbonCaptureSimulator/releases/tag/v1.2.1)**  
Application build date / 软件构建日期: **27 November 2026 / 2026 年 11 月 27 日**

| Platform / 平台 | Application / 软件包 | Required MATLAB Runtime / 所需运行库 |
| --- | --- | --- |
| Windows x64 | [Download ZIP / 下载 Windows 版](https://github.com/Phil-cjy/CarbonCaptureSimulator/releases/download/v1.2.1/CarbonCaptureSimulator_Windows_x64_V1.2.1_R2025b.zip) | **R2025b (25.2), Update 6+** within R2025b / 同一 R2025b 版本的 Update 6 或更高更新 |
| macOS Apple Silicon | [Download ZIP / 下载 Mac 版](https://github.com/Phil-cjy/CarbonCaptureSimulator/releases/download/v1.2.1/CarbonCaptureSimulator_macOS_AppleSilicon_V1.2.1.zip) | **R2026b (26.2), Update 1+** within R2026b / 同一 R2026b 版本的 Update 1 或更高更新 |

[SHA-256 checksums / 文件校验值](https://github.com/Phil-cjy/CarbonCaptureSimulator/releases/download/v1.2.1/SHA256SUMS.txt) · [Supplementary software information / SI 软件说明](https://github.com/Phil-cjy/CarbonCaptureSimulator/releases/download/v1.2.1/SI_Software_Readme.txt)

Install the matching Runtime from the **[official MathWorks download page / MathWorks 官方运行库下载页](https://www.mathworks.com/products/compiler/matlab-runtime.html)**. Runtime is downloaded separately; a MATLAB license is not required to run these compiled applications. The supplied builds support Windows x64 and Apple Silicon Macs; no Intel Mac or Linux build is provided.

请先安装上表对应版本及架构的 MATLAB Runtime。运行库需单独下载；运行编译后的软件不需要 MATLAB 许可证。当前提供 Windows x64 和 Apple Silicon Mac 版本，未提供 Intel Mac 或 Linux 版本。

> Download the named **application ZIP** from Release Assets. GitHub's automatically generated **Source code** archives contain only this public repository's documentation and image assets.  
> 请在发布页的 **Assets** 中下载对应平台的软件 ZIP。GitHub 自动生成的 **Source code** 压缩包仅包含本公开仓库的说明和图片，不是软件安装包。

<a id="quick-start"></a>
## Quick start / 快速开始

| Step / 步骤 | English | 中文 |
| --- | --- | --- |
| 1 | Install the matching MATLAB Runtime listed above. | 安装上表对应版本的 MATLAB Runtime。 |
| 2 | Extract the application ZIP into a local folder outside OneDrive or other cloud-synced folders. Keep all extracted files together. | 将软件 ZIP 解压到 OneDrive 等云同步目录以外的本地文件夹，保持解压后的文件完整。 |
| 3 | Open `CarbonCaptureSimulator.exe` on Windows or `CarbonCaptureSimulator.app` on macOS. | Windows 打开 `.exe`；macOS 打开 `.app`。 |
| 4 | Select **Run Simulation**, inspect the results, then change inputs and repeat as needed. | 点击 **Run Simulation** 运行模拟；查看结果，按需修改输入后重新计算。 |
| 5 | Select **Export Results...** to save the inputs and results in a new folder. | 点击 **Export Results...**，将输入参数及结果保存到新文件夹。 |

Each ZIP includes a platform-specific `README.txt`. If double-clicking does not launch the macOS application, open Terminal in the extracted folder and run:

每个 ZIP 内均有对应平台的 `README.txt`。若 Mac 双击未能启动，可在解压目录打开终端并运行：

```sh
./run_CarbonCaptureSimulator.sh /Applications/MATLAB/MATLAB_Runtime/R2026b
```

The macOS package is ad-hoc signed and is not Apple Developer ID signed or notarized; macOS may require approval to open it. A previous OneDrive extraction omitted required app resources, so extract locally and preserve the complete `.app` bundle.

Mac 版本采用 ad-hoc 签名，尚未进行 Apple Developer ID 签名或公证，首次打开时可能需要系统授权。此前 OneDrive 解压曾遗漏应用资源，因此请在本地目录解压并保留完整的 `.app` 文件包。

<a id="results"></a>
## Default result check / 默认结果核对

Run without changing the initial inputs. Small differences in the final digits can occur across platforms.

保持初始参数不变运行一次，可参考下表核对结果。不同平台的末尾数位可能略有差异。

| Quantity / 指标 | Approximate result / 参考值 |
| --- | ---: |
| CO2 permeate purity / 渗透侧 CO2 纯度 | **11.290168%** |
| CO2 recovery / CO2 回收率 | **77.126088%** |
| Stage cut / 渗透流量占进料比例 | **24.592540%** |
| Retentate flow / 截留侧流量 | 0.754074604 mol/s |
| Permeate flow / 渗透侧流量 | 0.245925396 mol/s |

Default feed: **1 mol/s, 2 bar, 298.15 K**; permeate outlet pressure: **0.2 bar**. Feed mole fractions: CO2 0.036, N2 0.774, H2O 0.090, O2 0.100; CH4, H2, and CO are zero.

默认进料：**1 mol/s、2 bar、298.15 K**；渗透侧出口压力：**0.2 bar**。进料摩尔分数为 CO2 0.036、N2 0.774、H2O 0.090、O2 0.100；CH4、H2 和 CO 均为零。

### Exported files / 导出文件

| File / 文件 | Contents / 内容 |
| --- | --- |
| `result.mat` | Inputs and full numerical results / 输入参数及完整数值结果 |
| `parameters.csv` | Operating and fiber inputs with units / 操作与纤维参数及单位 |
| `performance.csv` | Performance metrics / 性能指标 |
| `streams.csv` | Component stream quantities and mass-balance residuals / 组分物流及质量衡算残差 |
| `profiles.csv` | Axial profiles: length in m, pressure in Pa, flow in mol/s / 轴向分布：长度 m、压力 Pa、流量 mol/s |

**Units:** purity, recovery, stage cut, and relative mass-balance error in `performance.csv` are stored as **fractions**; multiply by 100 for percentages. Component residuals in `streams.csv` are in mol/s.

**单位说明：** `performance.csv` 中的纯度、回收率、stage cut 和相对质量衡算误差均按**小数比例**保存，乘以 100 后才是百分数。`streams.csv` 中的组分衡算残差单位为 mol/s。

## Verification scope / 验证范围

- **Native-platform checks:** both applications were checked on their respective development systems. Windows passed default and 2.1 bar feed-pressure runs, UI checks, and export checks. The macOS default compiled self-test and local launch checks passed.  
  **本机平台检查：** 两个平台的软件均在对应开发系统上完成检查。Windows 通过默认工况、2.1 bar 进料压力工况、界面和导出检查；Mac 通过默认编译程序自检及本地启动检查。
- **Runtime-only machines:** neither package has yet been tested on a clean computer with only MATLAB Runtime installed.  
  **纯运行库环境：** 尚未在仅安装 MATLAB Runtime 的全新电脑上完成验证。
- **Convergence:** some input combinations may fail. A separate Windows R2025b check at 2.2 bar feed pressure and 0.16 mol/s feed flow, using a reference operating configuration, did not converge. A failed solve is not a valid result.  
  **收敛性：** 部分输入组合可能无法收敛。Windows R2025b 在另一参考工况下，进料压力 2.2 bar、流量 0.16 mol/s 的独立检查未收敛。失败的计算不能视为有效结果。
- **Model scope:** one steady-state stage; multistage and transient simulations are not implemented. Numerical checks do not establish experimental validation or a validated operating range.  
  **模型范围：** 单级稳态模拟，未实现多级或动态模拟。数值检查不等同于实验验证，也不代表已确定有效操作范围。

## Verify a download / 校验下载文件

**macOS:** put both ZIPs and `SHA256SUMS.txt` in one folder and run the following command there.  
**macOS：** 将两个 ZIP 和 `SHA256SUMS.txt` 放在同一文件夹，在该目录执行：

```sh
shasum -a 256 -c SHA256SUMS.txt
```

**Windows PowerShell:** compare the hash below with the Windows line in `SHA256SUMS.txt`.  
**Windows PowerShell：** 将以下命令输出与 `SHA256SUMS.txt` 中 Windows 软件包对应的校验值比较：

```powershell
Get-FileHash .\CarbonCaptureSimulator_Windows_x64_V1.2.1_R2025b.zip -Algorithm SHA256
```

## Source availability / 源码说明

The downloads contain compiled applications and user documentation. The editable MATLAB project source, original reference scripts, and Simulink model are not distributed. The standalone applications solve the steady-state problem directly; they do not run Simulink internally.

下载内容为编译后的应用及用户说明，不提供可编辑 MATLAB 项目源码、原始参考脚本或 Simulink 模型。独立应用直接求解稳态问题，运行时不调用 Simulink。

<a id="citation"></a>
## Citation and supplementary information / 论文引用与 SI

Use the fixed **v1.2.1** release URL when citing this version. Report the platform and MATLAB Runtime version, and retain the exported inputs alongside simulation results. Citation metadata is provided in [CITATION.cff](CITATION.cff).

引用本版本时，请使用固定的 **v1.2.1** 发布链接，注明操作平台和 MATLAB Runtime 版本，并随模拟结果保存导出的输入参数。[CITATION.cff](CITATION.cff) 提供软件引用元数据。

> Cheng, Jingyue. *Single-Stage Hollow Fiber Carbon Capture Process Simulator*, version V1.2.1.  
> https://github.com/Phil-cjy/CarbonCaptureSimulator/releases/tag/v1.2.1

**Suggested SI wording / SI 表述示例：**

> The compiled Single-Stage Hollow Fiber Carbon Capture Process Simulator (V1.2.1) is available for Windows x64 and macOS Apple Silicon at the version-specific release link above. Installation requirements, a default numerical check, and file checksums accompany the software. Editable source code is not included.
>
> 单级中空纤维膜碳捕集过程模拟器 V1.2.1 的 Windows x64 与 macOS Apple Silicon 编译版本可通过上述固定版本链接获取。软件随附安装要求、默认工况参考结果及文件校验值，不包含可编辑源码。

Model literature / 模型文献: Pan, C. Y. Gas separation by high-flux, asymmetric hollow-fiber membrane. *AIChE Journal* **32**, 2020–2027 (1986).
