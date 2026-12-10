# powerful-matlab-simulink-skill

![skill 文件结构](assets/filetree.png)

给 AI 编程助手用的 Simulink 建模 skill，面向 IC 设计的各类模型：ADC、PLL/VCO、放大器、时间域电路、控制环。装上就能用，帮你把 Simulink 建模的活干得更稳。适用于 Claude Code 和其他能加载 `SKILL.md` 的 agent。

A skill for AI coding agents that builds and verifies Simulink behavioral models of integrated circuits (data converters, PLL/VCO, amplifiers, time-domain circuits, control loops), with per-circuit playbooks, an acceptance checklist, and Simulink Agentic Toolkit workflow notes. MIT.

## 它解决什么

AI 搭 Simulink 模型，常见的问题有三类：搭完不知道对不对，改了又不敢确认，换个画法结果就不一样了。这个 skill 把这些经验写成了可以直接执行的规则：

- **先判断要不要用 Simulink**，再定一个会失败的工况，搭完能被它拦住才算数。
- **按电路类型给做法**：流水线 ADC 怎么抓帧错配，PLL 怎么校准 VCO 噪声，OTA 为什么只看相位裕度会漏判，时间域电路怎么写纯算术参考，PI 限幅为什么要同时看积分器状态。
- **搭建循环**：读模型、改一层、读回、仿真、判定。含 Simulink Agentic Toolkit 的护栏和常见坑。
- **三种交付模式**：代码版、原生积木版、论文框图版，由你想怎么看模型来定。
- **布局与连线**：信号从左到右、反馈从下方绕回、智能走线、整层排布，以及出图后的检查表。
- **验收清单**：负对照、解析预测、步长减半、边界邻点，以及被评审推翻的结论要怎么撤回。
- **调试**：先用信号记录定位，再用 `sldebug` 逐方法跟踪。

## 目录

```text
SKILL.md                              入口：流程与选型
references/delivery-modes.md          三种交付模式
references/layout-and-wiring.md       布局与连线整齐度
references/toolkit-workflow.md        Toolkit 搭建与仿真循环、护栏
references/ic-model-playbook.md       按电路类型的建模做法
references/verification-checklist.md  验收清单
references/debugging.md               调试
NOTICE.md                             致谢与第三方说明
```

## 安装

把整个文件夹放进 agent 的 skills 目录。Claude Code 用户级：

```powershell
git clone https://github.com/LouiShark/powerful-matlab-simulink-skill "$HOME/.claude/skills/simulink-ic-modeling"
```

然后直接说「用 Simulink 给这个 PLL 建个行为模型」「按论文图搭」「帮我查这个模型为什么在某一拍状态被清零」之类的话。

## 布局实测

下图是故意摆乱的 PI 闭环的三种处理对比：整层排布加走线后，交叉从 12 降到 0，线长从 4750 降到 1192，仿真输出不变；只用 `routeLine` 反而更乱。

注意，这只适用于简单的新建模型。在复杂的 ADC 模型上，指标好坏不一，而且论文框图式（paper）的手工布局会被打乱、注释被甩离原位，所以复杂模型不要自动排布。完整数据和用法见 [references/layout-and-wiring.md](references/layout-and-wiring.md)。

![布局对比](assets/layout-compare.png)

## 已知边界

- 读–改–读回那套流程依赖官方 [Simulink Agentic Toolkit](https://github.com/matlab/simulink-agentic-toolkit)。没装时，其余规则仍可用，动作用 MATLAB 脚本完成。
- 作者在 MATLAB R2024b 和 R2025b 上做过其中的实验，其他版本没试。
- 这是一份工作方法，不含 Simulink 模型。
- 各电路类型的做法来自作者的实验与评审记录，占位参数下的结论不应当成电路发现。

## 协议

MIT，见 [LICENSE](LICENSE)。第三方说明见 [NOTICE.md](NOTICE.md)。
