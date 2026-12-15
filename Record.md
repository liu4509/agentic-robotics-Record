### 1. 用第三步的方法为种子 88 生成并查看执行记录（python run_with_record.py 88 与 python ../harness/record.py out/seed-88/record.jsonl）。这个回合最早在第几个动作出现异常？绿色积木最终偏离原位多远？失败原因和种子 51 相同吗？

![alt text](image.png)
![alt text](replay.gif)

`原因差不多，多是机械臂夹具误触碰撞到 绿方块 导致放下 红方块 时 绿方块 实际位置与预期不同，`

### 2. 打开 01/run.py，临时删去 steps 列表末尾的三个动作条目（set_gripper("open")、升起 CLEAR 和 rest()，保留列表结尾的 ]），运行 python run.py 1 再运行 python ../grader/stack.py out/seed-1。评分器返回了哪条理由，对应图 5 的哪一条标准？验证完把 01/run.py 恢复原样，再重新跑一次 python run.py 1 覆盖临时状态文件。

![alt text](image-1.png)
![alt text](image-2.png)

`评分器返回了 失败：夹爪还碰着红色积木 ，对应判定标准中 2 脱离接触 存在夹具和积木红色积木还处于接触状态 所以判定失败`

`完成叠积木脚本运行和独立评分后，我对“程序运行结束”和“任务真正成功”的区别有了更具体的认识。相同的脚本在不同初始布局下都可能打印“完成”，但独立评分器会根据积木的位置、夹爪是否仍接触积木，以及松开后是否保持稳定，给出不同的判断。这让我意识到，验收标准需要提前定义，并通过实际状态验证，不能只依赖执行程序的返回信息。批量测试也能暴露单次成功演示容易遗漏的问题。结合我正在规划的摄像头视觉工作台，检测到手势后，还需要确认选中了正确物品；以后通过自然语言修改 BIM 属性，也需要重新读取目标构件，确认修改实际生效。接下来，我希望进一步学习如何结合执行日志定位失败原因，让系统既能判断结果，也能解释问题发生在哪一步`
## 参考资料

- 课程资料：[Datawhale Agentic Robotics](https://datawhalechina.github.io/agentic-robotics/)。
- 实验与练习来源：[实验 1：评分器和执行记录](https://datawhalechina.github.io/agentic-robotics/simulation/experiment-01.html)。本文练习题引自该教程，运行截图及动画为本人本地实践记录。
- 课程源码：[datawhalechina/agentic-robotics](https://github.com/datawhalechina/agentic-robotics)。
