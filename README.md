# Heloop: A Domain-Specific Mapping & Exploration Framework for FHE Accelerators

**Heloop** is a performance modeling and scheduling exploration tool designed for Fully Homomorphic Encryption (FHE) accelerators (inspired by architectures like F1, CraterLake, and BTS). 

It functions as the **"Timeloop for FHE"**, bridge the gap between high-level FHE programs and heterogeneous hardware constraints.

## 核心定位 | Core Position
FHE 程序具有**密文膨胀**与**计算模式固定（如 NTT 蝶形结构）**的特性。Heloop 旨在解决“有限的片上缓存”与“海量密文数据”之间的矛盾，通过自动化搜索空间探索（DSE），寻找最优的数据切分与调度策略。

## 核心功能 | Key Features

### 1. 算子降级与解析 (Frontend - "The Translator")
- 对接 **HEIR** 等编译器前端。
- 将高级 FHE 方案（如 CKKS, BGV）降级为底层算子序列（NTT, BConv, Add, Mult）。
- 分析计算图的原始数据量与计算强度。

### 2. 硬件约束建模 (Modeling - "The Lawmaker")
- 建立 FHE 特有的物理约束模型。
- **Bank Conflict 建模**：针对 NTT 算子的特殊访存模式，约束数据切分方式。
- **存储层次建模**：定义片上 SRAM 分片（Tiled）与带宽权重。

### 3. 映射空间探索 (Exploration - "The Referee")
- 在庞大的调度空间中寻找最优解：
  - **维度切分**：选择切分系数维度（Coefficient）还是模数维度（Residue）。
  - **数据流映射**：最小化 Off-chip DRAM 带宽开销，提升 Data Reuse。

### 4. 性能仿真评估 (Evaluation - "The Prophet")
- **性能预测**：提供时钟周期级（Cycle-accurate）或解析算法级的性能预测。
- **设计空间验证**：对比现有硬件（如 CraterLake）的论文数据，验证模拟器精度（Error < 10%）。
- **策略优化**：发现现有架构在特定层（如浅层网络）的资源浪费，并提供优化建议。

## 项目结构 | Repository Structure
- `/src/frontend`: IR 解析与算子序列提取。
- `/src/mapper`: 核心调度算法与映射逻辑。
- `/config`: 硬件架构参数配置文件（如 SRAM 大小、PE 数量）。
- `/tests`: 单元测试与典型用例（如 ResNet-20 FHE 部署验证）。

## 目标产出 | Roadmap
- **工具链**：完善的 FHE 硬件映射与性能评估软件。
- **研究成果**：支撑针对 FHE 调度优化的顶会论文 (HPCA / ASPLOS)。

---
*Maintainer: fengjx (ShanghaiTech University)*
