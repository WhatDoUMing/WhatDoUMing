# 你好，我是 WhatDoUMing

我是一名本科生，正在准备测试开发方向的实习，也在学习后端。最近做得最多的是两个项目：AAMS 管理本地 Agent 的协作，潮汐清洗是我在 Godot 里做的一套横版战斗玩法。

## AAMS

**Agents AutoLoop Management System** 是一个本地多 Agent 协作工具。我关心的是：看板说任务「已派出」之后，怎么知道它有没有执行、交回了什么？

我把派发、执行和回执分开记录。以重试为例：请求可能已经到达，但返回丢了。重试时先按命令 ID 核对原单，避免重复派发；新命令还在排队时，也不能拿旧回执把它标成完成。

[看公开前身 CAS 的回归用例](https://github.com/WhatDoUMing/codex-agents-team-sync/blob/c713d7f81614b89060aaaa8fd729b151f3f483eb/browser_qa.js#L226-L285)

## 潮汐清洗

「潮汐清洗」是《潮核协议》里的一套 2D 横版动作玩法，用 Godot 开发。玩家靠走位、弹反和牵引打完一场，在战斗之间选强化，再进入下一场。

我在打磨两件事：弹反成功时，玩家要立刻知道自己挡住了；选强化前，玩家要看得懂它对下一战难度的影响。现在仍在做原型和试玩迭代。

## 其他项目

[CET Writing Studio](https://github.com/WhatDoUMing/cet-writing-studio)：用 Python 和 PyQt6 做的四六级作文批改工具，支持图片文字识别（OCR）、学生练习和教师复核。
