# Example Distillation: cepc-higgs-p8-analysis

> 这是 `scientific-codebase-distillation` 技能的真实应用案例。
> 展示如何将一篇 arXiv 论文 + 一个研究代码库蒸馏为可复用的方法论技能。
>
> *本文档保留中文，因为这是一个中国国内 HEP 研究案例的真实记录。*
> *英文读者可以把它当作 "what does the output of this skill look like" 的具体示例。*
>
> 注意：本案例中提到的两个产出技能（`cepc-higgs-p8-analysis` 和
> `ihep-hep-analysis-workflow`）是作者私有的内部技能，不在本仓库中公开。
> 这里只展示**蒸馏过程**和**关键提取**，不展示完整产出。

---

## Phase 1: 建立访问 + 结构探查

```bash
ssh user@lxlogin.ihep.ac.cn
# 代码库路径: /hpcfs/cepc/higgsgpu/<user>/cepc_hss_scripts/
# 论文: arXiv:2512.21558
```

**保存到 memory**：服务器地址、用户目录、conda 环境名称。

```
cepc_hss_scripts/
├── BDTEvent/          # C++ 数据准备 (TChain → TTree)
├── BDTrain/           # C++ BDT 训练编排
├── higgs-s-solver/    # H→ss 专用数据准备
├── read_delphes/      # Delphes → Ntuple (split + merge)
├── estimation/        # 产额估计 (exp_yield.cpp)
├── Analysis/
│   ├── BDT/                       # Python XGBoost 生产训练
│   ├── CutFlow_modern_Update/     # bb/cc/gg 信号提取
│   ├── CutFlow_ss_Update/         # H→ss 信号提取
│   ├── Draw_general/              # 出版级绘图
│   └── share/                     # 共享工具库 (sscommon)
└── submission/        # SLURM 脚本
```

**语言分布**：C++ (~40%) + Python (~35%) + Shell (~15%) + YAML (~10%)

**关键发现**：跨语言桥接是 ONNX；C++ 做数据准备和信号提取，Python 做 ML 训练。

## Phase 2: 阅读论文

arXiv:2512.21558 关键提取：

- **物理**：e+e- → ZH，H→bb / cc / gg / ss，√s = 240 GeV，20/ab
- **方法**：两阶段 ML（jet tagger → event XGBoost）
- **结果**：H→bb 0.18%，H→cc 1.07%，H→gg 0.52%，H→ss ~78%

## Phase 3: 阅读已有方法论文档

作者维护了一个独立的方法论参考仓库（内部代号 MoltHep），其中包含：分析笔记
模板、盲分析协议、系统误差分类。这是**代码库本身没有记录但研究流程依赖**的
关键约定 —— 也是 Phase 3 强调要查找 "supplementary reference repos" 的原因。

## Phase 4–6: 深度代码探索 + 方法论提取

详细产物从略（位于内部技能中）。**关键提取**：

- **架构**：两阶段分类（jet tagger → event XGBoost）
- **桥接**：ONNX（PyTorch / XGBoost → C++ ONNX Runtime）
- **命名**：
  - `leading_score_{flavor}_{Model}{seed}`
  - `XGB_{Variant}_{Region}_score_{Class}`
- **配置**：YAML 驱动，嵌套列表按物理过程分组
- **绘图**：双体系（C++ ROOT + Python `atlas_mpl_style`）
- **盲分析**：4a → 4b → 4c 三阶段协议

## Phase 7–8: 产出技能 + 持久记忆

最终产出**两个互补技能**（私有，未在本仓库公开）：

- `cepc-higgs-p8-analysis`：分析方法论（**为什么**这样做）
- `ihep-hep-analysis-workflow`：集群操作（**怎么**做）

**保存到 memory**：

- 服务器连接：`lxlogin.ihep.ac.cn`
- 代码路径：`/hpcfs/cepc/higgsgpu/<user>/cepc_hss_scripts/`
- 绘图风格：`atlas_mpl_style` + `SetCEPCStyle`
- 命名规范：`leading_score_*`、`XGB_*_score_*`

---

## 这个例子说明什么

1. **Phase 顺序很重要**：先看目录结构和论文，再读代码，否则会被实现细节淹没。
2. **跨语言桥接是核心架构线索**：本案例的 ONNX 桥接是从配置文件 + 训练脚本
   交叉对比中识别出来的，单看任一侧都不完整。
3. **方法论可能跨多个仓库**：HEP 研究的 blinding 协议、分析笔记规范在主代码
   库里通常找不到，必须问用户是否有附属的方法论参考仓库。
4. **一次蒸馏可以产出多个技能**："为什么"和"怎么做"分开，未来复用时定位更快。
