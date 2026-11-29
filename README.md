# AI利率风险研究：下载与续接

[打开项目下载页面](https://github.com/thinkingwhile/interest-rate-risk-research/releases/tag/delivery-2026-11-29)

## 推荐：轻量续跑版（约22.4MB）

在发布页下载 `risk_project_light_2026-11-29.zip`。包含自编代码、冻结曲线数据、主要权重、主要预测和风险结果、报告及Phase3续接说明。解压先读 `README_LIGHT_先读我.md`。需要本机Python3.12，按 `handoff/requirements-core.txt` 安装依赖。

轻量版省略大型原始情景、旧批量中间数组和离线运行环境，不能替代完整原始归档。继续Phase3不需要重算旧情景。

## 全部成果和离线环境（约4.55GB）

在同一发布页下载 `DOWNLOAD_COMPLETE_WINDOWS.cmd`，运行后自动下载小分块、断点续传、合并和校验。完成后解压ZIP并运行 `START_HERE.cmd`。建议Windows x64及20GB空余空间。

不要仅下载GitHub的Source code ZIP。完整归档包含全部既有数据、代码、权重、月度检查点、大型情景和报告，原科学结果未更改，API凭证未包含。

## 研究进度

Phase1滚动预测、Phase2风险回测、交叉归因和完整档案审计已经完成。TCN-FHS未显示相对GARCH-FHS的优势。Phase3仅完成设计，新预警模型尚未训练。

下一步：两特征Logistic与浅XGBoost预警，再检验费用和执行滞后后的管理价值。完整保留负向证据，避免重复全套旧审计。把包内 `handoff/CONTINUE_WITH_CODEX.md` 交给新电脑的Codex即可继续。

历史快照前缀回测、合成组合，不代表实际交易收益。
