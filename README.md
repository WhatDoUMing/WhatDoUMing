# Hi，我是 WhatDoUMing

我是一名本科生，正在准备测试开发方向的实习，也在学习后端。最近在搞两个项目：AAMS 管理本地 Agent 的协作，潮汐清洗是我用 Godot 打磨的肉鸽自走棋原型。

## AAMS

**Agents AutoLoop Management System** 是一个本地多 Agent 协作工具。人类注意力有限，本项目旨在用 agent 管理 agent，减少人类重复性工作，让agent自己派单、自己开会、自己审pr，只有重大决策以及需要客户侧反馈的问题才会来找人类。一部分内核来自**数字生命卡兹克**的***Auto-loop***。

我把派发、执行和回执分开记录。以重试为例：可能请求已经到达，但返回丢了。重试时先按命令 ID 核对原单，避免重复派发；

[看公开前身 CAS 的回归用例](https://github.com/WhatDoUMing/codex-agents-team-sync/blob/c713d7f81614b89060aaaa8fd729b151f3f483eb/browser_qa.js#L226-L285)

## 潮汐清洗

「潮汐清洗」是我在《潮核协议》里打磨的肉鸽自走棋玩法。我在用 Godot 验证一个设计问题：每轮选强化时，玩家能不能看懂这个选择会怎样改变下一场战斗？目前还在做原型和试玩迭代。

## 开源贡献

[qasync #181](https://github.com/CabbageDevelopment/qasync/pull/181)（已合并）：修复 pytest 9.1 日志捕获导致的两条线程资源释放测试误报，保留原来的资源释放断言。

## 其他项目

[CET Writing Studio](https://github.com/WhatDoUMing/cet-writing-studio)：用 Python 和 PyQt6 做的四六级作文批改工具，支持图片文字识别（OCR）、学生练习和教师复核。
