### 使用指南（USAGE）

本项目是“股票AI操盘手”开源仓库的本地使用说明。涵盖环境要求、依赖安装、数据源配置与示例运行。

---

## 1. 环境要求
- Python 3.8（推荐）
- 操作系统：Linux/macOS/Windows

## 2. 安装依赖
在仓库根目录执行：
```bash
pip install -r requirements.txt
```

可选：若需技术指标或风险指标的扩展支持，安装 TA-Lib：
```bash
pip install TA-Lib
```
如遇到 TA-Lib 安装失败，可参考 docs/README.md 中离线安装方法。

## 3. 数据源配置（TuShare）
本仓库默认示例使用 TuShare Pro 获取行情数据。

1) 注册并获取 Token：登录 TuShare 官网（`https://tushare.pro/`）在个人主页复制 token。

2) 在本地新增文件以配置 Token：
- 创建目录：`data/private/`
- 新建文件：`data/private/tushare_token.py`
- 内容示例：
```python
tushare_token = "你的_tushare_token"
```

3) 若未配置 token，程序会在首次导入 `quant_brain/data_io/api_tushare_data.py` 时退出并提示。

提示：若未开通会员，部分指数等接口可能不可用。可在 `egs_local_strategies/rules/double_ma/conf/double_ma.yaml` 中将 `benchmark` 保持为 `'None'` 以跳过基准数据。

## 4. 示例一：双均线回测（double_ma）
示例路径：`egs_local_strategies/rules/double_ma/`

1) 调整回测配置：
- 编辑 `conf/double_ma.yaml`
- 关键字段：
  - `data_condition.stock_lst`: 股票列表（如 `['000001.SZ', '600000.SH']`）
  - `data_condition.start_time` / `end_time`: 回测起止日期（YYYY-MM-DD）
  - `test_condition.ma_short` / `ma_long`: 短/长均线窗口

2) 运行回测（两种方式）：
- 简易模式（自动创建数据与输出目录）：
```bash
cd egs_local_strategies/rules/double_ma
python back_tester.py --debug_off --config conf/double_ma.yaml
```

- 指定数据与输出目录运行：
```bash
cd egs_local_strategies/rules/double_ma
python back_tester.py \
  --debug_off \
  --config conf/double_ma.yaml \
  --data_dir ./data \
  --exp_dir ./exp
```

运行成功后：
- 行情缓存 CSV 将保存至 `data/`
- 交易曲线与K线交易点图保存至 `exp/`（文件名示例：`<stock_id>_plot_trades_on_k_line.svg`）
- 终端将打印风险指标与账户收益情况

3) 常见问题
- 未配置 TuShare Token：请按“数据源配置”章节新增 `data/private/tushare_token.py`
- 指数数据为空：非会员可能无法获取，保持 `benchmark: 'None'` 即可
- CSV 未生成：确认 `--data_dir` 路径存在或让脚本自动创建（简易模式）

## 5. 目录速览
- `egs_local_strategies/`: 本地量化策略示例
  - `rules/double_ma/`: 双均线策略示例（本指南使用的示例）
- `quant_brain/`: 核心算法与数据接口
- `tools/`: 通用工具（日志、绘图、配置等）
- `docs/`: 详细文档与教程

## 6. 参考
- 更完整介绍见根目录 `README.md`
- 详细本地平台搭建与回测说明见 `docs/README.md`

