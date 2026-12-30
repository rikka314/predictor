![Predictor · 时间序列预测与滚动回测](.github/readme/banner.svg)

**上传一张 Excel 表，预测下一期的数值。** 这款 Streamlit 应用还会用历史数据逐期回测，对比预测值和真实值。

[在线试用](https://gfm156.com/predictor/) · [示例表格](dataset.xlsx?raw=true) · [Windows 本地运行](#windows-本地运行) · [输入输出约定](document/interfaces/data-contract.md)

## 用示例数据跑一次

打开[在线应用](https://gfm156.com/predictor/)，上传包含 500 条观测的 [dataset.xlsx](dataset.xlsx?raw=true)。也可以使用自己的 `.xlsx` 文件，按时间从旧到新排列。应用只读取第一个工作表，`y` 必须为数值且无缺失，`date` 可选。

| AIE1902 Final | 计算方式 | 可以看到什么 |
| --- | --- | --- |
| Part 1 | 用全部已知数据做一步预测 | 单个预测值 ŷ<sub>N+1</sub> |
| Part 2 | 按时间切分 80% / 20%，逐期滚动回测 | 对比折线图、RMSE、MAE、MAPE |

**下载的 Excel 文件包含测试段的逐期预测。** 示例表的前 400 条用于初始训练，后 100 条对应导出的 100 行预测。每一行对应一个测试时点，`y` 为预测值。输入包含 `date` 时，输出也会保留该列，方便与原表对齐。

## 预测方法

[预测模块](core/predictor.py) 按以下默认权重融合三个模型的结果。

| 模型 | 权重 | 说明 |
|------|------|------|
| Auto-ARIMA | 75% | 自动选阶 |
| XGBoost | 20% | 用滞后特征训练梯度提升树 |
| Holt-Winters (ETS) | 5% | 自动选择指数平滑配置 |

## Windows 本地运行

### 前提条件

- 已安装 **Python 3.9+**（[下载地址](https://www.python.org/downloads/)，安装时务必勾选 **Add Python to PATH**）

### 启动步骤

1. 解压项目文件夹
2. 双击 [start.bat](start.bat)

脚本会自动完成以下操作：
- 检测 Python 环境
- 创建虚拟环境（首次运行）
- 安装所有依赖（首次运行，约 1-2 分钟）
- 启动 WebApp 并自动打开浏览器

首次启动约需 1-2 分钟（安装依赖），后续启动约 5 秒。

> 如浏览器未自动打开，请手动访问：**http://localhost:8501**

### 手动启动（可选）

在仓库的上级目录打开 Windows 命令提示符。

```bat
cd predictor
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py --server.port 8501 --server.baseUrlPath ""
```

## 目录结构

```
predictor/
├── start.bat              ← Windows 一键启动
├── app.py                 ← 应用入口
├── requirements.txt       ← Python 依赖
├── dataset.xlsx           ← 示例数据
├── core/
│   ├── config.py          ← 配置常量
│   ├── io.py              ← 数据读写
│   └── predictor.py       ← 预测核心逻辑
├── ui/
│   ├── predict_page.py    ← 页面渲染
│   └── theme.py           ← 主题样式
├── .streamlit/
│   └── config.toml        ← Streamlit 配置
└── deploy/                ← 服务器部署脚本
```
