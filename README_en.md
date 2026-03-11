# Market Agent - Intelligent Stock Analysis Assistant

[中文](./README.md) | English

## 📋 Overview

Market Agent is an intelligent stock analysis assistant based on OpenClaw. It helps users discover investment opportunities, analyze market trends, and generate daily reports.

## 🎯 Features

### 1. Market Discovery

Help users discover undervalued investment opportunities, emerging industries, and trend changes.

**Capabilities:**
- Investment opportunity discovery (undervalued stocks, earnings turning points, policy benefits, tech breakthroughs)
- Trend analysis (golden cross, volume breakout, trend reversal, sector rotation)
- Emerging industries tracking (AI, humanoid robots, brain-computer interfaces)
- Unusual activity alerts (limit-up, capital flow, news)

**Trigger Keywords:**
```
发现机会、帮我发现低估的股票、最近有什么政策利好
趋势向上的行业、板块轮动方向、新兴行业有哪些
今日异动股票、资金净流入的股票
```

### 2. Market Report

Generate daily market reports with overview, index performance, sector movements, hot stocks, and major news.

**Supported Markets:**
- A-Shares (Shanghai, Shenzhen)
- HK Stocks (Hang Seng Index)
- US Stocks (Dow Jones, NASDAQ, S&P 500)

**Trigger Keywords:**
```
生成今日市场简报昨日市场总结
盘前分析、收盘总结
```

### 3. Stock Monitor

Real-time monitoring of stock price movements, capital flows, and news.

### 4. Stock Screener

Filter stocks based on custom conditions.

### 5. Portfolio Management

Manage investment portfolio and track position performance.

## 🚀 Quick Start

### 1. Installation

Ensure OpenClaw is installed (version >= 2026.2.26):

```bash
openclaw -v
```

If not installed, visit [OpenClaw官网](https://openclaw.ai/).

### 2. Configuration

Set the workspace-market directory as the Market Agent workspace:

```bash
# Add workspace in OpenClaw
openclaw workspace add ./workspace-market
```

Or configure in openclaw.json:

```json
{
  "agents": {
    "market": {
      "workspace": "./workspace-market"
    }
  }
}
```

### 3. Usage

Simply @mention the Agent in supported messaging platforms (Feishu, WeCom, Discord, etc.) to start.

## 📖 Examples

### Discover Investment Opportunities

```
User: 帮我发现最近低估的股票
Agent: 🔍 投资机会分析

Based on latest data, here are current undervalued opportunities...
```

### View Market Trends

```
用户: 最近的趋势向上的行业
Agent: 📈 行业趋势分析

1. 新能源车 - 强度: 强 ⭐⭐⭐
2. 半导体 - 强度: 中 ⭐⭐
3. 医药 - 强度: 弱 ⭐
```

### Generate Daily Report

```
用户: 帮我生成今日市场简报
Agent: 📊 2026-03-12 市场简报

【整体概况】
A股今日震荡上行，成交量 1.2万亿...

【指数表现】
上证指数 +0.5%
深证成指 +0.8%
...
```

## 📁 Project Structure

```
workspace-market/
├── AGENTS.md          # Agent behavior guidelines
├── IDENTITY.md        # Agent identity definition
├── USER.md            # User information
├── MEMORY.md          # Long-term memory
├── TOOLS.md           # Local tools configuration
├── BOOTSTRAP.md       # Initialization script
├── HEARTBEAT.md       # Heartbeat tasks
├── SOUL.md            # Core values
├── memory/            # Daily memory storage
└── .openclaw/        # OpenClaw configuration
```

## 🔧 Related Skills

| Skill | Description |
|-------|-------------|
| `market-discovery` | Market discovery, investment analysis |
| `market-report` | Daily market report generation |
| `market-monitor` | Real-time stock monitoring |
| `market-screener` | Stock screening |
| `market-portfolio` | Portfolio management |
| `market-news` | News intelligence |

## ⚠️ Risk Warning

1. Data and analysis provided by Market Agent are for reference only and do not constitute investment advice
2. AI may produce hallucinations; consult professionals for important decisions
3. Investment involves risks, proceed with caution
4. Recommended to use "preview first, then confirm" mode

## 🤝 Contributing

Issues and Pull Requests are welcome!

## 📄 License

MIT License

## 🔗 Related Links

- [OpenClaw Official Website](https://openclaw.ai/)
- [OpenClaw GitHub](https://github.com/anthropics/claude-code)
- [Feishu Official Plugin Documentation](https://www.feishu.cn/content/article/7613711414611463386)

---

*This project is for learning and research purposes only and does not constitute any investment advice.*
