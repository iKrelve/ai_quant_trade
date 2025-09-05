# 股票AI操盘手 - 使用简明手册

> 本文档基于仓库 README 与 docs 材料整理而成，旨在帮助首次接触该项目的用户快速完成环境搭建并运行示例策略。

## 1. 快速开始

1. 克隆仓库
   ```bash
   git clone https://github.com/charliedream1/ai_quant_trade.git
   cd ai_quant_trade
   ```
2. 安装依赖
   ```bash
   # 建议使用 Python 3.8+
   pip install -r requirements.txt
   ```
3. 运行示例策略（以经典“双均线”策略为例）
   ```bash
   python egs_local_strategies/rules/double_ma/run.py
   ```
   程序将在终端输出回测结果及关键指标，并在 `output/` 目录生成图表与日志。

## 2. 目录结构概览

| 目录 | 说明 |
| ---- | ---- |
| `ai_wiki/` | AI 全栈教学知识，Markdown / Notebook 形式整理 |
| `docs/` | 本仓库使用说明与教程文档 |
| `egs_aide/` | 辅助操盘工具示例，如“看盘神器” |
| `egs_data/` | 数据获取与处理示例 |
| `egs_local_strategies/` | 本地量化策略（强化学习、规则策略等） |
| `egs_online_platform/` | 在线投研平台（聚宽、优矿等）策略示例 |
| `quant_brain/` | 核心算法库，实现因子计算、模型训练等 |
| `runtime/` | 模型部署与实际运行脚本 |
| `tools/` | 项目辅助脚本 |

> 详细文件说明请参考各目录下 `README` 或源码注释。

## 3. 常见任务指南

### 3.1 运行本地强化学习策略
```bash
python egs_local_strategies/reinforcement_learn/proto_sb3/train.py
```
训练完成后模型与日志会保存在 `runs/` 目录，可使用 TensorBoard 可视化。

### 3.2 使用 Wind 数据进行实盘模拟
```bash
python egs_local_strategies/real_bid_simulate/wind/run.py
```
填写 Wind 账号后即可开始本地模拟交易。

### 3.3 在线投研平台部署
1. 登录聚宽等平台，新建策略
2. 将 `egs_online_platform/聚宽_JoinQuant/` 下策略脚本复制到编辑器
3. 配置回测时间段 & 资金后即可回测 / 实盘

## 4. 数据源支持
- Wind
- Baostock
- qstock
- Tushare

如需切换数据源，请在对应策略脚本中修改 `data_loader` 配置。

## 5. 常见问题
1. **依赖安装失败**：确保使用 Python3.8+，并升级 `pip`。
2. **缺少 Wind 许可证**：仅 Wind 相关脚本需要，其他示例不依赖。
3. 更多问题请查看 `docs/常见问题.md` 或在 Issues 提问。

## 6. 贡献 & 交流
- Star / Fork 项目支持作者
- 在 GitHub Discussions 参与讨论
- 提交 PR 共建更完善的量化交易生态

---
版权所有 © Charlie Lee, 2022-2025，基于 Apache 2.0 许可协议发布。