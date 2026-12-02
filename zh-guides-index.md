[源文档 / Source](https://github.com/XS-MLVP/toffee/blob/main/docs/zh/guides/index.md) · [English](https://github.com/XS-MLVP/toffee/wiki/en-guides-index)

# 操作指南

这里按项目任务组织步骤，适合已经能运行一条测试的读者。第一次使用请从
[累加器教程](https://github.com/XS-MLVP/toffee/wiki/zh-getting-started-index)开始；查默认值和限制请看[参考](https://github.com/XS-MLVP/toffee/wiki/zh-reference-index)。

## 接入与运行仿真

| 任务 | 指南 |
| --- | --- |
| 创建 Backend、启动测试、复用 fixture | [配置 Execution 与 Backend](https://github.com/XS-MLVP/toffee/wiki/zh-guides-execution-and-backend) |
| 等待时钟、信号、超时或外部事件 | [使用 Trigger](https://github.com/XS-MLVP/toffee/wiki/zh-guides-triggers) |
| 识别跨周期条件与状态变化 | [编译条件、Sequence 与 FSM](https://github.com/XS-MLVP/toffee/wiki/zh-guides-compiled-triggers) |
| 持续接收事件并保存采样快照 | [持久订阅](https://github.com/XS-MLVP/toffee/wiki/zh-guides-subscriptions) |
| 接入 HTTP、Queue 或后台服务 | [集成 asyncio 与 pytest](https://github.com/XS-MLVP/toffee/wiki/zh-guides-asyncio-and-pytest) |

## 组织验证组件

| 任务 | 指南 |
| --- | --- |
| 创建工程、检查组件依赖和继承 | [初始化和检查验证工程](https://github.com/XS-MLVP/toffee/wiki/zh-guides-project-layout) |
| 绑定信号、结构化 Bundle 与定长 unpacked 数组 | [信号、Bundle 与数组](https://github.com/XS-MLVP/toffee/wiki/zh-guides-data) |
| 实现单周期、多周期或可重叠的输入 | [编写 Driver](https://github.com/XS-MLVP/toffee/wiki/zh-guides-drivers) |
| 收集输出，避免漏掉单拍结果 | [编写 Monitor](https://github.com/XS-MLVP/toffee/wiki/zh-guides-monitors) |
| 组合组件并接入有状态参考模型 | [Agent 与参考模型](https://github.com/XS-MLVP/toffee/wiki/zh-guides-agents-and-reference-models) |
| 比较结果，按顺序、编号或固定延迟关联事务 | [使用 Scoreboard](https://github.com/XS-MLVP/toffee/wiki/zh-guides-scoreboard) |
| 使用 ready/valid 通道的现成视图 | [协议视图](https://github.com/XS-MLVP/toffee/wiki/zh-guides-protocols) |
| 运行连续输入和阶段重叠场景 | [流水输入示例](https://github.com/XS-MLVP/toffee/wiki/zh-guides-pipeline-examples) |

## 覆盖率与项目回归

| 任务 | 指南 |
| --- | --- |
| 定义分桶、交叉和覆盖目标 | [功能覆盖率](https://github.com/XS-MLVP/toffee/wiki/zh-guides-coverage) |
| 用类复用覆盖模型 | [覆盖模型类声明](https://github.com/XS-MLVP/toffee/wiki/zh-guides-coverage-classes) |
| 统计请求响应延迟与乱序 | [事务覆盖](https://github.com/XS-MLVP/toffee/wiki/zh-guides-coverage-transactions) |
| 统计跨周期事件 | [时序覆盖](https://github.com/XS-MLVP/toffee/wiki/zh-guides-coverage-patterns) |
| 将验证要求变成可观测场景 | [功能点与跨用例覆盖](https://github.com/XS-MLVP/toffee/wiki/zh-guides-functional-points) |
| 将组件、检查和覆盖采样接入同一环境 | [组合验证环境](https://github.com/XS-MLVP/toffee/wiki/zh-guides-verification-flow) |
| 运行多进程回归，查看报告并定位失败 | [运行测试与汇总覆盖率](https://github.com/XS-MLVP/toffee/wiki/zh-guides-runner) |

## 迁移与维护

- [迁移到 Toffee 2](https://github.com/XS-MLVP/toffee/wiki/zh-guides-toffee-v2-migration)：分别处理 XReactor 和 Toffee Legacy 项目。
- [版本、CI 与发布](https://github.com/XS-MLVP/toffee/wiki/zh-guides-versioning-and-releases)：为框架变更选择版本，检查发布结果。

需要完整代码时，按[示例索引](https://github.com/XS-MLVP/toffee/wiki/zh-examples)选择可运行的项目。
