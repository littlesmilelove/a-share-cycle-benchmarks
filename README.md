# 周期刻度 · A 股国资大宗商品周期股公开基准数据（每日收盘自动更新）

> **官网**：https://cycle.roam-star.com ｜ **最新有效交易日**：`2026-12-23` ｜ **RSS**：https://cycle.roam-star.com/rss.xml ｜ **AI 索引**：https://cycle.roam-star.com/llms.txt
>
> 据周期刻度（https://cycle.roam-star.com）截至 `2026-12-23` 公开财报与行情结构化统计：当前覆盖 **53 家** A 股国资大宗商品周期股，28 项公开财报与治理排雷结果为 **绿灯 3 家 / 黄灯 32 家 / 橙灯 15 家 / 红灯 3 家**；其中 **25 家** PB 处于近 5 年 10% 以下历史低位。

## 项目定位

「周期刻度」定位为**上市公司公开财报结构化解析与历史数据研究工具**，聚焦 A 股国资大宗商品周期股（化工、民爆、小金属、新能源材料、农化、农垦、贵金属/黑色/铜、稀土、农牧 9 大赛道），基于交易所公开财报、法定公告与历史行情数据提供：

- 每个交易日盘后自动刷新的 **3–8 年股价分位、PB 历史分位、商品价格周期分位与盈亏平衡价回归**；
- 完整开源的 **[28 项 A 股周期股财报与治理排雷方法论](./METHODOLOGY_28_CHECKS.md)**；
- 覆盖全池的公开基准快照 **[data/public_snapshot.csv](./data/public_snapshot.csv)**（纯免费公开刻度，不含任何付费正文）。

## 一、9 篇永久免费全文标杆研报（各赛道 1 篇开放完整 7 节）

| 代码 | 公司 | 赛道 | 公司分型 | 28 项排雷灯号 | 一句话定位 | 免费全文直链 |
| --- | --- | --- | --- | --- | --- | --- |
| 000762 | 西藏矿业 | 新能源材料 | 资源约束周期型 | 黄灯（一般关注） | 西藏矿业是央企控股的盐湖锂钾与罗布莎铬铁矿双资源平台，2025A铬铁矿以1.88亿元收入、53.3%占比和40.5%毛利率托底，锂精矿与碳酸锂贡献弹性；公司无大规模贸易业务，核心主业收入占比99.3%，利润真实来源是自产铬矿与盐湖锂钾放量。 | [免费全文](https://cycle.roam-star.com/report/000762) |
| 002100 | 天康生物 | 农牧 | 产能过剩周期型 | 橙灯（重点关注） | 天康生物是新疆兵团国资控股的农牧全产业链平台，2025A营收169.81亿元中饲料占30.6%、生猪养殖产业链占33.7%、玉米收储与蛋白油脂合计占26.6%，但真正稳定的利润来自收入占比仅5.13%的兽药板块所贡献的5.11亿元毛利；玉米收储属外购贸易需剥离，生猪养殖是估值与盈亏的主波动源。 | [免费全文](https://cycle.roam-star.com/report/002100) |
| 002155 | 湖南黄金 | 贵金属/黑色/铜 | 资源约束周期型 | 橙灯（重点关注） | 湖南黄金是省级国资控股的黄金与锑双资源矿企，利润的真实来源是自产金 3,431 千克与自产锑 14,206 吨的高毛利矿段，而非占营收 93.67%、毛利率仅 3.42% 的外购非标金冶炼收入；剥离 501.81 亿元营收中的加工贸易水分后，约 5.5% 的锑收入贡献约 45% 的毛利。 | [免费全文](https://cycle.roam-star.com/report/002155) |
| 002408 | 齐翔腾达 | 化工 | 产能过剩周期型 | 橙灯（重点关注） | 依托山东齐鲁石化管道直供碳四原料的全球甲乙酮与顺酐龙头，核心靠碳四/碳三深加工制造赚取化工品加工价差（2025A分产品口径下化工制造毛利6.96亿元，占化工与贸易两大主营板块合计毛利8.84亿元的78.7%），外加占营收37.19%的低毛利国际化工贸易。 | [免费全文](https://cycle.roam-star.com/report/002408) |
| 600096 | 云天化 | 农化 | 资源约束周期型 | 黄灯（一般关注） | 云天化是国内磷肥与磷矿一体化龙头，利润几乎全部来自自有磷矿支撑的磷肥、尿素与复合肥制造：2025A磷肥收入154.79亿元、毛利率36.06%、毛利55.82亿元，是第一利润源；商品粮食与商贸化肥合计107.21亿元收入仅贡献1.23亿元毛利，属零毛利通道业务，研究口径须彻底剥离，聚焦矿肥自给与高股息现金流。 | [免费全文](https://cycle.roam-star.com/report/600096) |
| 600301 | 华锡有色 | 小金属 | 资源约束周期型 | 黄灯（一般关注） | 广西国资委旗下坐拥南丹大厂矿田（铜坑矿、高峰锡矿、佛子冲铅锌矿）的锡锑铟多金属矿山龙头，核心靠高品位自有矿山采选（锡、锑、锌、铟伴生）赚取低成本自有矿超额毛利，外加部分外购锡精矿冶炼加工。 | [免费全文](https://cycle.roam-star.com/report/600301) |
| 600392 | 盛和资源 | 稀土 | 资源约束周期型 | 黄灯（一般关注） | 盛和资源是以稀土冶炼分离与金属加工为主业、以海外稀土矿与锆钛重砂矿为资源支点的全球化资源平台，2025A营收149.91亿元中稀土产品占94.10%，利润主要由氧化镨钕等稀土产品价差决定，锆钛业务尚处培育期，外购精矿与转售成本计入营业成本而非独立利润中心。 | [免费全文](https://cycle.roam-star.com/report/600392) |
| 600737 | 中粮糖业 | 农垦 | 产能过剩周期型 | 黄灯（一般关注） | 央企中粮集团控股的食糖全链条平台，真实利润来自加工糖配额价差、自产糖成本与售价之差、番茄制品出口三条线，2025A营收265.11亿元中32.94%为毛利率仅1.41%的贸易糖通道业务，分析须先剥离该部分再看11%出头的综合毛利率与9.51亿元归母净利。 | [免费全文](https://cycle.roam-star.com/report/600737) |
| 603977 | 国泰集团 | 民爆 | 牌照事件驱动型 | 橙灯（重点关注） | 江西省国资委旗下唯一民爆生产企业（工业炸药许可产能18.8万吨/年、电子雷管2,727万发/年），靠专营牌照壁垒下的民爆器材产销与爆破工程一体化贡献77.1%毛利，兼具钽铌氧化物/固体火箭助推器等军工新材料与轨交信息化业务。 | [免费全文](https://cycle.roam-star.com/report/603977) |

## 二、PB 处于历史 10% 以下低位名单（共 25 家 · 截至 2026-12-23）

| 代码 | 公司 | 赛道 | 当前 PB | PB 历史分位 | 股价分位 | 周期状态 | 28 项排雷灯号 | 在线刻度 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 600075 | 新疆天业 | 化工 | 0.67x | 0.2% | 0.1% | 🔥 右侧共振 | 黄灯（一般关注） | [刻度](https://cycle.roam-star.com/stock/600075) / [研报](https://cycle.roam-star.com/report/600075) |
| 002408 | 齐翔腾达 | 化工 | 0.98x | 0.3% | 0.5% | 🟢 左侧潜伏 | 橙灯（重点关注） | [刻度](https://cycle.roam-star.com/stock/002408) / [研报](https://cycle.roam-star.com/report/002408) |
| 600195 | 中牧股份 | 农牧 | 1.00x | 0.3% | 0.4% | 🟢 左侧潜伏 | 黄灯（一般关注） | [刻度](https://cycle.roam-star.com/stock/600195) / [研报](https://cycle.roam-star.com/report/600195) |
| 002096 | 易普力 | 民爆 | 1.25x | 0.4% | 2.6% | 🟢 左侧潜伏 | 黄灯（一般关注） | [刻度](https://cycle.roam-star.com/stock/002096) / [研报](https://cycle.roam-star.com/report/002096) |
| 002237 | 恒邦股份 | 贵金属/黑色/铜 | 1.04x | 0.4% | 17.5% | 🟢 左侧潜伏 | 橙灯（重点关注） | [刻度](https://cycle.roam-star.com/stock/002237) / [研报](https://cycle.roam-star.com/report/002237) |
| 600328 | 中盐化工 | 化工 | 0.63x | 0.4% | 0.4% | 🟢 左侧潜伏 | 红灯（高危） | [刻度](https://cycle.roam-star.com/stock/600328) / [研报](https://cycle.roam-star.com/report/600328) |
| 600929 | 雪天盐业 | 化工 | 0.94x | 0.4% | 0.4% | 🟢 左侧潜伏 | 黄灯（一般关注） | [刻度](https://cycle.roam-star.com/stock/600929) / [研报](https://cycle.roam-star.com/report/600929) |
| 000707 | 双环科技 | 化工 | 0.81x | 0.5% | 0.9% | 🟢 左侧潜伏 | 黄灯（一般关注） | [刻度](https://cycle.roam-star.com/stock/000707) / [研报](https://cycle.roam-star.com/report/000707) |
| 603977 | 国泰集团 | 民爆 | 1.60x | 0.7% | 36.0% | 🟢 左侧潜伏 | 橙灯（重点关注） | [刻度](https://cycle.roam-star.com/stock/603977) / [研报](https://cycle.roam-star.com/report/603977) |
| 600961 | 株冶集团 | 小金属 | 2.67x | 0.8% | 82.5% | 🟢 左侧潜伏 | 橙灯（重点关注） | [刻度](https://cycle.roam-star.com/stock/600961) / [研报](https://cycle.roam-star.com/report/600961) |
| 000762 | 西藏矿业 | 新能源材料 | 2.89x | 0.9% | 1.7% | 🟢 左侧潜伏 | 黄灯（一般关注） | [刻度](https://cycle.roam-star.com/stock/000762) / [研报](https://cycle.roam-star.com/report/000762) |
| 603227 | 雪峰科技 | 民爆 | 1.29x | 1.2% | 15.8% | 🟢 左侧潜伏 | 黄灯（一般关注） | [刻度](https://cycle.roam-star.com/stock/603227) / [研报](https://cycle.roam-star.com/report/603227) |
| 600459 | 贵研铂业 | 小金属 | 1.32x | 1.2% | 46.1% | 🟢 左侧潜伏 | 橙灯（重点关注） | [刻度](https://cycle.roam-star.com/stock/600459) / [研报](https://cycle.roam-star.com/report/600459) |
| 600618 | 氯碱化工 | 化工 | 1.00x | 1.5% | 14.5% | 🟢 左侧潜伏 | 绿灯（正常） | [刻度](https://cycle.roam-star.com/stock/600618) / [研报](https://cycle.roam-star.com/report/600618) |
| 600456 | 宝钛股份 | 小金属 | 1.52x | 1.7% | 2.7% | 🟢 左侧潜伏 | 黄灯（一般关注） | [刻度](https://cycle.roam-star.com/stock/600456) / [研报](https://cycle.roam-star.com/report/600456) |
| 000655 | 金岭矿业 | 贵金属/黑色/铜 | 0.94x | 1.9% | 20.8% | 🟢 左侧潜伏 | 黄灯（一般关注） | [刻度](https://cycle.roam-star.com/stock/000655) / [研报](https://cycle.roam-star.com/report/000655) |
| 000758 | 中色股份 | 小金属 | 1.53x | 2.3% | 57.5% | 🟢 左侧潜伏 | 黄灯（一般关注） | [刻度](https://cycle.roam-star.com/stock/000758) / [研报](https://cycle.roam-star.com/report/000758) |
| 600866 | 星湖科技 | 农垦 | 0.90x | 3.2% | 10.5% | 🟢 左侧潜伏 | 橙灯（重点关注） | [刻度](https://cycle.roam-star.com/stock/600866) / [研报](https://cycle.roam-star.com/report/600866) |
| 002092 | 中泰化学 | 化工 | 0.43x | 3.8% | 3.9% | 🔥 右侧共振 | 黄灯（一般关注） | [刻度](https://cycle.roam-star.com/stock/002092) / [研报](https://cycle.roam-star.com/report/002092) |
| 000923 | 河钢资源 | 贵金属/黑色/铜 | 0.86x | 5.2% | 19.7% | 🟢 左侧潜伏 | 黄灯（一般关注） | [刻度](https://cycle.roam-star.com/stock/000923) / [研报](https://cycle.roam-star.com/report/000923) |
| 600230 | 沧州大化 | 化工 | 1.04x | 5.9% | 14.2% | 🟢 左侧潜伏 | 黄灯（一般关注） | [刻度](https://cycle.roam-star.com/stock/600230) / [研报](https://cycle.roam-star.com/report/600230) |
| 002312 | 川发龙蟒 | 农化 | 1.37x | 7.0% | 16.7% | 🟢 左侧潜伏 | 黄灯（一般关注） | [刻度](https://cycle.roam-star.com/stock/002312) / [研报](https://cycle.roam-star.com/report/002312) |
| 000928 | 中钢国际 | 贵金属/黑色/铜 | 0.90x | 7.1% | 38.6% | 🟢 左侧潜伏 | 黄灯（一般关注） | [刻度](https://cycle.roam-star.com/stock/000928) / [研报](https://cycle.roam-star.com/report/000928) |
| 002182 | 宝武镁业 | 小金属 | 1.97x | 8.1% | 10.0% | 🟢 左侧潜伏 | 橙灯（重点关注） | [刻度](https://cycle.roam-star.com/stock/002182) / [研报](https://cycle.roam-star.com/report/002182) |
| 688707 | 振华新材 | 新能源材料 | 1.19x | 9.7% | 5.4% | 🟢 左侧潜伏 | 黄灯（一般关注） | [刻度](https://cycle.roam-star.com/stock/688707) / [研报](https://cycle.roam-star.com/report/688707) |

## 三、独家跨赛道公开专题榜单（共 10 个）

| 专题名称 | 筛选口径摘要 | 当前命中标的数 | 在线链接 |
| --- | --- | --- | --- |
| PB历史低位 | PB分位低于10%的国资商品股 | 25 家 | [查看榜单](https://cycle.roam-star.com/topic/pb-bottom) |
| 破净周期股(PB<1) | 当前市净率低于1.0倍的国资商品股 | 10 家 | [查看榜单](https://cycle.roam-star.com/topic/pb-under-1) |
| 高股息低PB周期股 | 静态股息率≥3%且PB分位低于50%的标的 | 4 家 | [查看榜单](https://cycle.roam-star.com/topic/high-dividend-cycle) |
| 贸易剥离真实毛利率榜 | 低毛利贸易营收占比≥10%的还原对比 | 9 家 | [查看榜单](https://cycle.roam-star.com/topic/trade-stripped) |
| 高少数股东损益提示榜 | 少数股东损益占合并净利≥20%的权益分流提示 | 8 家 | [查看榜单](https://cycle.roam-star.com/topic/minority-interest) |
| 现金短债安全垫榜 | 现金/短债≥1.0倍的流动性稳健标的 | 28 家 | [查看榜单](https://cycle.roam-star.com/topic/cash-safe) |
| 28项排雷绿灯与低关注榜 | 0高危且关注项≤3项的国资周期股 | 8 家 | [查看榜单](https://cycle.roam-star.com/topic/green-light-28) |
| 商品与股价剪刀差榜 | 右侧共振或商品分位显著领先股价分位的标的 | 6 家 | [查看榜单](https://cycle.roam-star.com/topic/commodity-divergence) |
| 跌破盈亏平衡线 | 商品现价低于测算盈亏平衡价的标的 | 3 家 | [查看榜单](https://cycle.roam-star.com/topic/below-breakeven) |
| 重组与减值追踪 | 近90天重组、注入或重大减值事件 | 8 家 | [查看榜单](https://cycle.roam-star.com/topic/restructuring) |

## 四、全部 53 家核心国资周期股公开刻度总表（按 PB 分位升序）

| 代码 | 公司 | 赛道 | 公司分型 | 当前 PB | PB 分位 | 股价分位 | 关联商品(5年分位) | 有效盈亏平衡价 | 28 项排雷灯号 | 在线入口 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 600075 | 新疆天业 | 化工 | 产能过剩周期型 | 0.67x | 0.2% | 0.1% | PVC(29.4%) | — | 黄灯（一般关注）(高危0/关注6) | [刻度](https://cycle.roam-star.com/stock/600075) · [研报](https://cycle.roam-star.com/report/600075) |
| 002408 | 齐翔腾达 | 化工 | 产能过剩周期型 | 0.98x | 0.3% | 0.5% | 现货/合同 | — | 橙灯（重点关注）(高危0/关注7) | [刻度](https://cycle.roam-star.com/stock/002408) · [研报](https://cycle.roam-star.com/report/002408) |
| 600195 | 中牧股份 | 农牧 | 产能过剩周期型 | 1.00x | 0.3% | 0.4% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注4) | [刻度](https://cycle.roam-star.com/stock/600195) · [研报](https://cycle.roam-star.com/report/600195) |
| 002096 | 易普力 | 民爆 | 牌照事件驱动型 | 1.25x | 0.4% | 2.6% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注4) | [刻度](https://cycle.roam-star.com/stock/002096) · [研报](https://cycle.roam-star.com/report/002096) |
| 002237 | 恒邦股份 | 贵金属/黑色/铜 | 产能过剩周期型 | 1.04x | 0.4% | 17.5% | 沪金(78.7%) | — | 橙灯（重点关注）(高危0/关注9) | [刻度](https://cycle.roam-star.com/stock/002237) · [研报](https://cycle.roam-star.com/report/002237) |
| 600328 | 中盐化工 | 化工 | 产能过剩周期型 | 0.63x | 0.4% | 0.4% | 纯碱(7.4%) | 1,510 | 红灯（高危）(高危1/关注6) | [刻度](https://cycle.roam-star.com/stock/600328) · [研报](https://cycle.roam-star.com/report/600328) |
| 600929 | 雪天盐业 | 化工 | 产能过剩周期型 | 0.94x | 0.4% | 0.4% | 纯碱(7.4%) | 1,232 | 黄灯（一般关注）(高危0/关注4) | [刻度](https://cycle.roam-star.com/stock/600929) · [研报](https://cycle.roam-star.com/report/600929) |
| 000707 | 双环科技 | 化工 | 产能过剩周期型 | 0.81x | 0.5% | 0.9% | 纯碱(7.4%) | 1,437 | 黄灯（一般关注）(高危0/关注6) | [刻度](https://cycle.roam-star.com/stock/000707) · [研报](https://cycle.roam-star.com/report/000707) |
| 603977 | 国泰集团 | 民爆 | 牌照事件驱动型 | 1.60x | 0.7% | 36.0% | 现货/合同 | — | 橙灯（重点关注）(高危0/关注10) | [刻度](https://cycle.roam-star.com/stock/603977) · [研报](https://cycle.roam-star.com/report/603977) |
| 600961 | 株冶集团 | 小金属 | 产能过剩周期型 | 2.67x | 0.8% | 82.5% | 沪锌(60.8%) | — | 橙灯（重点关注）(高危0/关注7) | [刻度](https://cycle.roam-star.com/stock/600961) · [研报](https://cycle.roam-star.com/report/600961) |
| 000762 | 西藏矿业 | 新能源材料 | 资源约束周期型 | 2.89x | 0.9% | 1.7% | 碳酸锂(42.6%) | — | 黄灯（一般关注）(高危0/关注3) | [刻度](https://cycle.roam-star.com/stock/000762) · [研报](https://cycle.roam-star.com/report/000762) |
| 603227 | 雪峰科技 | 民爆 | 牌照事件驱动型 | 1.29x | 1.2% | 15.8% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注4) | [刻度](https://cycle.roam-star.com/stock/603227) · [研报](https://cycle.roam-star.com/report/603227) |
| 600459 | 贵研铂业 | 小金属 | 产能过剩周期型 | 1.32x | 1.2% | 46.1% | 国际铂金(70.7%) | — | 橙灯（重点关注）(高危0/关注9) | [刻度](https://cycle.roam-star.com/stock/600459) · [研报](https://cycle.roam-star.com/report/600459) |
| 600618 | 氯碱化工 | 化工 | 产能过剩周期型 | 1.00x | 1.5% | 14.5% | 烧碱(2.4%) | 1,148 | 绿灯（正常）(高危0/关注2) | [刻度](https://cycle.roam-star.com/stock/600618) · [研报](https://cycle.roam-star.com/report/600618) |
| 600456 | 宝钛股份 | 小金属 | 产能过剩周期型 | 1.52x | 1.7% | 2.7% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注4) | [刻度](https://cycle.roam-star.com/stock/600456) · [研报](https://cycle.roam-star.com/report/600456) |
| 000655 | 金岭矿业 | 贵金属/黑色/铜 | 资源约束周期型 | 0.94x | 1.9% | 20.8% | 铁矿石(0.6%) | — | 黄灯（一般关注）(高危0/关注6) | [刻度](https://cycle.roam-star.com/stock/000655) · [研报](https://cycle.roam-star.com/report/000655) |
| 000758 | 中色股份 | 小金属 | 资源约束周期型 | 1.53x | 2.3% | 57.5% | 沪锌(60.8%) | — | 黄灯（一般关注）(高危0/关注6) | [刻度](https://cycle.roam-star.com/stock/000758) · [研报](https://cycle.roam-star.com/report/000758) |
| 600866 | 星湖科技 | 农垦 | 产能过剩周期型 | 0.90x | 3.2% | 10.5% | 现货/合同 | — | 橙灯（重点关注）(高危0/关注9) | [刻度](https://cycle.roam-star.com/stock/600866) · [研报](https://cycle.roam-star.com/report/600866) |
| 002092 | 中泰化学 | 化工 | 产能过剩周期型 | 0.43x | 3.8% | 3.9% | PVC(29.4%) | — | 黄灯（一般关注）(高危0/关注6) | [刻度](https://cycle.roam-star.com/stock/002092) · [研报](https://cycle.roam-star.com/report/002092) |
| 000923 | 河钢资源 | 贵金属/黑色/铜 | 资源约束周期型 | 0.86x | 5.2% | 19.7% | 铁矿石(0.6%) | — | 黄灯（一般关注）(高危0/关注5) | [刻度](https://cycle.roam-star.com/stock/000923) · [研报](https://cycle.roam-star.com/report/000923) |
| 600230 | 沧州大化 | 化工 | 产能过剩周期型 | 1.04x | 5.9% | 14.2% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注4) | [刻度](https://cycle.roam-star.com/stock/600230) · [研报](https://cycle.roam-star.com/report/600230) |
| 002312 | 川发龙蟒 | 农化 | 资源约束周期型 | 1.37x | 7.0% | 16.7% | 磷酸一铵/磷肥(93.9%) | — | 黄灯（一般关注）(高危0/关注6) | [刻度](https://cycle.roam-star.com/stock/002312) · [研报](https://cycle.roam-star.com/report/002312) |
| 000928 | 中钢国际 | 贵金属/黑色/铜 | 牌照事件驱动型 | 0.90x | 7.1% | 38.6% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注5) | [刻度](https://cycle.roam-star.com/stock/000928) · [研报](https://cycle.roam-star.com/report/000928) |
| 002182 | 宝武镁业 | 小金属 | 产能过剩周期型 | 1.97x | 8.1% | 10.0% | 现货/合同 | — | 橙灯（重点关注）(高危0/关注7) | [刻度](https://cycle.roam-star.com/stock/002182) · [研报](https://cycle.roam-star.com/report/002182) |
| 688707 | 振华新材 | 新能源材料 | 产能过剩周期型 | 1.19x | 9.7% | 5.4% | 碳酸锂(42.6%) | — | 黄灯（一般关注）(高危0/关注5) | [刻度](https://cycle.roam-star.com/stock/688707) · [研报](https://cycle.roam-star.com/report/688707) |
| 600063 | 皖维高新 | 化工 | 产能过剩周期型 | 1.02x | 12.3% | 27.3% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注6) | [刻度](https://cycle.roam-star.com/stock/600063) · [研报](https://cycle.roam-star.com/report/600063) |
| 600392 | 盛和资源 | 稀土 | 资源约束周期型 | 1.98x | 16.3% | 53.4% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注5) | [刻度](https://cycle.roam-star.com/stock/600392) · [研报](https://cycle.roam-star.com/report/600392) |
| 002683 | 广东宏大 | 民爆 | 牌照事件驱动型 | 2.95x | 28.2% | 61.7% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注4) | [刻度](https://cycle.roam-star.com/stock/002683) · [研报](https://cycle.roam-star.com/report/002683) |
| 688779 | 五矿新能 | 新能源材料 | 产能过剩周期型 | 1.64x | 29.6% | 34.3% | 碳酸锂(42.6%) | — | 橙灯（重点关注）(高危0/关注8) | [刻度](https://cycle.roam-star.com/stock/688779) · [研报](https://cycle.roam-star.com/report/688779) |
| 688778 | 厦钨新能 | 新能源材料 | 产能过剩周期型 | 2.16x | 30.4% | 46.7% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注3) | [刻度](https://cycle.roam-star.com/stock/688778) · [研报](https://cycle.roam-star.com/report/688778) |
| 600876 | 凯盛新能 | 新能源材料 | 产能过剩周期型 | 1.87x | 30.7% | 0.2% | 现货/合同 | — | 橙灯（重点关注）(高危0/关注8) | [刻度](https://cycle.roam-star.com/stock/600876) · [研报](https://cycle.roam-star.com/report/600876) |
| 000893 | 亚钾国际 | 农化 | 资源约束周期型 | 1.97x | 32.8% | 69.8% | 氯化钾(49.0%) | — | 黄灯（一般关注）(高危0/关注6) | [刻度](https://cycle.roam-star.com/stock/000893) · [研报](https://cycle.roam-star.com/report/000893) |
| 002226 | 江南化工 | 民爆 | 牌照事件驱动型 | 1.46x | 34.5% | 76.8% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注4) | [刻度](https://cycle.roam-star.com/stock/002226) · [研报](https://cycle.roam-star.com/report/002226) |
| 000831 | 中国稀土 | 稀土 | 资源约束周期型 | 8.77x | 35.0% | 75.4% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注4) | [刻度](https://cycle.roam-star.com/stock/000831) · [研报](https://cycle.roam-star.com/report/000831) |
| 601069 | 西部黄金 | 贵金属/黑色/铜 | 资源约束周期型 | 3.35x | 37.2% | 81.2% | 沪金(78.7%) | — | 橙灯（重点关注）(高危0/关注7) | [刻度](https://cycle.roam-star.com/stock/601069) · [研报](https://cycle.roam-star.com/report/601069) |
| 600111 | 北方稀土 | 稀土 | 资源约束周期型 | 4.56x | 47.1% | 67.3% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注3) | [刻度](https://cycle.roam-star.com/stock/600111) · [研报](https://cycle.roam-star.com/report/600111) |
| 002258 | 利尔化学 | 农化 | 产能过剩周期型 | 1.34x | 47.7% | 60.2% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注3) | [刻度](https://cycle.roam-star.com/stock/002258) · [研报](https://cycle.roam-star.com/report/002258) |
| 600096 | 云天化 | 农化 | 资源约束周期型 | 1.93x | 52.9% | 75.4% | 磷酸一铵/磷肥(93.9%) | — | 黄灯（一般关注）(高危0/关注3) | [刻度](https://cycle.roam-star.com/stock/600096) · [研报](https://cycle.roam-star.com/report/600096) |
| 600714 | 金瑞矿业 | 小金属 | 资源约束周期型 | 4.33x | 55.4% | 61.2% | 现货/合同 | — | 红灯（高危）(高危1/关注5) | [刻度](https://cycle.roam-star.com/stock/600714) · [研报](https://cycle.roam-star.com/report/600714) |
| 000960 | 锡业股份 | 小金属 | 资源约束周期型 | 1.53x | 56.2% | 82.2% | 沪锡(84.0%) | 143,647 | 橙灯（重点关注）(高危0/关注7) | [刻度](https://cycle.roam-star.com/stock/000960) · [研报](https://cycle.roam-star.com/report/000960) |
| 600301 | 华锡有色 | 小金属 | 资源约束周期型 | 5.22x | 61.9% | 90.2% | 沪锡(84.0%) | 141,521 | 黄灯（一般关注）(高危0/关注4) | [刻度](https://cycle.roam-star.com/stock/600301) · [研报](https://cycle.roam-star.com/report/600301) |
| 002155 | 湖南黄金 | 贵金属/黑色/铜 | 资源约束周期型 | 3.10x | 64.1% | 79.1% | 沪金(78.7%) | 202 | 橙灯（重点关注）(高危0/关注7) | [刻度](https://cycle.roam-star.com/stock/002155) · [研报](https://cycle.roam-star.com/report/002155) |
| 601118 | 海南橡胶 | 农垦 | 资源约束周期型 | 2.54x | 65.8% | 64.5% | 橡胶(98.3%) | — | 橙灯（重点关注）(高危0/关注8) | [刻度](https://cycle.roam-star.com/stock/601118) · [研报](https://cycle.roam-star.com/report/601118) |
| 605006 | 山东玻纤 | 新能源材料 | 产能过剩周期型 | 2.06x | 66.4% | 82.3% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注4) | [刻度](https://cycle.roam-star.com/stock/605006) · [研报](https://cycle.roam-star.com/report/605006) |
| 600497 | 驰宏锌锗 | 小金属 | 资源约束周期型 | 1.85x | 68.2% | 82.6% | 沪锌(60.8%) | — | 绿灯（正常）(高危0/关注1) | [刻度](https://cycle.roam-star.com/stock/600497) · [研报](https://cycle.roam-star.com/report/600497) |
| 301526 | 国际复材 | 新能源材料 | 产能过剩周期型 | 6.36x | 71.9% | 74.5% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注4) | [刻度](https://cycle.roam-star.com/stock/301526) · [研报](https://cycle.roam-star.com/report/301526) |
| 600737 | 中粮糖业 | 农垦 | 产能过剩周期型 | 2.25x | 74.4% | 80.1% | 白糖(3.0%) | 4,960 | 黄灯（一般关注）(高危0/关注4) | [刻度](https://cycle.roam-star.com/stock/600737) · [研报](https://cycle.roam-star.com/report/600737) |
| 000962 | 东方钽业 | 小金属 | 产能过剩周期型 | 4.13x | 74.5% | 81.5% | 现货/合同 | — | 橙灯（重点关注）(高危0/关注8) | [刻度](https://cycle.roam-star.com/stock/000962) · [研报](https://cycle.roam-star.com/report/000962) |
| 601958 | 金钼股份 | 小金属 | 资源约束周期型 | 2.72x | 77.6% | 84.6% | 现货/合同 | — | 绿灯（正常）(高危0/关注1) | [刻度](https://cycle.roam-star.com/stock/601958) · [研报](https://cycle.roam-star.com/report/601958) |
| 002100 | 天康生物 | 农牧 | 产能过剩周期型 | 1.71x | 78.3% | 70.1% | 生猪(0.2%) | — | 橙灯（重点关注）(高危0/关注7) | [刻度](https://cycle.roam-star.com/stock/002100) · [研报](https://cycle.roam-star.com/report/002100) |
| 000657 | 中钨高新 | 小金属 | 资源约束周期型 | 6.40x | 80.2% | 82.4% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注4) | [刻度](https://cycle.roam-star.com/stock/000657) · [研报](https://cycle.roam-star.com/report/000657) |
| 002037 | 保利联合 | 民爆 | 牌照事件驱动型 | 3.56x | 89.8% | 20.0% | 现货/合同 | — | 红灯（高危）(高危1/关注7) | [刻度](https://cycle.roam-star.com/stock/002037) · [研报](https://cycle.roam-star.com/report/002037) |
| 002827 | 高争民爆 | 民爆 | 牌照事件驱动型 | 13.25x | 91.7% | 92.8% | 现货/合同 | — | 黄灯（一般关注）(高危0/关注4) | [刻度](https://cycle.roam-star.com/stock/002827) · [研报](https://cycle.roam-star.com/report/002827) |

## 合规与免责声明

本仓库由「周期刻度」（https://cycle.roam-star.com）自动同步生成，仅包含上市公司公开财报结构化解析与历史行情公开刻度数据，**不构成任何投资建议、目标价预测或收益承诺**。市场有风险，研究与决策请独立判断。
