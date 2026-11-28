# Longbridge Skills

Longbridge（长桥）开发者平台的技能包，共 13 个 skill：行情、基本面、新闻公告、期权窝轮、财报、量化、组合与交易等。
每个子目录是一个独立 skill，入口为 `SKILL.md`；`references/` 放参考资料，`scripts/` 放可执行脚本。

| Skill | 说明 |
|---|---|
| [`longbridge`](./longbridge/SKILL.md) | 总入口：Longbridge CLI/MCP 的安装与登录、数据源与市场路由、通用约定 |
| [`longbridge-market-data`](./longbridge-market-data/SKILL.md) | 实时行情、K 线、盘口与成交、日内资金流、市场温度、交易日历、ADR 溢价 |
| [`longbridge-fundamentals`](./longbridge-fundamentals/SKILL.md) | 三表与分部数据、分红、估值倍数、公司/高管档案、DCF 与价值筛选 |
| [`longbridge-content`](./longbridge-content/SKILL.md) | 新闻、监管公告、社区话题，以及 SEC 10-K/10-Q/8-K/Form 4 解读 |
| [`longbridge-derivatives`](./longbridge-derivatives/SKILL.md) | 期权链与报价、Greeks、隐含波动率、港股窝轮与牛熊证 |
| [`longbridge-earnings`](./longbridge-earnings/SKILL.md) | 财报前预览（指引/卖方预期/关注点）与财报后快评/完整研报 |
| [`longbridge-intel`](./longbridge-intel/SKILL.md) | 策略筛选、热度榜、异动与消息联动、指数成分、ETF 资金流、板块轮动 |
| [`longbridge-portfolio`](./longbridge-portfolio/SKILL.md) | 账户与持仓、盈亏与流水、下单/撤单/定投、组合诊断与再平衡、VaR |
| [`longbridge-quant`](./longbridge-quant/SKILL.md) | 配对交易与协整、波动率状态、多因子 IC/IR、相关性、回测与执行建模 |
| [`longbridge-research`](./longbridge-research/SKILL.md) | 机构评级与目标价、一致预期、股东与基金持仓、内部人交易、空头数据 |
| [`longbridge-technical`](./longbridge-technical/SKILL.md) | K 线形态、一目均衡、RSI/MACD/布林、谐波、艾略特、缠论、SMC、海龟 |
| [`longbridge-value-investing`](./longbridge-value-investing/SKILL.md) | 格雷厄姆 NCAV/净网与巴菲特护城河框架、批量筛选与安全边际 |
| [`longbridge-watchlist`](./longbridge-watchlist/SKILL.md) | 自选股分组管理、价格提醒、社区股票清单（sharelist） |

## 安装

把需要的目录复制进 DSH 的技能目录（`~/.dsh/skills/`，或项目级 skills 目录）即可被发现：

```bash
git clone git@github.com:lingsoneike/bridge.git
cp -r bridge/longbridge* ~/.dsh/skills/
```

## 说明

- 每个 skill 的 `SKILL.md` 头部有 `name` / `description`，DSH 依据它决定何时加载。
- 部分 skill 需要本机已登录 Longbridge CLI（或配置 App Key / Secret / Token）才能取到数据；
  凭据请留在本机环境变量或配置文件里，不要提交进仓库。
- 本仓库只包含技能说明与脚本，不含任何账户凭据。
