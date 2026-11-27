# Adaptive Shepherding Intelligence（ASI）

**自适应牧羊智能控制系统**：研究未知异质动力学与异步决策条件下，如何可靠地引导群体，以及规则、数值方法和学习模型各自在什么条件下具有价值。

本分支建立 **v0.1 研究迁移基础**。原始项目 [shepherding_sim](https://github.com/erzonexx/shepherding_sim) 的代码、实验程序和研究记录完整保留，新入口位于 `src/shepherding`。LLM 是可替换的候选决策来源；运行本版 CPU 仿真、数据导出和延迟审计不需要模型服务。

## 当前可以做什么

| 能力 | 状态与边界 |
| --- | --- |
| CPU 仿真与规则控制 | 已实现；按帧对照原 `SwarmEnv`，使用每回合独立 RNG、配置、检测器与控制器记忆 |
| 可观测状态接口 | 已实现；控制器只接收位置、速度、报警等观测，不接收真实类型标签 |
| 有限候选生成 | 已实现；相关修复模式各至多 3 个目标，加上 `FOLLOW_RULE` |
| 已知模型反事实预测 | 已实现；明确标注使用真实类型和已知动力学，只评估一次介入后交还规则 |
| 延迟扫描与准入工具 | 已实现离线审计；检查到达时效、报警、目标资格、导航点和有限延迟集合内的最小收益 |
| Shepherding Dataset v1 | 已实现完整精度轨迹、动作、独立真值文件、来源信息、场景族分割和 SHA-256 校验 |
| ShepherdingBench v1 | 已实现批量运行和场景配对比较；拒绝缺失、重复或协议不一致的配对 |
| 在线辨识、GNN/GRU、学习世界模型 | 后续阶段；提供模块边界与验收条件，尚无训练权重或性能结论 |
| Qwen 候选生成、微调与选择性调用 | 后续阶段；保留原仓库 LLM 实验，新增接口尚未连接模型服务 |
| 完整鲁棒自适应在线闭环与机器人部署 | 后续阶段；离线准入通过不等于已证明闭环安全或稳定 |

**本版新增在线执行策略为 `legacy_rule` 与 `rule_no_repair`。候选预测和鲁棒准入目前通过独立离线延迟实验使用。**

## 项目架构

下面是目标架构；虚线部分是后续集成，具体实现状态见上表。

```mermaid
flowchart TD
    Sim["仿真与扰动"] --> Obs["观测与报警"]
    Obs --> Rule["逐帧规则控制"]
    Rule --> Execute["低层执行"]
    Execute --> Sim
    Obs --> Candidates["规则与数值候选"]
    Obs -.-> Estimate["在线辨识与学习模型"]
    Estimate -.-> Candidates
    Qwen["Qwen 可选组件"] -.-> Candidates
    Candidates --> Audit["预测与延迟准入审计"]
    Audit -.-> Execute
    Sim --> Data["Shepherding Dataset"]
    Execute --> Data
    Data --> Bench["ShepherdingBench"]
    Bench -.-> Estimate
```

详细说明：[架构](docs/asi/ARCHITECTURE.md) · [研究路线图](docs/asi/RESEARCH_ROADMAP.md) · [迁移与复现](docs/asi/MIGRATION.md) · [本分支验收记录](docs/asi/VALIDATION.md)。

## 快速开始

建议 Python 3.10 及以上，在仓库根目录执行：

```bash
python -m venv .venv
# Linux / DGX Spark
source .venv/bin/activate
# Windows PowerShell 对应：.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev,legacy]"

asi verify-baseline
python -m pytest -q
```

仅使用新 CPU 运行入口，可安装 `python -m pip install -e .`；完整旧测试与旧图形/Parquet/API 工具使用 `legacy` 依赖。`asi` 可等价替换成 `python -m shepherding`。这是源码工作流：基线校验和原实验脚本需要保留整个 checkout。

### 1. 运行并验证一次仿真

```bash
asi run --config configs/normal.json --seed 70 --output outputs/normal-70
asi validate-run outputs/normal-70
```

输出包括 `manifest.json`、`states.jsonl`、`actions.jsonl`、`truth.json` 与 `metrics.json`。运行目录拒绝覆盖；使用新名称重新运行。`states.jsonl` 记录所有决策前状态以及最后状态，位置和速度保留浮点精度。校验器根据轨迹复算成功检查、区内数、离圈、边界违规与移动路程，配对时还核对真实类型分配和有效物理设置。真实类型只保存在特权 `truth.json` 中。

### 2. 运行配对基准

```bash
asi benchmark --config configs/mixed_abc.json --seeds 70,71 --controller legacy_rule --output outputs/rule-batch
asi benchmark --config configs/mixed_abc.json --seeds 70,71 --controller rule_no_repair --output outputs/no-repair-batch
asi compare outputs/rule-batch outputs/no-repair-batch
```

比较以同一场景为单位，输出成功率差、配对恢复/损失数量、截断完成帧数差和双侧精确 McNemar p 值。开发示例没有统计功效保证；多重比较未自动校正。正式研究应事先登记主要对比、独立测试集和统计方案。

### 3. 审计一次介入对延迟的敏感性

```bash
asi delay-study --config configs/mixed_abc.json --seed 70 --trigger-frame 180 --delays 0,1,3 --horizon 60 --output outputs/delay-study.json
```

在触发时生成固定候选并保留原始触发报警，复制完整仿真/检测器/规则记忆，按规则推进至各到达时刻，再比较继续规则和一次介入。所有到达时刻共享同一评价截止帧。窗口内未完成标记为删失，不能直接当作整个任务失败。默认快照有效期为 5 帧；可以通过 `--max-age-frames` 显式配置。

要检查包含双报警和实际候选的开发案例，可将命令中的种子改为 `70073`、触发帧改为 `750`、预测窗改为 `400`。这是已研究场景的工具检查，不能充当独立测试证据。

准入工具要求候选在指定延迟集合中均有效，且最小配对收益严格大于 `--margin`。这是已知模型下的有限集合评估；当前没有真实网络延迟、在线模型不确定性或全局稳定性证明。若触发前已终止，命令会明确报错；若没有相关报警，候选集只含规则参照。

## 保留的实验语义

- 一个引导者、默认 20 个目标；`configs/legacy_rule.json` 对应原默认 3A/3B，`configs/mixed_abc.json` 对应 5A/5B/5C/5Normal。
- 每帧先检测报警，再在**运动前**判断所有目标是否严格满足 `distance < GOAL_RADIUS`。成功帧不再移动或产生控制动作。
- 所以正常场景 seed 70 在预算 144 帧时即使最后运动后已经全员入圈，仍按旧协议计超时；预算 145 帧时才会检测成功。这项行为有独立对照测试。
- 速度单位是空间单位/帧。名义 `nominal_hz=10` 用于记录与展示，不改变离散动力学，也不表示本命令按真实 10 Hz 调度。
- 目标区保持力是仿真假设，可通过配置关闭。首次全员入圈、持续保持、边界约束是不同指标。v1 保留首次入圈任务，并另外记录离圈次数与边界违规帧数。
- 当前轨迹从初始种子和完整前缀可重建记忆；任意中间帧的持久化恢复检查点属于后续数据格式扩展。

## 目录职责

| 路径 | 内容 |
| --- | --- |
| `src/shepherding/simulation`, `dynamics`, `observation`, `detection` | 隔离的仿真、动力学桥接、观测与报警 |
| `src/shepherding/controllers`, `intervention`, `world_model` | 执行与候选接口、离线延迟准入、已知模型参照 |
| `src/shepherding/identification`, `llm` | 后续行为辨识与可选模型组件的接口 |
| `src/shepherding/evaluation` | 数据校验、版本来源、配对评估 |
| `baselines` | 原版来源与哈希清单、基线入口说明 |
| `datasets`, `benchmarks`, `configs` | 数据格式、场景分割规则、开发基准与可运行配置 |
| `experiments` | 原实验与五条新研究方向的独立入口/协议 |
| `models`, `deployment`, `visualization` | 模型版本规则、机器分工与可视化约定 |
| `docs/legacy/README.md` | 原 README 原文归档 |
| `EXPERIMENT_NOTES.md`, `SPARK_SETUP.md` | 完整保留的历史实验与 Spark 操作记录 |

`baselines/legacy_manifest.json` 冻结来源提交 `799a7ccd55303b10a0923867102aae04dbe37aef`。`asi verify-baseline` 检查原始文件是否改变。根 README 与忽略规则是新增项目说明，不在冻结范围内。适配器继续调用经过已有测试覆盖的原动力学和控制器，尚未把所有旧模块物理移动到新包中。

## 研究推进与验收

| 阶段 | 目标 | 下一阶段的前置证据 |
| --- | --- | --- |
| 0 | 冻结与复现 | 控制行为与实验协议一致，正式旧结果复现另行进行 |
| 1 | 延迟鲁棒介入、可恢复性 | 延迟反转机制、修正收益与计算代价有独立证据 |
| 2 | 未知异质动力学、在线辨识 | 真值与名义模型存在可测控制差距，简单辨识有合适参照 |
| 3 | 学习型世界模型 | 相比简单辨识带来闭环控制收益，而非仅降低预测误差 |
| 4 | Qwen 有效性与选择性调用 | 同信息、同权限、同预算强基线下存在额外价值 |
| 5 | 数据积累、持续迭代 | 场景族分割、独立回归评估、模型版本与回退机制持续维护 |

Xeon 128GB 主要承担仿真、数值方法、数据生成和统计评估；DGX Spark 128GB 后续承担小型学习模型和 Qwen 推理/适配实验。当前工作可以仅用 CPU 完成。具体分工和阶段停止条件见[部署说明](deployment/README.md)与[研究路线图](docs/asi/RESEARCH_ROADMAP.md)。

历史正式实验使用过 `Qwen3.6-35B-A3B`；不能将其结果归于 Qwen3.8-27B。`configs/models/qwen3.8-27b.example.json` 仅为未来组件的元数据示例，不启动服务、不下载权重，也不代表已经完成训练。

## 原项目与许可

原根目录入口和全部历史测试保留，旧版使用方式见[原 README](docs/legacy/README.md)。原工作作者和许可证保持原样：[MIT License](LICENSE)。本分支代码通过测试说明的是迁移和工具行为；研究假设、性能提升、稳定性及论文贡献需要后续实验验证。
