## 使用说明（USAGE）

本项目提供从学习、回测到实盘的量化交易示例与工具。下文给出最小可用的安装、配置与运行步骤，默认以本地双均线回测示例为起点。

### 1. 环境准备
- **Python**: 建议 Python 3.8
- **依赖安装**:
  ```bash
  python -m venv .venv
  source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
  pip install -r requirements.txt
  ```
- 可选：某些环境下需要安装 TA-Lib（仅当你需要其指标时）。

### 2. 配置数据源（TuShare）
回测示例默认使用 TuShare 数据，需提前在 TuShare 个人主页获取 token。

在仓库根目录创建文件 `data/private/tushare_token.py`（如目录不存在请先创建），内容如下：
```python
tushare_token = "YOUR_TUSHARE_TOKEN"
```

注意：若未配置该文件，运行时会提示“Please add your tushare token here!”并退出。

### 3. 运行本地回测示例（双均线）
进入示例目录 `egs_local_strategies/rules/double_ma`：

- 推荐（自动使用默认配置并创建数据与输出目录）：
  ```bash
  python back_tester.py
  ```

- 或显式指定配置（仍保留默认数据/输出目录的自动创建）：
  ```bash
  python back_tester.py --config conf/double_ma.yaml
  ```

- 仅当你同时手动传入所有目录时再使用 `--debug_off`：
  ```bash
  python back_tester.py \
    --debug_off \
    --config conf/double_ma.yaml \
    --data_dir ./data \
    --exp_dir ./exp
  ```

### 4. 修改回测配置
编辑 `egs_local_strategies/rules/double_ma/conf/double_ma.yaml` 中关键项：
- `data_condition.benchmark`: 指数基准（无 TuShare 会员时建议设为 `'None'`）
- `data_condition.stock_lst`: 股票代码列表（如 `['000001.SZ', '600000.SH']`）
- `data_condition.start_time` / `end_time`: 回测起止日期（YYYY-MM-DD）
- `test_condition.capital`: 初始资金
- `test_condition.ma_short` / `ma_long`: 双均线窗口

### 5. 输出说明
- 数据缓存：`egs_local_strategies/rules/double_ma/data/`
  - 文件名格式：`<代码>_<开始日期>_<结束日期>.csv`
- 回测结果（指标与图表）：`egs_local_strategies/rules/double_ma/exp/`
  - 指标：`risk_indicator.csv`
  - 交易明细：`trading_info.csv`
  - 图表：`<代码>_plot_trades_on_capital.svg`，`<代码>_plot_trades_on_k_line.svg`

### 6. 其它示例与资料
- 本地策略集合：`egs_local_strategies/`
- 数据处理：`egs_data/`（如 Wind，参考 `egs_data/wind/README.md`）
- 文档教程：`docs/README.md`

### 7. 常见问题
- **Token 未配置**：创建 `data/private/tushare_token.py` 并填入有效 token。
- **基准指数拉取失败**：非会员常无权限，设置 `benchmark: 'None'` 可跳过。
- **依赖安装问题**：优先使用虚拟环境；如需 TA-Lib，按系统环境单独安装后再重试。

### 8. 参考命令速查
```bash
# 进入示例目录
cd egs_local_strategies/rules/double_ma

# 直接运行（推荐）
python back_tester.py

# 或显式指定配置
python back_tester.py --config conf/double_ma.yaml

# 完全显式（仅在你手动传入所有目录时使用）
python back_tester.py --debug_off --config conf/double_ma.yaml --data_dir ./data --exp_dir ./exp
```

