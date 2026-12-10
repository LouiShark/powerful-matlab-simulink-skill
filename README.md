# powerful-matlab-simulink-skill

A skill for AI coding agents that builds Simulink models in the form you want to read them (plain code, native blocks, or a paper-style block diagram) and checks that the variants agree. It also covers reading and editing models through MathWorks' Simulink Agentic Toolkit. Works with Claude Code and any agent that loads `SKILL.md` skills.

做 Simulink 行为模型，我常被问两句：能不能让我一块块点开看？能不能照论文框图画？

这个 skill 就是把这个习惯写下来。你说想怎么看模型，它就怎么搭。只要结果，给代码版。想一块块点开看，给原生积木版。想对着论文审，给论文框图版。三种画法共用一套激励和断言，换画法时从保存的 SLX 重新加载、重跑、逐拍核对，原始结果文件哈希相同才算一致。

验收也写在里面：

- 先定一个会失败的工况。比如故意把这一帧的粗码接到上一帧的细码，看帧 ID 能不能抓出来。相邻两帧输入一样时，数值碰巧是对的，只看幅度会漏。
- 有限幅就同时记指令、执行器输出和积分器状态。只看输出波形，会漏掉执行器受限时积分还在涨。
- 先写解析预测，再看仿真。

我用它搭过一个两级增量 ΔΣ ADC 的三版模型，在 R2024b 上各跑 7 个工况，5 份结果文件三版逐字节相同。当然，那是行为级模型，不含热噪声和开关瞬态，也只在 R2024b 上验证过。

## 用法

把整个文件夹放进你的 agent 的 skills 目录，例如 Claude Code 用户级：

```powershell
git clone https://github.com/LouiShark/powerful-matlab-simulink-skill "$HOME/.claude/skills/simulink-modeling-modes"
```

然后直接说「用 Simulink 搭一个……」「按论文图搭」「用原生器件搭」之类的话。内容见 [SKILL.md](SKILL.md)。

## 已知边界

- 模型级读写依赖官方 [Simulink Agentic Toolkit](https://github.com/matlab/simulink-agentic-toolkit)，没装时 skill 里的建模模式和验收规则仍可用，读–改–读回那套流程用不了。
- 只在 MATLAB R2024b 上验证过，其他版本没试。
- 这是一份工作方法，不含 Simulink 模型。

## 协议

MIT，见 [LICENSE](LICENSE)。
