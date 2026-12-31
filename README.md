# AI Finance Daily

[![Daily update](https://github.com/theneao/ai-finance-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/theneao/ai-finance-daily/actions/workflows/daily.yml)

每天自动搜集 AI 投资研究、金融 Agent、交易框架、金融工具和交易游戏。论文源结合 arXiv 与 [Hugging Face Trending Papers](https://huggingface.co/papers/trending)，仅筛选 AI 投资交易研究，按 arXiv ID 去重；Trending 中重新走热的旧论文也可收录，保留原发表日期与 HF 社区热度。

**[📚 完整热门项目总榜（全部历史项目 · Star 排名 · 分类导航）](HOT_PROJECTS.md)** · **[本月月报](archive/2026-12.md)** · **[历月归档](archive/index.md)**

最近更新 2026-12-31（北京时间）。

热门总榜每天刷新，按 Star 降序排列。**500–999 Star** 须近一年有代码更新且 Star 增长 **≥ 30%**。**1,000 Star 及以上**须近三年有代码更新。分类包括 Agent、交易框架（回测/语言）、工具（看板/数据源/创意）、游戏、论文研究，市场标签区分美股、A股、虚拟货币、期货、因子。

每天北京时间 **08:30** 运行，也可在 Actions 页面手动运行。首页展示当月累计月报，每天合并去重，按月保存一份 Markdown。`data/` 中 JSON 用于累计和去重，不是逐日归档。月报新增项目须 **Star ≥ 200**，且近半年有代码更新或 Star 增长 **≥ 30%**。涨幅按窗口内最早一条有效 Star 快照与当前值比较，缺少历史快照时无法验证增长。项目名称、简介、topics、README 和论文标题、摘要会进行政治敏感主题筛选，检查不可用的仓库暂缓展示。同时排除 `.github`/个人主页仓库、资源导航合集及超过 400 字符的冗长简介仓库，优先展示可使用的项目。检索范围和阈值见 [`config.yaml`](config.yaml)。

---

## 热门项目 · Star ≥ 500

按 Star 降序，按分类直接展示各类前 10 个项目；[查看全部热门项目](HOT_PROJECTS.md)。

### Agent

| 项目 | 简介 | ⭐ | 半年内已观测涨幅 | 语言 | 分类 | 市场/因子 | 能力/用途 |
|---|---|---:|---:|---|---|---|---|
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TradingAgents: Towards Agentic Finance Research | 128038 | +5.0%（自 2026-11-11） | TypeScript | Agent | 未明确（需查文档） | Agent |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。  LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashboard, automated notifications, and cost-free scheduled runs. | 79171 | +13.6%（自 2026-11-11） | Python | Agent | 未明确（需查文档） | Agent |
| [openbq-org/OpenBB](https://github.com/openbq-org/OpenBB) | Open Data Platform for analysts, quants and AI agents. | 77255 | +2.6%（自 2026-11-11） | Python | Agent | 虚拟货币、期货 | Agent |
| [microsoft/qlib](https://github.com/microsoft/qlib) | Qlib is an AI-oriented Quant investment platform that aims to use AI tech to empower Quant Research, from exploring ideas to implementing productions. Qlib supports diverse ML modeling paradigms, including supervised learning, market dynamics modeling, and RL, and is now equipped with https://github.com/microsoft/RD-Agent to automate R&D process. | 51766 | +3.1%（自 2026-11-11） | Python | Agent | 未明确（需查文档） | Agent |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | 410 Claude Code skills & agent skills & plugins (120+ Agents, custom commands, 410+ skills, customizable references, scripts)for Claude Code, Codex, Gemini CLI, Cursor, and 8 more coding agents — engineering, marketing, product, compliance, C-level advisory, research, business operations, commercial & finance, and your daily productivity skills. | 31803 | +7.4%（自 2026-11-11） | Python | Agent | 未明确（需查文档） | Agent |
| [virattt/dexter](https://github.com/virattt/dexter) | An autonomous agent for deep financial research | 28119 | +1.1%（自 2026-11-11） | TypeScript | Agent | 未明确（需查文档） | Agent |
| [HKUDS/AI-Trader](https://github.com/HKUDS/AI-Trader) | AI-Trader: From Trading Agents to Financial Intelligence. Build autonomous trading agents. Explore collective intelligence. Verify financial reasoning. | 23888 | +2.9%（自 2026-11-11） | JavaScript | Agent | 未明确（需查文档） | Agent |
| [stefan-jansen/machine-learning-for-trading](https://github.com/stefan-jansen/machine-learning-for-trading) | Code for Machine Learning for Trading, 3rd edition — from data sourcing to live execution. | 22846 | +5.9%（自 2026-10-27） | Jupyter Notebook | Agent | 未明确（需查文档） | Agent |
| [hummingbot/hummingbot](https://github.com/hummingbot/hummingbot) | Open source software that helps you create and deploy high-frequency crypto trading bots | 21940 | — | Python | Agent | 虚拟货币 | Agent |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | The most complete open-source, self-hosted Agentic Trading OS—AI research, Python strategies, factor discovery, backtesting, optimization, paper/live multi-asset execution, risk controls, monitoring, MCP, and multi-tenant SaaS in one auditable stack. | 14763 | +12.3%（自 2026-10-27） | Python | Agent | 虚拟货币、因子 | Agent |

### 交易框架

| 项目 | 简介 | ⭐ | 半年内已观测涨幅 | 语言 | 分类 | 市场/因子 | 能力/用途 |
|---|---|---:|---:|---|---|---|---|
| [vnpy/vnpy](https://github.com/vnpy/vnpy) | 基于Python的开源量化交易平台开发框架 | 46932 | — | Python | 交易框架 | 未明确（需查文档） | 回测：需查文档 |
| [mementum/backtrader](https://github.com/mementum/backtrader) | Python Backtesting library for trading strategies | 23995 | +1.2%（自 2026-11-11） | Python | 交易框架 | 未明确（需查文档） | 回测：明确提及 |
| [QuantConnect/Lean](https://github.com/QuantConnect/Lean) | Lean Algorithmic Trading Engine by QuantConnect (Python, C#) | 23239 | +3.4%（自 2026-11-11） | C# | 交易框架 | 未明确（需查文档） | 回测：需查文档 |
| [myhhub/stock](https://github.com/myhhub/stock) | stock股票.获取股票数据,计算股票指标,筹码分布,识别股票形态,综合选股,选股策略,股票验证回测,股票自动交易,支持PC及移动设备。 | 15786 | +4.5%（自 2026-11-11） | Python | 交易框架 | 未明确（需查文档） | 回测：明确提及 |
| [Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill) | 11 Claude skills for day trading: scan thousands of charts, track breaking news, time every entry and exit, and replay every outcome before you risk a dollar. | 13915 | +104.0%（自 2026-11-11） | Python | 交易框架 | 未明确（需查文档） | 回测：明确提及 |
| [yutiansut/QUANTAXIS](https://github.com/yutiansut/QUANTAXIS) | QUANTAXIS 支持任务调度 分布式部署的 股票/期货/期权  数据/回测/模拟/交易/可视化/多账户 纯本地量化解决方案 | 11462 | +0.9%（自 2026-11-11） | Python | 交易框架 | 期货 | 回测：明确提及 |
| [StockSharp/StockSharp](https://github.com/StockSharp/StockSharp) | Algorithmic trading and quantitative trading open source platform to develop trading robots (stock markets, forex, crypto, bitcoins, and options). | 11335 | — | C# | 交易框架 | 虚拟货币 | 回测：明确提及 |
| [kernc/backtesting.py](https://github.com/kernc/backtesting.py) | 🔎 📈 🐍 💰  Backtest trading strategies in Python. | 9585 | +3.9%（自 2026-11-11） | Python | 交易框架 | 未明确（需查文档） | 回测：明确提及 |
| [ricequant/rqalpha](https://github.com/ricequant/rqalpha) | A extendable, replaceable Python algorithmic backtest && trading framework supporting multiple securities | 6962 | +1.8%（自 2026-10-27） | Python | 交易框架 | 期货 | 回测：明确提及 |
| [Mathieu2301/TickWire](https://github.com/Mathieu2301/TickWire) | Open-source market data toolkit for TypeScript: official data sources, local indicators and backtests. | 6200 | +3.6%（自 2026-12-02） | TypeScript | 交易框架 | 虚拟货币 | 回测：明确提及 |

### 工具

| 项目 | 简介 | ⭐ | 半年内已观测涨幅 | 语言 | 分类 | 市场/因子 | 能力/用途 |
|---|---|---:|---:|---|---|---|---|
| [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) | Free, open source crypto trading bot | 58581 | — | Python | 工具 | 虚拟货币 | 分析/策略工具 |
| [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | Kronos: A Foundation Model for the Language of Financial Markets | 50822 | +6.8%（自 2026-11-11） | Python | 工具 | 未明确（需查文档） | 分析/策略工具 |
| [ccxt/ccxt](https://github.com/ccxt/ccxt) | A unified trading API with more than 100 crypto exchanges and prediction markets in JavaScript / TypeScript / Python / C# / PHP / Go / Java / Rust | 45440 | — | Python | 工具 | 虚拟货币 | 数据源 |
| [akfamily/akshare](https://github.com/akfamily/akshare) | AKShare is an elegant and simple financial data interface library for Python, built for human beings! 开源财经数据接口库 | 24057 | +3.3%（自 2026-11-11） | Python | 工具 | A股、期货 | 数据源 |
| [AI4Finance-Foundation/FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) | FinGPT: Open-Source Financial Large Language Models!  Revolutionize 🔥    We release the trained model on HuggingFace. | 21882 | +1.0%（自 2026-11-22） | Jupyter Notebook | 工具 | 未明确（需查文档） | 分析/策略工具 |
| [quantopian/zipline](https://github.com/quantopian/zipline) | Zipline, a Pythonic Algorithmic Trading Library | 20352 | +0.6%（自 2026-11-11） | Python | 工具 | 未明确（需查文档） | 分析/策略工具 |
| [bbfamily/abu](https://github.com/bbfamily/abu) | 阿布量化交易系统(股票，期权，期货，比特币，机器学习) 基于python的开源量化交易，量化投资架构 | 19500 | +1.8%（自 2026-11-11） | Python | 工具 | 虚拟货币、期货 | 分析/策略工具 |
| [xcanwin/KeepChatGPT](https://github.com/xcanwin/KeepChatGPT) | 这是一款提高ChatGPT的数据安全能力和效率的插件。并且免费共享大量创新功能，如：自动刷新、保持活跃、数据安全、取消审计、克隆对话、言无不尽、净化页面、展示大屏、拦截跟踪、日新月异、明察秋毫等。让我们的AI体验无比安全、顺畅、丝滑、高效、简洁。 | 14868 | -0.1%（自 2026-11-11） | JavaScript | 工具 | 未明确（需查文档） | 数据源 |
| [wechat-article/wechat-article-exporter](https://github.com/wechat-article/wechat-article-exporter) | 一款在线的 微信公众号文章批量下载 工具，支持导出阅读量与评论数据，无需搭建任何环境，可通过 在线网站 使用，支持 docker 私有化部署和 Cloudflare 部署。  支持下载各种文件格式，其中 HTML 格式可100%还原文章排版与样式。 | 13272 | +1.0%（自 2026-11-11） | TypeScript | 工具 | 未明确（需查文档） | 数据源 |
| [Lee-xeo/Claude-Cage](https://github.com/Lee-xeo/Claude-Cage) | Cage：为 Claude 特化的轻量化虚拟机，彻底杜绝网络泄露。多平台适配，支持多账号管理、远程部署、移动端操控。 | 13014 | +517.7%（自 2026-11-11） | Go | 工具 | 未明确（需查文档） | 分析/策略工具 |

### 游戏

| 项目 | 简介 | ⭐ | 半年内已观测涨幅 | 语言 | 分类 | 市场/因子 | 能力/用途 |
|---|---|---:|---:|---|---|---|---|
| [liyupi/yuindex](https://github.com/liyupi/yuindex) | 程序员鱼皮编程导航原创全栈项目，一款极客范儿的命令行浏览器主页与开源 Web 终端组件（Geek Browser Startpage & Web Terminal）。项目基于 Vue 3 + TypeScript + Vite + Pinia + Ant Design Vue + Node.js + Express + Sequelize + MySQL + Redis 实现，从 0 自研可复用的微终端和插件化命令系统，支持多引擎聚合搜索、类 Linux 书签空间管理、Tab 自动补全、全局快捷键、中英翻译、待办清单、变量命名、全网热榜、在线音乐、摸鱼小游戏、Docker 部署与 Chrome 新标签页扩展。既能作为程序员日常提效的个人起始页，也很适合前端进阶与全栈系统设计实战。 | 2110 | -0.0%（自 2026-11-23） | TypeScript | 游戏 | 未明确（需查文档） | 游戏 |
| [kingston-csj/jforgame](https://github.com/kingston-csj/jforgame) | jforgame是一个一站式游戏服务器开发框架。包含游戏服务器开发所需要的各种组件，比如socket服务端与客户端，高性能线程模型，自定义二进制消息编解码，自定义orm工具，异步持久化方案，游戏热更新，配置表自动化仓库，游戏通用工具等等，同时提供大量业务案例以供学习。亦可用于其他socket应用，例如及时聊天等。 | 1111 | +0.8%（自 2026-11-11） | Java | 游戏 | 未明确（需查文档） | 游戏 |

### 论文研究

| 项目 | 简介 | ⭐ | 半年内已观测涨幅 | 语言 | 分类 | 市场/因子 | 能力/用途 |
|---|---|---:|---:|---|---|---|---|
| [UFund-Me/Qbot](https://github.com/UFund-Me/Qbot) | [🔥updating ...] AI 自动量化交易机器人(完全本地部署) AI-powered Quantitative Investment Research Platform. 📃 online docs: https://ufund-me.github.io/Qbot   ✨ :news: qbot-mini: https://github.com/Charmve/iQuant | 18977 | +0.9%（自 2026-11-11） | Jupyter Notebook | 论文研究 | 虚拟货币 | 论文研究 |
| [polakowo/vectorbt](https://github.com/polakowo/vectorbt) | The research engine that gives you an unfair advantage. Run thousands of trading ideas before others finish one. | 10381 | +8.7%（自 2026-10-27） | Python | 论文研究 | 虚拟货币 | 论文研究 |
| [hugo2046/QuantsPlaybook](https://github.com/hugo2046/QuantsPlaybook) | 量化研究-券商金工研报复现 | 7155 | +4.1%（自 2026-11-11） | Jupyter Notebook | 论文研究 | 未明确（需查文档） | 论文研究 |
| [Drakkar-Software/OctoBot](https://github.com/Drakkar-Software/OctoBot) | Free open source crypto trading bot to automate AI, Grid, DCA and TradingView strategies on Binance, Hyperliquid and 15+ exchanges, with a simple interface. | 7094 | +3.3%（自 2026-10-27） | Python | 论文研究 | 虚拟货币 | 论文研究 |
| [Superalgos/Superalgos](https://github.com/Superalgos/Superalgos) | Free, open-source crypto trading bot, automated bitcoin / cryptocurrency trading software, algorithmic trading bots. Visually design your crypto trading bot, leveraging an integrated charting system, data-mining, backtesting, paper trading, and multi-server crypto bot deployments. | 5886 | — | JavaScript | 论文研究 | 虚拟货币 | 论文研究 |
| [cybergeekgyan/Quant-Developers-Resources](https://github.com/cybergeekgyan/Quant-Developers-Resources) | Resources to Prepare for Quant Developers/ Quantitative Researcher/ Quantitative Trader/ Quant Analyst/ Software Engineers in Quant Trading Firms, HFTs and Hedge Funds | 4328 | +9.8%（自 2026-09-19） | Python | 论文研究 | 未明确（需查文档） | 论文研究 |
| [AI4Finance-Foundation/FinRL-Trading](https://github.com/AI4Finance-Foundation/FinRL-Trading) | FinRL-X: An AI-Native Modular Infrastructure for Quantitative Trading | 4062 | +9.5%（自 2026-09-18） | Python | 论文研究 | 未明确（需查文档） | 论文研究 |
| [mpquant/Ashare](https://github.com/mpquant/Ashare) | 股票行情实时数据接口-A股,完全免费的沪深证券股票数据-中国股市,python最简封装的API接口,包含日线,历史K线,分时线,分钟线,全部实时采集，系统包括新浪腾讯双数据核心采集获取，自动故障切换，STOCK数据格式成DataFrame格式,可用来查询研究量化分析，股票程序自动化交易系统.为量化研究者在数据获取方面极大地减轻工作量，更加专注于策略和模型的研究与实现。 | 3985 | +1.2%（自 2026-11-11） | Python | 论文研究 | A股 | 论文研究 |
| [hello245m/free-stockdb](https://github.com/hello245m/free-stockdb) | 面向 A 股日K、分钟K与ETF分钟数据的本地量化引擎，集成增量同步、本地缓存、复权、批量查询、回测与指标计算。 | 3338 | +5.6%（自 2026-11-11） | HTML | 论文研究 | A股 | 论文研究 |
| [weslynn/AlphaTree-graphic-deep-neural-network](https://github.com/weslynn/AlphaTree-graphic-deep-neural-network) | AI Roadmap:机器学习(Machine Learning)、深度学习(Deep Learning)、对抗神经网络(GAN），图神经网络（GNN），NLP，大数据相关的发展路书(roadmap), 并附海量源码（python，pytorch）带大家消化基本知识点，突破面试，完成从新手到合格工程师的跨越，其中深度学习相关论文附有tensorflow caffe官方源码，应用部分含推荐算法和知识图谱 | 3024 | -0.1%（自 2026-11-11） |  | 论文研究 | 未明确（需查文档） | 论文研究 |


---

## AI 金融月报 · 2026-12

本月累计收录 **11 篇论文**（其中 3 篇找到可能的代码）和 **51 个 GitHub 项目**。

### AI 投资与交易论文

| 日期 | 论文 | 作者 | 代码 | 市场/因子 | 来源/热度 |
|---|---|---|---|---|---|
| 2026-12-30 | [Vibe Trading: Natural-Language Strategy Generation with Deterministic Execution Guardrails](https://arxiv.org/abs/2612.48039) | Dongnuan Tian, Hongtao Wang, Wenjun Tang 等 | [论文链接](https://github.com/openGildata/Vibe-Trading-GAOS) | 因子 | arXiv |
| 2026-12-28 | [Technical Report: Stock Price Prediction Using a Pre-trained GPT2 Model](https://arxiv.org/abs/2612.45617) | Ryosuke Mori, Naoki Sato, Paulo Cayanan 等 | — | 未明确（需查文档） | arXiv |
| 2026-12-27 | [Distributional Bayesian Robust Financial Trading with Adversarial Synthetic Market Data](https://arxiv.org/abs/2612.43403) | Simin Li, Ruixiao Xu, Zihao Mao 等 | [论文链接](https://github.com/lzqbuaaer/Bayesian-Robust-Financial-Trading-with-Adversarial-Synthetic-Market-Data) | 未明确（需查文档） | arXiv |
| 2026-12-22 | [SortinoStreet: Evaluating Persistent LLM Traders Against the Tape](https://arxiv.org/abs/2612.36412) | Quanfeng Lu, Yike Wang, Shuai Zhong 等 | — | 未明确（需查文档） | arXiv |
| 2026-12-18 | [Beyond DeepLOB: Novel Deep Learning Architectures for Mid-Price Prediction of Limit Order Book](https://arxiv.org/abs/2612.31148) | Sreraman Muralidharan | [标题匹配](https://github.com/prajjwalgandharv/Stock-price-direction-prediction-using-XGBoost-and-Deep-Learning) | A股 | arXiv |
| 2026-12-15 | [TradingTeam: Programmatic Multi-Agent Orchestration for Financial Decision Making](https://arxiv.org/abs/2612.23566) | Shaolei Zhang, Shiqi Meng, Ju Fan | — | A股 | arXiv |
| 2026-12-14 | [CoCo-Alpha: Continual Co-Evolving Long-Horizon Agentic On-Policy Self-Distillation for Alpha Mining](https://arxiv.org/abs/2612.23219) | Gaochen Wu, Yuehan Jin, Junhui Liu 等 | — | 因子 | arXiv |
| 2026-12-11 | [Micro-Level Inductive Bias Enables Macro-Level Learning of Neural Agent-Based Models](https://arxiv.org/abs/2612.18257) | Matteo Tusoni, Aldo Glielmo, Andrea Coletta 等 | — | 未明确（需查文档） | arXiv |
| 2026-12-03 | [The Consensus Trap: LLM-Driven Algorithmic Trading, Crowding, and Fragility in Digital Asset Markets](https://arxiv.org/abs/2612.05866) | Yiyao Yang | — | 虚拟货币 | arXiv |
| 2026-12-02 | [VolSDEFactor: Learning Symbolic Factors for Stochastic Volatility Forecasting](https://arxiv.org/abs/2612.03947) | Sayan Dhan, Selvaraju Natarajan | — | A股、因子 | arXiv |
| 2026-12-02 | [Reinforcement Learning of Active Weights for Portfolio Optimization](https://arxiv.org/abs/2612.04137) | Joshua Rosaler, Keiko Kimura, Hanyi Chen 等 | — | 未明确（需查文档） | arXiv |


### GitHub 金融与交易工具

| 项目 | 简介 | ⭐ | 半年内已观测涨幅 | 语言 | 分类 | 市场/因子 | 能力/用途 |
|---|---|---:|---:|---|---|---|---|
| [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | Claude Code skills for equity investors and traders — market analysis, technical charting, economic calendars, screeners, and trading strategy development. | 11225 | — | Python | Agent | 未明确（需查文档） | Agent |
| [Mathieu2301/TickWire](https://github.com/Mathieu2301/TickWire) | Open-source market data toolkit for TypeScript: official data sources, local indicators and backtests. | 5987 | — |  | 交易框架 | 虚拟货币 | 回测：明确提及 |
| [atilaahmettaner/tradingmcp](https://github.com/atilaahmettaner/tradingmcp) | MCP server for market analysis in AI assistants: screeners, multi-timeframe technical analysis, backtests and sentiment for crypto, stocks, forex and futures. 39 tools. Self-host free, or use the hosted version, TradingMCP. | 5360 | — | Python | 交易框架 | 虚拟货币、期货 | 回测：明确提及 |
| [skiyee/unibest](https://github.com/skiyee/unibest) | 【这是新仓库，codercup那个进不去不维护了。】unibest - 最好用的 uniapp 开发框架。unibest 是由 uniapp + Vue3 + Ts + Vite5 + UnoCss + WotUI 驱动的跨端快速启动模板，使用 VS Code 开发，具有代码提示、自动格式化、统一配置、代码片段等功能，同时内置了大量平时开发常用的基本组件，开箱即用，让你编写 uniapp 拥有 best 体验。 | 2337 | — | Vue | 工具 | 未明确（需查文档） | 分析/策略工具 |
| [ranaroussi/qtpylib](https://github.com/ranaroussi/qtpylib) | QTPyLib, Pythonic Algorithmic Trading  | 2270 | — | Python | 交易框架 | 未明确（需查文档） | 回测：明确提及 |
| [guchengwuyue/yshop-crm](https://github.com/guchengwuyue/yshop-crm) | YSHOP意象AI-CRM，Spring Boot 3 + LangChain4j + Vue3 前后端分离，打通企业微信 SCRM 一体，AI 智能助手 + MCP 可接入，帮销售全流程管好客户，从线索到成交、续费与库存全链路覆盖，直接拉动销售业绩。 | 1897 | — | Java | 工具 | 未明确（需查文档） | 分析/策略工具 |
| [enzoampil/fastquant](https://github.com/enzoampil/fastquant) | fastquant — Backtest and optimize your ML trading strategies with only 3 lines of code! | 1766 | — | Jupyter Notebook | 交易框架 | 虚拟货币 | 回测：明确提及 |
| [MGdaasLab/WHartTest](https://github.com/MGdaasLab/WHartTest) | 面向研发全流程的 AI 智能验证与质量保障平台,功能即插件、双向 MCP、开源可私有化部署 \|  Open-source AI verification & QA platform for the full development lifecycle. Plugin-driven, bidirectional MCP support, and fully self-hostable. | 1127 | — | Python | 工具 | 未明确（需查文档） | 分析/策略工具 |
| [TreborNamor/strategy-workbench-ml](https://github.com/TreborNamor/strategy-workbench-ml) | HyperView is an offline command-line toolkit for backtesting Python strategies and optimizing parameters with local candle CSVs. | 1031 | — | Python | 交易框架 | 未明确（需查文档） | 回测：明确提及 |
| [SII-WANGZJ/Polymarket_data](https://github.com/SII-WANGZJ/Polymarket_data) | A comprehensive dataset of 1.1 billion trading records from Polymarket, processed into multiple analysis-ready formats. Features cleaned data, unified token perspectives, and user-level transformations — ready for market research, behavioral studies, and quantitative analysis. | 938 | +4.6%（自 2026-11-11） | Python | 论文研究 | 未明确（需查文档） | 论文研究 |
| [guangxiangdebizi/FinanceMCP](https://github.com/guangxiangdebizi/FinanceMCP) | 面向 AI Agent 的金融数据与量化研究 MCP 服务器。集成 Binance、Tushare、Gildata（恒生聚源）、Qveris、Twingly 等，支持多数据源自动路由与来源追溯。可查询 A 股、港股、美股和加密资产行情，以及财报、宏观数据和财经新闻。部分公开数据免 Key。内置 610 个指标与因子定义，支持自定义公式、跨标的筛选和因子检验。 | 887 | — | TypeScript | Agent | A股、虚拟货币、因子 | Agent |
| [JulyIghor/QtBitcoinTrader](https://github.com/JulyIghor/QtBitcoinTrader) | Secure multi crypto exchange trading client | 801 | +0.1%（自 2026-11-11） | C++ | 工具 | 虚拟货币 | 分析/策略工具 |
| [BenjiKCF/MIRA](https://github.com/BenjiKCF/MIRA) |  | 764 | — | HTML | 工具 | 未明确（需查文档） | 分析/策略工具 |
| [chenzifan1995/gnn-credit-fraud-networks](https://github.com/chenzifan1995/gnn-credit-fraud-networks) | A comprehensive research and engineering framework demonstrating how GNNs can model credit risk and detect fraud in complex financial networks. It includes synthetic data generation, PyTorch Geometric models (GraphSAGE, GAT), training pipelines with PyTorch Lightning, and full CI/testing infrastructure for reproducible AI-finance experiments. | 741 | +44.4%（自 2026-11-28） | Python | 论文研究 | 未明确（需查文档） | 论文研究 |
| [cli117/antigravity-hakimi](https://github.com/cli117/antigravity-hakimi) | macOS Apple Silicon 独立增强版 哈基米.app 构建工具：账号地区解锁（桌面/CLI/VSCode/Linux）、Remote SSH 适配、macOS 深度适配（钥匙串多账号冷切/Finder 右键定位/代码块一键运行/自定义图标与代理）、双源自动升级、模型额度与实时 Token 监控、全量汉化（零改动官方 Antigravity.app） | 700 | — | JavaScript | 工具 | 未明确（需查文档） | 分析/策略工具 |
| [nhovongoc0-max/trend-workbench](https://github.com/nhovongoc0-max/trend-workbench) | DeFi狙击手开发的本地趋势判断工作台。支持加密货币、美股、A股和大宗商品，提供多周期看盘、方向复盘与多空之战。X https://x.com/bi_9527zx ｜讨论社群 https://t.me/jujishou9527 | 593 | — | TypeScript | 工具 | A股、虚拟货币 | 分析/策略工具 |
| [aozorae/EdgeSSH](https://github.com/aozorae/EdgeSSH) | 基于 Cloudflare Workers 的轻量 WebSSH 工作台，支持主机管理、加密存储、SFTP、进程监控与地球可视化。A lightweight WebSSH workspace on Cloudflare Workers with host management, encrypted storage, SFTP, process monitoring and globe visualization.  | 546 | — | TypeScript | 工具 | 未明确（需查文档） | 看板 |
| [Celiknaledi1987/phidata](https://github.com/Celiknaledi1987/phidata) | Phidata is a Python framework for building AI agents with memory and knowledge, used by developers to wire tools and models together and run agent teams locally, including on Windows. | 523 | — | Rust | Agent | 未明确（需查文档） | Agent |
| [bharinosha/gnm](https://github.com/bharinosha/gnm) | gnm — adapted from a trending project | 520 | — | Python | 工具 | 未明确（需查文档） | 分析/策略工具 |
| [jackson-cmd/zeus-options-terminal](https://github.com/jackson-cmd/zeus-options-terminal) | Self-hosted, all-in-one options trading terminal: live positions & Greeks, P/L and risk, exit alerts, paper trading, stock screener, bilingual news (Finviz · WSJ · MarketWatch · Benzinga), SEC filings, trade journal, MCP for AI agents. tastytrade, Alpaca, Public or a CSV. 宙斯期权终端：本地部署的美股期权交易终端 | 513 | — | Python | Agent | 美股、期货 | Agent |
| [flagify-com/OctoMation](https://github.com/flagify-com/OctoMation) | OctoMation是一款免费的，具有可视化拖拽功能的编排与自动化产品。通过精心编排的Playbook，OctoMation能够联动数百款安全、网络、IT和SaaS等产品的基础能力。其主要特点包括低代码剧本编排、自动化事件响应、标准化流程操作以及可视化过程监控。  借助OctoMation，运营团队能够开展7x24小时自动化事件响应，不仅可以大幅减少对人员的过度依赖，还能确保团队工作质量始终维持在较高的水准上，最终实现“极速降本增效”。 | 509 | -0.6%（自 2026-11-11） | Shell | 工具 | 未明确（需查文档） | 看板 |
| [monad-xyz/monte](https://github.com/monad-xyz/monte) | The framework for building signal-driven algorithmic trading strategies | 508 | — | Rust | 工具 | 未明确（需查文档） | 分析/策略工具 |
| [526077247/GenshinGamePlay](https://github.com/526077247/GenshinGamePlay) | 参考Genshin的GamePlay框架，基于 TaoTie 轻量级 Unity 框架构建，涵盖战斗（AbilitySystem）、解谜（SceneGroup）、怪物 AI、剧情（Story）、相机控制等完整游戏玩法系统。  使用 Json 序列化的 Graph 编辑器进行可视化配置，Proto/Json序列化的配置加载，YooAsset 管理资源,架构方便支持热更 | 501 | — | C# | 游戏 | 未明确（需查文档） | 游戏 |
| [zzquant/zzshare](https://github.com/zzquant/zzshare) | 自在量化的开放接口 | 501 | — | Python | 工具 | 未明确（需查文档） | 分析/策略工具 |
| [yeahrb/CEX-Option-Futures-Crypto-Quant-Algorithm-Trading-Bot](https://github.com/yeahrb/CEX-Option-Futures-Crypto-Quant-Algorithm-Trading-Bot) | https://t.me/ubuntuph Automated cex option futures spot algorithm crypto quant binance bitget bybit kucoin trading bot binance trading bot binance trading bot binance trading bot binance trading bot binance trading bot binance trading bot binance trading bot binance trading bot binance trading bot binance trading bot binance trading bot binance bot | 497 | — | Python | 工具 | 虚拟货币、期货 | 分析/策略工具 |
| [algorover/algorover-hub](https://github.com/algorover/algorover-hub) | AlgoRover’s official plugin distribution repository for strategy research, backtesting, and trade execution. | 453 | — | JavaScript | 论文研究 | 未明确（需查文档） | 论文研究 |
| [yeonholee50/ampyfin](https://github.com/yeonholee50/ampyfin) | End-to-end ensemble trading framework that trains, backtests, and promotes validated strategies to live execution. | 429 | — | Python | 交易框架 | 未明确（需查文档） | 回测：明确提及 |
| [binkljinokef/tesla-stock](https://github.com/binkljinokef/tesla-stock) | tesla stock analysis CLI: open-source Python tool for TSLA price action, RSI(14), SMA20/50, annualised volatility and max drawdown from bundled daily OHLCV data. Works with --csv on any ticker. | 395 | — | Python | 工具 | 美股 | 数据源 |
| [heysanjeevv/market-lab](https://github.com/heysanjeevv/market-lab) | NSE market dashboard you run on your own computer: Smart Money, Sector Map, swing backtests, research notes. Educational, not investment advice. | 391 | — | Python | 论文研究 | 未明确（需查文档） | 论文研究 |
| [degenview/degenview](https://github.com/degenview/degenview) | Open-source TradingView alternative with Pine script support | 373 | — | Rust | 工具 | 虚拟货币 | 分析/策略工具 |
| [gameworkerkim/vibe-investing](https://github.com/gameworkerkim/vibe-investing) | AI-powered Vibe Investing for NASDAQ, S&P500 & crypto: LLM quant trading tools, multi-agent backtesting, and data-driven market columns (mNAV arbitrage, BTC-Nasdaq coupling, Alpha Arena). 미국 주식·가상화폐 AI 투자 큐레이션·칼럼·트레이딩 봇. | 373 | — | HTML | Agent | 美股、虚拟货币 | Agent |
| [judder659/Forven](https://github.com/judder659/Forven) | An open-source research lab for crypto strategies. Build trading rules, backtest them on historical prices and paper trade on your own computer. | 366 | — | Python | 论文研究 | 虚拟货币 | 论文研究 |
| [TalyxTerminal/TalyxTerminal](https://github.com/TalyxTerminal/TalyxTerminal) | A local, open financial terminal: charts, quant research and an AI agent, built from modules. Build limitless. Join our Discord: https://discord.gg/7GZ87RJ8CU | 354 | — | Python | Agent | 虚拟货币 | Agent |
| [stlavcd/qanat](https://github.com/stlavcd/qanat) | A data platform for investment research. Ingests financial data sources and computes point-in-time financial metrics for valuation and screening. Delivered as an MCP server. | 343 | — | Python | 论文研究 | 未明确（需查文档） | 论文研究 |
| [11charts/11charts-app](https://github.com/11charts/11charts-app) | Free order flow terminal for crypto. Footprints, delta clusters, CVD, TPO, DOM, tick replay. Windows and macOS. | 332 | — |  | 工具 | 虚拟货币、期货 | 看板、数据源 |
| [DresdenGman/EPSILON-trading-simulator](https://github.com/DresdenGman/EPSILON-trading-simulator) | Open-source quantitative decision lab: test market assumptions, preserve negative results, and reproduce evidence. | 330 | — | TypeScript | 论文研究 | 未明确（需查文档） | 论文研究 |
| [keptaduona/wickline](https://github.com/keptaduona/wickline) | Free, open-source charting app: live crypto, stocks, forex and futures on any timeframe, 100 indicators, option chains, JavaScript strategies with backtesting, community scripts. Windows, macOS and Linux. | 327 | — | JavaScript | 交易框架 | 虚拟货币、期货 | 回测：明确提及 |
| [linsumaxwl/3.0-Financial-Ai-Systems](https://github.com/linsumaxwl/3.0-Financial-Ai-Systems) | Machine learning and optimization models designed to enhance financial system stability through portfolio optimization, risk forecasting, and network-based financial risk analysis. | 284 | — | HTML | 工具 | 未明确（需查文档） | 分析/策略工具 |
| [Linus-Ma/CryptoPerpML](https://github.com/Linus-Ma/CryptoPerpML) | Deep learning CTA system for cryptocurrency perpetual futures. Quantitative research and systematic trading with PyTorch, walk-forward validation, event-driven backtesting, portfolio risk controls and autonomous cloud paper trading. Includes an offline replay. | 249 | — | Python | 论文研究 | 虚拟货币、期货 | 论文研究 |
| [nekt0/free-trading-apis](https://github.com/nekt0/free-trading-apis) | OpenTape — 42 free trading API endpoints from 12 providers. Track forecasts for 20 crypto markets, backtest six spot strategies with adjustable risk and export bot prompts with MCP. | 247 | — | JavaScript | 交易框架 | 虚拟货币 | 回测：明确提及 |
| [mcncarl/yichen-research-skill](https://github.com/mcncarl/yichen-research-skill) | 调研 Skill：去小红书、抖音等 16 个平台找真实评论，做竞品分析、选题和舆情。Open-source research Skill for Claude Code and Codex. Give it a topic, brand, company or account. It finds real posts and comments on 16 social platforms, looks up market data such as prices and financial reports, and writes a report that links to the original posts. Free sources first, paid data optional. | 243 | — | Python | Agent | 未明确（需查文档） | Agent |
| [SYNCBLUEBEST/wealth-lab-8-pro](https://github.com/SYNCBLUEBEST/wealth-lab-8-pro) | Wealth Lab 8 Pro for Windows 10/11. Backtests trading strategies on historical stock, forex and crypto data, then refines rules and ranks results before moving a system to live paper trading. | 224 | — | Rust | 论文研究 | 虚拟货币 | 论文研究 |
| [Ramesh1Bafna/quant-trading-bot](https://github.com/Ramesh1Bafna/quant-trading-bot) | Automate your buy/sell orders and backtest strategies with Quant Trading Bot. | 223 | — | HTML | 交易框架 | 未明确（需查文档） | 回测：明确提及 |
| [nazribenla/jastxmarket](https://github.com/nazribenla/jastxmarket) | JASTX Market - AI-native quantitative trading system by NOKI Research Group. Project Home: https://jastx.com \| Trading Portal: https://www.jastxmarket.com/ \|Born from the Core DNA of TradingView. Pioneering the AI Era of Global Quantitative Trading. | 218 | — | TypeScript | Agent | 未明确（需查文档） | Agent |
| [seleniumdbt/hyperliquid-trading-bot](https://github.com/seleniumdbt/hyperliquid-trading-bot) | Hyperliquid L1 Perps Vault & Whale Copy-Trader Automated Crypto Trading Bot, Sniper & Copytrade Suite (v2.5.4 Windows 10/11 x64) — Full Pro Crack, Zero-Latency RPC & CLI 2026. | 213 | — | Rust | 工具 | 虚拟货币 | 分析/策略工具 |
| [DegenSugarBoo/OpenBook](https://github.com/DegenSugarBoo/OpenBook) | Real-time Crypto Futures depth heatmap in Rust (egui/eframe) with live order flow and trade tape. | 212 | — | Rust | 工具 | 虚拟货币、期货 | 分析/策略工具 |
| [kay-ou/ptradeAPI](https://github.com/kay-ou/ptradeAPI) | PTrade is a full‑featured quantitative trading platform for developing, backtesting and executing strategies across stocks, convertible bonds, futures, ETFs, and options. This project provides API wrappers and documentation to help developers access PTrade efficiently. For local prototyping or offline testing, see my open‑source project SimTradeLab | 212 | — | Python | 交易框架 | 期货 | 回测：明确提及 |
| [bharinosha/stock-research](https://github.com/bharinosha/stock-research) | stock research — open-source AI agent skills for stock analysis, options research and financial research. | 206 | — | Python | Agent | 美股 | Agent |
| [AlphaPilotHQ/apilot](https://github.com/AlphaPilotHQ/apilot) | Open-source quant trading engine with free financial data for crypto, US and China stocks, from research to live trading. 免费金融数据，开源量化引擎，从研究到实盘。 | 205 | — | Python | 论文研究 | A股、虚拟货币、因子 | 论文研究 |
| [Opselon/NexusTradingForexBot](https://github.com/Opselon/NexusTradingForexBot) | 👑 Enterprise-grade, high-frequency quantitative scalp trading engine for XAUUSD (Gold). Driven by PyTorch (TCN + Self-Attention), Smart Money Concepts (SMC/ICT) , Win32 C++ MT5 IPC bindings, and a real-time FastAPI Canvas Web Dashboard. | 204 | — | Python | 交易框架 | 未明确（需查文档） | 回测：需查文档 |
| [yyexee/stocks-agent](https://github.com/yyexee/stocks-agent) | stocks agent — a benchmark and leaderboard for LLM trading agents on US stocks, with news replayed by the minute it was published. | 200 | — | Python | Agent | 美股 | Agent |


> 论文代码按“论文自带链接 → Papers with Code → ResearchCode → arXiv 页面 → GitHub”依次匹配；低可信标题匹配仍需人工复核。本仓库只做研究信息整理，不构成投资建议。

