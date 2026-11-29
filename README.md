# AI利率风险研究：完整项目与续接指南

本仓库用于分享截至2026-11-29的完整项目迁移交付包。

## 下载完整项目

前往 [完整下载页面](https://github.com/thinkingwhile/interest-rate-risk-research/releases/tag/migration-2026-11-29)，下载全部三个分卷 `.zip.001`、`.zip.002`、`.zip.003`，以及 `MERGE_WINDOWS.cmd`，放入同一文件夹。双击合并脚本后，解压生成的ZIP，再运行 `START_HERE.cmd`。

完整包约4.55GB，包含代码、原始及整理数据、模型权重、月度检查点、完整情景档案、研究报告、Windows x64离线Python环境和Phase3续接说明。请勿只下载GitHub的Source code ZIP，它不是完整交付包。

## 已完成成果

- Phase1：Direct VAR9均值、GARCH/TCN/Ridge/Constant条件二阶矩滚动预测。
- Phase2：债券组合VaR/ES回测、GARCH与TCN尺度/残差池交叉归因、完整档案独立审计。
- Phase3：动态风险识别与有成本管理方案的设计及可行性评估。

此前TCN-FHS未显示相对GARCH-FHS的优势；该结论完整保留。Phase3新预警模型尚未训练。

## 在另一台电脑继续

完整解压后，阅读 `handoff/PROJECT_STATUS.md` 与 `handoff/NEXT_STEPS.md`，把 `handoff/CONTINUE_WITH_CODEX.md` 交给新电脑的Codex。下一步直接做Logistic和浅层XGBoost风险预警，再做计入费用和执行滞后的管理模拟，避免重复全套历史审计。

数据与研究结果为历史快照前缀回测及合成组合，不代表实际交易收益。API凭证未包含。
