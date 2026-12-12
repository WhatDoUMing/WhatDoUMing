# 你好，我是 WhatDoUMing

我是一名本科生，正在准备测试开发方向的实习，也在学习后端开发。最近主要做两个项目：一个管 Agent 怎么协作，一个做横版动作战斗。

## 关注的项目

### [AAMS / Codex Agents Team Sync](https://github.com/WhatDoUMing/codex-agents-team-sync)

一个本地 Agent 协作工具。通过工作池看任务由谁领取、当前进行到哪一步、实际提交了什么结果。我想解决的是：看板说「已派出」之后，怎么知道任务真的跑了？

[浏览器回归用例](https://github.com/WhatDoUMing/codex-agents-team-sync/blob/c713d7f81614b89060aaaa8fd729b151f3f483eb/browser_qa.js#L226-L285) 里有两个例子：提交响应丢了，重试先核对原命令，避免重复发送；新命令还在排队时，旧命令的回执不能算到它头上。

### 潮核协议：潮汐清洗

一个用 Godot 开发的 2D 横版动作项目，核心是弹反、牵引和走位。「潮汐清洗」是我在做的战斗玩法：每打完一场做一次强化选择，再面对下一场战斗。

我在打磨动作反馈和局内信息。比如弹反成功后要让玩家立刻看懂发生了什么，强化选择也要说明会给下一场带来多少难度变化。项目仍在开发中。

## 其他项目

- [CET Writing Studio](https://github.com/WhatDoUMing/cet-writing-studio)：用 Python 和 PyQt6 写的四六级作文批改工具，支持拍照识别、学生练习和教师复核。
