# 市场盯盘看板 — 系统架构设计方案

> 架构师：高见远 | 版本：v1.0 | 日期：2026-06-18
> 参考原型：gold-monitor.html（暗色金色主题黄金监控看板）
> 目标：在金价监控基础上扩展为「金价 + 当天整个市场」的综合盯盘看板

---

## 0. 设计约束与原则

| 维度 | 约束 |
|------|------|
| 部署形态 | 单 HTML 文件，纯前端，无后端依赖 |
| 运行环境 | 本地 file:// 直接打开 或 任意静态服务器 |
| 数据依赖 | 真实 API 可选（有则用），不可用时降级为确定性模拟数据引擎 |
| 图表库 | ECharts 5.4.3（CDN: cdn.jsdelivr.net） |
| 主题 | 暗色金色（底色 #0d1117 / 卡片 #161b22 / 金色 #f0b90b），涨跌色可切换（A股红涨绿跌 / 国际绿涨红跌） |
| 兼容性 | Chrome / Edge / Firefox 现代浏览器，响应式适配移动端 |
| 扩展基准 | 当前 3 金价品种 + 3 指数 + 板块 → 预留扩展到更多品种的接口 |

**核心原则**：过度设计是架构的大敌。以「单文件 + 模拟引擎 + 自动化任务文件桥接」为最小可行架构，不引入构建工具、框架、后端服务。

---

## 1. 页面布局与模块划分

页面从上到下分为 **7 个模块区**：

```
┌─────────────────────────────────────────────────────────┐
│  ① Header 顶栏                                          │
│  标题 | 市场开休市状态 Pills | 刷新控制 | 涨跌色切换     │
├─────────────────────────────────────────────────────────┤
│  ② 金价实时监控区（核心）                                │
│  [COMEX黄金期货] [伦敦金现货] [上海AU9999]  三卡片       │
├─────────────────────────────────────────────────────────┤
│  ③ 大盘行情总览区（新增）                                │
│  [上证指数] [深成指] [创业板指]  三指数卡片               │
│  [市场情绪温度计] [涨跌家数/涨停跌停]                     │
│  [板块涨跌排行 — 横向柱状热力图]                          │
├─────────────────────────────────────────────────────────┤
│  ④ 金价 K 线图                                          │
│  品种切换 | 周期切换(1/7/30/90日) | 均线(MA5/10/20)      │
├─────────────────────────────────────────────────────────┤
│  ⑤ 定时分析面板                                         │
│  时间轴卡片列表，按日期分组，展示自动化任务产出的金价分析  │
├─────────────────────────────────────────────────────────┤
│  ⑥ 市场资讯区                                           │
│  黄金/市场相关新闻列表                                   │
├─────────────────────────────────────────────────────────┤
│  ⑦ Footer                                               │
│  免责声明 | 数据来源 | 实时时钟                          │
└─────────────────────────────────────────────────────────┘
```

### 各模块功能说明

| 模块 | 功能 |
|------|------|
| ① Header | 看板标题；四个市场开休市状态指示（COMEX/伦敦金/上海金/A股）；手动/自动刷新切换 + 倒计时；涨跌配色切换（A股/国际）；API 状态指示灯 |
| ② 金价监控 | 三个金价品种实时卡片，含价格、涨跌幅、sparkline 迷你走势图、今开/昨收/最高/最低/成交量等明细。价格跳动时闪色高亮 |
| ③ 大盘行情 | A股三大指数卡片（价格/涨跌幅/mini走势）；市场情绪面板（涨家数/跌家数/平家数/涨停/跌停/温度计）；板块涨跌热力图（领涨领跌 Top10 横向柱状图） |
| ④ K线图 | ECharts 蜡烛图，支持品种切换(COMEX/伦敦金/上海金)、周期切换(1日盘内/7日/30日/90日)、均线叠加(MA5/10/20)、dataZoom 缩放 |
| ⑤ 定时分析 | 读取 analysis.json 展示自动化任务产出的金价起伏分析。时间轴卡片，按日期分组（今日高亮），含金价数据快照 + 大盘数据快照 + 分析文本。fetch 失败时降级展示内置模拟分析 |
| ⑥ 资讯 | 黄金及市场相关新闻列表，标题/来源/时间/摘要，可点击跳转 |
| ⑦ Footer | 免责声明、数据来源标注、实时时钟 |

---

## 2. 数据来源策略（关键）

### 2.1 整体数据流架构

```
                    ┌──────────────────┐
                    │  WorkBuddy 自动化  │
                    │  (定时分析任务)    │
                    └────────┬─────────┘
                             │ 联网搜索 + AI分析
                             ▼
                    ┌──────────────────┐
                    │  analysis.json    │  ← 文件桥接
                    └────────┬─────────┘
                             │ fetch (cache-busting)
                             ▼
┌───────────────────────────────────────────────────────┐
│              市场盯盘看板 (HTML)                        │
│                                                       │
│  ┌─────────────┐     ┌──────────────────────────────┐ │
│  │ 数据适配层    │     │      模拟数据引擎              │ │
│  │ DataAdapter  │────▶│  SimulationEngine (降级方案)   │ │
│  │              │     │  - 确定性种子 (date+symbol)    │ │
│  │ ① 尝试真实API │     │  - 随机游走 + 波动率模型       │ │
│  │ ② 失败→模拟   │     │  - 品种间关联性               │ │
│  └──────┬───────┘     └──────────────────────────────┘ │
│         │ data                                         │
│         ▼                                              │
│  ┌─────────────────────────────────────────────────┐  │
│  │              渲染层 (Render)                      │  │
│  │  金价卡片 | 大盘卡片 | K线图 | 分析面板 | 资讯     │  │
│  └─────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────┘
```

### 2.2 实时行情数据策略

采用**适配层模式**：所有数据请求经过 `DataAdapter`，它先尝试真实 API，失败后无缝切换到模拟引擎。

```javascript
// 数据适配层伪代码
const DataAdapter = {
  async getGoldQuotes() {
    // 1. 尝试真实 API（NeoData proxy 或其他行情接口）
    try {
      const data = await fetch('/api', { method:'POST', body: ... });
      if (data.ok) return parseRealData(data);
    } catch(e) { /* 静默降级 */ }
    // 2. 降级到模拟引擎
    return SimulationEngine.generateGoldQuotes();
  },

  async getMarketOverview() {
    try {
      const data = await fetch('/api/market');
      if (data.ok) return data.json();
    } catch(e) {}
    return SimulationEngine.generateMarketOverview();
  }
};
```

**API 探测策略**：
- 首次加载时探测 `/api` 是否可连通（500ms 超时）
- 可连通 → 标记 `apiMode = 'real'`，使用真实数据
- 不可连通 → 标记 `apiMode = 'sim'`，使用模拟引擎，API 状态灯显示「模拟模式」
- 每 5 次模拟刷新后重新探测一次真实 API（自动恢复）

### 2.3 模拟数据引擎算法（SimulationEngine）

**设计目标**：数据看起来真实、会随时间波动、同一日内多次刷新数据连续（不会跳变）、不同品种间有关联性。

#### 核心算法：确定性种子 + 随机游走

```javascript
// 1. 确定性伪随机数生成器（mulberry32）
function mulberry32(seed) {
  return function() {
    seed |= 0; seed = seed + 0x6D2B79F5 | 0;
    var t = Math.imul(seed ^ seed >>> 15, 1 | seed);
    t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t;
    return ((t ^ t >>> 14) >>> 0) / 4294967296;
  };
}

// 2. 品种配置（基准价、日波动率、货币单位）
const SYMBOL_CONFIG = {
  comex:   { base: 2350,  vol: 0.004,  currency:'USD', unit:'oz',  name:'COMEX黄金期货' },
  london:  { base: 2348,  vol: 0.0035, currency:'USD', unit:'oz',  name:'伦敦金现货' },
  shanghai:{ base: 678,   vol: 0.0025, currency:'CNY', unit:'g',   name:'上海AU9999' },
  sh:      { base: 3200,  vol: 0.006,  name:'上证指数' },
  sz:      { base: 10500, vol: 0.007,  name:'深成指' },
  cyb:     { base: 2100,  vol: 0.009,  name:'创业板指' }
};

// 3. 生成某品种的日内走势序列
function generateIntradaySeries(symbol, date) {
  const cfg = SYMBOL_CONFIG[symbol];
  // 种子 = 日期 + 品种名 hashCode → 同一天同一品种结果确定
  const seed = hashDate(date) + hashString(symbol);
  const rng = mulberry32(seed);

  // 昨收 = 基准价 × (1 + 日偏移)，日偏移由种子决定 [-2%, +2%]
  const prevClose = cfg.base * (1 + (rng() - 0.5) * 0.04);

  // 今日趋势方向（种子决定）[-0.5%, +0.5%] 漂移
  const dailyDrift = (rng() - 0.48) * 0.01;

  // 生成 9:30 到当前时间的分钟级价格序列
  const series = [];
  let price = prevClose * (1 + dailyDrift * 0.3); // 开盘价
  const minutes = tradingMinutesElapsed(date); // 已交易分钟数

  for (let i = 0; i < minutes; i++) {
    // 布朗运动：每分钟波动 = vol / sqrt(240) （240 = 日交易分钟数）
    const noise = gaussian(rng) * cfg.vol / Math.sqrt(240);
    price = price * (1 + noise + dailyDrift / 240);
    series.push(price);
  }

  return {
    prevClose,
    current: price,
    open: series[0] || prevClose,
    high: Math.max(...series, price),
    low: Math.min(...series, price),
    series,  // 完整走势用于 sparkline / K线
    changePct: ((price - prevClose) / prevClose * 100),
    change: price - prevClose
  };
}
```

#### 关联性设计

| 关联对 | 关联逻辑 |
|--------|----------|
| 伦敦金 → 上海金 | 上海金 ≈ 伦敦金 × USD/CNY汇率 / 31.1035(盎司转克) + 溢价(0.5-1.5%) |
| COMEX → 伦敦金 | COMEX 期货贴近伦敦现货，价差 < 0.3%，期货略带升水 |
| 金价 → 黄金板块 | 黄金板块涨跌幅 = 金价涨跌幅 × 1.5~2.5（杠杆效应） |
| 三大指数 | 各自独立随机游走，但日内趋势有 0.6-0.8 的正相关（同涨同跌概率高） |

#### 板块数据生成

```javascript
const SECTORS = [
  '半导体','有色金属','证券','银行','白酒','医药','新能源',
  '军工','房地产','煤炭','钢铁','电力','消费电子','光伏',
  '稀土','黄金概念','锂电池','人工智能','数据要素','机器人'
];

function generateSectors(date) {
  const rng = mulberry32(hashDate(date) + 999);
  return SECTORS.map(name => {
    // 板块涨跌幅服从正态分布，均值跟随大盘趋势，标准差 2%
    const changePct = gaussian(rng) * 2 + marketDrift;
    return { name, changePct: +changePct.toFixed(2) };
  }).sort((a,b) => b.changePct - a.changePct);
}
```

#### 市场情绪生成

```javascript
function generateSentiment(date) {
  const rng = mulberry32(hashDate(date) + 777);
  const total = 5000; // A股约5000只股票
  const upRatio = 0.4 + rng() * 0.3; // 40%-70% 上涨
  const upCount = Math.floor(total * upRatio);
  const downCount = Math.floor(total * (1 - upRatio) * 0.85);
  const flatCount = total - upCount - downCount;
  const limitUp = Math.floor(rng() * 80) + 10;
  const limitDown = Math.floor(rng() * 20);
  // 温度计：0-100，基于涨跌比
  const temperature = Math.round(upRatio * 100);
  return { upCount, downCount, flatCount, limitUp, limitDown, temperature };
}
```

#### 实时跳动（tick）机制

模拟模式下，每 3 秒在当前价格基础上做微小扰动，制造「实时跳动」效果：

```javascript
function tickPrice(symbol) {
  const cfg = SYMBOL_CONFIG[symbol];
  const current = state[symbol].current;
  // 每次跳动 ±0.01% ~ ±0.05%
  const delta = (Math.random() - 0.5) * cfg.vol * 0.1;
  const newPrice = current * (1 + delta);
  state[symbol].current = newPrice;
  // 更新 high/low
  state[symbol].high = Math.max(state[symbol].high, newPrice);
  state[symbol].low = Math.min(state[symbol].low, newPrice);
  // 追加到 sparkline 数据
  state[symbol].series.push(newPrice);
  return newPrice;
}
```

### 2.4 定时分析数据策略

```
WorkBuddy自动化任务 ──联网搜索──▶ AI分析 ──写入──▶ analysis.json
                                                        │
                                          看板 fetch (带时间戳防缓存)
                                                        │
                                              ┌─────────┴─────────┐
                                          成功                  失败
                                              │                   │
                                        渲染真实分析        降级模拟分析
```

- 看板每 60 秒 fetch 一次 `analysis.json?t=时间戳`（防缓存）
- fetch 成功 → 解析 JSON，渲染时间轴卡片
- fetch 失败（文件不存在/404）→ 降级展示内置的模拟分析条目（基于当天模拟数据生成）
- 分析面板始终有内容展示，不会空白

---

## 3. 金价监控模块设计

### 3.1 三卡片布局

沿用参考文件的卡片设计，3 列等宽网格，响应式下折叠为 2 列 / 1 列。

### 3.2 卡片数据字段

| 字段 | COMEX | 伦敦金 | 上海AU9999 | 说明 |
|------|-------|--------|------------|------|
| 品种名称 | COMEX黄金期货 | 伦敦金现货 | 上海金AU9999 | 含图标 + 单位标注 |
| 最新价格 | ✓ | ✓ | ✓ | 大字号，跳动闪色 |
| 涨跌幅% | ✓ | ✓ | ✓ | 带涨跌色 + 绝对值 |
| 今开 | ✓ | ✓ | ✓ | |
| 昨收 | ✓ | ✓ | ✓ | |
| 最高 | ✓ | ✓ | ✓ | |
| 最低 | ✓ | ✓ | ✓ | |
| 成交量 | ✓ | — | — | COMEX: 成交数量 |
| 持仓量 | ✓ | — | — | COMEX 专有 |
| 均价 | — | ✓ | ✓ | |
| 结算价 | — | ✓ | ✓ | 昨日结算价 |
| 52周最高 | ✓ | ✓ | ✓ | |
| 52周最低 | ✓ | ✓ | ✓ | |
| sparkline | ✓ | ✓ | ✓ | 30点迷你走势图 |

### 3.3 卡片视觉

- 左侧 3px 彩色条标识品种（COMEX 蓝 / 伦敦金 古铜 / 上海金 金黄）
- 休市时卡片右上角显示「休市」标签，价格不跳动
- 暂无数据时显示「暂无数据」标签，半透明
- 价格跳动：涨闪红（A股模式）/ 闪绿（国际模式），跌反之，0.6 秒后恢复

---

## 4. 大盘行情模块设计（新增）

### 4.1 三大指数卡片

与金价卡片视觉风格一致，3 列网格：

| 指数 | 基准值 | 字段 |
|------|--------|------|
| 上证指数 | 3200 | 价格、涨跌幅%、涨跌点数、今开、昨收、最高、最低、成交量、sparkline |
| 深成指 | 10500 | 同上 |
| 创业板指 | 2100 | 同上 |

### 4.2 市场情绪面板

一个独立卡片，包含：

```
┌─ 市场情绪 ──────────────────────────────┐
│                                         │
│   市场温度计                             │
│   ████████████░░░░░░░░  65°  偏热        │
│                                         │
│   上涨 2800    下跌 2100    平盘 100     │
│   涨停 45      跌停 5                    │
│                                         │
│   涨跌比 1.33                            │
└─────────────────────────────────────────┘
```

**温度计**：0-100 水平进度条，0=极冷（全跌），50=中性，100=极热（全涨）。颜色从蓝→青→绿→黄→橙→红渐变（用 CSS 分段着色，不用渐变滤镜）。

**数据结构**：
```javascript
{
  upCount: 2800,      // 上涨家数
  downCount: 2100,    // 下跌家数
  flatCount: 100,     // 平盘家数
  limitUp: 45,        // 涨停数
  limitDown: 5,       // 跌停数
  temperature: 65,    // 温度 0-100
  upDownRatio: 1.33   // 涨跌比
}
```

### 4.3 板块涨跌热力图

领涨 Top5 + 领跌 Top5，横向柱状图形式（ECharts 横向 bar 或纯 CSS 实现）：

```
┌─ 板块涨跌排行 ──────────────────────────┐
│  有色金属  ████████████████████  +3.85%  │
│  半导体    ████████████████      +3.12%  │
│  黄金概念  ██████████████        +2.67%  │
│  稀土      ████████████          +2.34%  │
│  军工      ██████████            +1.89%  │
│  ─────────────────────────────────────  │
│  房地产    ████████████          -2.15%  │
│  白酒      ██████████            -1.78%  │
│  煤炭      ████████              -1.45%  │
│  ...                                    │
└─────────────────────────────────────────┘
```

- 涨幅柱用涨色（A股模式红色），跌幅柱用跌色（绿色），长度按绝对值占比
- 鼠标悬停显示板块成交额
- 可选：用 ECharts 横向 bar 图实现，支持点击板块切换

**数据结构**：
```javascript
[
  { name: '有色金属', changePct: 3.85, turnover: '125亿' },
  { name: '半导体',   changePct: 3.12, turnover: '98亿' },
  // ... Top5 涨 + Top5 跌
]
```

---

## 5. 金价 K 线图设计

沿用参考文件的 ECharts K 线方案，保持一致体验：

### 5.1 交互控件

| 控件 | 选项 | 默认 |
|------|------|------|
| 品种 | COMEX / 伦敦金 / 上海金 | 上海金 |
| 周期 | 1天(盘内小时K) / 7天 / 30天 / 90天 | 30天 |
| 均线 | 无 / MA5 / MA10 / MA20 | 无 |

### 5.2 数据生成

- 1 天模式：生成 9:30~15:00 的小时级 K 线（6 根），含 OHLC
- 7/30/90 天模式：生成日 K 线，每根含 OHLC，用模拟引擎的历史数据
- 均线：基于收盘价计算 MA5/MA10/MA20，叠加为折线

### 5.3 图表配置要点

- ECharts candlestick series，涨红跌绿（跟随涨跌色主题）
- tooltip 显示 OHLC + 均线值
- dataZoom 支持滚轮缩放 + 底部 slider
- 暗色主题：背景透明、坐标轴 #30363d、网格线 #21262d
- 响应式：高度 320px，移动端 250px

---

## 6. 定时分析面板设计

### 6.1 展示形式

时间轴卡片列表，按日期倒序分组：

```
┌─ 今日 2026-06-18  NEW ───────────────────────────┐
│                                                   │
│  ● 14:30  [盘中盯盘]                              │
│    金价：AU9999 ¥680.5(+0.75%) | 伦敦金 $2351(+0.85%)│
│    大盘：上证 3205(+0.16%) | 深成 10520(+0.19%)    │
│    分析：金价午后窄幅震荡，伦敦金站稳$2350上方...    │
│    [避险] [震荡]                                   │
│                                                   │
│  ● 11:30  [盘中盯盘]                              │
│    金价：AU9999 ¥679.2(+0.56%) | 伦敦金 $2349(+0.78%)│
│    ...                                            │
│                                                   │
├─ 2026-06-17 ─────────────────────────────────────┤
│  ● 15:00  [收盘总结]                              │
│    ...                                            │
└───────────────────────────────────────────────────┘
```

### 6.2 卡片内容字段

每条分析卡片包含：
- **时间**：HH:MM
- **来源标签**：盘中盯盘 / 收盘总结 / 盘中异动
- **金价快照**：三个品种的价格 + 涨跌幅
- **大盘快照**：三大指数的价格 + 涨跌幅
- **分析文本**：金价起伏分析（支持多段，换行渲染）
- **标签**：关键词标签（如「突破」「避险」「回调」）
- **摘要**：一句话核心结论

### 6.3 看板读取 analysis.json 的逻辑

```javascript
async function loadAnalysis() {
  try {
    // 带时间戳防缓存
    const resp = await fetch('analysis.json?t=' + Date.now());
    if (!resp.ok) throw new Error('HTTP ' + resp.status);
    const data = await resp.json();
    if (data && data.entries && data.entries.length > 0) {
      renderAnalysis(data.entries);
      markAnalysisSource('real'); // 标记为真实数据
      return;
    }
    throw new Error('empty');
  } catch(e) {
    // 降级：生成模拟分析
    const simEntries = SimulationEngine.generateAnalysisEntries();
    renderAnalysis(simEntries);
    markAnalysisSource('sim'); // 标记为模拟数据
  }
}
```

- 每 60 秒自动重新 fetch（定时器）
- 手动刷新按钮立即 fetch
- 数据源标记：真实数据无标记，模拟数据显示「模拟」标签

---

## 7. 定时分析任务（WorkBuddy 自动化）数据流

### 7.1 任务调度

| 项目 | 配置 |
|------|------|
| 调度类型 | recurring（周期执行） |
| RRULE | `FREQ=HOURLY;INTERVAL=1;BYDAY=MO,TU,WE,TH,FR;BYHOUR=10,11,13,14;BYMINUTE=0,30` |
| 执行时间点 | 工作日 10:00, 10:30, 11:00, 11:30, 13:00, 13:30, 14:00, 14:30（共 8 次/天） |
| 额外任务 | 收盘总结：`scheduleType=once` 或单独 recurring，15:00 执行 |
| 有效期 | validFrom / validUntil 可设为长期 |

> **说明**：RRULE 不支持 MINUTELY 频率，用 HOURLY + BYMINUTE=0,30 实现 30 分钟间隔。如需 9:30 开盘首条，可额外加一个 9:30 的 once 任务或调整 BYHOUR 包含 9（prompt 内自行判断是否在交易时段）。

### 7.2 自动化任务执行内容

自动化任务的 prompt 指示 AI agent 执行以下步骤：

1. **联网搜索**：获取当前金价（COMEX/伦敦金/上海AU9999）和 A 股大盘数据（上证/深成/创业板/涨跌家数/板块）
2. **分析金价起伏**：结合当日金价走势、大盘联动、宏观消息，生成分析文本
3. **读取现有文件**：读取 `analysis.json`（如存在）
4. **追加写入**：构造新的 entry 对象，追加到 entries 数组头部，写回 `analysis.json`

### 7.3 analysis.json 文件规范

**文件路径**：与看板 HTML 同目录下的 `analysis.json`

**JSON 结构**：

```json
{
  "version": "1.0",
  "lastUpdated": "2026-06-18T14:30:00+08:00",
  "entries": [
    {
      "id": "20260618-1430",
      "datetime": "2026-06-18 14:30",
      "date": "2026-06-18",
      "time": "14:30",
      "session": "afternoon",
      "source": "盘中盯盘",
      "summary": "金价午后窄幅震荡，伦敦金站稳2350上方",
      "gold": {
        "comex":    { "price": 2351.20, "changePct": 0.85, "change": 19.80 },
        "london":   { "price": 2349.50, "changePct": 0.82, "change": 19.10 },
        "shanghai": { "price": 680.50,  "changePct": 0.75, "change": 5.05 }
      },
      "market": {
        "indices": {
          "sh":  { "value": 3205.30, "changePct": 0.16, "change": 5.12 },
          "sz":  { "value": 10520.40, "changePct": 0.19, "change": 20.05 },
          "cyb": { "value": 2102.80, "changePct": 0.13, "change": 2.75 }
        },
        "sentiment": {
          "upCount": 2800,
          "downCount": 2100,
          "limitUp": 45,
          "limitDown": 5,
          "temperature": 65
        },
        "topSectors": [
          { "name": "有色金属", "changePct": 3.85 },
          { "name": "半导体",   "changePct": 3.12 }
        ]
      },
      "analysis": "金价午后窄幅震荡，伦敦金站稳$2350上方。COMEX黄金期货交投活跃，持仓量小幅增加。大盘方面，三大指数全线飘红，有色板块领涨，市场风险偏好与避险需求并存。短期金价支撑位$2340，阻力位$2360。",
      "tags": ["震荡", "避险"]
    }
  ]
}
```

**字段说明**：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| version | string | 是 | 格式版本，当前 "1.0" |
| lastUpdated | string | 是 | 最后更新时间 ISO 8601 |
| entries | array | 是 | 分析条目数组，按时间倒序（最新在前） |
| entries[].id | string | 是 | 唯一ID，格式 YYYYMMDD-HHMM |
| entries[].datetime | string | 是 | 显示用日期时间 |
| entries[].date | string | 是 | YYYY-MM-DD，用于日期分组 |
| entries[].time | string | 是 | HH:MM |
| entries[].session | string | 是 | "morning" / "afternoon" / "close" |
| entries[].source | string | 是 | "盘中盯盘" / "收盘总结" / "盘中异动" |
| entries[].summary | string | 否 | 一句话摘要 |
| entries[].gold | object | 是 | 三品种金价快照 |
| entries[].market | object | 是 | 大盘数据快照 |
| entries[].analysis | string | 是 | 分析文本，支持 \n 换行 |
| entries[].tags | array | 否 | 关键词标签数组 |

**容量管理**：entries 数组最多保留 100 条（约 12 个交易日），超出时自动截断旧数据。

### 7.4 自动化任务 prompt 模板（供 team-lead 配置自动化时参考）

```
你是市场盯盘分析助手。请执行以下任务：

1. 联网搜索获取以下实时数据：
   - 金价：COMEX黄金期货(USD/盎司)、伦敦金现货(USD/盎司)、上海AU9999(CNY/克)的最新价格和涨跌幅
   - A股大盘：上证指数、深成指、创业板指的最新点位和涨跌幅
   - 市场情绪：涨跌家数、涨停跌停数
   - 今日领涨/领跌板块Top5

2. 分析金价当日起伏情况：
   - 金价走势（涨跌幅、关键点位、支撑/阻力位）
   - 金价与大盘的联动关系
   - 驱动因素（宏观消息、资金流向、避险情绪等）
   - 生成200-400字的分析文本

3. 读取当前目录下的 analysis.json 文件（如不存在则创建新文件）

4. 构造一条新的分析条目，JSON格式如下：
   {
     "id": "YYYYMMDD-HHMM",
     "datetime": "YYYY-MM-DD HH:MM",
     "date": "YYYY-MM-DD",
     "time": "HH:MM",
     "session": "morning|afternoon|close",
     "source": "盘中盯盘",
     "summary": "一句话摘要",
     "gold": { "comex": {"price":0,"changePct":0,"change":0}, "london": {...}, "shanghai": {...} },
     "market": { "indices": {"sh":{...},"sz":{...},"cyb":{...}}, "sentiment": {...}, "topSectors": [...] },
     "analysis": "分析文本",
     "tags": ["标签1","标签2"]
   }

5. 将新条目插入 entries 数组头部，更新 lastUpdated 字段，保留最近100条，写回 analysis.json。

注意：输出文件必须是合法 JSON，确保字段完整。
```

---

## 8. 技术选型确认

| 类别 | 选型 | 理由 |
|------|------|------|
| 文件形态 | 单 HTML 文件（内联 CSS + JS） | 零依赖部署，可离线运行，与参考文件一致 |
| 图表库 | ECharts 5.4.3 (CDN: cdn.jsdelivr.net) | 参考文件已验证，K线/柱状图/热力图均支持 |
| 主题 | CSS 变量暗色金色主题 | 参考文件已定义完整色板，直接复用 |
| 涨跌色 | A股模式(红涨绿跌) / 国际模式(绿涨红跌) 可切换 | data-theme 属性切换，localStorage 持久化 |
| 数据层 | DataAdapter 适配层 + SimulationEngine 模拟引擎 | API优先，失败降级模拟，无后端依赖 |
| 文件桥接 | fetch('analysis.json') | 自动化任务写文件，看板读文件，解耦 |
| 字体 | 系统字体 + JetBrains Mono(数字) | 参考文件方案，等宽数字对齐 |
| 响应式 | CSS Grid + @media 断点(900px/600px) | 参考文件已验证方案 |

### CDN 依赖（仅一个）

```html
<script src="https://cdn.jsdelivr.net/npm/echarts@5.4.3/dist/echarts.min.js"></script>
```

### 离线降级

如果 CDN 不可用（无网络），ECharts 加载失败时：
- K 线图区域显示「图表库加载失败，请检查网络」提示
- 金价卡片、大盘卡片、分析面板、资讯区**不依赖 ECharts**，仍可正常工作
- sparkline 用纯 SVG 绘制（参考文件方案），不依赖 ECharts

---

## 9. 代码模块划分（供前端工程师参考）

单 HTML 文件内，JS 按功能模块分区（用注释分隔）：

```
┌─ <style> ─────────────────────────────────────┐
│  CSS 变量定义 (主题色板)                        │
│  Header 样式                                   │
│  金价卡片样式                                   │
│  大盘行情样式 (新增)                            │
│  K线图样式                                      │
│  分析面板样式                                   │
│  资讯样式                                       │
│  响应式 @media                                  │
├─ <body> HTML 结构 ────────────────────────────┤
│  Header > 金价卡片 > 大盘行情 > K线 > 分析 > 资讯│
├─ <script> ────────────────────────────────────┤
│  ① 全局状态 (state)                            │
│  ② 模拟数据引擎 (SimulationEngine)             │
│  ③ 数据适配层 (DataAdapter)                    │
│  ④ 市场状态判断 (marketStatus)                 │
│  ⑤ 金价卡片渲染 (renderGoldCards)              │
│  ⑥ 大盘行情渲染 (renderMarket) — 新增          │
│  ⑦ K线图渲染 (renderChart)                     │
│  ⑧ 分析面板渲染 (renderAnalysis)               │
│  ⑨ 资讯渲染 (renderNews)                       │
│  ⑩ 自动刷新控制 (autoRefresh)                  │
│  ⑪ 启动入口 (DOMContentLoaded)                 │
└────────────────────────────────────────────────┘
```

---

## 10. 关键技术决策记录（ADR）

### ADR-01: 选择单文件而非工程化构建

- **背景**：看板需要快速交付、灵活部署
- **决策**：单 HTML 文件，内联 CSS/JS
- **理由**：用户可直接双击打开运行，无需 npm install / build；与参考文件一致；维护成本可控（预估 < 1500 行）
- **权衡**：牺牲了模块化/TypeScript/热更新，但换取了零部署门槛

### ADR-02: 选择模拟数据引擎而非强制依赖 API

- **背景**：参考文件依赖本地 NeoData API，但新看板作为独立文件运行时 API 不存在
- **决策**：DataAdapter 适配层，API 优先 + 模拟引擎降级
- **理由**：看板在任何环境下都能展示完整功能；真实 API 可用时自动切换；模拟数据用确定性种子保证一致性
- **权衡**：模拟数据非真实行情，但通过 API 状态灯明确标识数据来源

### ADR-03: 选择文件桥接而非 API 桥接自动化任务结果

- **背景**：WorkBuddy 自动化任务产出的分析需要展示在看板上
- **决策**：自动化任务写 analysis.json，看板 fetch 读取
- **理由**：文件桥接最简单可靠，无需后端服务；自动化任务的 AI agent 有文件读写能力；fetch 失败时降级模拟
- **权衡**：文件需与 HTML 同目录部署；但这是最小可行方案

### ADR-04: 大盘行情用模拟数据为主

- **背景**：A股实时行情 API 通常需要付费/鉴权
- **决策**：大盘行情默认使用模拟数据引擎，预留真实 API 接口
- **理由**：模拟引擎可生成逼真的指数/板块/情绪数据；未来接入真实 API 时只需修改 DataAdapter
- **权衡**：数据非真实，但用于盯盘看板的功能演示和布局验证足够

---

## 11. 风险识别与缓解

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| ECharts CDN 不可用 | K线图无法渲染 | 非 ECharts 模块（卡片/分析/资讯）仍可工作；显示加载失败提示 |
| analysis.json 不存在/格式错误 | 分析面板空白 | fetch 失败时降级为模拟分析条目，面板始终有内容 |
| file:// 协议下 fetch 受限 | analysis.json 读取失败 | 提示用户通过本地 HTTP 服务器打开；或改用内联 JSON |
| 模拟数据过于规律被识别 | 体验不真实 | 引入高斯噪声 + 品种关联性 + 日趋势种子，增加随机感 |
| 自动化任务执行失败/超时 | analysis.json 不更新 | 看板降级模拟分析，不影响其他模块；下次任务成功后自动恢复 |
| 自动化任务写入 JSON 格式错误 | 看板解析失败 | 看板 JSON.parse 加 try-catch，解析失败降级模拟 |

---

## 12. 文件清单与交付物

| 文件 | 说明 | 负责人 |
|------|------|--------|
| market-dashboard.html | 看板主文件（单文件，含 CSS+JS） | 前端工程师 |
| analysis.json | 定时分析数据文件（自动化任务产出，初始可不存在） | WorkBuddy自动化 |
| WorkBuddy 自动化任务 | 金价分析定时任务配置 | team-lead 配置 |

> analysis.json 初始不存在是正常的，看板会自动降级为模拟分析。自动化任务首次执行后即生成该文件。

---

*— 架构师高见远，方案完毕。如有疑问请通过任务系统沟通。*
