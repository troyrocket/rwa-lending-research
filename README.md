# RWA Lending 发展现状与实现机制研究

> 核心问题:RWA(真实世界资产)如何上链作为抵押品?协议方如何处理"快市场 + 慢资产"的清算矛盾?
> 整理时间:2026-06-14

---

## 引言

DeFi 借贷 + RWA(真实世界资产)是 2025-2026 年最热的细分,但同时也是技术上最难的细分。难在哪里?**底层矛盾极尖锐:**

- **DeFi 借贷**:秒级清算、自动化、连续做市
- **RWA**:T+1 估值、60-180 天赎回周期、法律强制执行流程数月

这是个**"快市场遇到慢资产"**的根本性结构性矛盾。当 BTC 跌 30% 时,Aave 几分钟内清算瀑布;当 BlackRock BUIDL 想要赎回时,需要 T+1 到下一个 NAV strike,跨链桥 + Securitize portal + 银行转账,**最快也要数小时,最慢数天**。

本文档系统梳理:
1. RWA Lending 整体规模和头部玩家
2. 三种主流架构(Maple、Centrifuge、Morpho)
3. Morpho 上的 RWA Curator 生态
4. **RWA 实时清算问题的本质 + 4 种解决方案**
5. RedStone Settle(2026 年最重要的 RWA 清算基础设施)
6. 对你的启示

---

# 一、RWA Lending 市场现状(2026 数据)

## 1.1 整体规模

| 指标 | 数据 | 出处 |
|---|---|---|
| 全部代币化资产(公链) | **$320 亿+**(2026-05) | RWA.xyz |
| 代币化美债 | **$128-150 亿** | RWA.xyz |
| 链上私人信贷(活跃) | **$189 亿+** | RWA.xyz |
| 非稳定币 RWA 总规模 | **$264-290 亿**(2026 Q1) | RWA.xyz |

## 1.2 三大代币化美债玩家

| 玩家 | AUM | 部署链 |
|---|---|---|
| **BlackRock BUIDL** | **$25.2 亿**(2026-03) | Ethereum、Aptos、Arbitrum、Avalanche、Optimism、Polygon |
| **Franklin Templeton BENJI** | ~$10-15 亿 | 多链 |
| **Ondo OUSG / USDY** | ~$27.5 亿(分布资产) | 多链 |

→ 出处:[BlackRock BUIDL Deep Dive](https://eco.com/support/en/articles/15254013-buidl-deep-dive-2026)、[Tokenized Treasuries Hit $15B](https://intellectia.ai/blog/tokenized-treasuries-2026-blackrock-buidl)

## 1.3 RWA Lending 头部协议

| 协议 | TVL | 定位 |
|---|---|---|
| **Maple Finance** | **~$21 亿** | 机构信贷,半许可池 |
| **Ondo Finance** | **~$37 亿**(分布) | 代币化美债 + USDY 稳定币 |
| **Centrifuge** | ~$5-10 亿 | 结构化信用、供应链金融 |
| **Goldfinch** | 萎缩中(17.6% → 2.5% 份额) | 新兴市场无担保贷款 |
| **Morpho RWA Vaults**(Gauntlet 等策展) | **~$12 亿+** | 通用基础设施 + 第三方策展 |

→ 出处:[VaaSBlock RWA Private Credit 2026](https://www.vaasblock.com/news/rwa-private-credit-onchain-maple-goldfinch-centrifuge-2026/)

---

# 二、三种主流 RWA Lending 架构

不同协议处理"上链 + 借贷 + 清算"用了完全不同的工程哲学。

## 2.1 架构一:Maple 模式(信用池 + Pool Delegate)

**核心机制:**
- 机构出资人(借款方)向 Maple 提交申请
- Pool Delegate(类似传统信贷经理)审批 + 设定条款
- LP 给池子注资,LP 收益 = 借款利息 - Delegate 抽成 - 协议费
- **抵押率灵活**:可以是过抵押,也可以是无担保信用贷

**清算逻辑:**
- 默认事件触发 → Pool Delegate 启动法律追偿
- LP 承担最终损失(类似传统私募信贷基金 LP)
- **没有"链上自动清算"** — 整个过程是离线法律驱动

**代表用例:** 给加密做市商(Wintermute 之类)、矿企信贷

## 2.2 架构二:Centrifuge 模式(资产支持证券 ABS 链上化)

**核心机制:**
- 资产发起方(originator)把贸易应收、房产、供应链资产打包
- 在 Centrifuge 上发行 **NFT 表示具体资产**
- 多个 NFT 组成 Pool,分级为 **Senior tranche + Junior tranche**(类似 ABS / CDO)
- LP 选择投 Senior(低风险低收益)或 Junior(高风险高收益)

**清算逻辑:**
- 每个 NFT 有独立的法律实体和 SPV
- 违约时,SPV 启动法律追偿
- Junior tranche 先吸收损失
- **本质是把传统 ABS 的"风险分层" + "SPV 隔离"上链化**

**代表用例:** New Silver(房地产桥贷)、ConsolFreight(供应链)

## 2.3 架构三:Morpho 模式(策展人 + 隔离市场)

**核心机制:**
- Morpho Blue 提供**"无许可隔离市场"基础设施**
- 第三方 **Curator(策展人)**创建特定 RWA 市场
- Curator 决定:接受什么抵押品、风险参数、清算阈值、KYC 要求
- LP 把钱存进 Curator 的 vault
- Curator 拿 5-20% 市场费作为管理费

**清算逻辑:**
- 因为 Morpho 是无许可基础设施,**清算逻辑由 Curator 决定**
- 大多数 Curator 仍然用"标准清算"(自动 + 折扣 + 清算人激励)
- 但**这对 RWA 抵押品行不通**(下面详述)

**代表用例:** Gauntlet(Apollo sACRED RWA 策略)、Steakhouse(Coinbase DeFi Lend)、Securitize(sToken)

→ 出处:[Morpho RWA Playbook 官方博客](https://morpho.org/blog/the-morpho-rwa-playbook-make-tokenized-rwas-productive-via-defi-lending/)

---

# 三、Morpho 上的 RWA Curator 生态(详细)

## 3.1 Gauntlet — 最大的 RWA 策展人

- **当前策展规模:$12 亿+** Morpho vault deposits
- 服务对象:**Apollo Diversified Credit、Ondo**
- 核心能力:量化风险参数优化
- **2026 年 4 月跟 Securitize 合作**,把 Apollo Diversified Credit(sACRED)上链
- 在 Polygon PoS 上运行**杠杆型 RWA 策略**

→ 出处:[Gauntlet Enhancing RWA Returns](https://www.gauntlet.xyz/resources/enhancing-rwa-returns-with-gauntlets-optimization-engine)

## 3.2 Steakhouse Financial — Coinbase 集成的策展人

- 策展 **Coinbase DeFi Lend 的 USDC 主 vault**
- 客户:Coinbase 上的散户(用 USDC 借贷)
- 公开发布过清算流程文档(在最近的市场波动中)
- 注重透明度和操作规范

## 3.3 Apollo Global Management — 直接进入 Morpho 生态

- **2026 年 2 月签署正式合作协议**
- Apollo 获得 **48 个月内最多 9000 万 MORPHO 代币**的权益
- 推出**机构信贷 vault**,直接服务 onchain RWA 客户
- 跟 Securitize + Gauntlet 三方合作上线 sACRED

→ 出处:[CoinDesk: Apollo + Morpho Token Deal](https://www.coindesk.com/business/2026/02/15/wall-street-giant-apollo-deepens-crypto-push-with-morpho-token-deal)

## 3.4 Securitize sToken — 把 RWA 代币化 + 上链借贷的桥

- Securitize 把传统资产代币化(BlackRock BUIDL、Apollo ACRED 等都是它做的)
- sToken vault 技术:让代币化 RWA 直接成为 Morpho 上的合格抵押品
- 处理:KYC、法律合规、传统券商接口、链上凭证发行

## 3.5 BlackRock — 间接参与

- BlackRock BUIDL ($25 亿+ AUM)已经在 Morpho 生态间接流转
- BlackRock 还把代币化基金跟 **Uniswap 的交易 rails** 集成
- 跟 Apollo 形成 **"代币化资产 + DeFi 借贷"双巨头格局**

→ 出处:[Blockonomi: RWA Goes Mainstream](https://blockonomi.com/rwa-goes-mainstream-blackrock-and-apollo-plug-billions-into-uniswap-and-morpho-protocols)

## 3.6 KYC + 受限 vault 设计

为了让传统机构敢用 Morpho 上的 RWA vault,Curator 普遍采用:
- **KYC-gated access**(只有通过 KYC 的钱包能存款 / 借款)
- **司法管辖区限制**(美国、欧盟、亚洲分别有不同 vault)
- **监管报告**(每月给参与者出 NAV 报告)
- **核心机制:** vault 合约代码不变,**只在 access 层加权限控制**

→ 出处:[RWA.xyz Allocation Vaults Primer](https://rwa.xyz/blog/allocation-vaults-primer-for-institutional-asset-managers)

---

# 四、RWA 实时清算的"不可能三角"

这是 RWA Lending 最核心的工程难题。

## 4.1 问题陈述

```
DeFi 借贷的世界:
  ├─ 抵押品估值:秒级更新(oracle)
  ├─ 清算触发:LTV 越线立刻触发
  ├─ 清算执行:几秒内完成,清算人抢拍
  └─ 资金回流:几分钟内到 LP

RWA 资产的世界:
  ├─ 估值更新:T+1 / T+7 NAV(BUIDL 每日,Apollo Credit 每周)
  ├─ 赎回流程:60-180 天(机构基金的 redemption notice)
  ├─ 法律执行:违约后法律追偿数月到数年
  └─ 资金回流:跨境结算、银行转账、Securitize portal

冲突核心:
  快市场要求"立刻平仓",慢资产没法立刻平仓
```

→ 出处:[ChainCatcher: When slow assets meet fast markets](https://www.chaincatcher.com/en/article/2203244)

## 4.2 为什么传统 DeFi 清算机制不适用?

**Aave 标准清算流程(BTC 抵押):**
1. Oracle 报价 BTC 跌 30%
2. 用户头寸 LTV 越线
3. 清算人抢拍,5% 折扣买走 BTC
4. 几分钟内,LP 拿回美元

**同样流程套到 RWA(BUIDL 抵押):**
1. ❌ Oracle 报价?BUIDL 每天 NAV strike,无法秒级估值
2. ❌ LTV 越线?可能 24 小时后才知道
3. ❌ 清算人抢拍?BUIDL 谁愿意买?买了之后 60 天才能赎回
4. ❌ LP 拿回美元?要等几个月

**结果:** 整个机制崩塌,Aave 上**几乎没有 BUIDL 类资产作为可借贷抵押品**。

## 4.3 业界共识:这是 DeFi RWA 最大的瓶颈

> "When liquidation mechanisms activate for RWA collateral, the seized collateral becomes worthless and illiquid, leaving lending protocols with unrecoverable bad debts. Tying illiquid assets to hyper-liquid markets does not make them safer; it makes them more dangerous."
>
> — 行业共识(综合多篇分析)

把 illiquid 资产连接到 hyper-liquid 借贷市场,**不是变安全,是变更危险**。一旦清算被触发,协议方拿到的是法律上属于自己但没法变现的资产。

---

# 五、RWA 清算问题的 4 种解决方案

业界目前在尝试 4 种不同的解决路径,各有 trade-off。

## 5.1 方案一:**RedStone Settle**(拍卖 + Solver,2026 主流方案)

这是 2026 年最重要的 RWA 清算基础设施。**关键创新:把"链上瞬时清算"和"链下慢赎回"用 Solver 拍卖机制衔接起来。**

### 工作原理

```
RWA 借款人头寸 LTV 越线触发清算
   ↓
RedStone Settle 启动链上拍卖
   ↓
Solver 池子的报价(各家 Solver 实时竞价)
   ↓
最高 bid 的 Solver 接走头寸
   ├─ 即刻支付 USDC 给协议 → 协议方拿到现金,LP 安心
   └─ Solver 承担 60-180 天的慢赎回风险
   ↓
60-180 天后 Solver 通过传统流程赎回 → 兑现利差
```

### Solver 类型

不同的 Solver 用不同方式 fund 拍卖出价:
- **流动 Restaking 资金池**(用 LRT 作担保)
- **稳定币按需铸造**(打白条 + 后续偿还)
- **机构 OTC desk**(用自有资产负债表吸收)
- **专属结算 vault**(基金式集合资金)

### 关键机制细节

- 每个 Solver 必须 **KYC 验证 + 白名单**,针对每种 RWA token 单独审批
- 合规在结算层强制执行,不是事后审计
- **基于 RedStone Atom 架构**(2025 年 7 月推出)
- **拍卖执行 < 300 毫秒**

### 解决的市场规模

RedStone 估算**释放 $300 亿** 此前因清算不可行而被排除在 DeFi 之外的 RWA 抵押品。

→ 出处:[RedStone Settle 官方博客](https://blog.redstone.finance/2026/04/28/redstone-settle-bringing-instant-settlement-to-real-world-assets-liquidations/)、[Cointelegraph 报道](https://cointelegraph.com/news/redstone-settlement-layer-rwa-liquidity-gap-defi-lending)、[Crypto Briefing 报道](https://cryptobriefing.com/tokenized-assets-collateral-defi/)

## 5.2 方案二:**MakerDAO Tell-and-Cure 机制**

- 不做即时拍卖
- Oracle 检测到抵押品价值不足时:
  - **Freeze** 抵押品计算价值(暂停继续下跌的影响)
  - **Tell**(告诉)借款人:你需要补救
  - 给 **Grace period**(缓冲期,通常数天到数周)
  - 借款人在缓冲期内可以追加抵押或还款
  - 缓冲期满仍未补救才启动正式清算流程

**适合:** 大型 RWA 借款方(机构),有时间反应
**不适合:** 散户 / 短期借贷

## 5.3 方案三:**深度过抵押 + 缓冲区**

- 不解决慢赎回问题,**用"超额抵押"硬扛**
- RWA 借款 LTV 设得很低(20-40%,而不是 BTC 抵押的 60-75%)
- 留出 60% 的"价值缓冲",**即使资产真的需要 180 天才能赎回,也不会瞬间穿仓**
- 协议方在等待赎回期间也愿意持有

**代表协议:** Maple 早期、Centrifuge Senior tranche

**问题:** 资本效率极低,机构借款人觉得 LTV 太低不划算

## 5.4 方案四:**受限赎回窗口 + Solver 兜底**

- 接受"清算不能即时" 这个事实
- 设定**每月 / 每季度的清算窗口**
- 窗口期间集中处理违约
- 用基金式 Solver(机构集合资金)兜底

**代表:** 某些 Centrifuge Pool、传统 ABS 结构

---

# 六、四种方案的对比

| 维度 | RedStone Settle | MakerDAO Tell-and-Cure | 深度过抵押 | 受限窗口 + Solver |
|---|---|---|---|---|
| 清算时效 | **<300ms 拍卖** | 数天 grace period | 不清算(靠缓冲) | 月/季度窗口 |
| 谁吸收慢赎回风险 | **专业 Solver** | 借款人(自救) | LP(持有到期) | Solver 基金 |
| LP 流动性 | 即时拿回现金 | 资金锁定 grace 期 | 资金长期锁定 | 窗口期外锁定 |
| 资本效率 | 高 | 中 | 极低 | 中 |
| 适合资产 | 中等流动性 RWA(代币化基金) | 大额机构借款 | 长期持有型 | 私募信贷 / 应收账款 |
| 已落地? | ✅ 2026 年 4 月发布 | ✅ MakerDAO 多年在用 | ✅ Maple、Centrifuge | ✅ 部分 Centrifuge Pool |
| 行业判断 | **最有希望成为标准** | 服务特定 niche | 资本效率瓶颈 | 服务特定 niche |

**核心判断:RedStone Settle 模式(Solver-based instant settlement)有最大潜力成为 RWA 借贷的标准清算层。** 因为它**保留了 DeFi 即时性的体验,同时把慢赎回风险打包给专业 Solver**,符合传统金融的"专业化分工"逻辑。

---

# 七、给你(OpenFi)的启示

## 启示 1:**RWA Lending 真正的护城河在"清算层",不在"借贷层"**

- 借贷层已经被 Morpho、Aave 占据
- 资产代币化层被 Securitize、Backed、Ondo 占据
- **清算 / 结算层目前是 RedStone Settle 一家初创占据**
- **如果你做 RWA 借贷,真正的差异化机会在清算 / 结算 / Solver 层**

## 启示 2:**Curator 模式给了小团队进入 RWA 借贷的入口**

- 不用做协议,做 Curator
- Gauntlet 服务美元大客户(Apollo、Ondo)
- **你可以服务亚洲中型客户**:
  - 中概股 token 化(BABA、PDD、JD)抵押借贷
  - 港股 token 化(腾讯、美团)
  - 亚洲 RWA(矿场未来 hashrate、商品仓单)
- 用 Morpho 基础设施 + 你自己的 Curator 业务

## 启示 3:**清算问题给你创业的 4 个机会**

| 机会 | 路径 |
|---|---|
| **亚洲 Solver 业务** | 跟 RedStone Settle 合作,做亚洲 RWA 拍卖的 Solver(类似套利者) |
| **特定垂直清算工具** | 针对中概股 / 港股 / 日股的清算逻辑,做工具卖给 Curator |
| **受限赎回 RWA 借贷** | 接受清算慢的现实,做 month-windows 的低成本借贷,服务亚洲机构 |
| **RWA 借贷的合规 + 报告 SaaS** | 给所有做 RWA 借贷的 Curator 提供合规 + 报告工具 |

## 启示 4:**你之前的"BTC 非清算借贷"想法可以借鉴 RWA 行业经验**

RWA 行业已经在处理"慢资产清算"这个问题 4 年了,有现成方案:
- **拍卖式 Solver** 可以借鉴(RedStone Settle 模式)
- **Tell-and-Cure 缓冲期**可以借鉴(适合上市公司,给 IR 团队反应时间)
- **过抵押缓冲**可以借鉴(降低清算触发频率)

**你的产品可以做混合机制:** 平时用 Tell-and-Cure(给上市公司 24 小时 grace period 应对舆论),极端情况用 Solver 拍卖(快速兑现)。

## 启示 5:**RWA 借贷会是 2026-2028 最大的机构资金入场赛道**

- Apollo、BlackRock 已经全面进入
- TVL 从 2025 年初的几十亿涨到 2026 年的几百亿
- **预期 2028 年代币化 RWA 总规模 $1-3 万亿**
- **早期上车的策展人 / Solver / 工具方,5 年后会是赢家**

---

# 八、3 句话总结

1. **RWA Lending 的核心矛盾是"快市场 + 慢资产"** — DeFi 秒级清算 vs RWA 60-180 天赎回。

2. **2026 年最重要的 RWA 创新是 RedStone Settle** — Solver 拍卖机制把链上即时清算和链下慢赎回衔接起来,300ms 内拍卖完成,Solver 承担慢赎回风险。

3. **Morpho 已经成为 RWA 借贷的事实基础设施层** — Gauntlet 策展 $12 亿+,Apollo / BlackRock 直接进入。**真正的差异化机会在清算 / 结算 / Solver 层,以及亚洲细分 Curator 业务**,不在再造借贷协议本身。

---

# 出处汇总

## Morpho RWA 生态
- [Morpho RWA Playbook 官方博客](https://morpho.org/blog/the-morpho-rwa-playbook-make-tokenized-rwas-productive-via-defi-lending/)
- [The Morpho Effect: February 2026](https://morpho.org/blog/the-morpho-effect-february-2026/)
- [Markets Media: Tokenized Apollo Credit Fund](https://www.marketsmedia.com/tokenized-apollo-credit-fund-used-for-levered-rwa-strategy/)
- [CoinDesk: Apollo + Morpho Token Deal](https://www.coindesk.com/business/2026/02/15/wall-street-giant-apollo-deepens-crypto-push-with-morpho-token-deal)
- [Sentora: BlackRock and Apollo Using DeFi Rails](https://medium.com/sentora/beyond-tokenization-how-blackrock-and-apollo-are-utilizing-defi-rails-5fa34cfd2903)
- [Blockonomi: RWA Goes Mainstream](https://blockonomi.com/rwa-goes-mainstream-blackrock-and-apollo-plug-billions-into-uniswap-and-morpho-protocols)
- [Gauntlet RWA Optimization](https://www.gauntlet.xyz/resources/enhancing-rwa-returns-with-gauntlets-optimization-engine)
- [RWA.xyz Allocation Vaults Primer](https://rwa.xyz/blog/allocation-vaults-primer-for-institutional-asset-managers)

## RWA 清算问题
- [ChainCatcher: Slow Assets Meet Fast Markets](https://www.chaincatcher.com/en/article/2203244)
- [Cointelegraph: RedStone Settlement Layer](https://cointelegraph.com/news/redstone-settlement-layer-rwa-liquidity-gap-defi-lending)
- [RedStone Settle 官方博客](https://blog.redstone.finance/2026/04/28/redstone-settle-bringing-instant-settlement-to-real-world-assets-liquidations/)
- [Crypto Briefing: $30B RWA Collateral](https://cryptobriefing.com/tokenized-assets-collateral-defi/)
- [Crowdfund Insider: Figure Forge](https://www.crowdfundinsider.com/2026/03/267959-figure-launches-figure-forge-to-transform-illiquid-loans-into-tradable-defi-collateral/)

## RWA 头部协议
- [VaaSBlock: RWA Private Credit 2026](https://www.vaasblock.com/news/rwa-private-credit-onchain-maple-goldfinch-centrifuge-2026/)
- [Bitcoin Foundation: Top RWA Projects 2026](https://bitcoinfoundation.org/news/defi/top-rwa-crypto-projects-2026-ondo-maple-centrifuge/)
- [Fensory: Maple vs Goldfinch](https://fensory.com/insights/compare/maple-vs-goldfinch)
- [Fensory: Private Credit Analysis](https://fensory.com/intelligence/rwa/private-credit-rwa-tokenization-analysis-february-2026)

## 代币化美债
- [BlackRock BUIDL Guide 2026](https://www.altrady.com/blog/cryptocurrency/blackrock-buidl-tokenized-treasury-2026)
- [Gate Blog: RWA Three Giants](https://miniapp.gate.com/blog/102069/rwa-market-triopoly-blackrock-buidl-ondo-franklin-templeton-tokenized-us-treasury-market-real-world-assets-rwa-competition-onchain-treasuries-institutional-adoption-analysis)
- [CoinDesk: BlackRock Tokenization Push](https://www.coindesk.com/business/2026/05/09/blackrock-deepens-tokenization-push-with-new-onchain-fund-offerings)

## 学术与综合
- [arxiv: SoK of RWA Tokenization](https://arxiv.org/html/2604.06608v1)
- [Statemind: Fixed-Rate Lending Design Review](https://statemind.io/blog/fixed-rate-design)
