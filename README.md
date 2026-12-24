# Hi，我是 WhatDoUMing

我是一名本科生，正在准备测试开发方向的实习，也在学习python和rust。最近在搞两个项目：AAMS 管理本地Agent集群的协作，潮汐清洗是我在 Godot 里做的一套横版战斗demo。如果你想联系我，请发信到2511640103@tiangong.edu.cn

## AAMS

**Agents AutoLoop Management System** 是一个本地多 Agent 协作工具。人类注意力有限，本项目旨在用 agent 管理 agent，减少人类重复性工作，让agent自己派单、自己开会、自己审pr，只有重大决策以及需要客户侧反馈的问题才会来找人类。一部分内核来自**数字生命卡兹克**的***Auto-loop***。

我把派发、执行和回执分开记录。以重试为例：可能请求已经到达，但返回丢了。重试时先按命令 ID 核对原单，避免重复派发；

[看公开前身 CAS 的回归用例](https://github.com/WhatDoUMing/codex-agents-team-sync/blob/c713d7f81614b89060aaaa8fd729b151f3f483eb/browser_qa.js#L226-L285)

## 潮汐清洗

「潮汐清洗」是《潮核协议》里的一套 2D 横版动作玩法，用 Godot 开发。玩家靠走位、瞬移无敌帧、协议间的组合搭配打完一场，在战斗之间选强化，再进入下一场。

我在打磨两件事：协议间的联动性与游戏难度间的平衡，玩家要能预估它对下一战难度的影响。现在仍在做原型和试玩迭代。

## 其他项目

[CET Writing Studio](https://github.com/WhatDoUMing/cet-writing-studio)：用 Python 和 PyQt6 做的四六级作文批改工具，支持图片文字识别（OCR）、学生练习和教师复核。
