# 两级密勒补偿 CMOS 运放（L = 2.68 μm）全流程设计与实现规划

本规划基于本仓库课程资料整理，工艺为 **CSMC 0.5 μm DPTM（`st02` / `s05mixdtssa01v12.scs`）**，电源 `VDD = 5 V`，偏置电流 `Ibias = 20 μA`，负载电容 `CL = 3 pF`，将参考设计中的核心晶体管沟道长度 **`L = 3.16 μm` 调整为 `L = 2.68 μm`**。

- 课程手册：`集成电路设计与测试实验 手册.pdf`
- Symbol 与前仿说明：`sr仿真说明 (1).pdf`
- 参考实现（`L = 3.16 μm`）：`IC综合实验设计报告_2023310104010(1).docx`
- 工艺理论课件：`集成电路设计与测试iv-mos.pdf`、`共源级放大器.pdf`、`Cox计算.txt`
- 报告与导图模板：`IC综合实验4-设计报告模板_2024.doc`、`如何更为清晰的导出cadence的电路图.doc`

---

## 一、本地交接环境信息（Windows + VMware RHEL 5）

- **EDA 运行环境**：本机 VMware Workstation 运行的 `Red Hat Enterprise Linux 5 64-bit` 镜像（含 Cadence IC5141 / Virtuoso / Spectre / Diva / Calibre）。
- **已确认虚拟机网络信息**：`eth0` IP 为 `192.168.137.129`（NAT），登录用户 `User1`。
- **推荐 Windows SSH 别名配置**（`~/.ssh/config`，兼容 RHEL 5 老版 OpenSSH）：
  ```text
  Host eda-vm
      HostName 192.168.137.129
      User User1
      KexAlgorithms +diffie-hellman-group14-sha1,diffie-hellman-group1-sha1
      HostKeyAlgorithms +ssh-rsa
      PubkeyAcceptedAlgorithms +ssh-rsa
  ```
- **课程课件中给出的 CSMC 0.5 μm 典型工艺参数（供报告手算推导）**：
  - $t_{oxn} = 1.28 \times 10^{-8}\ \text{m}$，$t_{oxp} = 1.24 \times 10^{-8}\ \text{m}$
  - $V_{thn} \approx 0.716\ \text{V}$，$V_{thp} \approx -0.9508\ \text{V}$
  - $\mu_n \approx 404.257\ \text{cm}^2/(\text{V}\cdot\text{s})$，$\mu_p \approx 219.5\ \text{cm}^2/(\text{V}\cdot\text{s})$
  - 双多晶硅电容 `st02/cpip` 单位面积电容：$0.00072\ \text{F/m}^2 = 0.72\ \text{fF}/\mu\text{m}^2$

---

## 二、总体实施路线图

```mermaid
flowchart LR
    P1["阶段 1：环境与基础实验\n(实验一 NMOS IV / 实验二 CS_opt)"] --> P2["阶段 2：OTA 原理图搭建\n(L=2.68u 等比缩放 + Symbol)"]
    P2 --> P3["阶段 3：DC 静态与微调\n(全管饱和 region=2 + Vout≈2.5V)"]
    P3 --> P4["阶段 4：五工艺角全指标前仿\n(STB/PSRR/CMRR/SR/ICMR/VOS/Noise)"]
    P4 --> P5["阶段 5：版图绘制与签核\n(Layout 匹配 + Diva/Calibre DRC & LVS + 可选 PEX)"]
    P5 --> P6["阶段 6：实验报告整理\n(反白导出原图 + 五角汇总表)"]
```

---

## 三、核心器件尺寸迁移方案（`L = 3.16 μm → 2.68 μm`）

### 1. 缩放原则：等宽长比 + 电流镜比例守恒

若只把 `L` 改为 `2.68u` 而不改 `W`，所有晶体管宽长比 $W/L$ 会增大 17.9%，导致 $g_{m1}$ 与 GBW 升高、恶化本就偏紧的 SS 角相位裕度（参考设计 SS 角 PM 仅 46.0°）。

因此按比例系数：

$$k = \frac{L_{\text{new}}}{L_{\text{ref}}} = \frac{2.68}{3.16} \approx 0.84810$$

同步缩放所有 MOS 宽度并对齐到 **0.1 μm 工艺格点**（兼容所有版图格点），同时保证电流镜比例与系统失调平衡关系：

$$\frac{(W/L)_{\text{PM3}}}{(W/L)_{\text{PM2}}} \approx 2 \cdot \frac{(W/L)_{\text{NM1}}}{(W/L)_{\text{NM2}}}$$

### 2. 推荐初始器件参数对照表（`st02/OTA-work`）

| 器件名 | 器件单元 | 功能说明 | 参考尺寸 (`L=3.16u`) | **推荐初始尺寸 (`L=2.68u`)** | 并联数 `m` | 总等效 $W/L$（相对参考误差） |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **NM5** | `st02/mn` | 偏置参考管（20 μA） | `w=4.4u, l=3.16u` | **`w=3.7u, l=2.68u`** | `1` | `1.381` (-0.85%) |
| **NM2** | `st02/mn` | 第一级尾电流源管 | `w=9.4u, l=3.16u` | **`w=7.9u, l=2.68u`** | `1` | `2.948` (镜比误差 -0.06%) |
| **NM3, NM7** | `st02/mn` | NMOS 差分输入对 | `w=19u, l=3.16u` | **`w=16.1u, l=2.68u`** | `2` | `12.015` (-0.09%) |
| **PM4, PM2** | `st02/mp` | 第一级有源电流镜负载 | `w=23u, l=3.16u` | **`w=19.5u, l=2.68u`** | `1` | `7.276` (-0.03%) |
| **PM3** | `st02/mp` | 第二级共源放大主驱动管 | `w=81u, l=3.16u` | **`w=68.7u, l=2.68u`** | `4` | `102.537` (+0.01%) |
| **NM1** | `st02/mn` | 第二级有源电流源负载 | `w=67.5u, l=3.16u` | **`w=56.8u, l=2.68u`** | `1` | `21.194` (镜比误差 +0.07%) |
| **R1** | `st02/rpplus` | 密勒调零电阻（4 段串联） | `segW=1.2u, segL=10.8u, 4 seg` | **暂保持不变**（`≈ 6.08 kΩ`） | `1` | 按实测 $g_{m6}$ 微调 `segL` |
| **C1** | `st02/cpip` | 双多晶硅密勒补偿电容 | `w=37u, l=60u`（`1.5984 pF`） | **暂保持不变**（若要求 PM≥60° 调至 `w=45u~55u`） | `1` | $0.72\ \text{fF}/\mu\text{m}^2$ |

> 系统失调比例核对：$(68.7 \times 4) / 19.5 = 14.092$（参考 `14.087`），$2 \times (56.8 / 7.9) = 14.380$（参考 `14.362`）。

### 3. `L = 2.68 μm` 预期性能指标

| 指标 | 参考电路 (`L=3.16u`, TT) | 课程验收底线 | 预计电路 (`L=2.68u`, TT) | 物理原因 |
| :--- | :---: | :---: | :---: | :--- |
| 低频开环增益 $A_v$ | 28,811 V/V (89.19 dB) | **> 6,000 V/V (75.56 dB)** | **~20,000–22,000 V/V (~86 dB)** | $r_{o1}r_{o2} \propto L^2$ 缩小约 28%，仍高出指标 3 倍以上 |
| 单位增益带宽 GBW | 27.51 MHz | 越高越好 | **~27–28 MHz** | $g_{m1}$ 与 $C_c$ 保持不变 |
| 相位裕度 PM | 50.9°（SS 角 46.0°） | ≥ 45°（建议 ≥ 60°） | **~52°–55°（略有提升）** | 栅极面积 $WL$ 缩小 28%，非主极点寄生电容减小 |
| 转换速率 SR | +42.7 / -30.3 V/μs | 满足教材指标 | **~+42 / -30 V/μs** | $I_{\text{tail}} \approx 43\ \mu\text{A}$ 与 $C_c$ 不变 |
| 静态功耗 $P_{\text{diss}}$ | 1.815 mW | 低功耗 | **~1.82 mW** | 静态电流基本不变 |
| 1 kHz 输入参考噪声 | 88.67 nV/√Hz | 越低越好 | **~100–105 nV/√Hz** | $1/f$ 电压噪声 $\propto 1/\sqrt{WL}$，略增约 18% |

---

## 四、分阶段执行与验证清单

### 阶段 1：基础实验（实验一、实验二）
1. 在 `/home/User1/<学号>` 建立独立工程目录，配置 `s05mixdtssa01v12.scs`、`st02` 库及 `cds.lib`，清理残留 `.cdslck` 锁文件。
2. **实验一（NMOS IV）**：建立 `st02/NMOS`（`W=20u, L=500n`）与 `st02/NMOS_W10u`（`W=10u, L=500n`），确保 **S 与 B 共接 `gnd!`**，完成 `tt/ss/sf/fs/ff` 五角扫描并提取 $V_{th}, I_D, g_m, r_o, \lambda$。
3. **实验二（共源放大器）**：复现 `st02/CS` 手册参数，再建立 `st02/CS_opt`（如 `L=3u, Wn=30u, Wp=20u, VB=3.40V`），验证五工艺角下两管全饱和且 $|A_v| \ge 100\ \text{V/V}$ (40 dB)。

### 阶段 2：OTA 原理图与 Symbol 搭建（`st02/OTA-work`）
1. 按表三填入 `L = 2.68u` 参数，严格检查连线：
   - 6 个标准端口：`VDD`、`VSS`（`inputOutput`），`BIAS`、`VIN`、`VIP`（`input`），`VOUT`（`output`）；
   - **所有 NMOS（含差分对 `NM3/NM7`）衬底必须全部接 `VSS`**；所有 PMOS 衬底全部接 `VDD`；
   - `R1` 左端接第一级输出节点（`NM7` 漏 / `PM2` 漏 / `PM3` 栅），右端接 `C1` 下极板，`C1` 上极板接 `VOUT`；
   - 执行 `Check and Save` 达到 `0 errors, 0 warnings`。
2. 按 `sr仿真说明 (1).pdf` 生成并改型为标准三角形 `symbol`。

### 阶段 3：DC 工作点核查与静态微调
1. ADE 加载 `s05mixdtssa01v12.scs` 的 3 个 section：`tt`、`restypical`、`captypical`。
2. 单位增益闭环（`VIP = 2.5V`, `VDD = 5V`, `Ibias = 20uA`, `CL = 3pF`）跑 DC，检查 8 只 MOS 管：
   - 全部满足 **`region = 2`（饱和区）**；
   - `PM2` 与 `PM4` 的 $V_{DS}$ 接近（差值 < 20 mV）；
   - 若开环静态输出 `VOUT` 偏离 `2.5 V`，以 `0.2u~0.5u` 步进微调 **`NM1` 宽度 `W`**（`VOUT` 偏低减小 `W`，偏高增大 `W`）。

### 阶段 4：实验三五工艺角全指标前仿（TT / FF / SS / FS / SF）

模型角同步联动电阻/电容角（`restypical/fast/slow`、`captypical/fast/slow`）：

| 测试台 | 仿真类型 | 配置要点 | 验收标准 |
| :--- | :--- | :--- | :--- |
| `OTA-STB` | `dc` + `stb`（串入 `iprobe`） | `VIP=2.5V`, `CL=3pF` | **5 角全部 $A_v > 6000\ \text{V/V}$ (75.56 dB)**；确认 GBW、PM（建议 ≥ 50°~60°）、GM（> 10 dB） |
| `OTA-PSRR` / `OTA-PSRR-` | `ac` (`1 Hz ~ 1 GHz`) | 单位增益跟随，分别在 `VDD` / `VSS` 加 `acm=1` | 低频衰减 **≥ 75 dB** |
| `OTA-CMRR` | `ac` (`1 Hz ~ 1 GHz`) | 1k/100k 电桥法或单位增益共模激励法 | 记录低频 CMRR（通常 > 80 dB） |
| `OTA-SR` | `tran` | 单位增益跟随，输入大信号方波阶跃（如 `1.8V ↔ 3.5V`, `tr=tf=1ns`） | 测量 `SR+` / `SR-` 且无明显振铃 |
| `OTA-ICMR` & `OTA-VOS` | `dc` 扫 `vip` (`0 ~ 5V`) | 监测尾电流 `/I0/NM2/D` 与 `VOUT`，核查全管饱和区间 | 记录 ICMR（约 `1.4~4.5 V`）与 45° 线性跟随区 |
| `OTA-Noise` | `noise` (`1 Hz ~ 1 GHz`) | Output 选 `VOUT / gnd!`，打印 10 Hz `Noise Summary` | 验证输入对 `NM3/NM7` 闪烁噪声占主导 |
| **Step 8 参数灵敏度** | TT 单变量扫描 | 扫 `Ibias`（10/20/40 μA）、`Cc`（1.0/1.6/2.6 pF）、`CL`（3/6 pF） | 验证 $A_v$/GBW/PM 变化方向与理论一致 |

**稳定度微调旋钮**：若 SS 角 PM 偏低（例如 < 60°），优先增大 `C1` 宽度 `w`（`37u → 45u~55u`），再配合微调 `R1` 的 `segL`（`9.5u ~ 13.0u`）。

### 阶段 5：实验四版图设计（Layout）与双重物理验证
1. **尺寸与并联同步**：全部 MOS 栅长统一为 `2.68u`；若需更方正的版图长宽比，可将 `NM1`（`56.8u, m=1`）在**原理图与版图同步**改为 `w=28.4u, m=2`。
2. **模拟匹配与防闩锁**：
   - `NM3 / NM7`（各 `m=2`）采用同方向垂直栅极、紧凑对称/共质心（`A-B-B-A`）排列；
   - `PM3`（`m=4`）放于同一 N-well 内并由 A2 垂直干线等长并联；
   - `R1`（`rpplus`）独立 N-well 必须打 N+ 接触接 `VDD`，且与 PMOS N-well 保持 **$\ge 4.0\ \mu\text{m}$**（满足 `TB.c` 规则）；
   - 顶部 N-well 整排 `ntap` 接 `VDD`，底部 P-sub 整排 `ptap` 接 `VSS`。
3. **布线与端口**：优先仅用 `GT / A1 / W1 / A2 / W2` 双层金属布线；6 个端口（`VDD`, `VSS`, `BIAS`, `VIN`, `VIP`, `VOUT`）统一放于 `A1` 与 `A1TEXT` 层（切勿将 `VSS` 写为 `gnd`）。
4. **验证签核**：
   - **Diva**：`divaDRC` = 0 → `divaEXT` = 0 → `divaLVS` (`The net-lists match.`)；
   - **Calibre**：`Calibre DRC`（启用 `metal3_process` + `DISABLE_DENSITY`）= **0 errors**；`Calibre LVS` = **`CORRECT`**（6/6 端口、10/10 网络、10/10 器件全匹配，0 softchk）；
   - **可选后仿**：如课程要求，完成 PEX 提取并在阶段 4 测试台上跑后仿对比。

### 阶段 6：报告输出
- 按 `如何更为清晰的导出cadence的电路图.doc` 导出高清白底原理图、版图与波形图；
- 对照 `IC综合实验4-设计报告模板_2024.doc` 汇总全部 `L = 2.68 μm` 实测数据、五角表格、理论分析与 DRC/LVS 签核截图。
