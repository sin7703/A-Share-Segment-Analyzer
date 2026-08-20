# Code Wiki: 日线线段顶底识别程序

> 版本: 1.0 | 更新日期: 2026-08-20

---

## 目录

1. [项目概述](#1-项目概述)
2. [目录结构](#2-目录结构)
3. [模块详解](#3-模块详解)
4. [核心算法详解](#4-核心算法详解)
5. [数据结构与模型](#5-数据结构与模型)
6. [配置参数](#6-配置参数)
7. [使用指南](#7-使用指南)
8. [输出字段说明](#8-输出字段说明)
9. [扩展与二次开发](#9-扩展与二次开发)
10. [常见问题](#10-常见问题)

---

## 1. 项目概述

### 1.1 项目定位

本项目是一个基于 Python 的日线级别股票线段顶底识别工具，用于识别股票价格走势中的连续线段、确认顶/底、中枢、转折K以及未确认的候选点。项目支持命令行（CLI）和 Tkinter 图形界面（GUI）两种使用方式。

### 1.2 核心功能

- **线段识别**：自动识别历史K线中的连续上涨/下跌线段
- **顶底确认**：通过四法则确认每条线段的唯一顶/底组合
- **中枢分析**：识别中枢确认K、中枢线、中枢区间及中枢类型（肉眼可见/非肉眼可见）
- **转折K检测**：为每个确认端点分配对应的转折K
- **端点延伸**：线段确认后自动延伸到更优端点
- **批量分析**：支持批量分析某日涨停池股票
- **数据缓存**：自动缓存行情数据，避免重复网络请求

### 1.3 技术栈

| 组件 | 说明 |
|------|------|
| 编程语言 | Python 3.10+（使用 `from __future__ import annotations`） |
| 数据处理 | pandas ≥ 2.2 |
| 网络请求 | requests ≥ 2.31 |
| 数据源 | AkShare ≥ 1.18（东方财富/腾讯兜底） |
| 数据模型 | dataclass（标准库） |
| GUI 框架 | Tkinter（标准库） |

---

## 2. 目录结构

```
/workspace/
├── main.py                          # 命令行入口
├── requirements.txt                 # 依赖清单
├── README.md                        # 英文说明
├── README.zh-CN.md                  # 中文说明
├── CODE_WIKI.md                     # 本文档
├── LICENSE                          # 许可证
├── .gitignore                       # Git 忽略规则
└── segment_analyzer/                # 核心分析包
    ├── __init__.py                  # 包导出入口
    ├── models.py                    # 数据结构定义（dataclass）
    ├── indicators.py                # OHLC标准化与MA计算
    ├── data_fetcher.py              # 行情数据抓取（含多级兜底）
    ├── analyzer.py                  # 核心分析算法（线段、中枢、顶底）
    ├── agent.py                     # 调度层：数据获取、批量任务、JSON输出
    └── gui.py                       # Tkinter 图形界面
```

### 2.1 模块依赖关系

```
main.py (CLI入口)
  └── segment_analyzer/
      ├── __init__.py ── 导出 SegmentAnalysisAgent / SegmentAnalyzer / AnalyzerConfig
      │
      ├── agent.py (SegmentAnalysisAgent) ── 调度层
      │   ├── analyzer.py (SegmentAnalyzer)  ── 核心算法
      │   ├── data_fetcher.py (StockDataClient)  ── 数据抓取
      │   ├── indicators.py  ── MA计算
      │   └── models.py  ── 数据结构
      │
      ├── analyzer.py
      │   ├── indicators.py
      │   └── models.py
      │
      ├── data_fetcher.py
      │   └── indicators.py
      │
      ├── gui.py
      │   ├── agent.py
      │   ├── analyzer.py
      │   ├── data_fetcher.py
      │   └── models.py
      │
      └── models.py (无内部依赖)
```

---

## 3. 模块详解

### 3.1 `main.py` — 命令行入口

**文件位置**: [main.py](file:///workspace/main.py)

**职责**:
- 解析命令行参数（`argparse`）
- 初始化 `AnalyzerConfig` 和 `SegmentAnalysisAgent`
- 根据子命令分发到不同的分析流程
- 处理异常并输出 JSON 结果

**核心函数**:

| 函数 | 签名 | 说明 |
|------|------|------|
| `build_parser()` | `() -> ArgumentParser` | 构建参数解析器，包含 4 个子命令 |
| `add_runtime_args()` | `(parser: ArgumentParser) -> None` | 添加通用运行时参数（缓存、输出、扫描模式等） |
| `main()` | `() -> None` | 主入口，解析参数并分发执行 |

**子命令说明**:

| 子命令 | 用途 | 关键参数 |
|--------|------|----------|
| `stock` | 分析单只股票 | `--symbol`, `--start`, `--end`, `--direction`, `--adjust` |
| `limit-up` | 批量分析某日涨停池 | `--date`, `--lookback-days`, `--limit` |
| `csv` | 分析本地 CSV 文件 | `--file`, `--symbol`, `--name`, `--direction` |
| `gui` | 启动 Tkinter 图形界面 | 无额外参数 |

**代码片段示例**:
```python
# 从 [main.py#L63-L82](file:///workspace/main.py#L63-L82)
def main() -> None:
    args = build_parser().parse_args()
    config = AnalyzerConfig(max_segments=args.max_segments)
    agent = SegmentAnalysisAgent(config=config)
    # ...
    if args.command == "gui":
        from segment_analyzer.gui import run_gui
        run_gui(...)
```

---

### 3.2 `segment_analyzer/__init__.py` — 包导出入口

**文件位置**: [__init__.py](file:///workspace/segment_analyzer/__init__.py)

**职责**: 定义包的公开 API，供外部使用。

```python
from .agent import SegmentAnalysisAgent
from .analyzer import SegmentAnalyzer, AnalyzerConfig

__all__ = ["SegmentAnalysisAgent", "SegmentAnalyzer", "AnalyzerConfig"]
```

**使用方式**:
```python
from segment_analyzer import SegmentAnalysisAgent, AnalyzerConfig
```

---

### 3.3 `segment_analyzer/models.py` — 数据结构

**文件位置**: [models.py](file:///workspace/segment_analyzer/models.py)

**职责**: 使用 `@dataclass` 定义所有输出和中间数据结构。

**核心数据类**:

#### 3.3.1 `KRef` — K线引用

```python
@dataclass
class KRef:
    index: int       # 在 DataFrame 中的行索引
    date: str        # 日期字符串 YYYY-MM-DD
    price: float     # 对应价格（顶用high，底用low）
    role: str        # 角色标识（如 "confirmed_top", "historical_low_bottom"）
```

#### 3.3.2 `PivotInfo` — 中枢信息

```python
@dataclass
class PivotInfo:
    confirm_index: int              # 中枢确认K索引
    confirm_date: str               # 确认K日期
    pivot_line: float               # 中枢线价格
    pivot_type: str                 # "visual" (肉眼可见) / "non_visual" (非肉眼可见)
    lower: float                    # 中枢区间下轨
    upper: float                    # 中枢区间上轨
    start_patterns: list[str]       # 命中的起手三式: ["反正两穿", "三笔", "5K重叠"]
    formation_end_index: int        # 中枢形成结束索引
    black_k_indices: list[int]      # 黑K索引列表
    extension_or_recomposition: str # "none"/"extension"/"recomposition"
    has_multiple_pivots: bool       # 是否存在多个中枢
    reasoning: list[str]            # 中枢判断过程说明
```

#### 3.3.3 `CandidateEvaluation` — 候选顶/底评估

```python
@dataclass
class CandidateEvaluation:
    candidate_type: CandidateType   # "top" 或 "bottom"
    middle_index: int               # 3K组合中间K索引
    middle_date: str
    indexes: list[int]              # 3K索引 [左, 中, 右]
    price: float
    checks: dict[str, bool]         # 四法则检查结果 {"独立2K": True, "MA34/MA5": False, ...}
    turn_k_index: int | None        # 关联转折K索引
    turn_k_date: str | None
    status: str                     # "candidate"/"confirmed"/"rejected"
    rejected_reasons: list[str]     # 未被确认的原因
    notes: list[str]
```

#### 3.3.4 `SegmentReport` — 线段分析报告

```python
@dataclass
class SegmentReport:
    segment_no: int                         # 线段编号（从1开始）
    segment_direction: Direction            # "up" (向上) / "down" (向下)
    start_index: int                        # 线段起点索引
    start_date: str | None
    end_index: int | None                   # 线段终点索引
    end_date: str | None
    K0_index: int | None                    # 当前线段K0索引
    K0_date: str | None
    pivot_confirm_k: int | None             # 中枢确认K索引
    pivot_confirm_date: str | None
    pivot_line: float | None                # 中枢线
    pivot_type: str | None                  # 中枢类型
    pivot_lower: float | None               # 中枢下轨
    pivot_upper: float | None               # 中枢上轨
    start_pattern: list[str]                # 命中的起手三式
    has_black_k: bool                       # 是否存在黑K
    independent_2k_side: str                # 独立2K满足侧: "顶"/"底"/"未满足"
    candidate_top: list[CandidateEvaluation]   # 所有3K顶候选
    candidate_bottom: list[CandidateEvaluation] # 所有3K底候选
    confirmed_top: KRef | None              # 唯一确认顶
    confirmed_bottom: KRef | None           # 唯一确认底
    turn_k: KRef | None                     # 确认端点对应的转折K
    ma34_check: bool                        # MA34检查是否通过
    initial_cross: KRef | None              # MA5/MA34初始交叉点
    extension_or_recomposition: str         # 延伸/重组状态
    refresh_status: str                     # "none"/"extension"/"anchored_boundary_closure"/"global_replacement"
    decision_status: str                    # "confirmed"/"candidate"/"invalid"/"needs_more_k"
    reasoning_summary: str                  # 人类可读摘要
    unconfirmed_candidates: list[CandidateEvaluation] # 未确认候选及原因
    diagnostics: dict[str, Any]             # 调试/解释信息
```

#### 3.3.5 `AnalysisRun` — 单次分析运行结果

```python
@dataclass
class AnalysisRun:
    symbol: str | None              # 股票代码
    name: str | None                # 股票名称
    trade_date: str | None          # 交易日（批量任务时有值）
    data_start: str | None          # 数据起始日期
    data_end: str | None            # 数据结束日期
    segment_count: int              # 识别到的线段数
    reports: list[SegmentReport]    # 线段报告列表
    errors: list[str]               # 错误信息列表
```

#### 3.3.6 辅助函数 `jsonable()`

```python
def jsonable(value: Any) -> Any
```
将任意嵌套结构（含 `dataclass`、`pandas.Timestamp`、numpy 标量等）递归转换为可 JSON 序列化的 Python 原生类型。

---

### 3.4 `segment_analyzer/indicators.py` — 指标计算

**文件位置**: [indicators.py](file:///workspace/segment_analyzer/indicators.py)

**职责**:
- OHLC 数据列名标准化（支持中英文列名）
- 计算移动平均线 MA5 和 MA34
- 日期格式化

**核心函数**:

| 函数 | 签名 | 说明 |
|------|------|------|
| `normalize_ohlc()` | `(df: DataFrame) -> DataFrame` | 标准化列名、类型转换、去重排序 |
| `add_moving_averages()` | `(df: DataFrame) -> DataFrame` | 在标准化后的数据上追加 `ma5` 和 `ma34` 列 |
| `format_date()` | `(value: object) -> str` | 转成 `YYYY-MM-DD` 格式字符串 |

**列名映射表** (中 → 英):
```
日期/时间 → date
开盘 → open
最高 → high
最低 → low
收盘 → close
成交量 → volume
成交额 → amount
振幅 → amplitude
涨跌幅 → pct_change
涨跌额 → change
换手率 → turnover
```

**代码片段** ([indicators.py#L9-L37](file:///workspace/segment_analyzer/indicators.py#L9-L37)):
```python
def normalize_ohlc(df: pd.DataFrame) -> pd.DataFrame:
    mapping = {"日期": "date", "开盘": "open", "最高": "high", ...}
    out = df.rename(columns={c: mapping.get(c, c) for c in df.columns}).copy()
    out["date"] = pd.to_datetime(out["date"])
    out = out.sort_values("date").drop_duplicates("date", keep="last")
    return out.reset_index(drop=True)
```

---

### 3.5 `segment_analyzer/data_fetcher.py` — 数据抓取

**文件位置**: [data_fetcher.py](file:///workspace/segment_analyzer/data_fetcher.py)

**职责**:
- 抓取 A 股日线数据（优先 AkShare → 东方财富直连 → 腾讯接口，三级兜底）
- 抓取涨停池股票列表
- 本地磁盘缓存管理（CSV 格式）

**核心类**: `StockDataClient`

#### 3.5.1 初始化

```python
client = StockDataClient(
    cache_dir="data/cache",  # 缓存目录，None=禁用
    use_cache=True            # 是否读取缓存
)
```

#### 3.5.2 主要方法

| 方法 | 说明 | 兜底顺序 |
|------|------|----------|
| `fetch_daily(symbol, start, end, adjust)` | 获取单股日线 | AkShare → 东方财富 → 腾讯 |
| `fetch_limit_up_pool(trade_date)` | 获取某日涨停池 | AkShare → 东方财富 |

#### 3.5.3 缓存规则

- 日线缓存路径: `{cache_dir}/hist/{symbol}_{start}_{end}_{adjust}.csv`
- 涨停池缓存路径: `{cache_dir}/limit_up/{YYYYMMDD}.csv`
- 缓存使用原始 DataFrame 直接 `to_csv`，读取后经过 `normalize_ohlc()` 标准化

#### 3.5.4 辅助函数

| 函数 | 说明 |
|------|------|
| `normalize_symbol()` | 股票代码标准化为 6 位数字 (补零) |
| `compact_date()` | 日期压缩为 8 位数字 `YYYYMMDD` |
| `dashed_date()` | 日期转换为 `YYYY-MM-DD` |
| `eastmoney_market()` | 判断东方财富市场代码（沪=1，深/京=0） |
| `tencent_market()` | 判断腾讯市场前缀（沪=`sh`，深=`sz`） |
| `limit_up_records()` | 将涨停池 DataFrame 转为 `StockIdentity` 列表 |

---

### 3.6 `segment_analyzer/analyzer.py` — 核心分析算法

**文件位置**: [analyzer.py](file:///workspace/segment_analyzer/analyzer.py)

**职责**: 实现线段识别的全部核心规则（这是项目最复杂的模块）。

**核心类**:
- `AnalyzerConfig`: 算法配置参数
- `SegmentAnalyzer`: 线段分析器

#### 3.6.1 公开入口方法

| 方法 | 签名 | 说明 |
|------|------|------|
| `analyze_all()` | `(df, initial_direction, previous_pivot) -> list[SegmentReport]` | `history` 模式：从历史左侧滑动发现 |
| `analyze_from_lowest()` | `(df, max_segments) -> list[SegmentReport]` | `lowest` 模式：从历史最低点向前后双向扫描 |
| `analyze_one()` | 内部方法 | 分析单条线段 |

#### 3.6.2 核心内部方法

| 方法 | 说明 |
|------|------|
| `_scan_from_endpoint()` | 从给定端点开始，按指定方向连续扫描线段 |
| `_scan_left_of_lowest_by_extreme_anchors()` | 向历史最低点的左侧补全线段 |
| `_left_extreme_anchor()` | 寻找左侧极值锚点（最高/最低） |
| `_boundary_closure_reports()` | 将锚点和边界之间的缺口闭合为线段 |
| `_extend_until_opposite_endpoint()` | 端点延伸逻辑 |
| `_post_adjust_shared_endpoints_by_in_range_candidates()` | 全局后处理：共享端点替换 |
| `analyze_one()` | 单条线段分析：K0 → 中枢确认 → 顶底候选 → 四法则 → 确认 |

---

### 3.7 `segment_analyzer/agent.py` — 调度层

**文件位置**: [agent.py](file:///workspace/segment_analyzer/agent.py)

**职责**: 作为轻量调度层，隔离数据抓取、核心分析、输出格式化三个阶段。

**核心类**: `SegmentAnalysisAgent`

#### 3.7.1 初始化

```python
agent = SegmentAnalysisAgent(
    data_client=None,   # 自定义 StockDataClient，None=使用默认
    analyzer=None,      # 自定义 SegmentAnalyzer，None=使用默认
    config=None,        # AnalyzerConfig，None=使用默认
)
```

#### 3.7.2 主要方法

| 方法 | 签名 | 说明 |
|------|------|------|
| `analyze_stock()` | `(symbol, start_date, end_date, direction, adjust, name, scan_mode) -> AnalysisRun` | 分析单只股票：抓取 → 分析 → 封装结果 |
| `analyze_dataframe()` | `(df, direction, symbol, name, scan_mode) -> AnalysisRun` | 分析已加载的 DataFrame |
| `analyze_limit_up_pool()` | `(trade_date, lookback_days, direction, adjust, limit, scan_mode) -> BatchResult` | 批量分析涨停池 |
| `write_json()` | `(payload, output) -> Path` | 写入 JSON 文件（自动创建目录） |
| `explain_run()` | `(run: AnalysisRun) -> str` | 生成人类可读的 TXT 摘要 |
| `explain_batch()` | `(batch: BatchResult) -> str` | 生成批量任务摘要 |

#### 3.7.3 辅助函数

| 函数 | 说明 |
|------|------|
| `segment_source_label()` | 判断线段来源："中枢确认" vs "极值锚点" vs "未确认来源" |
| `dataframe_with_ma_preview()` | 返回带 MA 的 DataFrame 预览 |

---

### 3.8 `segment_analyzer/gui.py` — Tkinter 图形界面

**文件位置**: [gui.py](file:///workspace/segment_analyzer/gui.py)

**职责**: 提供桌面图形界面，方便非技术用户使用。

**核心类**: `SegmentAnalyzerGUI`

#### 3.8.1 界面布局

```
┌─────────────────────────────────────────────────────┐
│ 分析参数 (LabelFrame)                                │
│ ┌────┐ ┌──────┐ ┌───┐ ┌──────┐ ┌───┐ ┌──────┐     │
│ │代码│ │Entry │ │开│ │Entry │ │结│ │Entry │       │
│ └────┘ └──────┘ └───┘ └──────┘ └───┘ └──────┘     │
│ ┌────┐ ┌──────┐ ┌───┐ ┌──────┐ ┌───┐ ┌──────┐     │
│ │复权│ │Combo │ │扫│ │Combo │ │方│ │Combo │       │
│ └────┘ └──────┘ └───┘ └──────┘ └───┘ └──────┘     │
│              [分析] [下载TXT] [下载JSON]            │
├─────────────────────────────────────────────────────┤
│ 结果输出 (Text + Scrollbar)                         │
│ ...                                                 │
├─────────────────────────────────────────────────────┤
│ ⏳ 状态信息                                          │
└─────────────────────────────────────────────────────┘
```

#### 3.8.2 关键特性

| 特性 | 说明 |
|------|------|
| 异步分析 | 分析在后台线程执行，主线程不阻塞（带 spinner 动画） |
| 股票历史记录 | 自动保存最近 20 个股票代码，带自动补全下拉 |
| 四步进度提示 | `1/4 抓取 → 2/4 识别 → 3/4 摘要 → 4/4 JSON` |
| 双格式导出 | TXT 摘要（便于快速浏览）+ JSON 详情（便于程序处理） |
| 参数校验 | 股票代码和日期格式校验，使用 `messagebox` 提示 |

#### 3.8.3 启动入口

```python
def run_gui(*, cache_dir, use_cache, max_segments, initial_scan_mode) -> None
```

#### 3.8.4 导出辅助函数

| 函数 | 说明 |
|------|------|
| `build_segments_text()` | 将 `AnalysisRun` 格式化为多行 TXT 文本 |
| `build_json_payload()` | 将 `AnalysisRun` 转为可 JSON 化的 dict（追加 `segment_source` 字段） |

---

## 4. 核心算法详解

> 本章节描述 `SegmentAnalyzer` 中的核心判断逻辑。所有价格比较先取 **2 位小数**。

### 4.1 两种扫描模式

#### 4.1.1 `lowest` 模式（默认）

流程:
1. 在全历史范围找到 `low` 的最小值点，作为确认底锚点
2. 从最低点**向未来**扫描，按 `↑ → ↓ → ↑ → ↓` 交替识别线段
3. 最低点的左侧数据，使用**极值锚点补全法**：
   - 在左侧范围内找最高 high → 向下画到最低点
   - 再找该最高点之前的最低 low → 向上画到最高点
   - 循环直到剩余 K 线不足（< 15 根）
4. 所有线段保持连续：上一线段终点 = 下一线段起点
5. 最后执行全局共享端点替换

适用场景：大多数股票，避免早期数据不足导致的误判。

#### 4.1.2 `history` 模式

流程:
1. 从 `ma34` 首次有效值位置开始
2. 按初始方向（`auto`→`both`，或用户指定的 `up`/`down`）尝试识别第一条线段
3. 若失败则 `start_index += 1` 重试（最多 5000 次）
4. 成功后方向取反，继续识别下一条线段
5. 直到剩余 K 线不足 `min_remaining_bars`（默认 45）

适用场景：需要从历史早期开始严格按时间顺序测试。

### 4.2 K0

K0 是线段内用于寻找**中枢确认K**的起始独立K。

- 每个候选中枢确认K判断时，取它前面最近的 K0 计算起手三式和 5K 重叠
- K0 的中枢区间重叠判断只和**同一线段内**前一个中枢有关，不和上一线段的中枢混用

### 4.3 中枢确认K和中枢线

**MA5 反向突破筛选**:
- 向上线段：实体最低价 < MA5
- 向下线段：实体最高价 > MA5

**跳空规则**:
- 确认K实体没有严格穿越 MA5 时视为跳空
- 普通跳空：中枢线仍按实体下沿（向上）或上沿（向下）取值
- 双跳空：取实体上下沿中距离 MA5 最近的价格

### 4.4 起手三式

中枢成立需要满足以下三式之一（多个满足时取更近的 K 为成立K）：

| 起手三式 | 说明 |
|----------|------|
| 反正两穿 | MA5 与中枢线的两次方向交叉 |
| 三笔 | 三段价格走势的笔结构（可早于 K0，但必须包含确认K） |
| 5K 重叠 | 从 K0 往前找首K和破坏K，累计 5 根 K 与重叠区间有交集（边缘重叠算，最多允许 1 根跳空K） |

### 4.5 黑K约束

- 只在判断中枢是否成立时寻找**一次**
- 黑K要求：价格区间（最高/最低）**严格穿越** MA5（不只看实体）
- 中枢成立后，顶/底候选只需判断自身是否就是该唯一黑K

### 4.6 中枢类型：肉眼可见 vs 非肉眼可见

#### 肉眼可见
- 向上线段：确认K之后、下一确认K之前，出现 MA5 < 确认K.MA5
- 向下线段：确认K之后、下一确认K之前，出现 MA5 > 确认K.MA5

#### 非肉眼可见（三根新高/新低推进）
- 向上：确认K后连续三根K的最大值逐次创新高
- 向下：确认K后连续三根K的最小值逐次创新低
- 取轨规则：从确认K往前扫描到前一转折K，向上找两根相邻 high 都大于中枢线的交集K，两 high 的较小值为上轨；向下对称

### 4.7 中枢延伸和重组

- **重组**：新确认K中枢线按方向推进 + 方向实体条件满足 → 替代旧中枢
- **延伸**：旧中枢是肉眼可见时，满足条件的新确认K延伸区间
- **特殊情况**：旧非肉眼可见 → 新肉眼可见，视为重组
- **锁定**：旧中枢已能确认顶/底后，延伸/重组不再生效

### 4.8 转折K

转折K独立于顶/底判断：

- 顶的转折K条件：实体下沿 < MA5
- 底的转折K条件：实体上沿 > MA5
- 顶/底K本身**不能**是转折K（重合则视为转折K，取消顶/底）
- 一个转折K只分配给离它**最近**的唯一顶/底（先到先得，后来者被忽略）

### 4.9 顶底四法则

#### 法则 1：独立 2K
- 线段顶底组合**任一侧**满足即可
- 顶候选：候选K low ≥ 中枢上轨，且三根K中**至少两根** low ≥ 中枢上轨
- 底候选：候选K high ≤ 中枢下轨，且三根K中**至少两根** high ≤ 中枢下轨
- 左侧极值锚点的顶/底默认通过此法则

#### 法则 2：MA34/MA5
- 顶：顶K实体上沿 > MA34 **且** 顶K.MA5 > 顶K.MA34
- 底：底K实体下沿 < MA34 **且** 底K.MA5 < 底K.MA34

#### 法则 3：结构完美
- 一般情况：顶K low ≥ 上轨 / 底K high ≤ 下轨
- 例外（线段只有一个中枢且不满足独立2K）：
  - 向上：顶K high > 中枢下轨
  - 向下：底K low < 中枢上轨

#### 法则 4：初始交叉
顶底组合之间必须存在 MA5/MA34 交叉点（从正→负 / 负→正 / 等于0）。

### 4.10 端点延伸

一个线段确认后，优先寻找新的反向线段。若反向线段成立前出现更优端点，则延伸：

- 向上线段可延伸：新确认顶价格更高 **或** 转折K.MA5更高
- 向下线段可延伸：新确认底价格更低 **或** 转折K.MA5更低
- 价格延伸的额外条件：新顶实体上沿必须**严格高于**旧顶实体下沿（重叠不算）
- 转折K MA5 延伸不需要满足实体条件

### 4.11 全局后处理：共享端点替换

所有线段画完后，检查每条线段范围内的候选顶/底，用于修正共享端点：

**判断范围**:
取上一线段两个端点各自对应的转折K之间的 MA5 极值（起点用再上一线段的 `turn_k`，终点用上一线段自己的 `turn_k`）。缺少任一侧转折K则跳过。

**替换规则**:
- 向下线段：候选顶满足四法则，且候选顶前后各 2 根 K（共 5 根）中任一根 MA5 > 上一线段转折K范围 MA5 最大值 → 替换（选 MA5 最大的候选）
- 向上线段：候选底满足四法则，且候选底前后各 2 根 K（共 5 根）中任一根 MA5 < 上一线段转折K范围 MA5 最小值 → 替换（选 MA5 最小的候选）
- 替换后同步相邻线段共享端点，保持线段连续

---

## 5. 数据结构与模型

本节汇总各模块之间的数据流向：

```
Input DataFrame (原始OHLC)
    │
    ▼ indicators.add_moving_averages()
DataFrame + ma5 + ma34
    │
    ▼ SegmentAnalyzer.analyze_*()
list[SegmentReport]
    │
    ├──► 每条 SegmentReport 包含:
    │    ├── candidate_top/bottom: list[CandidateEvaluation]
    │    ├── confirmed_top/bottom: KRef
    │    ├── turn_k: KRef
    │    ├── initial_cross: KRef
    │    └── pivot_* 字段 + diagnostics
    │
    ▼ agent.analyze_*() 封装
AnalysisRun (symbol, name, reports, errors)
    │
    ├──► explain_run() / explain_batch() → str (TXT摘要)
    └──► jsonable() + write_json() → JSON 文件
```

**KRef 角色 (role) 汇总**:
| role 值 | 含义 |
|---------|------|
| `confirmed_top` | 线段确认顶 |
| `confirmed_bottom` | 线段确认底 |
| `historical_low_bottom` | 全历史最低点（lowest 模式锚点） |
| `left_anchor_top` | 左侧补全用的最高锚点 |
| `left_anchor_bottom` | 左侧补全用的最低锚点 |
| `anchored_bridge_top` | 锚点之间的过渡桥顶点 |
| `anchored_bridge_bottom` | 锚点之间的过渡桥底点 |
| `turn_k` | 转折K |
| `initial_cross` | MA5/MA34 初始交叉点 |
| `pivot_confirm_k` | 中枢确认K |
| `K0` | K0 |

---

## 6. 配置参数

`AnalyzerConfig` 的完整字段：

```python
@dataclass
class AnalyzerConfig:
    max_segments: int = 200           # 最多识别线段数
    min_remaining_bars: int = 45      # history 模式剩余K线阈值
    start_pattern_scan_bars: int = 80 # 起手三式扫描窗口
    pivot_zone_scan_bars: int = 80    # 中枢取轨扫描窗口
    visual_ma5_overlap_ratio: float = 0.0015  # 肉眼可见MA5容差
    batch_error_limit: int = 20       # 批量任务最大允许错误数
    max_discovery_attempts: int = 5000 # history 模式最大重试次数
```

**CLI 参数映射**:
| CLI 参数 | 对应配置/字段 | 默认值 |
|----------|---------------|--------|
| `--max-segments` | `AnalyzerConfig.max_segments` | 200 |
| `--scan-mode` | `analyze_from_lowest()` / `analyze_all()` | `lowest` |
| `--direction` | `initial_direction` | `auto` |
| `--adjust` | `fetch_daily(adjust=)` | `qfq` |
| `--cache-dir` | `StockDataClient.cache_dir` | `data/cache` |
| `--no-cache` | `StockDataClient.use_cache = False` | False |
| `--output` | `agent.write_json()` | stdout 预览 |

---

## 7. 使用指南

### 7.1 安装

```bash
cd /workspace
pip install -r requirements.txt
```

### 7.2 CLI 用法

#### 7.2.1 分析单只股票

```bash
# 基本用法：分析 001259，使用前复权，lowest 模式
python3 main.py stock --symbol 001259 --start 20200101 --end 20260529

# 输出到 JSON 文件
python3 main.py stock --symbol 001259 --output out/001259.json

# 使用不复权 + history 模式 + up 初始方向
python3 main.py stock --symbol 600519 --adjust "" --scan-mode history --direction up
```

#### 7.2.2 批量分析涨停池

```bash
# 分析 2026-05-15 所有涨停股，向前 520 自然日数据
python3 main.py limit-up --date 20260515 --lookback-days 520 --output out/zt_20260515.json

# 只分析前 10 只（调试用）
python3 main.py limit-up --date 20260515 --limit 10
```

#### 7.2.3 分析本地 CSV

CSV 可使用英文字段 (`date/open/high/low/close`) 或中文字段 (`日期/开盘/最高/最低/收盘`)：

```bash
python3 main.py csv --file data/sample.csv --direction both --output out/sample.json
```

#### 7.2.4 启动 GUI

```bash
python3 main.py gui
```

### 7.3 编程式使用（作为库）

```python
import pandas as pd
from segment_analyzer import SegmentAnalysisAgent, AnalyzerConfig
from segment_analyzer.models import jsonable

# 初始化
config = AnalyzerConfig(max_segments=100)
agent = SegmentAnalysisAgent(config=config)

# 方式1：在线分析
run = agent.analyze_stock(
    symbol="000001",
    start_date="20200101",
    end_date="20260820",
    adjust="qfq",
    scan_mode="lowest",
)

# 方式2：分析已有 DataFrame
df = pd.read_csv("my_data.csv")
run = agent.analyze_dataframe(df, direction="both", symbol="MY001")

# 输出结果
print(agent.explain_run(run))          # TXT 摘要
print(jsonable(run))                   # JSON 结构
agent.write_json(run, "out.json")      # 写入文件
```

---

## 8. 输出字段说明

### 8.1 单段线段报告 (SegmentReport)

| 字段 | 类型 | 说明 |
|------|------|------|
| `segment_no` | int | 线段编号（从1开始） |
| `segment_direction` | str | `"up"` 向上 / `"down"` 向下 |
| `start_index` / `start_date` | int / str | 线段起点 |
| `end_index` / `end_date` | int / str | 线段终点 |
| `K0_index` / `K0_date` | int / str | 线段使用的 K0 |
| `pivot_confirm_k` / `pivot_confirm_date` | int / str | 中枢确认K |
| `pivot_line` | float | 中枢线价格 |
| `pivot_type` | str | `"visual"` 肉眼可见 / `"non_visual"` 非肉眼可见 |
| `pivot_lower` / `pivot_upper` | float | 中枢区间下/上轨 |
| `start_pattern` | list[str] | 命中的起手三式 |
| `has_black_k` | bool | 是否存在黑K |
| `independent_2k_side` | str | `"顶"` / `"底"` / `"未满足"` |
| `candidate_top` | list[CandidateEvaluation] | 所有 3K 顶候选 |
| `candidate_bottom` | list[CandidateEvaluation] | 所有 3K 底候选 |
| `confirmed_top` | KRef \| null | 唯一确认顶 |
| `confirmed_bottom` | KRef \| null | 唯一确认底 |
| `turn_k` | KRef \| null | 确认端点对应的转折K |
| `ma34_check` | bool | MA34 法则是否通过 |
| `initial_cross` | KRef \| null | MA5/MA34 初始交叉 |
| `extension_or_recomposition` | str | `"none"` / `"extension"` / `"recomposition"` |
| `refresh_status` | str | `"none"` / `"extension"` / `"anchored_boundary_closure"` / `"global_replacement"` |
| `decision_status` | str | `"confirmed"` / `"candidate"` / `"invalid"` / `"needs_more_k"` |
| `reasoning_summary` | str | 人类可读的判断摘要 |
| `unconfirmed_candidates` | list[CandidateEvaluation] | 未确认候选及原因 |
| `diagnostics` | object | 详细调试/解释信息（如取轨过程、延伸边界、锚点信息） |

### 8.2 decision_status 枚举

| 值 | 含义 |
|----|------|
| `confirmed` | 线段已确认（顶底组合通过四法则） |
| `candidate` | 有候选但未满足全部法则 |
| `invalid` | 分析失败（如端点未推进、数据不足等） |
| `needs_more_k` | 需要更多后续K线才能判断 |

---

## 9. 扩展与二次开发

### 9.1 添加新的数据源

继承或替换 `StockDataClient`：

```python
from segment_analyzer.data_fetcher import StockDataClient
from segment_analyzer.indicators import normalize_ohlc
import pandas as pd

class MyStockClient(StockDataClient):
    def fetch_daily(self, symbol, start_date, end_date, adjust="qfq"):
        # 1. 检查缓存（可复用父类 _cache_path）
        cache_path = self._cache_path("hist", f"{symbol}_{start_date}_{end_date}_{adjust}.csv")
        if self.use_cache and cache_path and cache_path.exists():
            return normalize_ohlc(pd.read_csv(cache_path))
        
        # 2. 从你的数据源获取
        raw = self._fetch_from_my_api(symbol, start_date, end_date, adjust)
        df = normalize_ohlc(raw)
        
        # 3. 写缓存
        if cache_path:
            df.to_csv(cache_path, index=False)
        return df

# 使用
from segment_analyzer import SegmentAnalysisAgent
agent = SegmentAnalysisAgent(data_client=MyStockClient())
```

### 9.2 自定义算法规则

继承 `SegmentAnalyzer` 并重写相关方法：

```python
from segment_analyzer import SegmentAnalyzer, AnalyzerConfig

class MyAnalyzer(SegmentAnalyzer):
    def _custom_rule(self, data, pivot_info, candidates):
        # 在此添加你的自定义规则
        pass
    
    def analyze_one(self, *args, **kwargs):
        report = super().analyze_one(*args, **kwargs)
        # 在此后处理 report
        return report

# 使用
from segment_analyzer import SegmentAnalysisAgent
agent = SegmentAnalysisAgent(analyzer=MyAnalyzer(AnalyzerConfig()))
```

### 9.3 新增输出格式

扩展 `agent.py` 中的输出方法，或直接操作 `AnalysisRun.reports`:

```python
import csv

def reports_to_csv(run, csv_path):
    with open(csv_path, "w", newline="", encoding="utf-8") as f:
        writer = csv.writer(f)
        writer.writerow(["segment_no", "direction", "start_date", "end_date", 
                         "bottom_price", "top_price", "pivot_line", "decision"])
        for r in run.reports:
            writer.writerow([
                r.segment_no, r.segment_direction,
                r.start_date, r.end_date,
                r.confirmed_bottom.price if r.confirmed_bottom else "",
                r.confirmed_top.price if r.confirmed_top else "",
                r.pivot_line or "", r.decision_status
            ])
```

---

## 10. 常见问题

### Q1: 程序报错 `数据不足，无法计算 MA34`

**原因**: 输入的 K 线数量不足 34 根（MA34 需要至少 34 根收盘价）。

**解决**: 增大 `--start` 与 `--end` 之间的时间跨度，或使用更多数据的 CSV。

---

### Q2: 为什么 `lowest` 模式下最早的几条线段状态是 `anchored_boundary_closure`？

**原因**: 在历史最低点左侧的数据中，如果按正时序扫描无法自然闭合到当前极值边界，程序会按规则将边界极值直接作为确认端点（标记为 `refresh_status = "anchored_boundary_closure"`）。这些线段的来源是「极值锚点」，不经过中枢确认四法则。

**判断方法**: 使用 `segment_source_label()` 函数，或查看 JSON 中的 `segment_source` 字段。

---

### Q3: 缓存目录越来越大，如何清理？

**方法 1（手动）**: 直接删除 `data/cache/` 目录或其子目录。

**方法 2（禁用缓存）**: 使用 `--no-cache` 参数运行。

**方法 3（自定义目录）**: 使用 `--cache-dir /tmp/seg_cache` 指定临时目录。

---

### Q4: `decision_status` 为 `needs_more_k` 的线段如何处理？

说明当前数据不足以确认顶/底，需要更多后续 K 线。建议：
- 延长结束日期 `--end` 到更近期
- 或在后续新增数据后重新运行，端点延伸逻辑会自动处理
- 批量任务中可以过滤掉 `decision_status != "confirmed"` 的线段

---

### Q5: AkShare 接口不稳定如何处理？

程序已经内置三级兜底：`AkShare → 东方财富直连 → 腾讯接口`，如果三级都失败：
1. 检查网络连接
2. 使用 `--no-cache` 重试（可能旧缓存损坏）
3. 改用本地 CSV：先从其他渠道导出 CSV，再用 `csv` 子命令分析

---

### Q6: 如何在其他项目中引用此模块？

```bash
# 方式1：将 segment_analyzer 目录放到你的项目根目录下
# 方式2：使用 pip 安装（如打包后）
# 方式3：添加路径
import sys
sys.path.insert(0, "/workspace")
from segment_analyzer import SegmentAnalysisAgent
```

---

## 附录：代码参考索引

| 模块 | 入口函数/类 | 链接 |
|------|-------------|------|
| 命令行入口 | `main()` | [main.py#L63](file:///workspace/main.py#L63) |
| 数据模型 | `SegmentReport` | [models.py#L62](file:///workspace/segment_analyzer/models.py#L62) |
| 指标计算 | `add_moving_averages()` | [indicators.py#L40](file:///workspace/segment_analyzer/indicators.py#L40) |
| 数据抓取 | `StockDataClient.fetch_daily()` | [data_fetcher.py#L47](file:///workspace/segment_analyzer/data_fetcher.py#L47) |
| 核心算法-lowest模式 | `SegmentAnalyzer.analyze_from_lowest()` | [analyzer.py#L116](file:///workspace/segment_analyzer/analyzer.py#L116) |
| 核心算法-history模式 | `SegmentAnalyzer.analyze_all()` | [analyzer.py#L39](file:///workspace/segment_analyzer/analyzer.py#L39) |
| 调度层 | `SegmentAnalysisAgent.analyze_stock()` | [agent.py#L38](file:///workspace/segment_analyzer/agent.py#L38) |
| GUI 入口 | `run_gui()` | [gui.py#L508](file:///workspace/segment_analyzer/gui.py#L508) |
| TXT 导出 | `build_segments_text()` | [gui.py#L538](file:///workspace/segment_analyzer/gui.py#L538) |
