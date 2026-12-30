# Release plan

| Stage name      | Begin time | End time   |
| :-------------- | :--------- | :--------- |
| Collect feature | 2026/12/01 | 2026/12/15 |
| Develop         | 2026/12/10 | 2026/12/24 |
| Build           | 2026/12/15 | 2026/12/20 |
| Test round 1    | 2026/12/25 | 2027/01/05 |
| Test round 2    | 2027/01/06 | 2027/01/12 |
| QA  report      | 2027/01/12 | 2027/01/12 |
| pmc report      | 2027/01/13 | 2027/01/13 |
| Release         | 2027/11/15 | 2027/11/15 |

# Feature list

## 状态说明：discussion(方案讨论，需求未接受)，developing(开发中)，Testing(测试中)，Accepted(已验收)
| no | feature                                                                                           | status   | sig            | owner       |
| :- | :------------------------------------------------------------------------------------------------ | :------- | :------------- | :---------- |
| 1 | ACL Graph 支持按执行批次动态更新任务参数，无需重新捕获任务 | developing | runtime | [liubin1986](https://gitcode.com/liubin1986) |
| 2 | 支持在同一进程内导出和使用设备内存的 DMA（Direct Memory Access）Buffer 文件描述符 | developing | runtime | [tingwood](https://gitcode.com/tingwood) |
| 3 | 支持在运行时加载 Fatbin 格式的算子二进制文件并执行自定义算子 | developing | runtime | [zhou-wuxiao](https://gitcode.com/zhou-wuxiao) |
| 4 | 自定义算子的辅流资源申请与上报、自定义变长数据能力提供 Python 接口，与已有 C++ 接口对齐 | developing | ge | [yelongjian](https://gitcode.com/yelongjian) |
