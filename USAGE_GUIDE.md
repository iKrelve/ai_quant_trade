# 股票AI操盘手 - 使用指南

## 概述

股票AI操盘手是一个一站式量化交易平台，集成了从学习、模拟到实盘的完整解决方案。本系统支持多种策略类型，包括因子挖掘、传统策略、机器学习、深度学习、强化学习、图网络、高频交易等。

## 目录

- [快速开始](#快速开始)
- [环境配置](#环境配置)
- [核心模块使用](#核心模块使用)
- [策略开发](#策略开发)
- [数据处理](#数据处理)
- [实盘交易](#实盘交易)
- [辅助工具](#辅助工具)
- [在线平台](#在线平台)
- [常见问题](#常见问题)
- [进阶使用](#进阶使用)

## 快速开始

### 1. 系统要求

- **操作系统**: Windows/Linux/MacOS
- **Python版本**: 3.8+
- **内存**: 建议8GB以上
- **硬盘空间**: 建议10GB以上

### 2. 安装步骤

```bash
# 1. 克隆项目
git clone https://github.com/charliedream1/ai_quant_trade.git
cd ai_quant_trade

# 2. 安装依赖
pip install -r requirements.txt

# 3. 验证安装
python -c "import pandas, numpy, sklearn; print('安装成功')"
```

### 3. 第一个策略运行

```bash
# 运行双均线策略示例
cd egs_local_strategies/rules/double_ma
python main.py
```

## 环境配置

### Python环境管理

推荐使用虚拟环境管理依赖：

```bash
# 创建虚拟环境
python -m venv ai_quant_env

# 激活环境 (Linux/Mac)
source ai_quant_env/bin/activate

# 激活环境 (Windows)
ai_quant_env\Scripts\activate

# 安装依赖
pip install -r requirements.txt
```

### 数据源配置

系统支持多种数据源，需要相应配置：

#### Wind数据源
```python
# Wind API配置
from WindPy import w
w.start()  # 启动Wind API
```

#### Tushare数据源
```python
import tushare as ts
# 设置token
ts.set_token('your_token_here')
pro = ts.pro_api()
```

#### Baostock数据源
```python
import baostock as bs
# 登录系统
lg = bs.login()
```

## 核心模块使用

### 1. quant_brain - 核心算法库

核心算法库包含以下模块：

- **back_test**: 回测框架
- **data_io**: 数据输入输出
- **portfolio**: 组合管理
- **rl**: 强化学习算法
- **rules**: 规则策略

#### 回测框架使用

```python
from quant_brain.back_test import BackTestEngine

# 创建回测引擎
engine = BackTestEngine(
    start_date='2020-01-01',
    end_date='2023-12-31',
    initial_capital=100000
)

# 添加策略
engine.add_strategy(your_strategy)

# 运行回测
results = engine.run()
```

#### 数据处理

```python
from quant_brain.data_io import DataLoader

# 加载股票数据
loader = DataLoader()
data = loader.get_stock_data('000001.SZ', '2020-01-01', '2023-12-31')
```

### 2. 策略开发框架

#### 策略基类

```python
from quant_brain.rules.base_strategy import BaseStrategy

class MyStrategy(BaseStrategy):
    def __init__(self):
        super().__init__()
        
    def on_bar(self, bar):
        # 策略逻辑
        pass
        
    def on_trade(self, trade):
        # 交易处理
        pass
```

## 策略开发

### 1. 传统规则策略

#### 双均线策略示例

```python
# 位置: egs_local_strategies/rules/double_ma/
class DoubleMAStrategy:
    def __init__(self, short_period=5, long_period=20):
        self.short_period = short_period
        self.long_period = long_period
    
    def generate_signals(self, data):
        # 计算移动平均线
        data['MA_short'] = data['close'].rolling(self.short_period).mean()
        data['MA_long'] = data['close'].rolling(self.long_period).mean()
        
        # 生成交易信号
        data['signal'] = 0
        data.loc[data['MA_short'] > data['MA_long'], 'signal'] = 1
        data.loc[data['MA_short'] < data['MA_long'], 'signal'] = -1
        
        return data
```

### 2. 机器学习策略

```python
from sklearn.ensemble import RandomForestClassifier
from quant_brain.data_io import FeatureEngineering

class MLStrategy:
    def __init__(self):
        self.model = RandomForestClassifier()
        self.feature_eng = FeatureEngineering()
    
    def prepare_features(self, data):
        # 特征工程
        features = self.feature_eng.create_technical_indicators(data)
        return features
    
    def train_model(self, X, y):
        self.model.fit(X, y)
    
    def predict(self, X):
        return self.model.predict(X)
```

### 3. 强化学习策略

```python
# 位置: egs_local_strategies/reinforcement_learn/proto_sb3/
from stable_baselines3 import PPO
from quant_brain.rl import TradingEnv

class RLStrategy:
    def __init__(self):
        self.env = TradingEnv()
        self.model = PPO("MlpPolicy", self.env)
    
    def train(self, timesteps=10000):
        self.model.learn(total_timesteps=timesteps)
    
    def predict(self, observation):
        action, _ = self.model.predict(observation)
        return action
```

## 数据处理

### 1. Wind数据处理

```python
# 位置: egs_data/wind/
from WindPy import w

class WindDataProcessor:
    def __init__(self):
        w.start()
    
    def get_stock_data(self, code, start_date, end_date):
        data = w.wsd(code, "open,high,low,close,volume", 
                    start_date, end_date)
        return data
```

### 2. 数据清洗和预处理

```python
from tools.data_cleaner import DataCleaner

cleaner = DataCleaner()
clean_data = cleaner.process(raw_data)
```

## 实盘交易

### 1. 实盘模拟

```python
# 位置: egs_local_strategies/real_bid_simulate/wind/
from quant_brain.portfolio import Portfolio
from quant_brain.back_test import RealTimeEngine

class RealTradingSystem:
    def __init__(self):
        self.portfolio = Portfolio(initial_capital=100000)
        self.engine = RealTimeEngine()
    
    def start_trading(self):
        self.engine.start()
```

### 2. 风险管理

```python
class RiskManager:
    def __init__(self, max_position=0.1, stop_loss=0.05):
        self.max_position = max_position
        self.stop_loss = stop_loss
    
    def check_risk(self, position, price):
        # 风险检查逻辑
        pass
```

## 辅助工具

### 1. 看盘神器

```python
# 位置: egs_aide/看盘神器/
from PyQt5.QtWidgets import QApplication
from egs_aide.看盘神器.main_window import MainWindow

app = QApplication([])
window = MainWindow()
window.show()
app.exec_()
```

### 2. 技术指标计算

```python
from tools.technical_indicators import TechnicalIndicators

ti = TechnicalIndicators()
rsi = ti.calculate_rsi(data['close'], period=14)
macd = ti.calculate_macd(data['close'])
```

### 3. 可视化工具

```python
from tools.plots import PlotManager
import matplotlib.pyplot as plt

plotter = PlotManager()
plotter.plot_candlestick(data)
plotter.plot_strategy_performance(results)
plt.show()
```

## 在线平台

### 1. 聚宽平台

```python
# 位置: egs_online_platform/聚宽_JoinQuant/
# 聚宽平台专用代码示例

def initialize(context):
    # 初始化函数
    g.stock = '000001.XSHE'
    
def handle_data(context, data):
    # 主要交易逻辑
    order_target_percent(g.stock, 1.0)
```

### 2. 优矿平台

```python
# 位置: egs_online_platform/优矿_Uqer/
# 优矿平台专用代码示例
```

## 常见问题

### 1. 安装问题

**Q: pip install 失败怎么办？**
A: 
```bash
# 使用国内镜像
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple/

# 或者升级pip
pip install --upgrade pip
```

**Q: PyQt5安装失败？**
A:
```bash
# Windows
pip install PyQt5 -i https://pypi.douban.com/simple/

# Linux
sudo apt-get install python3-pyqt5
```

### 2. 数据获取问题

**Q: Wind API连接失败？**
A: 确保Wind终端已启动并登录

**Q: Tushare token无效？**
A: 检查token是否正确设置，访问 https://tushare.pro/ 获取

### 3. 策略运行问题

**Q: 回测结果不准确？**
A: 
- 检查数据质量
- 确认复权设置
- 验证交易成本设置

**Q: 内存不足？**
A: 
- 减少数据加载量
- 使用数据分块处理
- 优化代码内存使用

## 进阶使用

### 1. 自定义指标开发

```python
class CustomIndicator:
    @staticmethod
    def my_indicator(data, period=20):
        # 自定义指标计算
        result = data.rolling(period).apply(lambda x: custom_logic(x))
        return result
```

### 2. 多因子模型

```python
class MultiFactorModel:
    def __init__(self):
        self.factors = []
    
    def add_factor(self, factor):
        self.factors.append(factor)
    
    def calculate_scores(self, data):
        # 多因子评分
        pass
```

### 3. 组合优化

```python
from scipy.optimize import minimize

class PortfolioOptimizer:
    def optimize_weights(self, expected_returns, cov_matrix):
        # 投资组合优化
        pass
```

### 4. 高频交易

```python
class HighFrequencyStrategy:
    def __init__(self):
        self.tick_data = []
    
    def on_tick(self, tick):
        # 高频交易逻辑
        pass
```

### 5. 因子挖掘

```python
class FactorMining:
    def discover_factors(self, data):
        # 因子挖掘算法
        pass
    
    def validate_factors(self, factors, data):
        # 因子验证
        pass
```

## 性能优化建议

### 1. 数据处理优化

```python
# 使用向量化操作
data['returns'] = data['close'].pct_change()

# 避免循环
# 错误示例
for i in range(len(data)):
    data.loc[i, 'ma'] = data['close'].iloc[i-20:i].mean()

# 正确示例
data['ma'] = data['close'].rolling(20).mean()
```

### 2. 内存优化

```python
# 数据类型优化
data['volume'] = data['volume'].astype('int32')
data['price'] = data['price'].astype('float32')

# 及时释放内存
del large_dataframe
import gc
gc.collect()
```

### 3. 并行处理

```python
from multiprocessing import Pool

def parallel_backtest(params):
    # 并行回测
    pass

with Pool() as pool:
    results = pool.map(parallel_backtest, param_list)
```

## 部署指南

### 1. 本地部署

```bash
# 创建服务脚本
cat > start_service.sh << EOF
#!/bin/bash
cd /path/to/ai_quant_trade
source venv/bin/activate
python main.py
EOF

chmod +x start_service.sh
```

### 2. Docker部署

```dockerfile
FROM python:3.8
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "main.py"]
```

### 3. 云端部署

```yaml
# docker-compose.yml
version: '3'
services:
  quant_trader:
    build: .
    environment:
      - API_KEY=your_api_key
    volumes:
      - ./data:/app/data
```

## 监控和日志

### 1. 日志配置

```python
import logging
from tools.log import setup_logger

logger = setup_logger('quant_trader', 'logs/trader.log')
logger.info("策略启动")
```

### 2. 性能监控

```python
from tools.monitor import PerformanceMonitor

monitor = PerformanceMonitor()
monitor.start_monitoring()
```

## 联系方式

- **项目地址**: https://github.com/charliedream1/ai_quant_trade
- **问题反馈**: https://github.com/charliedream1/ai_quant_trade/issues
- **讨论区**: https://github.com/charliedream1/ai_quant_trade/discussions
- **知乎**: https://www.zhihu.com/people/yi-dui-ji-mu-zai-kuang-xiang

## 版本更新

- **v2023.02.05**: 新增看盘神器功能
- **v2023.01.01**: 新增强化学习策略
- **v2022.11.07**: 新增Wind实盘模拟
- **v2022.08.03**: 基础回测框架发布

## 许可证

本项目采用 Apache 2.0 许可证，详见 [LICENSE](LICENSE) 文件。

---

*最后更新时间: 2024-01-20*