# 广告波动诊断的开源复用候选

本项目的诊断规则位于 [diagnosis.ts](../src/engine/diagnosis.ts)，历史记录目前保存在浏览器。以下资源可分别用于规则回归与历史可视化。

| 项目 | 许可证 | 可复用部分 | 接入位置 |
| --- | --- | --- | --- |
| [Vitest](https://github.com/vitest-dev/vitest) | [MIT](https://github.com/vitest-dev/vitest/blob/main/LICENSE) | 参数化单测、失败用例和覆盖率 | 围绕 `diagnose` 建场景用例表。选择与当前 Vite 版本兼容的版本。 |
| [Recharts](https://github.com/recharts/recharts) | [MIT](https://github.com/recharts/recharts/blob/main/LICENSE) | React 折线图、Tooltip、响应式容器 | 有按日期的历史指标时接入历史页，先保留表格作为明细入口。 |

## 可复用的验证清单

1. 为 A、B、C、E、F 和未知场景各准备一组虚构输入。断言场景编号、风险级别及关键排查方向，避免把整段文案固定成快照。
2. 单独覆盖缺失指标与零指标、多个指标同时变化、阈值附近输入。每次改判断逻辑，先复查与上一版相邻的场景。
3. 有历史指标序列再引入图表。日期统一按时间排序，百分比和绝对量标明单位。缺测用空值保留断点，避免补零造成错误趋势。

这两项是接入候选，当前应用继续使用原有依赖。
