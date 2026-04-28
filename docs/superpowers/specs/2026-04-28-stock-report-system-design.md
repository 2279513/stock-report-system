# AI 股票分析报告系统 - 设计规格文档

> 日期：2026-04-28
> 状态：已确认

---

## 1. 项目概述

**项目名称：** Stock Report System（AI 股票分析报告系统）

**核心功能：** 用户添加自选股后，每天凌晨 00:00 自动生成专业股票分析日报，包含结论置顶、参考方向、市场情绪、成交量、技术分析、基本面、新闻摘要等模块。

**目标用户：** A 股个人投资者（小白到进阶）

**MVP 范围：** 无需登录，设备维度管理自选股

---

## 2. 技术架构

### 2.1 技术栈

| 组件 | 技术 | 说明 |
|------|------|------|
| 前端框架 | **Taro 4.x + React 18** | H5 + 微信小程序双端 |
| 后端 | **Next.js 15 (App Router)** | API Routes |
| 数据库 | **PostgreSQL** | 8.148.151.8:5432 |
| AI 引擎 | **MiniMax API** | sk-cp-S4w0Um7ctjbIN9oxa9KnhfFoV9-eRMRao_Ob2MgY8r1Mg7QAZEbo9rKBku7gqYe1VebbDEqHQd025BKOXQICmLRkcNc0JICHmxZLrCI7j2U5gcR7NUpJoW0 |
| 数据源 | **Tushare Pro API** | 行情/财务/资金流数据 |
| 定时任务 | **node-cron** | 每天凌晨 00:00 触发 |
| 图表 | **ECharts** | K线图、指标图 |

### 2.2 系统架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                         用户端                                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │   H5 Web   │  │  微信小程序  │  │     Taro 共享代码库      │ │
│  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘ │
└─────────┼────────────────┼─────────────────────┼───────────────┘
          │                │                     │
          └────────────────┴─────────────────────┘
                           │ REST API
          ┌────────────────┴─────────────────────┐
          │              负载均衡 / Nginx          │
          └────────────────┬─────────────────────┘
                           │
┌──────────────────────────┴──────────────────────────────────────┐
│                       后端服务 (Next.js)                          │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────────┐   │
│  │  API Routes    │  │  定时任务调度   │  │  数据采集服务    │   │
│  │  (REST 接口)    │  │  (node-cron)   │  │  (Tushare)      │   │
│  └───────┬────────┘  └───────┬────────┘  └────────┬─────────┘   │
│          │                   │                    │              │
│          │   ┌────────────────┴────────────────────┘              │
│          │   │                                                   │
│          │   ▼                                                   │
│  ┌───────────────────────┐    ┌─────────────────────────────┐   │
│  │     AI 分析引擎        │◄───│    MiniMax API             │   │
│  │   (结构化JSON输出)     │    └─────────────────────────────┘   │
│  └───────────┬───────────┘                                        │
│              │                                                    │
└──────────────┼──────────────────────────────────────────────────┘
               │ 结构化 JSON
               ▼
┌──────────────────────────────────────────────────────────────────┐
│                     PostgreSQL                                    │
│  ┌──────────┐  ┌──────────────┐  ┌───────────┐  ┌────────────┐ │
│  │watchlists│  │   reports    │  │stocks     │  │report_data │ │
│  │设备标识   │  │报告索引      │  │股票基础信息│  │报告JSON   │ │
│  └──────────┘  └──────────────┘  └───────────┘  └────────────┘ │
└──────────────────────────────────────────────────────────────────┘
```

---

## 3. 数据库设计

### 3.1 表结构

```sql
-- 股票基础信息（缓存，避免重复查询 Tushare）
CREATE TABLE stocks (
  code VARCHAR(10) PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  market VARCHAR(10) NOT NULL,  -- 'SH' / 'SZ'
  industry VARCHAR(50),
  list_date DATE,
  updated_at TIMESTAMP DEFAULT NOW()
);

-- 自选股（设备维度，无需登录）
CREATE TABLE watchlists (
  id SERIAL PRIMARY KEY,
  device_id VARCHAR(100) NOT NULL,
  stock_code VARCHAR(10) NOT NULL REFERENCES stocks(code),
  added_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(device_id, stock_code)
);

-- 报告索引
CREATE TABLE reports (
  id SERIAL PRIMARY KEY,
  stock_code VARCHAR(10) NOT NULL REFERENCES stocks(code),
  report_date DATE NOT NULL,
  status VARCHAR(20) DEFAULT 'pending',  -- pending/generating/completed/failed
  overall_score DECIMAL(3,1),  -- 1.0-10.0
  risk_level VARCHAR(10),       -- 低/中/高
  generated_at TIMESTAMP,
  UNIQUE(stock_code, report_date)
);

-- 报告数据（JSON 存储，前端统一渲染）
CREATE TABLE report_data (
  id SERIAL PRIMARY KEY,
  report_id INTEGER REFERENCES reports(id) ON DELETE CASCADE,
  data JSONB NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- 定时任务日志
CREATE TABLE cron_logs (
  id SERIAL PRIMARY KEY,
  run_at TIMESTAMP DEFAULT NOW(),
  status VARCHAR(20),
  stocks_processed INTEGER DEFAULT 0,
  reports_generated INTEGER DEFAULT 0,
  errors TEXT
);

-- 索引
CREATE INDEX idx_watchlists_device ON watchlists(device_id);
CREATE INDEX idx_reports_stock_date ON reports(stock_code, report_date);
CREATE INDEX idx_reports_status ON reports(status);
```

### 3.2 报告数据结构（JSON Schema）

```typescript
interface StockReport {
  // 模块1: 结论置顶（必须第一位）
  conclusion: {
    summary: string;           // 一段话总结（小白也能看懂）
    overallScore: number;     // 综合评分 1.0-10.0
    riskLevel: '低' | '中' | '高';
  };

  // 模块2: 参考方向（结论后第一位，用户最关心）
  investmentDirection: {
    shortTerm: {
      direction: '看多' | '看空' | '中性';
      keyPoints: string[];    // 核心逻辑（1-3条）
      riskHints: string[];     // 风险提示（1-3条）
      timeRange: '3天~1个月';
    };
    mediumTerm: {
      direction: '看多' | '看空' | '中性';
      keyPoints: string[];
      riskHints: string[];
      timeRange: '1~6个月';
    };
    longTerm: {
      direction: '看多' | '看空' | '中性';
      keyPoints: string[];
      riskHints: string[];
      timeRange: '6个月以上';
    };
  };

  // 模块3: 市场情绪
  marketSentiment: {
    sentiment: '亢奋' | '分歧' | '冰点' | '修复' | '平稳';
    score: number;             // 0-100
    capitalFlow: '净流入' | '净流出' | '持平';
    description: string;       // 情绪描述
  };

  // 模块4: 成交量分析
  volumeAnalysis: {
    volumeRatio: number;       // 当日量比
   异动类型: '放量上涨' | '放量下跌' | '缩量整理' | '地量整理' | '天量整理';
    description: string;
  };

  // 模块5: 行情数据
  priceData: {
    date: string;
    open: number;
    close: number;
    high: number;
    low: number;
    change: number;           // 涨跌幅 %
    volume: number;           // 成交量
    amount: number;           // 成交额
    amplitude: number;        // 振幅 %
  };

  // 模块6: 技术分析
  technicalAnalysis: {
    trend: '上升' | '下降' | '震荡';
    maSystem: {               // 均线系统
      ma5: number;
      ma10: number;
      ma20: number;
      ma60: number;
    };
    macd: {
      dif: number;
      dea: number;
      histogram: number;
      signal: '金叉' | '死叉' | '纠缠';
    };
    kdj: {
      k: number;
      d: number;
      j: number;
      signal: '金叉' | '死叉' | '纠缠';
    };
    rsi: number;              // RSI(6)
    patterns: string[];       // K线形态识别
  };

  // 模块7: 基本面分析
  fundamentalAnalysis: {
    // 杜邦分析
    dupont: {
      roe: number;            // 净资产收益率
      netProfitMargin: number; // 净利率
      assetTurnover: number;  // 资产周转率
      equityMultiplier: number; // 权益乘数
      analysis: string;       // 杜邦分析描述
    };
    // 估值指标
    valuation: {
      pe: number;             // 市盈率
      pb: number;             // 市净率
      pcf: number;            // 市现率
    };
    // 财务健康
    profitability: {
      grossMargin: number;    // 毛利率
      netMargin: number;     // 净利润率
      yoyGrowth: number;      // 营收同比 %
    };
  };

  // 模块8: 新闻摘要
  newsSummary: {
    headlines: Array<{
      title: string;
      sentiment: '利好' | '利空' | '中性';
      source: string;
      date: string;
    }>;
    overallSentiment: '利好' | '利空' | '中性';
  };

  // 元数据
  meta: {
    stockCode: string;
    stockName: string;
    reportDate: string;
    generatedAt: string;
    dataSources: string[];    // ['tushare', 'ths_news']
  };
}
```

---

## 4. API 设计

### 4.1 REST API 端点

| 方法 | 端点 | 说明 |
|------|------|------|
| GET | `/api/stocks` | 获取股票列表 |
| POST | `/api/watchlists` | 添加自选股 |
| GET | `/api/watchlists` | 获取自选股列表 |
| DELETE | `/api/watchlists/:code` | 删除自选股 |
| GET | `/api/reports/:code` | 获取最新报告 |
| GET | `/api/reports/:code/:date` | 获取指定日期报告 |
| GET | `/api/reports/history` | 获取历史报告列表 |

### 4.2 请求/响应示例

**POST /api/watchlists**
```json
// Request
{ "deviceId": "device_abc123", "stockCode": "000001" }

// Response
{ "success": true, "data": { "code": "000001", "name": "平安银行" } }
```

**GET /api/reports/000001**
```json
{
  "success": true,
  "data": {
    "reportId": 123,
    "stockCode": "000001",
    "reportDate": "2026-04-28",
    "status": "completed",
    "overallScore": 7.5,
    "riskLevel": "中",
    "report": { /* StockReport JSON */ }
  }
}
```

---

## 5. 核心模块划分

| 模块 | 目录 | 职责 |
|------|------|------|
| `data-collector` | `backend/services/collector` | Tushare API 数据采集 |
| `ai-engine` | `backend/services/ai` | MiniMax API 调用，生成结构化 JSON |
| `report-generator` | `backend/services/generator` | 定时调度，组装报告 |
| `api-server` | `backend/app/api` | REST API 路由 |
| `frontend` | `frontend` | Taro H5/小程序界面 |

---

## 6. 前端设计

### 6.1 技术选型

| 组件 | 选择 | 原因 |
|------|------|------|
| 框架 | Taro 4.x | H5 + 小程序双端 |
| UI 库 | NutUI | Taro 友好，组件丰富 |
| 图表 | ECharts | 金融图表成熟方案 |
| 状态 | Zustand | 轻量，React 友好 |
| 请求 | Taro Request | Taro 原生 |

### 6.2 页面结构

```
pages/
├── index.tsx              # 首页（自选股列表）
├── stock/[code].tsx       # 个股详情（报告展示）
├── add.tsx                # 添加自选股
└── history.tsx            # 历史报告
```

### 6.3 报告展示模板（固定样式）

```
┌─────────────────────────────────────────┐
│  📊 平安银行 (000001)                    │
│  报告日期：2026-04-28                   │
├─────────────────────────────────────────┤
│  🎯 结论置顶                            │
│  ┌─────────────────────────────────────┐│
│  │ 小白也能看懂的总结：                  ││
│  │ 今日股价震荡上扬，收盘涨2.3%，成交量   ││
│  │ 较前日放大明显，技术面MACD形成金叉，    ││
│  │ 短期或有机会...                       ││
│  │                                      ││
│  │ 综合评分：7.5/10  风险等级：中        ││
│  └─────────────────────────────────────┘│
├─────────────────────────────────────────┤
│  📈 参考方向                            │
│  ┌─────────────────────────────────────┐│
│  │ 【短线】看多                          ││
│  │ 核心逻辑：                          ││
│  │ 1. MACD金叉形成                      ││
│  │ 2. 成交量放大                        ││
│  │ 风险提示：注意回调风险                ││
│  ├─────────────────────────────────────┤│
│  │ 【中线】中性                          ││
│  │ 【长线】看多                          ││
│  └─────────────────────────────────────┘│
├─────────────────────────────────────────┤
│  😤 市场情绪 | 📊 成交量 | 📈 技术分析   │
│  ...（固定卡片布局）...                 │
└─────────────────────────────────────────┘
```

---

## 7. 定时任务流程

```
00:00 (每天凌晨)
    │
    ▼
┌─────────────────────────────────────┐
│ 1. 查询所有设备的所有自选股           │
└─────────────────┬───────────────────┘
                  │
    ┌─────────────┴─────────────┐
    ▼                             ▼
┌──────────────┐         ┌──────────────┐
│ 拉取Tushare │         │ 拉取Tushare  │
│ 行情数据     │         │ 财务数据     │
└──────┬───────┘         └──────┬───────┘
       │                         │
       └───────────┬─────────────┘
                   ▼
┌─────────────────────────────────────┐
│ 2. 调用 MiniMax API 生成结构化JSON   │
│    （严格控制输出格式）               │
└─────────────────┬───────────────────┘
                  │
                  ▼
┌─────────────────────────────────────┐
│ 3. 存储到 PostgreSQL                │
│    - reports 表（索引）               │
│    - report_data 表（JSON）          │
└─────────────────┬───────────────────┘
                  │
                  ▼
┌─────────────────────────────────────┐
│ 4. 记录 cron_logs                   │
└─────────────────────────────────────┘
```

---

## 8. MiniMax Prompt 设计

### 8.1 系统提示词（System Prompt）

```
你是一个专业的A股股票分析师。你的任务是根据提供的数据生成结构化的股票分析报告。

【重要约束】
1. 只输出JSON格式，不要输出任何其他内容
2. 不要使用"投资建议"、"投资策略"等词汇，使用"参考方向"
3. 所有评分和判断必须基于数据，客观公正
4. 结论要用小白能听懂的语言描述

【输出格式】
严格遵循以下JSON Schema...
```

### 8.2 用户提示词模板

```
请分析以下股票数据，生成结构化报告：

股票：{stockName}({stockCode})
报告日期：{reportDate}

【行情数据】
{priceData}

【技术指标】
{technicalData}

【基本面数据】
{fundamentalData}

【成交量数据】
{volumeData}

【市场情绪】
{sentimentData}

【近期新闻】
{newsData}

请严格按照JSON格式输出报告。
```

---

## 9. 验收标准

- [ ] 用户可添加/删除自选股（设备维度）
- [ ] 每天凌晨 00:00 自动生成报告
- [ ] 报告包含所有8个模块
- [ ] 报告输出严格为结构化JSON
- [ ] 前端统一模板展示所有报告
- [ ] H5 响应式适配移动端
- [ ] 可扩展支持微信小程序

---

## 10. 下一步

进入 implementation planning → writing-plans
