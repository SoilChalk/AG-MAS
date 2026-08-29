# AG-MAS 开发历程与决策总表

> 日期：2026-08-29（收尾定稿，随版本基线 v0.2.0 发布）
> 双仓库基线：`ag-mas-cli`（代码 + 实验底账）与 `AG-MAS`（本仓库，阶段报告）。
> 本文件是 2026-08 REALM-Bench 验证线全部工作的一次性汇总：时间线、四件套闭环、
> 决策登记（D 系列）与关键教训。细节以 `ag-mas-cli/docs/research/` 各文为准。

## 1. 版本基线（本次固定）

| 仓库 | Tag | Commit | 说明 |
| --- | --- | --- | --- |
| ag-mas-cli | `v1.5.0` | `99c12de` | REALM 对照线闭环终态（19 个 PR 合入后） |
| AG-MAS | `v0.2.0` | 本提交 | 阶段报告 v3 + 本总表 |
| REALM-Bench（submodule） | — | `283ee1b6` | 官方 `genglongling/REALM-Bench` origin/main 同步点 |

既有标签沿用：ag-mas-cli `v1.3.0`（04-27）/`v1.4.0`（05-03）/`safety-20260822`。
package.json 版本号（1.2.0）与 git 标签独立（无 npm 发布流程），标签为里程碑性质。

## 2. 开发历程时间线（2026-08）

实验链 R1-R16 + AF 线四件套，合计 **1293 次 flash LLM 调用**、0 次联系原作者、
全部实验预注册。PR 序列（merge 到 main 的顺序）：

### 早期（#142-#167）：实验族 A/B/C 主体

- R4.x 三臂发现（规则重排方向依赖）→ R5a 多轮协商（tokenGap 放大）
  → R5b 计划强度感知 Watcher（B 族机制化）→ R6 CP-SAT 基线
  → R7 多轨迹复制（K=3，漂移/假象入册）→ R8 JSSP-complex 检查器
  → R9 提示词格式消融（行序效应）→ R10 多模扩大（13/20 双模归因）
  → R11 J1c 最优 + CP-SAT → R12 K=5 复制扩样（168 调用）

### 论文分析期（#168-#171）

- #168 REALM 论文结果对照修正、#169 REALM 论文分析、
  #170 ALAS 论文分析（LRCP 协议）、#171 官方数据审计

### 协议复原 + 结果对照（#172-#183）

- #172 D23-D25 差异登记、#173 R13 协议逐字复刻（pass@1 4/10）
- #174 D25 修复（UB 语义修正）、#175 官方 DMU 16 实例导入
- #176 R14 CP-SAT 对照（45/45 无矛盾、6 OPTIMAL=UB）
- #177 R15 P3 URS 87km 枚举证明最优
- #178 R13b pass@2（5/10，flash 介于论文三模型之间）
- #179 AF 线四件套审计（4/4，D-AF1-3 登记）
- #180 P 系列全量 1000 实例导入（1MB bundle）
- #182 R14b TA/ABZ/SWV/YN 29 实例扩展（45 实例全集）
- #183 R16 LRCP vs Watcher 同条件对比（LRCP 修复 13=最优 vs SPT 重放 15）

### 文档收尾（#181-#188）

- #181 状态同步、#184 底账同步、#185 最终整理
- #186 目录地图（docs/README.md，7 节防误认）
- #187 知识资产注册修复（E2E 审计）
- #188 TASK 系列 16 个历史文档归档（git mv 保留历史）

## 3. 四件套闭环总览

**REALM 线（四件套全部闭环）：**

| 件 | 内容 | 状态 |
| --- | --- | --- |
| ① 参数重建 | 官方数据全量导入（M-APPLE-OS 主仓库 + 论文附录；DMU 16 + P1-P10 全 1000 实例） | ✅ |
| ② 协议复原 | R13/R13b 论文协议逐字复刻（含温度口径登记 D-R13）；ALAS LRCP 四阶段复刻 | ✅ |
| ③ 结果对照 | 45 实例 CP-SAT 0 矛盾；P3 URS 87km 枚举；J1d 13 对齐；论文 UB 列全部被独立验证 | ✅ |
| ④ 差异声明 | D1-D25 + D-AF1-3 + D-LRCP1-3 + D-R13 | ✅ |

**AF 线：** 四件套 4/4（①②④ 完整，③ 论文 Table 2/3 数字已提取并登记三处口径偏差）。

**关键结论（本配置口径）：**
Q1 通信修剪成本曲线成立（K=5 全维持）；质量无一致差异。
Q2 计划强度感知 Watcher 精确等于各条件下较优固定策略。
Q3 四问题精确最优（P1=190/J1d=11/P2=410/JSSP-complex=33）双向交叉验证。

## 4. 决策登记总表（D 系列）

> 来源文件均位于 `ag-mas-cli/docs/research/`（`rp`=realm-reproduction.md，
> `va`=validity-audit.md，`af`=../phase-af/four-suite-audit.md，
> `r13`/`r16`=realm-r13/r16-experiment.md，`r42`/`r5a`/`r5b`=realm-r42/r5a/r5b-experiment.md）。

| ID | 主题 | 内容摘要 | 来源 |
| --- | --- | --- | --- |
| D1 | P1 起始时间 | 论文未给值 → 定为 9:00 | rp |
| D2 | 时间窗语义 | B 访问须在 [9:00,16:00] 内完成，L 开始 ≥10:00 | rp |
| D3 | P2 容量规则 | "exclusive occupancy" 与 Table 2 矛盾 → 以容量规则为准 | rp |
| D4 | J1d 延迟 | δ~U(0,2) 在操作开始时揭示并加到时长 | rp |
| D5 | 行程时间 | 论文未给 → 最短可行近似补全（D-C=10 等） | rp |
| D6 | 出发离散 | 1 分钟粒度 | rp |
| D7 | 等待开门 | 访问开始 = max(到达, open) | rp |
| D8 | 延迟注入 | 外部 RNG 注入，模拟器确定性可复现 | rp |
| D9 | 延迟取整 | {0,1,2} 均匀（论文连续，取整声明） | rp |
| D10 | Watcher 触发 | 操作开始时揭示的延迟 >0，受 maxReplans 约束 | rp |
| D11 | Watcher 重排 | 未开始操作按 SPT；执行切换为优先级派工（防死锁） | rp |
| D12 | 静态 DAG 拓扑 | 3 作业 agent、共享机器即边、固定合成 | rp |
| D13 | Watcher 臂 | 初始计划 + 运行时 replanPolicy | rp |
| D14 | LLM 重排 | 解析失败回退 SPT | r42 |
| D16 | 计划强度估计 | 以 static 最优 11 估计强度，按阈值选触发策略 | r5b |
| D18 | 出价解析失败 | 保留上轮出价 | r5a |
| D19 | 机器映射 | M1→A / M2→B / M3→C / M4→D（原名存元数据） | rp |
| D20 | 材料模型 | 论文只给需求清单无可用性模型 → 清单仅作元数据 | rp |
| D21 | 延迟取整 | δ~U(0,3) 取整 {0,1,2,3} | rp |
| D22 | 材料中断 | 自设计扩展（C-X/F 各一段种子冻结不可用窗口） | rp |
| D23 | TA71/72 不符 | 论文 Table 26 dynamic 数字 ≠ 仓库 csv（论文更接近最优） | va |
| D24 | swv01 判定矛盾 | 论文 Table 27/28 判定与数据矛盾 | va |
| D25 | UB 语义（已修正） | UB 列实为 MAPLE 收敛值，非代码中的平凡下界（16/16 逐行相同） | va |
| D-AF1 | N 上限 | 冻结 N∈{1,2,4,8,16} ≠ 论文 15/20/40（对饱和结论无影响） | af |
| D-AF2 | 任务集 | 40 题子集 vs GSM8K 全 test 集 | af |
| D-AF3 | 模型 | flash vs LLaMA-2/GPT 系（换模型验证，已声明） | af |
| D-LRCP1 | Phase I 语义 | 窗口内未开始 op 也需顺延 | r16 |
| D-LRCP2 | Phase IV 语义 | 论文只写 job 顺序顺延，未写机器级处理 → 补全 | r16 |
| D-LRCP3 | 白盒例参数 | 5×3 实例参数论文未给出，无法数值复现 | r16 |
| D-R13 | 温度口径 | 真实调用审计显示 temperatureValue=0（协议为 1.0）→ 登记后按实际值解读 | r13 |

> 编号缺口 D15/D17：未被独立登记（历史编号规划后未启用），非遗漏。

## 5. 关键教训（质量纪律）

1. **"未开源/无数据"结论必须先实际验证链接**——曾因未验证摘要链接被问责。
2. **复刻必须登记决策**——D 系列是结果可比性的前提。
3. **温度参数必须看真实调用审计**（request-attempts.jsonl），不能假定（D-R13）。
4. **质量结论必须多轨迹复制**——R5a "pruned 更优"观察在 K=5 复制后作废。
5. **多模假象**——同 prompt 小样本会以模态纯化制造假分离/假一致（R10）。
6. **ag-mas-cli main 禁直接提交**（precommit gate）；AG-MAS 两仓库 git email
   固定 `204517146+SoilChalk@users.noreply.github.com`。

## 6. 本机数据治理（2026-08-29 执行记录）

- 清理：Windsurf/Codex 旧 worktree 136M、Cursor 缓存 6M、checkpoints 空占位
  765 个、测试会话检查点 66M、旧 plan 检查点 284 个（594M）、
  agmas-backup bundle + working patch + skills 克隆。
- 保留：`~/.ag-mas` 近 30 天 node-runs（全为 8 月实验数据）、sessions、
  logs、chrome-profile；主仓库与 submodule。
- **已知有意状态**：REALM-Bench submodule 本地未检出 `realmbench_env/`
  （官方仓库内嵌 venv ~1GB，本地删除省空间；submodule 工作树因此显示
  dirty，属预期）。需复现时 `git -C benchmarks/REALM-Bench checkout -- realmbench_env`
  或重跑 `git submodule update --init` 即可恢复，不影响 submodule pin。
