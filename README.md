# 市场盯盘看板 — 金价 & 大盘实时监控

> 一个纯前端的金融市场盯盘看板，聚焦金价实时行情与 A 股大盘走势，支持定时 AI 分析自动注入。
> 单 HTML 文件，零后端依赖，开箱即用。

![Tech](https://img.shields.io/badge/HTML-Single_File-e34c26) ![JS](https://img.shields.io/badge/JavaScript-Vanilla-f7df1e) ![Charts](https://img.shields.io/badge/ECharts-5.4.3-aa344d) ![Data](https://img.shields.io/badge/Data-东方财富JSONP-success)

---

## 功能概览

### 金价实时监控（核心）
- **上海金 AU9999**（CNY/克）— 上海黄金交易所现货
- **伦敦金 XAU**（USD/盎司）— 国际现货黄金
- **黄金 ETF 518880**（CNY）— 华安黄金 ETF
- 每张卡片含：实时价格（跳动闪色）、涨跌幅、今开/昨收/最高/最低/成交量/成交额、sparkline 迷你走势图

### A 股大盘行情
- 上证指数、深证成指、创业板指 三大指数实时卡片
- 板块涨跌排行：领涨 Top5 + 领跌 Top5 横向柱状图

### K 线图
- ECharts 蜡烛图，支持 6 品种切换（3 金价 + 3 指数）
- 4 种周期：1 日（5 分钟 K）/ 7 日 / 30 日 / 90 日
- 均线叠加：MA5 / MA10 / MA20
- 滚轮缩放 + 底部 dataZoom 滑块

### 定时分析面板
- 通过 WorkBuddy 自动化任务定时生成金价分析
- 分析结果写入 `analysis.json`，看板自动 fetch 读取
- 按日期分组展示，含金价快照 + 大盘快照 + 分析文本 + 标签

### 其他特性
- 暗色金色主题（底色 `#0d1117` / 金色 `#f0b90b`）
- 涨跌配色可切换：A股模式（红涨绿跌）/ 国际模式（绿涨红跌）
- 三市场开休市状态实时指示（上海金/伦敦金/A股）
- 手动/自动刷新切换，开市期间 10 秒刷新，休市 60 秒
- 响应式布局，适配桌面和移动端

---

## 快速开始

### 方式一：本地 HTTP 服务器（推荐）

```bash
# 进入项目目录
cd market-dashboard

# 使用 Python 启动本地服务器
python -m http.server 8765

# 浏览器打开
# http://127.0.0.1:8765/market-dashboard.html
```

### 方式二：直接打开

双击 `market-dashboard.html` 即可在浏览器中打开。

> 注意：`file://` 协议下 JSONP 行情数据正常加载，但 `analysis.json` 的 fetch 请求可能被浏览器拦截。如需分析面板功能，请使用 HTTP 服务器方式。

### 方式三：部署到静态托管

将整个目录上传到任意静态文件托管服务（GitHub Pages、Vercel、Netlify 等）即可。

---

## 项目结构

```
market-dashboard/
├── market-dashboard.html   # 看板主文件（单文件，含 CSS + JS，约 1100 行）
├── analysis.json           # 定时分析数据（自动化任务产出，看板 fetch 读取）
├── architecture-design.md  # 原始架构设计方案文档
├── README.md               # 本文件
└── ARCHITECTURE.md         # 架构详解 + 踩坑记录 + 复用指南
```

---

## 技术栈

| 类别 | 选型 | 说明 |
|------|------|------|
| 文件形态 | 单 HTML 文件 | 内联 CSS + JS，零构建依赖 |
| 图表库 | ECharts 5.4.3 | CDN 加载，K 线图核心 |
| 数据源 | 东方财富 JSONP API | 无需后端代理，浏览器直接跨域请求 |
| 主题 | CSS 变量 | 暗色金色主题，涨跌色可切换 |
| 字体 | 系统字体 + JetBrains Mono | 等宽数字对齐 |
| 响应式 | CSS Grid + @media | 900px / 600px 断点 |

### CDN 依赖（仅一个）

```html
<script src="https://cdn.jsdelivr.net/npm/echarts@5.4.3/dist/echarts.min.js"></script>
```

> ECharts 加载失败时，K 线图区域显示提示，其他模块（卡片/板块/分析）不受影响。

---

## 数据源

所有行情数据来自东方财富的公开 JSONP 接口，浏览器可直接跨域请求，无需后端代理。

| 数据类型 | API 端点 | 用途 |
|---------|---------|------|
| 批量实时行情 | `push2.eastmoney.com/api/qt/ulist.np/get` | 6 品种实时价格 |
| K 线数据 | `push2his.eastmoney.com/api/qt/stock/kline/get` | 蜡烛图 |
| 板块排行 | `push2.eastmoney.com/api/qt/clist/get` | 领涨/领跌 Top5 |

### 监控品种与 secid 对照

| 品种 | secid | 说明 |
|------|-------|------|
| 上海金 AU9999 | `118.AU9999` | 上海黄金交易所现货 |
| 伦敦金 XAU | `122.XAU` | 国际现货黄金 |
| 黄金 ETF | `1.518880` | 华安黄金 ETF |
| 上证指数 | `1.000001` | |
| 深证成指 | `0.399001` | |
| 创业板指 | `0.399006` | |

### API 调用示例

```javascript
// 批量获取 6 个品种实时行情
fetch('https://push2.eastmoney.com/api/qt/ulist.np/get?fltt=2&fields=f2,f3,f4,f5,f6,f12,f14,f15,f16,f17,f18&secids=118.AU9999,122.XAU,1.518880,1.000001,0.399001,0.399006&cb=callback')

// 获取 K 线（101=日K, 5=5分钟K）
fetch('https://push2his.eastmoney.com/api/qt/stock/kline/get?secid=118.AU9999&klt=101&fqt=1&end=20500101&lmt=30&fields1=f1,f2,f3,f4,f5,f6&fields2=f51,f52,f53,f54,f55,f56,f57,f58,f59,f60,f61&cb=callback')

// 获取板块排行（po=1 领涨, po=0 领跌）
fetch('https://push2.eastmoney.com/api/qt/clist/get?pn=1&pz=5&po=1&np=1&fltt=2&invt=2&fid=f3&fs=m:90+t:2&fields=f2,f3,f12,f14&cb=callback')
```

> **重要**：板块 API 的 `fs=m:90+t:2` 参数中 `+` 必须保持字面量，不能 URL 编码为 `%2B`（编码后 API 返回空）。

### 返回字段说明

| 字段 | 含义 |
|------|------|
| f2 | 最新价 |
| f3 | 涨跌幅 (%) |
| f4 | 涨跌额 |
| f5 | 总手（成交量） |
| f6 | 成交额 |
| f12 | 代码 |
| f14 | 名称 |
| f15 | 最高 |
| f16 | 最低 |
| f17 | 今开 |
| f18 | 昨收 |

---

## 定时分析自动化

看板支持通过 WorkBuddy 自动化任务定时生成金价分析，分析结果写入 `analysis.json`，看板自动读取展示。

### analysis.json 结构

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
        "topSectors": [
          { "name": "有色金属", "changePct": 3.85 }
        ]
      },
      "analysis": "金价午后窄幅震荡...",
      "tags": ["震荡", "避险"]
    }
  ]
}
```

### 自动化任务配置

| 项目 | 配置 |
|------|------|
| 调度 | 工作日 10:00/10:30/11:00/11:30/13:00/13:30/14:00/14:30（共 8 次/天） |
| RRULE | `FREQ=HOURLY;INTERVAL=1;BYDAY=MO,TU,WE,TH,FR;BYHOUR=10,11,13,14;BYMINUTE=0,30` |
| 执行内容 | 联网搜索实时金价+大盘数据 → AI 分析 → 写入 analysis.json |
| 容量管理 | entries 数组最多保留 100 条 |

---

## 自定义指南

### 添加新的监控品种

1. 在 `SECIDS` 对象中添加品种代码映射
2. 在 `NAMES` 和 `UNITS` 对象中添加对应名称和单位
3. 在 `ALL_SECIDS` 数组中添加 secid
4. 在 HTML 中添加对应的卡片结构
5. 在 K 线图的品种切换按钮中添加选项

```javascript
// 示例：添加白银品种
SECIDS.AG = '118.AG9999';
NAMES.AG = '上海银AG9999';
UNITS.AG = 'CNY/克';
ALL_SECIDS.push(SECIDS.AG);
```

### 修改刷新频率

```javascript
// 在 updatePills() 函数中修改
autoMs = s.isAnyOpen ? 10000 : 60000;  // 开市10秒，休市60秒
```

### 修改主题色

编辑 CSS 变量即可：

```css
:root {
  --bg: #0d1117;       /* 页面背景 */
  --card: #161b22;     /* 卡片背景 */
  --gold: #f0b90b;     /* 金色主调 */
  --up: #f85149;       /* A股模式涨色（红） */
  --dn: #3fb950;       /* A股模式跌色（绿） */
}
```

### 接入其他数据源

当前使用东方财富 JSONP API，如需替换为其他数据源（如新浪财经、腾讯财经等），只需修改以下函数：

- `fetchBatchQuotes()` — 批量实时行情
- `fetchKline()` — K 线数据
- `fetchSectors()` — 板块排行

保持返回数据结构一致即可，渲染层无需修改。

---

## 已知问题与解决方案

详见 [ARCHITECTURE.md](./ARCHITECTURE.md) 的「踩坑记录」章节。

| 问题 | 状态 | 解决方案 |
|------|------|---------|
| 板块 API 间歇性限流导致不显示 | 已修复 | 领涨领跌独立渲染 + 重试机制 + 刷新节流 |
| Sparkline 首次加载空白 | 已修复 | 启动时从 5 分钟 K 线预填充走势数据 |
| file:// 协议下 analysis.json 读取失败 | 已知限制 | 建议使用 HTTP 服务器打开 |
| 东方财富 API 偶尔限流 | 已缓解 | JSONP 超时参数化 + Promise.allSettled 容错 |

---

## 浏览器兼容性

- Chrome / Edge 90+
- Firefox 88+
- Safari 14+

需要支持 JSONP（script 标签跨域）和 ES6+ 语法（async/await、Promise.allSettled）。

---

## 免责声明

本项目仅供学习和个人使用，数据来源于东方财富公开接口，不构成任何投资建议。使用者自行承担使用本项目的所有风险。

---

## License

MIT
