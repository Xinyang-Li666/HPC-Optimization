# HPC Optimization · 高性能计算优化

一个按需调用的中文 Codex Skill，帮助研究者排查计算环境、定位性能瓶颈、设计小规模对照实验，并判断优化是否值得继续投入。适合已有计算脚本或作业日志，希望保留现有科学方法的用户。

## 快速安装

在目标项目的根目录执行以下命令。需要 Git 和支持项目级技能的 Codex，目标目录应为空或尚未创建。

```bash
git clone https://github.com/Xinyang-Li666/HPC-Optimization.git .agents/skills/hpc-optimization
```

重新打开项目，在 Codex 中显式调用 `$hpc-optimization`。更新已安装的副本可在项目根目录执行 `git -C .agents/skills/hpc-optimization pull --ff-only`。

## 从一个实际问题开始

> $hpc-optimization 同一个 LAMMPS 算例，压缩势函数后仍然很慢。请根据我提供的两份日志，区分初始化、建表和势函数推理开销。列出最值得先做的对照实验，先不提交任务。

可附上脱敏后的启动命令、硬件与软件版本、资源分配、循环计时和需要保持的物理条件。若要估算费用，再给出计价单位与目标计算量。请勿上传密钥、口令或未获许可的数据。

## 内容

| 研究问题 | 阅读入口 |
| --- | --- |
| 软件在新硬件上无法运行，先检查什么？ | [环境与性能诊断](references/optimization-guide.md) |
| 如何用少量计算区分多个优化因素？ | [基准测试与数值验证](references/benchmark-guide.md) |
| 优化投入需要运行多久才能收回？ | [成本分析与假设算例](references/cost-analysis.md) |
| DPA4C 接近十倍的提速来自哪些改动？ | [单卡 DCU 分子动力学案例](cases/single-dcu.md) |

单卡案例同时给出两条基线。100 步短测中，融合版每步约 18.06 毫秒，相对初始压缩版快 9.89 倍，相对上轮优化版快 1.98 倍。案例包含分项对照和数值校验，未分发势函数、运行库或集群配置。

[技能入口](SKILL.md)与[调用策略](agents/openai.yaml)随仓库提供。默认关闭隐式调用。仓库只包含指导文档和配置，无后台服务、调度器或自动提交脚本。实际计算需使用已有的授权环境。案例经过脱敏，适合借鉴实验设计，不能作为其他硬件的性能承诺。
