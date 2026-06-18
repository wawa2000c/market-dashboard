# 架构详解 + 踩坑记录 + 复用指南

> 本文档记录了市场盯盘看板的完整架构设计、开发过程中遇到的所有问题及解决方案，
> 以及如何复用本项目框架快速搭建其他金融数据看板。

---

## 目录

1. [架构总览](#1-架构总览)
2. [数据流设计](#2-数据流设计)
3. [核心模块详解](#3-核心模块详解)
4. [JSONP 跨域方案](#4-jsonp-跨域方案)
5. [踩坑记录（重要）](#5-踩坑记录重要)
6. [性能优化策略](#6-性能优化策略)
7. [复用指南](#7-复用指南)
8. [演进路线](#8-演进路线)

---

## 1. 架构总览

### 设计哲学

```
┌─────────────────────────────────────────────────────────────┐
│                    单 HTML 文件                              │
│                                                             │
│  ┌─────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ CSS 变量 │  │ HTML 结构 │  │ JS 逻辑   │  │ ECharts  │    │
│  │ (主题)   │  │ (语义化)  │  │ (原生ES6) │  │ (CDN)    │    │
│  └─────────┘  └──────────┘  └──────────┘  └──────────┘    │
│                                                             │
│  数据来源：东方财富 JSONP API（浏览器直接跨域）                  │
│  分析来源：WorkBuddy 自动化任务 → analysis.json → fetch       │
└─────────────────────────────────────────────────────────────┘
```

**核心决策**：单文件 + 原生 JS + CDN 依赖，零构建工具、零 npm、零后端。

### 为什么不用框架？

| 考虑 | 框架方案 | 单文件方案 |
|------|---------|-----------|
| 部署 | 需要 build → 部署 dist | 双击即用 |
| 维护 | 熟悉 React/Vue + 构建配置 | 只要会 JS |
| 体积 | 200KB+ 框架运行时 | 54KB 全部 |
| 离线 | 需要预构建 | 直接可用 |

结论：对于数据看板这种「展示型 + 低交互」场景，单文件方案完胜。

### 代码分区

```
market-dashboard.html (约 1100 行)
│
├── <style>  (1-152行)    CSS：变量定义 + 各模块样式 + 响应式
│
├── <body>   (154-378行)  HTML：Header → 金价卡片 → 大盘卡片 → 板块 → K线 → 分析 → Footer
│
└── <script> (380-1112行) JS：
    ├── 全局配置 (384-405)     SECIDS / NAMES / UNITS / ALL_SECIDS
    ├── JSONP 辅助 (410-433)   jsonp() 通用跨域请求函数
    ├── 数据获取 (438-485)     fetchBatchQuotes / fetchKline / fetchSectors / initSparklines
    ├── 市场状态 (490-531)     getBT / marketStatus / updatePills
    ├── 涨跌配色 (536-546)     setTheme / upColor / dnColor
    ├── 迷你走势图 (551-563)   drawSpark (纯 SVG)
    ├── 价格闪色 (568-579)     flash
    ├── 格式化 (584-594)       F / FV
    ├── 渲染：卡片 (599-669)   renderCards
    ├── 渲染：板块 (674-695)   renderSectorList
    ├── K线图 (700-823)        buildCandleData / calcMA / renderChart / toggleMA
    ├── 分析面板 (828-927)     loadAnalysis / renderAnalysis / renderList
    ├── API 状态 (932-938)     markAPI
    ├── 自动刷新 (943-982)     toggleAuto / startAuto / stopAuto
    ├── 主加载流程 (987-1058)  showProg / loadQuotes / doRefresh
    ├── 事件绑定 (1063-1078)   K线品种/周期按钮
    └── 启动入口 (1086-1109)   DOMContentLoaded
```

---

## 2. 数据流设计

### 实时行情数据流

```
浏览器                              东方财富服务器
  │                                      │
  │  1. 创建 <script> 标签                │
  │     src=push2.eastmoney.com/...       │
  │     &cb=_jp_1_1718700000              │
  │  ──────────────────────────────────▶  │
  │                                      │
  │  2. 服务器返回 JS 代码                │
  │     _jp_1_1718700000({data:{...}})    │
  │  ◀──────────────────────────────────  │
  │                                      │
  │  3. 回调函数被调用                     │
  │     window[cbName](data)              │
  │     → resolve(data)                   │
  │                                      │
  │  4. renderCards(data)                 │
  │     更新 DOM                          │
```

### 批量请求策略

一次 JSONP 请求获取全部 6 个品种的数据，而非 6 次单独请求：

```javascript
// 批量请求（1 次 JSONP 调用获取 6 个品种）
var url = 'https://push2.eastmoney.com/api/qt/ulist.np/get?fltt=2' +
          '&fields=f2,f3,f4,f5,f6,f12,f14,f15,f16,f17,f18' +
          '&secids=118.AU9999,122.XAU,1.518880,1.000001,0.399001,0.399006';
```

关键参数 `fltt=2`：让 API 返回正确的小数位数（否则金价可能返回需要除以 100 的整数）。

### 定时分析数据流

```
WorkBuddy 自动化任务（定时执行）
    │
    ├── 1. 联网搜索实时金价 + 大盘数据
    ├── 2. AI 分析金价起伏情况
    ├── 3. 读取现有 analysis.json
    ├── 4. 构造新的 entry 对象
    ├── 5. 追加到 entries 数组头部
    └── 6. 写回 analysis.json
                │
                ▼
        analysis.json（文件）
                │
    看板每 60 秒 fetch('analysis.json?t=时间戳')
                │
    ┌───────────┴───────────┐
    成功                     失败
    │                        │
    渲染时间轴卡片            显示加载失败提示
```

### 刷新频率策略

| 场景 | 频率 | 请求内容 |
|------|------|---------|
| 开市期间自动刷新 | 10 秒 | 行情（每次）+ 板块（每 6 次≈60 秒） |
| 休市期间自动刷新 | 60 秒 | 同上 |
| 手动刷新 | 点击即触发 | 行情 + 板块 + K 线 + 分析（全量） |
| 分析面板 | 60 秒 | fetch analysis.json |
| K 线（1日视图） | 跟随自动刷新 | 清除缓存重新获取 |
| K 线（其他周期） | 手动切换时 | 带缓存 |

**板块刷新节流**：自动刷新时板块数据每 6 次才请求一次（约 60 秒），手动刷新总是请求。这是为了避免东方财富 clist API 的限流。

---

## 3. 核心模块详解

### 3.1 JSONP 跨域请求函数

```javascript
function jsonp(url, timeout) {
  timeout = timeout || 12000;
  return new Promise(function(resolve, reject) {
    var cbName = '_jp_' + (++jsonpCounter) + '_' + Date.now();
    var script = document.createElement('script');
    var timer = setTimeout(function() {
      cleanup();
      reject(new Error('JSONP timeout'));
    }, timeout);

    function cleanup() {
      clearTimeout(timer);
      delete window[cbName];
      if (script.parentNode) script.parentNode.removeChild(script);
    }

    window[cbName] = function(data) {
      cleanup();
      resolve(data);
    };

    script.src = url + (url.indexOf('?') !== -1 ? '&' : '?') + 'cb=' + cbName;
    script.onerror = function() {
      cleanup();
      reject(new Error('JSONP error'));
    };
    document.head.appendChild(script);
  });
}
```

**设计要点**：
- 每个 JSONP 请求生成唯一的 callback 函数名（`_jp_1_1718700000`），避免并发冲突
- 支持自定义超时（板块 API 用 6s/10s，其他用 12s）
- 回调执行后立即清理 script 标签和全局函数，防止内存泄漏
- 返回 Promise，支持 async/await

### 3.2 批量行情渲染

```javascript
function renderCards(batchData) {
  // API 返回 { data: { diff: [{f12:'AU9999', f2:680.5, ...}, ...] } }
  // f12 是品种代码，用于匹配卡片
  var keyMap = {
    'AU9999': 'AU9999', 'XAU': 'XAU', '518880': 'ETF',
    '000001': 'SH', '399001': 'SZ', '399006': 'CYB'
  };
  // 遍历 API 返回的数据，按 f12 匹配卡片并更新 DOM
}
```

**字段映射**：
- `f2` = 最新价, `f3` = 涨跌幅%, `f4` = 涨跌额
- `f5` = 总手, `f6` = 成交额
- `f15` = 最高, `f16` = 最低, `f17` = 今开, `f18` = 昨收

### 3.3 Sparkline 迷你走势图

纯 SVG 实现，不依赖 ECharts：

```javascript
function drawSpark(id, prices) {
  // 将价格数组映射为 SVG path
  // 渐变填充 + 描边 + 末端圆点
  // 颜色根据首尾价格比较决定涨跌色
}
```

**初始化策略**：页面加载时并行请求 6 个品种的 5 分钟 K 线，用收盘价预填充 sparkline，避免首次加载空白。

### 3.4 K 线图（ECharts）

```javascript
async function buildCandleData(type, range) {
  // range=1 → 5分钟K线（48根，覆盖4小时交易时段）
  // range=7/30/90 → 日K线
  // 带缓存，避免重复请求
}

async function renderChart(type, range) {
  // ECharts candlestick series
  // 涨跌色跟随主题（A股/国际）
  // 支持 MA5/10/20 均线叠加
  // dataZoom 滚轮缩放 + 底部 slider
  // 最新价虚线标记
}
```

### 3.5 板块排行（独立渲染）

```javascript
// 领涨和领跌分别请求、分别渲染，互不影响
async function loadQuotes() {
  var results = await Promise.allSettled([
    fetchBatchQuotes(ALL_SECIDS),  // 行情
    fetchSectors(1),               // 领涨
    fetchSectors(0)                 // 领跌
  ]);

  // 行情失败 → 卡片显示"加载失败"
  // 领涨失败 → 只显示"加载失败，点击刷新重试"，领跌照常渲染
  // 领跌失败 → 同上
}
```

**关键**：使用 `Promise.allSettled` 而非 `Promise.all`，确保单个请求失败不影响其他模块。

---

## 4. JSONP 跨域方案

### 为什么用 JSONP？

东方财富的 API 不支持 CORS（不返回 `Access-Control-Allow-Origin` 头），普通的 `fetch` 请求会被浏览器拦截。但 API 支持 JSONP（通过 `cb` 参数指定回调函数名），返回格式为 `callbackName({data:...})` 的 JavaScript 代码。

JSONP 通过动态创建 `<script>` 标签实现跨域，因为 `<script>` 标签的 src 不受同源策略限制。

### JSONP vs 代理服务器

| 方案 | 优点 | 缺点 |
|------|------|------|
| JSONP（本项目） | 无需后端，纯前端 | 只支持 GET，无错误状态码 |
| 后端代理 | 支持 POST/PUT，可加缓存 | 需要服务器 |
| CORS | 标准、灵活 | 需要目标服务器配合 |

### 东方财富 API 的 JSONP 参数

所有东方财富 push2/push2his API 都支持 `cb` 参数：

```
https://push2.eastmoney.com/api/qt/ulist.np/get?...&cb=myCallback
```

服务器返回：
```javascript
myCallback({"data":{"diff":[...]}})
```

---

## 5. 踩坑记录（重要）

> 以下是开发过程中实际遇到的所有问题，记录于此以便复用者避坑。

### 坑 1：板块 API 间歇性返回空数据

**现象**：板块涨跌排行模块有时显示正常，有时完全不显示，卡在"加载中"。

**排查过程**：
1. 用 curl 测试 API，发现 `po=1`（领涨）通常正常，但 `po=0`（领跌）偶尔返回空
2. 多次测试发现 API 存在间歇性限流（短时间内频繁请求会被限制）
3. 检查代码发现：原代码用 `Promise.all` 要求领涨和领跌**两个请求都成功**才渲染，一个失败就全部不显示

**解决方案**：
1. 领涨领跌**独立渲染**：拆成两个 `renderSectorList` 调用，互不影响
2. 新增**重试机制**：第一次 6 秒超时 → 等 800ms → 重试 10 秒超时
3. **刷新节流**：自动刷新时板块每 6 次才请求（约 60 秒），避免频繁触发限流
4. 使用 `Promise.allSettled` 替代 `Promise.all`

**教训**：多个独立数据源的请求永远不要用 `Promise.all`，用 `Promise.allSettled` + 独立渲染。

---

### 坑 2：板块 API 的 `+` 号不能 URL 编码

**现象**：尝试将 `fs=m:90+t:2` 中的 `+` 编码为 `%2B`，API 返回空数据。

**原因**：东方财富的 API 后端对 `+` 号有特殊处理，`%2B` 会被当作普通字符串而非分隔符。

**解决方案**：保持 `+` 为字面量，不做 URL 编码。

```javascript
// 正确
var url = '...&fs=m:90+t:2&...';

// 错误（返回空）
var url = '...&fs=m:90%2Bt:2&...';
```

**教训**：不是所有 API 都遵循标准 URL 编码规范，需要实测验证。

---

### 坑 3：Sparkline 首次加载空白

**现象**：页面首次打开时，6 张卡片的 sparkline 区域是空的，要等 2-3 次自动刷新后才出现走势线。

**原因**：sparkline 数据来源于每次行情刷新的实时价格，首次加载时只有 1 个数据点，`drawSpark()` 需要至少 2 个点才能绘制路径。

**解决方案**：新增 `initSparklines()` 函数，页面加载时并行请求 6 个品种的 5 分钟 K 线，用收盘价数组预填充 sparkline：

```javascript
async function initSparklines() {
  var ids = Object.keys(SECIDS);
  await Promise.all(ids.map(async function(id) {
    var d = await fetchKline(SECIDS[id], 5, 40); // 40根5分钟K线
    var prices = d.data.klines.map(line => parseFloat(line.split(',')[2]));
    sparkData[id] = prices;
    drawSpark(id, prices);
  }));
}
```

**教训**：任何依赖历史数据累积的视觉元素，都需要在初始化时预填充数据。

---

### 坑 4：行情 API 失败时卡片永远卡在"加载中"

**现象**：如果批量行情 API 请求失败（网络问题或限流），所有 6 张卡片的"加载中"标签永远不会消失。

**原因**：`renderCards()` 只在 API 成功时执行，失败时没有任何 fallback 处理。

**解决方案**：
1. API 失败时遍历所有卡片，将"加载中"改为"加载失败"
2. API 成功但某品种未在响应中返回时，将"加载中"改为"暂无数据"

```javascript
// API 失败时的 fallback
if (results[0].status !== 'fulfilled') {
  ['AU9999','XAU','ETF','SH','SZ','CYB'].forEach(function(id) {
    var lt = document.getElementById('pc-' + id).querySelector('.loading-tag');
    if (lt && lt.style.display !== 'none') {
      lt.textContent = '加载失败';
      lt.style.color = '#f85149';
    }
  });
}
```

**教训**：每个 UI 状态都需要有对应的退出路径，"加载中"不能是终态。

---

### 坑 5：fltt 参数决定返回数据格式

**现象**：不加 `fltt=2` 参数时，API 返回的价格是整数（需要除以 100），加了之后返回正确小数。

**原因**：东方财富 API 有两种返回格式：
- `fltt=0`（默认）：价格 × 100 的整数（如 68050 表示 680.50）
- `fltt=2`：正确小数（如 680.50）

**解决方案**：所有行情请求都加 `fltt=2` 参数。

**教训**：API 文档不完善时，需要通过实际测试确定参数行为。

---

### 坑 6：file:// 协议下 fetch 受限

**现象**：直接双击 HTML 打开时，JSONP 行情数据正常，但 `analysis.json` 的 fetch 请求失败。

**原因**：`file://` 协议下，浏览器的同源策略会阻止 fetch 请求本地文件（即使是同目录文件）。

**解决方案**：
1. 推荐使用本地 HTTP 服务器（`python -m http.server`）
2. 分析面板的加载失败提示中引导用户使用 HTTP 服务器

**教训**：涉及 fetch 本地文件的场景，必须提示用户使用 HTTP 服务器。

---

### 坑 7：日内 K 线不随自动刷新更新

**现象**：切换到 1 日 K 线视图后，自动刷新时 K 线图不更新，需要手动刷新才能看到最新数据。

**原因**：K 线数据有缓存机制（`cachedKline`），自动刷新只调用 `loadQuotes()`，不重新获取 K 线。

**解决方案**：自动刷新时如果当前是 1 日视图，清除当前品种的缓存并重新渲染：

```javascript
autoT = setInterval(function() {
  loadQuotes();
  if (curRange === 1) {
    delete cachedKline[curType + '-1'];  // 只清除当前品种
    renderChart(curType, curRange);
  }
}, autoMs);
```

**教训**：缓存机制需要考虑自动刷新场景，特别是时效性强的数据。

---

### 坑 8：K 线缓存清除范围过大

**现象**：自动刷新时清除所有品种的 K 线缓存（`cachedKline = {}`），导致下次切换品种时需要重新请求。

**解决方案**：改为只清除当前品种的缓存：

```javascript
// 优化前：清除所有缓存
cachedKline = {};

// 优化后：只清除当前品种
delete cachedKline[curType + '-' + curRange];
```

---

## 6. 性能优化策略

### 6.1 批量请求

6 个品种的实时行情通过 1 次 JSONP 请求获取，而非 6 次单独请求。大幅减少网络开销和 JSONP 回调开销。

### 6.2 K 线数据缓存

```javascript
var cachedKline = {};
async function buildCandleData(type, range) {
  var cacheKey = type + '-' + range;
  if (cachedKline[cacheKey]) return cachedKline[cacheKey];
  // ... fetch and cache
}
```

切换品种/周期时，已请求过的数据直接从缓存读取，不重复请求。手动刷新时清空全部缓存。

### 6.3 板块刷新节流

```javascript
var sectorSkipCount = 0;
var fetchSectorsNow = isManual || sectorSkipCount <= 0;
if (fetchSectorsNow) sectorSkipCount = 6;
sectorSkipCount--;
```

自动刷新时板块数据每 6 次行情刷新才请求一次（约 60 秒），避免触发东方财富 API 限流。

### 6.4 SVG Sparkline 而非 Canvas

迷你走势图用纯 SVG path 实现，而非 ECharts 或 Canvas。优势：
- 体积更小（几行 SVG 代码 vs ECharts 实例）
- 自动响应式（`viewBox` + `preserveAspectRatio`）
- 不占用 ECharts 实例资源

### 6.5 价格闪色动画

```javascript
function flash(id, np) {
  var prev = lastP[id];
  if (prev !== undefined && np !== prev) {
    el.classList.add(np > prev ? 'flash-up' : 'flash-dn');
    setTimeout(function() { el.classList.remove('flash-up', 'flash-dn'); }, 600);
  }
}
```

仅当价格变化时才触发闪色动画，避免不必要的 DOM 操作。

---

## 7. 复用指南

### 7.1 复用整个项目

如果你想做一个类似的金融数据看板（比如加密货币、外汇、期货），可以直接 fork 本项目，修改以下部分：

1. **数据源**：替换 `SECIDS`、`fetchBatchQuotes()`、`fetchKline()`、`fetchSectors()` 中的 API 地址和参数
2. **品种配置**：修改 `NAMES`、`UNITS`、HTML 中的卡片结构
3. **市场状态**：修改 `marketStatus()` 中的交易时间判断
4. **主题色**：修改 CSS 变量

### 7.2 复用 JSONP 模块

`jsonp()` 函数是通用的，可用于任何支持 JSONP 的 API：

```javascript
// 通用 JSONP 调用
var data = await jsonp('https://example.com/api?param=value', 10000);
```

### 7.3 复用 Sparkline 模块

`drawSpark()` 函数可以独立使用，只需传入容器 ID 和价格数组：

```html
<div id="my-spark"><svg viewBox="0 0 200 28" preserveAspectRatio="none"></svg></div>
<script>
drawSpark('my-spark', [100, 102, 101, 105, 103, 108]);
</script>
```

### 7.4 复用 K 线图模块

ECharts K 线配置可以提取为独立函数，支持自定义品种、周期、均线。核心配置在 `renderChart()` 函数中。

### 7.5 复用定时分析框架

analysis.json 的数据结构设计是通用的，可以用于任何需要「定时 AI 分析 + 前端展示」的场景：

1. 配置 WorkBuddy 自动化任务定时执行
2. 任务产出写入 analysis.json（遵循数据结构规范）
3. 前端 fetch 读取并渲染

### 7.6 扩展品种的步骤

以添加「COMEX 白银」为例：

```javascript
// 1. 添加 secid（需要查找东方财富对应的代码）
SECIDS.AG = '118.AG9999';

// 2. 添加名称和单位
NAMES.AG = '上海银AG9999';
UNITS.AG = 'CNY/克';

// 3. 添加到批量请求列表
ALL_SECIDS.push(SECIDS.AG);

// 4. 在 HTML 中添加卡片
// <div class="pc" data-cat="gold" id="pc-AG">...</div>

// 5. 在 renderCards 的 keyMap 中添加映射
keyMap['AG9999'] = 'AG';

// 6. 在 K 线图品种切换按钮中添加
// <button class="tab-btn" data-type="AG">白银</button>
```

---

## 8. 演进路线

### 已完成
- [x] 金价实时监控（3 品种）
- [x] A 股大盘行情（3 指数 + 板块排行）
- [x] K 线图（6 品种 × 4 周期 × 3 均线）
- [x] 定时 AI 分析面板
- [x] 涨跌色切换
- [x] 响应式布局
- [x] 板块 API 限流容错

### 可扩展方向
- [ ] 市场情绪温度计（涨跌家数/涨停跌停数）
- [ ] 资讯新闻模块
- [ ] 更多品种（COMEX 期货、白银、铂金等）
- [ ] 技术指标（MACD/KDJ/RSI）
- [ ] 历史数据对比
- [ ] WebSocket 实时推送（替代轮询）
- [ ] 多主题切换
- [ ] 数据导出（CSV/Excel）
- [ ] PWA 离线支持
- [ ] 国际化（多语言）

---

*本文档随项目迭代持续更新。如有疑问，请提 Issue。*
