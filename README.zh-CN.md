<div align="center">

<img src="assets/app-icon.png" width="96" alt="NUS 应用图标">

<h1>Carbon Capture Membrane Process Simulator</h1>

<p><a href="README.md">English</a> · <strong>简体中文</strong></p>

<p><strong>碳捕集膜过程模拟器</strong></p>

<p>设置工况 · 运行模拟 · 查看分布 · 导出结果</p>

<p>
<img src="https://img.shields.io/badge/version-v1.2.1-003D7C" alt="版本 v1.2.1">
<img src="https://img.shields.io/badge/Windows-x64-0078D4" alt="Windows x64">
<img src="https://img.shields.io/badge/macOS-Apple_Silicon-555555" alt="macOS Apple Silicon">
<img src="https://img.shields.io/badge/interface-English-EF7C00" alt="软件界面为英文">
</p>

<p>
<a href="#downloads">软件下载</a> ·
<a href="#quick-start">快速开始</a> ·
<a href="#results">结果核对</a> ·
<a href="#citation">论文引用</a>
</p>

<p>新加坡国立大学 · Sui Zhang's Group<br>
作者：Jingyue Cheng, Sui Zhang</p>

</div>

---

本软件用于单级中空纤维膜碳捕集过程的稳态模拟。用户可调整操作条件、纤维尺寸、进料组成和膜渗透系数，查看性能指标及轴向分布，并导出结果进行后续分析。

软件界面为英文。本页为中文使用说明；[点击返回英文首页](README.md)。

<p align="center">
<img src="assets/application-interface.png" width="1320" alt="V1.2.1 软件界面及默认工况模拟结果">
<br><sub>V1.2.1 默认工况模拟结果界面。</sub>
</p>

<a id="downloads"></a>
## 软件下载

**[打开 v1.2.1 发布页](https://github.com/Phil-cjy/Carbon-Capture-Membrane-Process-Simulator/releases/tag/v1.2.1)**  
软件构建日期：**2026 年 11 月 27 日**

| 平台 | 软件包 | 所需 MATLAB Runtime |
| --- | --- | --- |
| Windows x64 | [下载 Windows 版](https://github.com/Phil-cjy/Carbon-Capture-Membrane-Process-Simulator/releases/download/v1.2.1/CarbonCaptureSimulator_Windows_x64_V1.2.1_R2025b.zip) | **R2025b (25.2)，Update 6 或同一 R2025b 版本的更高更新** |
| macOS Apple Silicon | [下载 Mac 版](https://github.com/Phil-cjy/Carbon-Capture-Membrane-Process-Simulator/releases/download/v1.2.1/CarbonCaptureSimulator_macOS_AppleSilicon_V1.2.1.zip) | **R2026b (26.2)，Update 1 或同一 R2026b 版本的更高更新** |

[SHA-256 校验值](https://github.com/Phil-cjy/Carbon-Capture-Membrane-Process-Simulator/releases/download/v1.2.1/SHA256SUMS.txt) · [中文 SI 软件说明](https://github.com/Phil-cjy/Carbon-Capture-Membrane-Process-Simulator/releases/download/v1.2.1/SI_Software_Readme.zh-CN.txt) · [英文 SI 软件说明](https://github.com/Phil-cjy/Carbon-Capture-Membrane-Process-Simulator/releases/download/v1.2.1/SI_Software_Readme.txt)

请从 **[MathWorks 官方运行库下载页](https://www.mathworks.com/products/compiler/matlab-runtime.html)** 安装上表对应版本及架构的 MATLAB Runtime。运行库需单独下载；运行编译后的软件不需要 MATLAB 许可证。当前提供 Windows x64 和 Apple Silicon Mac 版本，未提供 Intel Mac 或 Linux 版本。

> 请在发布页的 **Assets** 中下载对应平台的软件 ZIP。GitHub 自动生成的 **Source code** 压缩包仅包含公开仓库的说明和图片，不是软件安装包。

<a id="quick-start"></a>
## 快速开始

1. 安装上表对应版本的 MATLAB Runtime。
2. 将软件 ZIP 解压到 OneDrive 等云同步目录以外的本地文件夹，保持解压后的文件完整。
3. Windows 打开 `CarbonCaptureSimulator.exe`；macOS 打开 `CarbonCaptureSimulator.app`。
4. 点击 **Run Simulation** 运行模拟；查看结果，按需修改输入后重新计算。
5. 点击 **Export Results...**，将输入参数及结果保存到新文件夹。

每个 ZIP 内均有对应平台的 `README.txt`。若 Mac 双击未能启动，可在解压目录打开终端并运行：

```sh
./run_CarbonCaptureSimulator.sh /Applications/MATLAB/MATLAB_Runtime/R2026b
```

Mac 版本采用 ad-hoc 签名，尚未进行 Apple Developer ID 签名或公证，首次打开时可能需要系统授权。此前 OneDrive 解压曾遗漏应用资源，因此请在本地目录解压并保留完整的 `.app` 文件包。

<a id="results"></a>
## 默认结果核对

保持初始参数不变运行一次，可参考下表核对结果。不同平台的末尾数位可能略有差异。

| 指标 | 参考值 |
| --- | ---: |
| 渗透侧 CO2 纯度 | **11.290168%** |
| CO2 回收率 | **77.126088%** |
| Stage cut（渗透流量占进料比例） | **24.592540%** |
| 截留侧流量 | 0.754074604 mol/s |
| 渗透侧流量 | 0.245925396 mol/s |

默认进料：**1 mol/s、2 bar、298.15 K**；渗透侧出口压力：**0.2 bar**。进料摩尔分数为 CO2 0.036、N2 0.774、H2O 0.090、O2 0.100；CH4、H2 和 CO 均为零。

### 导出文件

| 文件 | 内容 |
| --- | --- |
| `result.mat` | 输入参数及完整数值结果 |
| `parameters.csv` | 操作与纤维参数及单位 |
| `performance.csv` | 性能指标 |
| `streams.csv` | 组分物流及质量衡算残差 |
| `profiles.csv` | 轴向分布：长度 m、压力 Pa、流量 mol/s |

**单位说明：** `performance.csv` 中的纯度、回收率、stage cut 和相对质量衡算误差均按**小数比例**保存，乘以 100 后才是百分数。`streams.csv` 中的组分衡算残差单位为 mol/s。

## 验证范围

- **本机平台检查：** 两个平台的软件均在对应开发系统上完成检查。Windows 通过默认工况、2.1 bar 进料压力工况、界面和导出检查；Mac 通过默认编译程序自检及本地启动检查。
- **纯运行库环境：** 尚未在仅安装 MATLAB Runtime 的全新电脑上完成验证。
- **收敛性：** 部分输入组合可能无法收敛。Windows R2025b 在另一参考工况下，进料压力 2.2 bar、流量 0.16 mol/s 的独立检查未收敛。失败的计算不能视为有效结果。
- **模型范围：** 单级稳态模拟，未实现多级或动态模拟。数值检查不等同于实验验证，也不代表已确定有效操作范围。

## 校验下载文件

**macOS：** 将两个 ZIP 和 `SHA256SUMS.txt` 放在同一文件夹，在该目录执行：

```sh
shasum -a 256 -c SHA256SUMS.txt
```

**Windows PowerShell：** 将以下命令输出与 `SHA256SUMS.txt` 中 Windows 软件包对应的校验值比较：

```powershell
Get-FileHash .\CarbonCaptureSimulator_Windows_x64_V1.2.1_R2025b.zip -Algorithm SHA256
```

## 源码说明

下载内容为编译后的应用及用户说明，不提供可编辑 MATLAB 项目源码、原始参考脚本或 Simulink 模型。独立应用直接求解稳态问题，运行时不调用 Simulink。

<a id="citation"></a>
## 论文引用与 SI

引用本版本时，请使用固定的 **v1.2.1** 发布链接，注明操作平台和 MATLAB Runtime 版本，并随模拟结果保存导出的输入参数。[CITATION.cff](CITATION.cff) 提供软件引用元数据。

> Jingyue Cheng, Sui Zhang. *Carbon Capture Membrane Process Simulator*, version V1.2.1.  
> https://github.com/Phil-cjy/Carbon-Capture-Membrane-Process-Simulator/releases/tag/v1.2.1

**SI 表述示例：**

> 碳捕集膜过程模拟器 V1.2.1 的 Windows x64 与 macOS Apple Silicon 编译版本可通过上述固定版本链接获取。软件随附安装要求、默认工况参考结果及文件校验值，不包含可编辑源码。

模型文献：Pan, C. Y. Gas separation by high-flux, asymmetric hollow-fiber membrane. *AIChE Journal* **32**, 2020–2027 (1986)。
