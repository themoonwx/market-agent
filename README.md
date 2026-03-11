# Market Agent - 智能股票分析助手

[English](./README_en.md) | 中文

## 📋 简介

Market Agent 是一个基于 OpenClaw 的智能股票分析助手，能够帮助用户发现投资机会、分析市场趋势、生成每日简报。

## 🎯 功能特性

### 1. 市场发现 (Market Discovery)

帮助用户发现市场中被低估的投资机会、新兴行业和趋势变化。

**功能：**
- 投资机会发现（低估机会、业绩拐点、政策利好、技术突破）
- 趋势分析（均线多头、放量突破、趋势反转、板块轮动）
- 新兴行业追踪（AI、人形机器人、脑机接口等）
- 异动提醒（涨停异动、资金异动、消息异动）

**触发关键词：**
```
发现机会、帮我发现低估的股票、最近有什么政策利好
趋势向上的行业、板块轮动方向、新兴行业有哪些
今日异动股票、资金净流入的股票
```

### 2. 市场报告 (Market Report)

每日自动生成市场简报，包含整体概况、指数表现、板块涨跌、热点个股和重大新闻。

**支持市场：**
- A 股（上海、深圳）
- 港股（恒生指数）
- 美股（道琼斯、纳斯达克、标普500）

**触发关键词：**
```
生成今日市场简报昨日市场总结
盘前分析、收盘总结
```

### 3. 股票监控 (Stock Monitor)

实时监控个股价格异动、资金流向和消息面变化。

### 4. 股票筛选 (Stock Screener)

根据自定义条件筛选符合条件的股票。

### 5. 投资组合管理 (Portfolio)

管理投资组合，追踪持仓表现。

## 🚀 快速开始

### 1. 安装

确保已安装 OpenClaw（版本 >= 2026.2.26）：

```bash
openclaw -v
```

如未安装，请访问 [OpenClaw 官网](https://openclaw.ai/)。

### 2. 配置

将 `workspace-market` 目录设置为 Market Agent 的工作空间：

```bash
# 在 OpenClaw 中加载工作空间
openclaw workspace add ./workspace-market
```

或通过配置文件指定：

```json
{
  "agents": {
    "market": {
      "workspace": "./workspace-market"
    }
  }
}
```

### 3. 启动

在支持的消息平台（飞书、企业微信、Discord 等）中 @Agent 即可开始对话。

## 📖 使用示例

### 发现投资机会

```
用户: 帮我发现最近低估的股票
Agent: 🔍 投资机会分析

根据最新数据，以下是当前低估的投资机会...

### 查看市场趋势

```
用户: 最近的趋势向上的行业
Agent: 📈 行业趋势分析

1. 新能源车 - 强度: 强 ⭐⭐⭐
2. 半导体 - 强度: 中 ⭐⭐
3. 医药 - 强度: 弱 ⭐
```

### 生成每日简报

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

## 📁 项目结构

```
workspace-market/
├── AGENTS.md          # Agent 行为规范
├── IDENTITY.md        # Agent 身份定义
├── USER.md            # 用户信息
├── MEMORY.md          # 长期记忆
├── TOOLS.md           # 本地工具配置
├── BOOTSTRAP.md       # 初始化脚本
├── HEARTBEAT.md       # 心跳任务
├── SOUL.md            # 核心价值观
├── memory/            # 日常记忆存储
└── .openclaw/        # OpenClaw 配置
```

## 🔧 相关 Skills

| Skill | 功能 |
|-------|------|
| `market-discovery` | 市场发现、投资机会分析 |
| `market-report` | 每日市场简报生成 |
| `market-monitor` | 实时股票监控 |
| `market-screener` | 股票筛选 |
| `market-portfolio` | 投资组合管理 |
| `market-news` | 新闻情报收集 |

## ⚠️ 风险提示

1. Market Agent 提供的数据和分析仅供参考，不构成投资建议
2. AI 存在"幻觉"可能，重要决策请咨询专业人士
3. 市场有风险，投资需谨慎
4. 建议开启"先预览，再确认"模式

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License

## 🔗 相关链接

- [OpenClaw 官网](https://openclaw.ai/)
- [OpenClaw GitHub](https://github.com/anthropics/claude-code)
- [飞书官方插件文档](https://www.feishu.cn/content/article/7613711414611463386)

---

*本项目仅供学习和研究使用，不构成任何投资建议。*
