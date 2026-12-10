---
name: simulink-ic-modeling
description: Model integrated-circuit systems in Simulink (ADC of any architecture, PLL/VCO/DLL, amplifiers and OTAs, LDO and power loops, time-domain converters, control loops) and prove the model is right. Covers deciding whether to use Simulink at all, choosing a delivery mode (code / native blocks / paper-style diagram), the read-edit-readback-simulate loop with the Simulink Agentic Toolkit (MCP model tools), per-circuit modeling playbooks, acceptance design (negative controls, analytic predictions, boundary neighbors, step-size halving), and debugging. Use when asked to build, review, debug or validate a Simulink behavioral model of a circuit. 用 Simulink 给 IC 电路或系统建行为模型、按论文图搭、用原生积木搭、评审或排查模型时使用。
---

# Simulink IC 建模

目标：搭出的行为模型能回答一个具体的设计问题，并且有证据说明它没搭错。

## 1. 先判断要不要用 Simulink

- **适合先用 Simulink**：结论取决于模块之间的交互、采样与多相时钟、状态对齐、环路动态或系统误差预算。挑最关键的一条信号链先验证。
- **先用解析式或小脚本**：解析式已经能回答架构问题时，先写出可核对的预测。
- **走晶体管级仿真**：问题在器件偏置、晶体管噪声、目标工艺或寄生上。
- 已经有可运行的行为模型时，从该模型要验证的工况开始，不重搭。

## 2. 开工前定五件事

1. 要回答的一个问题（带数值的判据更好）。
2. 最小模型：只保留能改变这个答案的状态和路径。
3. 接口、时钟、单位、假设。哪些是论文或规格给的，哪些是你推断的，哪些未知，分开写。
4. 一个验收量。
5. 一个**会失败的工况**。搭完能被它拦住，验收才算数。

## 3. 选交付模式

| 模式 | 何时用 |
| --- | --- |
| code（默认） | 用户没提出要亲自核对模型。用 MATLAB Function 表达算法和状态，最快 |
| native | 用户明确要求用原生库块展开 |
| paper | 用户要「方便审查」「论文格式」「按图搭」 |

用户点名哪种就交哪种。细则见 [references/delivery-modes.md](references/delivery-modes.md)。

模型要给人看（尤其是 paper 模式）时，搭完按 [references/layout-and-wiring.md](references/layout-and-wiring.md) 规整布局和连线，并导出图检查。

## 4. 搭建循环

读模型 → 改一层 → 读回 → 仿真 → 判定。每一步的工具、护栏和常见坑见 [references/toolkit-workflow.md](references/toolkit-workflow.md)。没装 Toolkit 时同样适用，用 MATLAB 脚本完成对应动作。

## 5. 按电路类型建模

打开 [references/ic-model-playbook.md](references/ic-model-playbook.md) 里对应的一节：

| 对象 | 小节 |
| --- | --- |
| SAR、流水线、增量 ΔΣ、连续时间 ΔΣ 等 ADC | 数据转换器 |
| PLL、VCO、注入锁定 | 锁相环与振荡器 |
| OTA、运放、采样保持 | 放大器与采样 |
| TDC、DLL、V2T 等时间域电路 | 时间域与事件模型 |
| 反馈控制、LDO、DC-DC | 控制环与限幅 |

## 6. 验收

清单见 [references/verification-checklist.md](references/verification-checklist.md)。最低要求：

- 一个负对照（故意搭错应当失败）和一个正对照（已知误差应当被检出）。
- 解析预测先于仿真，差距小于事先写下的容差。
- 关键指标在最大步长减半后基本不变。
- 同一个公式写在模型和验证器里，只能证明转录一致，不是独立验证，要如实写。
- 占位参数得到的结论写成条件句，不要写成电路发现。

## 7. 出问题时

先用信号记录定位哪些块、哪段时间不对，再用命令行调试器逐方法跟踪。见 [references/debugging.md](references/debugging.md)。

## 8. 交付时说明

- 用了哪种模式、为什么。
- 跑了哪些工况，哪些是故意失败的，结果如何。
- 模型表达了什么、没表达什么（噪声、有限建立、开关瞬态、PVT、寄生等）。
- 验证用的 MATLAB 与 Toolkit 版本；没验过的版本写明。
- 没有独立评审时如实写明；同一会话里换个角色不算独立。

## 致谢

建模循环中的工程规范参考了 MathWorks 的 Simulink Agentic Toolkit skill，见 [NOTICE.md](NOTICE.md)。
