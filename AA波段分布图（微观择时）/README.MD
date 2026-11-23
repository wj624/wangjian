# AA波段分布图（微观择时）

> **Pine Script v6** · **主图叠加**指标 · **当前版本：v2.3（左侧抄底单模式）**
> 脚本声明：
> `indicator("Structural Leg Profiler + 异常量AVWAP (左侧抄底 v2.3)", "波段分布图v2.3", overlay=true, max_boxes_count=500, max_lines_count=500, max_labels_count=500)`

---

## 0. 给接手维护的 AI：30 秒速读

1. **本目录是多版本并存**，最新可运行版本是 `AA波段分布图（微观择时）_v2.3.pine`；无扩展名的 `AA波段分布图（微观择时）` 是 v1.0 原始基线，**只读、不要改、不要删**。
2. **任何改动都必须新建文件 + 版本号递增**，禁止原地覆盖旧版本（见 §二、§十一）。
3. 改完 Pine 必须过静态自检清单（见 §十一.2）；Pine 编辑器里能编译 ≠ 能在实时 bar 上跑通，本指标历史上 3 次事故全部发生在**运行期**（实时 tick、数组越界），不在编译期。
4. 已经踩过的坑集中在 §十、§十一.3，**动手前先读完这两节**，能省掉 80% 的返工。
5. 一句话描述现状：本指标是**单模式（左侧阶梯抄底）**主图作战台，右侧突破模式已在 v2.0 中**整链剥离**，不要试图恢复它（如需恢复，请基于 v1.0 另开分支版本）。

---

## 一、这个指标解决什么问题

它是一个**主图一体化「波段结构 + 筹码分布 + 交易计划」作战台**，把五件原本要来回切换的事合并在同一张主图上：

| 能力 | 作用 |
|---|---|
| ① ATR ZigZag 波段识别 | 自动把行情切成一条条「腿」（leg） |
| ② 分段成交量分布（Volume Profile） | 每完成一条腿，在该腿区间画出横向筹码柱 |
| ③ POC 控制点 | 标出该腿成交最密集的价格 |
| ④ 异常量气泡 + AVWAP | 以放量为锚点的动态资金成本线 |
| ⑤ 左侧阶梯交易计划引擎 | 自动给出止盈 / 两档入场 / 两档止损 + 盈亏比 + 胜率评级，输出到右下看板 |

**核心问题**：支撑阻力在哪、量能是否异常、现在该在哪一档挂单、这笔单子盈亏比多少——一个主图 + 一个看板全部给出。

> 📌 **与本仓库其他脚本的关系（v1.0 时期说明）**：`BBB/集合RSI及MFI云图的筹码分布` 是本脚本的**增强版**（在相同引擎之上追加 RSI / MFI 自适应云图模块）。两者共用同一套波段切分与 AVWAP 逻辑。**该增强版未随本目录 v2.x 同步演进，跨目录移植时注意两者的支撑/阻力池实现已不同。**

---

## 二、文件与版本（重要，维护前必读）

| 文件 | 版本 | 状态 | 说明 |
|---|---|---|---|
| `AA波段分布图（微观择时）` | v1.0 | 🧊 冻结基线 | 原始版本，含右侧突破模式；仅作历史对照，**不再维护** |
| `AA波段分布图（微观择时）_v2.3.pine` | **v2.3** | ✅ **当前维护版** | 单模式（左侧抄底）、支撑/阻力池重构、v2.1/v2.2/v2.3 三次运行期修复后的稳定版 |
| `README.MD` | — | 📖 本文档 | 每次发版必须同步更新 §九 版本变更记录与 §十 维护日志 |

**版本号规则**

- 只改注释、参数默认值、文案 → 补丁位 `v2.3 → v2.3.1`
- 改逻辑、改池子、改评分、修 BUG → 次版本 `v2.3 → v2.4`
- 结构性重写（如再次增删模式）→ 主版本 `v2.x → v3.0`

**命名规则**：`AA波段分布图（微观择时）_vX.Y.pine`（全角括号、下划线、小写 v、扩展名 `.pine`）。文件名、`indicator()` 的 shorttitle、文件头注释里的版本号，**三处必须同时改**，漏一处会导致 TradingView 里显示错版本。

---

## 三、快速上手

### 第 1 步：加载

Pine 编辑器 → 新建指标 → 粘贴 `AA波段分布图（微观择时）_v2.3.pine` 全文 → 添加到图表。`overlay=true`，直接叠在 K 线上。

### 第 2 步：选择品种与周期

| 项目 | 建议 |
|---|---|
| 品种 | **必须有真实成交量**：期货主力连续、加密货币、美股个股、A 股个股/指数 |
| 周期 | 15m / 1H / 4H / 日线 |
| `ltfSelect` | 日线波段建议选 **15** 或 **30** |

> ⚠️ 外汇 / CFD 的 tick 量、或完全没有成交量的品种会严重失真，筹码分布与 Delta 全部失去意义。

### 第 3 步：读看板

右下看板 5 列 × 6 行，从上到下依次是：**止盈 → 目标 1（近支撑）→ 目标 2（次支撑）→ 预期利润率/盈亏比 → 多维胜率评级**。每一档的价格左侧都会标注**支撑/阻力来源**（`POC` / `异常量AVWAP` / `前高`），这是 v2.x 最重要的可读性改进——先看来源，再看价位。

> ⚠️ v2.0 起**没有「交易模式」开关**，指标只有左侧阶梯抄底一种模式。

---

## 四、核心计算逻辑

### 4.1 底层 LTF 数据池（`ltfHistory`）

```pine
[ltfOpens, ltfHighs, ltfLows, ltfCloses, ltfVolumes] =
     request.security_lower_tf(syminfo.tickerid, ltfSelect, [open, high, low, close, volume])
```

- `ltfSelect` 可选 `"1" / "5" / "15" / "30"`（分钟），默认 **30**
- 每根底层 K 线封装为 `LTFBar` 对象（`chartBar, h, l, v, buyV, sellV`）存入 `ltfHistory`

**买卖量拆分**（按收盘价在振幅中的相对位置线性切分），**零量兜底**：

```pine
float rng     = math.max(h - l, syminfo.mintick)
float buyVol  = v * (c - l) / rng
float sellVol = v * (h - c) / rng
// 零量替身：v = na(rawV) or rawV == 0 ? 1.0 : rawV
```

**池位管理（v2.2 / v2.3 的核心修复，动这段必须读懂）**

| 时机 | 动作 | 目的 |
|---|---|---|
| 每根 bar 起点 | `ltfBaseSize := ltfHistory.size()` | 记录锚点，供实时 tick 回滚 |
| 每根 bar 起点 | 若 `size > maxLtfBars`：**从头部逐条 `shift()`** 裁到上限 | 池子上限（默认 10000） |
| 实时 tick（非新 bar） | 若 `size > ltfBaseSize`：**从尾部循环 `pop()`** 回滚到锚点 | 防同一根 bar 的成交量被反复灌入 |
| 新 bar | 正常 `push` 本 bar 的 LTF 数据 | — |

> ⚠️ **两条硬约束**：
> 1. 裁剪必须在 **bar 起点**做，且只能在头部 `shift()`；头部 shift 与实时 tick 的尾部 `pop` 争抢锚点会导致成交量重复累加。
> 2. **绝对不要用 `array.slice` 重建这个数组**。`LTFBar` 是自定义类型（UDT），slice 出来的新数组继续 `push`，池子接近满额时会抛 `Index out of bounds ... array.insert`（v2.2 事故，见 §十）。

### 4.2 ATR ZigZag 波段切分

```pine
float globalAtr  = ta.atr(atrPeriod)        // 默认 ATR(5)
float revAmount  = nz(globalAtr, syminfo.mintick * 10) * swingMult   // ×2.5
```

- 上升腿中持续更新 `zzHigh`，一旦 `low < zzHigh − revAmount` → 确认**波段高点**
- 下降腿中持续更新 `zzLow`，一旦 `high > zzLow + revAmount` → 确认**波段低点**
- 确认瞬间调用 `f_processLeg(lastPivotBar, pivotBar, lastPivotPrice, pivotPrice, isUpLeg, ltfHistory, boxHeightLimit)` 处理刚结束的那条腿
- **腿边界 bar 归属为半开区间**（v2.0 修复）：边界那根 bar 的成交量只计入一条腿，不再被相邻两腿重复计入
- 腿内遍历 **倒序 + break**（v2.0 优化）：只取落在腿区间内的 bar，数据量越大收益越明显

### 4.3 筹码分布（分段、静态、无衰减）

> ⚠️ **本脚本没有使用任何衰减模型**。这是它与通达信 / 同花顺式「筹码分布」（带衰减系数）最大的差别——这里是**静态、全量、无衰减**的分段成交量分布图。若需要「当前流通筹码成本」，必须自行加入衰减系数（属于功能变更，需开新次版本）。

**分箱规则**：

```pine
float barRange = math.max(legHigh - legLow, syminfo.mintick)
int   numBoxes = math.max(1, int(math.round(barRange / targetBoxHeight)))
numBoxes := math.min(numBoxes, maxBoxes)          // 默认上限 20
float adjustedBoxHeight = barRange / numBoxes
```

名义箱高由 `ATR(14)/10` 推导，箱子数超限则自动放大箱高：

```pine
float boxHeightLimit  = nz(globalAtr14, syminfo.mintick * 10) / 10
float safeBase        = math.max(nz(baseBoxHeight, syminfo.mintick * 10), syminfo.mintick)
float targetBoxHeight = (groupRange / safeBase) > maxBoxes ? groupRange / maxBoxes : safeBase
```

**成交量分摊（重叠面积比例法）**：

```pine
float overlapHeight = math.max(0, math.min(boxTop, b.h) - math.max(boxBottom, b.l))
float overlapRatio  = overlapHeight / ltfBarRange
volDist.set(boxIndex, volDist.get(boxIndex) + nz(b.v * overlapRatio))
deltaDist.set(boxIndex, deltaDist.get(boxIndex) + (b.buyV - b.sellV) * overlapRatio)
```

等价于「K 线内成交量在价格上均匀分布」，按与各箱的重叠高度占比线性均摊，同时累计 **Delta 分布**（买量 − 卖量）。

**POC（控制点）** = 成交量最大箱体的中心价：

```pine
float pocPrice = legLow + (maxVolIdx * adjustedBoxHeight) + (adjustedBoxHeight / 2)
```

**未测试 POC 的生命周期**

| 阶段 | 规则 |
|---|---|
| 生成 | 每条腿处理完即 `untestedPocs.push(UntestedPOC.new(...))`，附带 `pocLine` |
| 延伸 | `extendPoc=true` 时右侧持续延伸，直到被判定失效 |
| 失效 | `bar_index > p.endBar` **且** 收盘穿越：支撑型(`isBull`) `close < price` 失效；压力型 `close > price` 失效 |
| 配额 | 多头保留 10 条 + 空头保留 10 条，超出者 `set_x2(endBar)` 截断并从池中移除 |

> ⚠️ 失效判定有**两个不可动的历史约束**：① 必须有 `bar_index > p.endBar` 的时间约束，否则 POC 生成当根就被判定「已测试」而立刻消失；② 必须用**收盘价穿越**而非插针（`high>=POC>=low`），否则一根长影线就报废整条筹码峰。

### 4.4 异常量气泡与 AVWAP

```pine
float volSma   = ta.sma(safeVolume, 20)
float volRatio = safeVolume / volSma
if volRatio >= bubbleMult      // 默认 2.0
    triggerAvwapReset := true
```

| 视觉 | 规则 |
|---|---|
| 气泡大小 | `ratio ≥ 3.0` 大号；`≥ 2.0` 中号；否则小号 |
| 气泡颜色 | 阳线 `upEndC #00E5FF`/40；阴线 `dnEndC #FF5252`/40 |
| 成交量数字 | `ratio ≥ bubbleMult × 1.5` 时显示 |
| 位置 | `hl2` |

**AVWAP 滚动重置**：从**最近一次放量 K 线**起算的滚动 VWAP（典型价 `hlc3` 加权），重置时打 `AVWAP\n重置` 标签；同一根 bar 的重复 tick 只保留一个标签（同 bar 先 `label.delete` 再 `label.new`）。

```pine
if triggerAvwapReset
    avwapCumVol := safeVolume
    avwapCumSrc := hlc3 * safeVolume
    isAvwapActive := true
else if isAvwapActive
    avwapCumVol += safeVolume
    avwapCumSrc += hlc3 * safeVolume
currentAvwap = avwapCumSrc / avwapCumVol
```

### 4.5 支撑池 / 阻力池（v2.0 核心重构）

> 这是本指标与 v1.0 最大的逻辑差别：**v1.0 的左侧抄底分支只引用 POC，异常量 AVWAP 完全没有参与阻力/支撑计算**，导致「股价 < 异常量AVWAP < 上方 POC」时，头顶实际第一道压力（资金成本线）被无视。v2.0 起三池合并。

**支撑池（下方两档）** = 未测试 POC（`price < close`）∪ 异常量 AVWAP（`currentAvwap < close`）
**阻力池（上方两档）** = 未测试 POC（`price > close`）∪ 异常量 AVWAP（`currentAvwap > close`）∪ 结构前高 `zzHigh`

- 各池按距现价距离升序取最近两档：支撑 `poc1 / poc2`（`sup1Src / sup2Src`），阻力 `res1 / res2`（`res1Src / res2Src`）
- 来源标记取值：`POC` / `异常量AVWAP` / `前高` / `--`
- 只有当**最近一档支撑来自 POC** 时，`leftPocObj` 才会被赋值——它是 §4.7 胜率评分的前置条件（评分只描述「筹码峰」结构，不描述纯 AVWAP 支撑）

**交易计划价格（v2.3 实际公式）**

| 价格 | 公式 | 说明 |
|---|---|---|
| 目标 1（入场 1） | `poc1 − ATR14 × targetAtrMult` | 支撑下方接针（扫流动性），`poc1` 可能来自 POC 或 AVWAP |
| 目标 2（入场 2） | `poc2 − ATR14 × targetAtrMult` | 次支撑下方接针 |
| 止损 1 | `poc1 − ATR14 × safeSlAtrMult` | — |
| 止损 2 | `poc2 − ATR14 × safeSlAtrMult` | — |
| 止盈 | 见 §4.6 分档规则 | — |

```pine
float safeSlAtrMult = math.max(slAtrMult, targetAtrMult + syminfo.mintick / math.max(safeGlobalAtr14, syminfo.mintick))
```

> 💡 源码注释强调：左侧用**减号**（深水区极值接盘、捕获扫损流动性），并强制 `safeSlAtrMult ≥ targetAtrMult`，杜绝「止损价高于入场价」的参数悖论。看板「ATR倍数」栏与 `leftSl*` 计算同源，均使用 `safeSlAtrMult`。

### 4.6 止盈分档与贴身顺延（v2.0）

止盈不再无差别地对「最近一档阻力」做 ATR 抢跑，而是**按阻力类型分档**：

| 阻力类型 | 止盈价 | 逻辑 |
|---|---|---|
| 硬阻力（`POC` / `前高`） | `effRes − ATR14 × tpAtrMult` | 筹码密集区/前高抛压，提前抢跑 |
| 动态阻力（`异常量AVWAP`） | `effRes − 2 × syminfo.mintick` | 资金成本线，价格到线即承压，**不做整档抢跑**，只贴线 |
| 最近阻力贴身（距现价 `< 0.5 × ATR14`） | 自动顺延到**第二档** `res2` | 否则抢跑价会低于现价、甚至与入场价倒挂 |
| `leftTp ≤ leftT1`（空间不足） | `leftTp := na`，标签「止盈 (空间不足)」 | 避免倒挂显示 |

```pine
float effRes = res1
if not na(res1) and (res1 - close) < (safeGlobalAtr14 * 0.5)
    effRes := res2          // 顺延第二档
if not na(effRes)
    leftTp := effResSrc == "异常量AVWAP" ? (effRes - syminfo.mintick * 2) : (effRes - (safeGlobalAtr14 * tpAtrMult))
```

### 4.7 四维胜率评分（满分 100，v2.2 修正基准）

`vR = ATR(5) / ATR(14)`（短/长 ATR 比，代表波动率扩张程度）

**前置条件**：`leftPocObj` 存在（即最近一档支撑来自 POC）。否则不评分，看板显示 `--`。

| 维度 | 条件 | 分值 |
|---|---|---|
| F1 筹码厚度 `pocVol / legVol` | `> 0.25` / `> 0.15` / 其他 | 25 / 15 / 5 |
| F2 POC Delta `pocDelta` | `> 0` / 其他 | 25 / 5 |
| F3 主力成本共振（基准 = **`leftPocObj.price`**） | 无 AVWAP→15；`\|ref − AVWAP\| ≤ ATR14`→30；`ref > AVWAP`→20；`AVWAP > ref + 2×ATR14`→0；其余 | 0–30（初始 10） |
| F4 波动率情绪 `vR` | `< 1.2` / `< 1.5` / 其他 | 20 / 10 / 0 |
| 可选扣分 | `enableAvwapFilter=true` 且 `close < currentAvwap` | −20（看板标注「成本线压制」） |

**评级**：≥80 高胜率 ★★★★☆（lime）→ ≥60 中等 ★★★☆☆（黄）→ ≥40 一般 ★★☆☆☆（橙）→ 其余 高风险 ★☆☆☆☆（红）

> ⚠️ **F3 的基准变量不能改回 `poc1`**（v2.2 事故）：`poc1` 可能已被异常量 AVWAP 覆盖（`sup1Src == "异常量AVWAP"`），此时 `poc1 ≡ currentAvwap`、`|poc1 − currentAvwap| ≡ 0`，任何结构都会无条件拿满 30 分、评级被虚抬。用 `leftPocObj.price` 作基准后：纯 POC 场景结果与原版逐值一致（零回归），AVWAP 场景才真实反映「筹码峰 vs 资金成本线」。压测口径：20 万次随机场景，AVWAP 场景原版 72.4% 误判满分。

### 4.8 右下看板

`table.new(position.bottom_right, 5, 6)`，5 列 × 6 行，`barstate.islast` 时刷新：

| 行 | 内容 |
|---|---|
| 0 | 表头：左侧阶梯抄底 / 参考价位 / ATR倍数 / 挂单目标 / 风控止损 |
| 1 | **止盈**（来源标注 + 价位 + `贴线` 或 `-Nx` + 挂单价） |
| 2 | **目标 1**（支撑来源 + 支撑价位 + `-Nx` + 挂单价 + 止损价） |
| 3 | **目标 2**（同上） |
| 4 | 预期利润率 + 盈亏比（`reward/risk`，risk 用 `safeSlAtrMult` 口径） |
| 5 | 多维胜率评级（厚度/主力/趋势/情绪 四维合计） |

> 「ATR倍数」栏在止盈行为 `异常量AVWAP` 时显示 **`贴线`**，其余显示 `-tpAtrMult`；止损行始终显示实际生效的 `safeSlAtrMult`。

### 4.9 告警（3 条 `alert()`，无 `alertcondition`）

| 警报 | 判定式 | 频率 |
|---|---|---|
| 【左侧抄底】 | `ta.crossunder(low, leftT1)` | `alert.freq_once_per_bar` |
| 【左侧深跌】 | `ta.crossunder(low, leftT2)` | 同上 |
| 【左侧止盈】 | `ta.crossover(high, leftTp)` | 同上 |

> ⚠️ **创建警报的正确姿势**：本脚本使用 `alert()` **运行时调用**，不是 `alertcondition()`。因此「创建警报」对话框的条件下拉框里**看不到具体条目**，必须选：
> **条件 → 本指标名称 → 「任何 alert() 函数调用 (Any alert() function call)」**
> 消息内容自动使用脚本内文案。另外：`alert()` 只在**实时 K 线**触发，历史回放不产生警报。

### 4.10 对象生命周期与配额

| 对象 | 上限 | 清理方式 |
|---|---|---|
| `box`（筹码箱） | `max_boxes_count=500` | `maxBoxes` 过大或长期运行后由 TradingView 自动回收最早对象 |
| `line`（POC 线 / 阻力参考线） | `max_lines_count=500` | 未测试 POC 失效即 `remove`；阻力参考线 `barstate.islast` 时先删后建 |
| `label`（腿摘要 / 气泡 / AVWAP 重置） | `max_labels_count=500` | 同 bar 先 `label.delete` 再 `label.new` |

---

## 五、参数速查（v2.3 全量）

### 波段检测（Swing Detection）

| 参数 | 默认 | 说明 |
|---|---|---|
| `atrPeriod` | 5 | ZigZag 反转量所用 ATR 周期，越小越敏感 |
| `swingMult` | 2.5 | 反转阈值 = ATR(5) × 2.5；越大捕捉越大的结构波段 |

### 分布图设置（Profile Settings）

| 参数 | 默认 | 说明 |
|---|---|---|
| `maxBoxes` | 20（10–150） | 每条腿最多画多少筹码箱，同时决定箱高自适应 |
| `alignMode` | 左侧 | 框内成交量文本对齐（左/右/居中） |
| `showBoxVol` | true | 是否在框后追加成交量数字 |
| `extendPoc` | true | 未测试 POC 是否向右延伸直到被价格触及 |

### 成交量异常（Volume Anomalies）

| 参数 | 默认 | 说明 |
|---|---|---|
| `showBubbles` | true | 显示成交量气泡 |
| `bubbleMult` | 2.0 | 量 ≥ 20 根量 SMA × 该倍数即触发气泡与 AVWAP 重置 |
| `showAvwap` | true | 叠加异常量 AVWAP |

### 样式与颜色（Style & Colors）

| 参数 | 默认 | 说明 |
|---|---|---|
| `colorMode` | 成交量渐变 | 成交量渐变 / 多空差值（买入 vs 卖出） |
| `upStartC` / `upMidC` / `upEndC` | `#01579B` / `#2962FF` / `#00E5FF` | 上涨腿低/中/高量渐变 |
| `dnStartC` / `dnMidC` / `dnEndC` | `#311B92` / `#C51162` / `#FF5252` | 下跌腿低/中/高量渐变 |
| `avwapC` | `#9b03a8` | AVWAP 线颜色 |

### 阶梯抄底与止盈止损（Trade Plan）

| 参数 | 默认 | 说明 |
|---|---|---|
| `targetAtrMult` | 1.0（≥0.1） | 入场缓冲：支撑下方接针距离 |
| `tpAtrMult` | 1.0（≥0.0） | 止盈抢跑：硬阻力下方提前减仓的 ATR 距离（AVWAP 阻力不走此规则） |
| `slAtrMult` | 2.5（≥0.5） | 止损向下延伸的 ATR 倍数，**会被强制 ≥ `targetAtrMult`** |
| `enableAvwapFilter` | **false** | AVWAP 趋势过滤（可选）：`close < AVWAP` 时胜率 −20 分并标注「成本线压制」。默认关闭以保持原评级口径 |

### 高级设置（Advanced）

| 参数 | 默认 | 说明 |
|---|---|---|
| `ltfSelect` | 30 | 底层数据精度（分钟）：1 / 5 / 15 / 30 |
| `maxLtfBars` | 10000（1000–20000，步长 1000） | LTF 历史池上限条数。**Pine 单序列上限 10 万条**，此值过大 + 高精度 + 小周期会撞墙 |

> ⚠️ v2.2 曾把该默认值设为 15000，v2.3 因运行期越界事故下调为 **10000**。上调前请先读 §十 的 v2.3 条目。

---

## 六、绘图元素

| 元素 | 说明 |
|---|---|
| **筹码箱** | 等宽字体进度条 `█/░`（长度 5–30），可选成交量数字；底色 90% 透明 |
| **腿线** | 灰色 50% 透明、点线、宽 2，连接两个波段枢轴 |
| **POC 线** | 未测试版虚线宽 2（持续右延）；被测试后 `set_x2` 收尾。**v2.0 起已删除 `historicalPocs` 历史副本链路** |
| **腿摘要标签** | 腿中点，显示「波段量 / 多空差 Delta / 控制点 POC」，文字色按 Delta 正负 |
| **放量气泡** | 圆形，tooltip 显示「成交量激增 X.XX 倍 / AVWAP 将以此 K 线为新锚点」 |
| **AVWAP 线** | 紫色 `#9b03a8`，`plot.style_linebr` |
| **止盈阻力参考线** | 最近有效阻力水平虚线（仅最后一根 bar），`异常量AVWAP` 用紫色、硬阻力用橙色，左侧带「止盈阻力-来源」标签 |
| **交易计划圆点** | 止盈（橙）/ 目标 1（青）/ 目标 2（蓝） |
| **数据窗口序列** | `leftSl1` / `leftSl2` / `effRes` / `dataWindowRr`（盈亏比），仅数据窗口可见，不污染图表 |
| **右下看板** | 5 列 × 6 行（见 §4.8） |

**plot 配额**：当前共 **8** 个 `plot()`，无 `plotshape/plotchar/bgcolor/hline/fill/alertcondition`。Pine 的 plot 类输出总配额为 64，新增绘图前必须重新统计。

---

## 七、使用建议

### 左侧阶梯抄底怎么用

1. 等价格运行到**未测试 POC 附近**，或回到**异常量 AVWAP**（看板会标出「目标 1 (POC)」或「目标 1 (异常量AVWAP)」）
2. 挂单放在**目标 1**（支撑下方 `targetAtrMult` × ATR 处）——主力扫流动性的常见位置
3. 止损用看板「风控止损」（`safeSlAtrMult` × ATR）
4. 止盈看**止盈行**：来源是 `POC/前高` 时按 `tpAtrMult` 抢跑；来源是 `异常量AVWAP` 时贴线减 2 tick，**不要贪**——成本线一旦被有效收复，性质就从「压力」变成「支撑」
5. 看板给出**预期利润率 + 盈亏比 + 多维胜率**，低于 40 分建议放弃

### 参数调优建议

| 场景 | 调整 |
|---|---|
| 波段太小、信号太碎 | 调大 `swingMult`（2.5 → 3.5）或 `atrPeriod`（5 → 10） |
| 筹码柱太密看不清 | 调小 `maxBoxes`（20 → 12） |
| 想看更细的筹码结构 | 调小 `ltfSelect`（30 → 15 或 5），注意性能与 intrabar 上限 |
| 止损太近被扫 | 调大 `slAtrMult`（2.5 → 3.0），同时适当减小 `targetAtrMult` |
| 止盈总在头顶贴太近 | 靠 §4.6 的 0.5×ATR 顺延机制自动处理；若仍过近，可减小 `tpAtrMult` |

---

## 八、已知问题与限制

1. **绘图对象会被自动回收**：`max_boxes_count=500` / `max_lines_count=500` / `max_labels_count=500`。`maxBoxes` 调到 150 或长期运行后，早期筹码箱会被 TradingView 自动删除，表现为「分布图消失」。
2. **`request.security_lower_tf` 历史深度有限**：图表左侧很老区间取不到 LTF 数据，脚本退化为「把当前 K 线本身当唯一一根 LTF bar」，POC 精度大幅下降。
3. **日线 + 1 分钟组合风险极高**：加密一天 1440 根、美股约 390 根，极易触发 Pine intrabar 数据量上限导致截断。**日线请用 15 或 30 分钟**。
4. **零成交量被替换为 1.0**：会产生极小量纲的虚假筹码与 Delta，通常可忽略，极端流动性枯竭品种需注意。
5. **未测试 POC 有清理上限**：多头/空头各 10 条，超出后按 `endBar` 截断，极老的 POC 会停止延伸（这是刻意设计，防止 line 配额被吃光）。
6. **无 `alertcondition`**：只能通过「任何 alert() 函数调用」建警报（见 §4.9）。
7. **单模式**：v2.0 起右侧突破模式整链移除，趋势行情请换用其他工具或基于 v1.0 自行改造。
8. **TradingView 编译通过 ≠ 运行通过**：本指标 3 次线上事故（v2.1 `array.resize`、v2.2/v2.3 数组越界）均需在图表上长时间挂着、且跨较多 bar 才会暴露。改动 §4.1 相关代码后**必须实盘挂图观察**。
9. ~~看板止损显示与真实计算不一致~~ **【已修复 · 2026-11-01，v1.0 时期】**：旧版看板「防守底线」行的 ATR 倍数栏显示的是用户输入的 `slAtrMult`，而实际止损用的是 `safeSlAtrMult = max(slAtrMult, targetAtrMult + mintick/ATR14)`；当用户把 `slAtrMult` 设得比 `targetAtrMult` 还小时触发钳制，显示值与实际计算不一致，会误导风控距离判断。修复后该栏显示实际生效值。**右侧模式已在 v2.0 剥离，该行随之下线；左侧沿用「显示值 = 实际计算值」的同源原则。** 仍建议保持 `slAtrMult > targetAtrMult`，从输入层面避免钳制。

---

## 九、版本变更记录

### 9.1 总览表

| 版本 | 日期 | 类型 | 一句话摘要 |
|---|---|---|---|
| v1.0 | — | 基线 | 双模式（左/右）+ 支撑阻力仅用 POC；仓库内无扩展名文件 |
| v2.0 | 2026-11-23 | 结构重构 | 剥离右侧突破、支撑/阻力池并入异常量 AVWAP、止盈分档、修 7 项 BUG |
| v2.1 | 2026-11-23 | 编译修复 | `array.resize` 在 Pine 中不存在 → 改尾部 `pop()` 回滚 |
| v2.2 | 2026-11-23 | 逻辑修复 + 参数化 | 胜率 F3 基准修正、LTF 池上限参数化并前移裁剪时机 |
| **v2.3** | 2026-11-23 | 运行期修复 | 回退 `array.slice` 重建 → 头部 `shift()` 裁剪，上限默认降至 10000 |

### 9.2 各版详情

#### v2.0 —— 结构重构（单模式化）

**【结构】**
1. 剥离「右侧突破」模式：相关输入参数、计算分支、绘图、看板行、警报、水平参考线**全部下线**，指标变为纯左侧阶梯抄底。
2. 支撑池重构：下方支撑 = 未测试 POC ∪ 异常量 AVWAP（`< close`），取最近两档并标注来源。
3. 阻力池重构：上方阻力 = 未测试 POC ∪ 异常量 AVWAP（`> close`）∪ 结构前高，取最近两档并标注来源。
   > 这正是用户提出的核心 BUG：v1.0 左侧分支仅引用 POC，`股价 < 异常量AVWAP < 上方POC` 时第一道真实压力被漏算。
4. 止盈分档：硬阻力（POC/前高）按 `tpAtrMult × ATR` 抢跑；动态阻力（异常量 AVWAP）贴线减 2 tick；最近阻力贴身（`< 0.5 ATR`）时顺延第二档。

**【修复】**
5. 实时 tick 重复灌入 LTF 数据 → 每根 bar 起点记录数组长度，实时 tick 先回滚再重建。
6. POC 生成当根即被判「已测试」而消失 + 插针即失效 → 失效判定加时间约束，并改为收盘价穿越。
7. 历史 POC 副本只 `shift` 不删线导致图线泄漏 → 删除整条 `historicalPocs` 链路。
8. 腿边界 bar 成交量被相邻两腿重复计入 → 归属改为半开区间。
9. 腿遍历全量扫描 → 倒序 + `break`。
10. 段摘要气泡 / AVWAP 重置标签在实时 bar 每 tick 重复创建 → 同 bar 先删后建。
11. 一行多声明的非法语法、死代码、冗余分支清理。

**【新增】**
12. AVWAP 趋势过滤（`enableAvwapFilter`，**默认关闭**）：`close < 异常量AVWAP` 时视为成本线压制，胜率降 20 分并标注。

#### v2.1 —— 编译修复

14. **报错**：`Could not find function or function reference 'array.resize' (CE10271)`。
    **原因**：Pine Script 根本没有 `array.resize`。
    **修复**：实时 tick 回滚改用「从尾部循环 `pop()`」，天然保持早期数据顺序。
    **教训**：写 Pine 数组操作前先确认函数是否真实存在（Pine v6 无 `resize`，也无容量预留语义）。

#### v2.2 —— 逻辑修复 + 参数化

15. **胜率「趋势共振」维度基准修正**：F3 改用 `leftPocObj.price` 比较，修掉「第一支撑为异常量 AVWAP 时 `|poc1 − currentAvwap| ≡ 0`、无条件满分 30 分」的漏洞。
    **压测**：20 万次随机场景，纯 POC 场景零回归，AVWAP 场景原版 72.4% 误判满分。
16. **LTF 历史池上限提为可调参数** `maxLtfBars`（默认 15000，原硬编码 5000），并把池位裁剪从 `push` 之后**前移到 bar 起点**。原因：否则头部 `shift` 会与实时 tick 的尾部 `pop` 回滚争夺锚点，长历史后成交量重复灌入复发。

#### v2.3 —— 运行期修复（当前版本）

17. **报错**：`Index out of bounds` / `array.insert`（索引约 15007）运行期崩溃。
    **原因**：v2.2 用 `array.slice` 重建 `LTFBar`（UDT）数组后继续 `push`，自定义类型数组在池子接近满额时越界。
    **修复**：回退为「头部逐条 `shift()`」裁剪；上限默认值 15000 → **10000**，给单根 bar 的底层条数留安全余量。
18. **教训（写进维护铁律）**：**UDT 数组不要 `slice` 后继续 `push`**。需要裁剪就用 `shift()`（头部）或 `pop()`（尾部），或 `array.remove`。

---

## 十、维护日志（时间线，倒序）

> 记录每次改动的原因、动作、验证方式与回退方法。新增条目请复制格式追加在顶部。

### 2026-11-23 · v2.3 发版

- **触发**：v2.2 上线后运行约 25 分钟，图表抛 `array.insert` 索引越界（约 15007），指标中断。
- **定位**：越界点在 `ltfHistory` 的 `push`，形态为「UDT 数组 + `array.slice` 重建 + 接近满额」。`ltfBaseSize` 锚点因 slice 换了数组引用而失效。
- **动作**：池位裁剪改回头部逐条 `shift()`；`maxLtfBars` 默认 15000 → 10000（min 1000 / max 20000 / step 1000）。
- **验证**：796 行全文括号配平；全文无 `array.slice` / `array.resize` 实际调用（仅注释提及）；`pop` 仅出现在实时 tick 回滚分支；`shift` 仅在 bar 起点裁剪分支。
- **回退**：回退到 `_v2.2.pine` 会重新触发越界；如需回退，请先把 v2.2 的 slice 段替换为 shift 段再上线。
- **残留观察点**：若后续出现「长时间挂图后成交量放大、POC 偏移」，优先检查 §4.1 的锚点与裁剪顺序，而不是评分逻辑。

### 2026-11-23 · v2.2 发版

- **触发**：审查发现胜率 F3 在「第一支撑来自异常量 AVWAP」时恒满分 30 分，评级虚高。
- **动作**：F3 基准改 `leftPocObj.price`；新增 `maxLtfBars` 参数并把裁剪前移到 bar 起点。
- **验证**：20 万次场景压测（纯 POC 零回归 / AVWAP 场景 72.4% 原版误判满分）；LTF 池仿真每 bar 幂等 240 条。
- **回退**：回退后评级会重新虚高，不建议长期停留在此版本（且该版存在 v2.3 所述越界隐患）。

### 2026-11-23 · v2.1 发版

- **触发**：用户贴出 `array.resize` 编译报错。
- **动作**：改尾部 `pop()` 循环回滚；版本号 2.0 → 2.1。
- **验证**：TradingView 编译通过。
- **回退**：v2.0 无法通过编译，不回退。

### 2026-11-23 · v2.0 发版

- **触发**：用户提出三项诉求 —— ① 去除右侧突破模式；② 验证并修正「左侧抄底下异常量 AVWAP 未纳入上方阻力」；③ 给出整体整改方案并落地。
- **动作**：单模式化重构 + 三池合并 + 止盈分档 + 7 项 BUG 修复 + AVWAP 趋势过滤（默认关闭）。
- **验证**：768 → 约 780 行全文静态复核；阻力/支撑池来源标注在看板可见。
- **回退**：`AA波段分布图（微观择时）`（无扩展名 = v1.0）保持原样未动，可随时对照。

---

## 十一、AI 维护 SOP（无提示词上手）

### 11.1 改版六步

1. **读本文档 §0 / §二 / §九 / §十**，确认当前版本与已踩过的坑。
2. **复制最新版本文件**为 `AA波段分布图（微观择时）_vX.Y.pine`，**不覆盖任何旧文件**。
3. 改代码；同步更新三处版本号（文件名 / 文件头注释块 / `indicator()` shorttitle），并在文件头注释块追加本次变更摘要（`【修复】/【新增】/【结构】` 分类，编号接续）。
4. **跑 §11.2 静态自检清单**（必须全绿）。
5. 更新本文档：§九 版本变更记录（总览表 + 详情）、§十 维护日志（置顶新增条目）、§五 参数表（若参数有变）、§六 plot 配额（若绘图有变）。
6. 提交（见 §11.4），提交信息写明：版本号 + 改动原因 + 验证方式 + 回退方法。

### 11.2 静态自检清单

| # | 检查项 | 做法 |
|---|---|---|
| 1 | 括号配平 | 统计 `(` `)` `[` `]` `{` `}` 数量一致（注释里的括号要排除或人工确认） |
| 2 | 禁用函数 | 全文搜索 `array.resize`、`array.slice`（对 UDT 数组）——**出现即拦下** |
| 3 | plot 配额 | 统计 `plot/plotshape/plotchar/bgcolor/hline/fill/alertcondition` 总数 **< 64**（当前 8） |
| 4 | 版本号三处一致 | 文件名 / 头注释 / `indicator()` 标题 |
| 5 | 单行单声明 | 无 `int a = 1, b = 2` 这类一行多声明 |
| 6 | 变量先定义后用 | UDT 方法 / 函数内引用的外部变量必须在其之前声明 |
| 7 | `na` 保护 | 所有价格运算走 `nz()` 或 `not na()` 守卫（`safeGlobalAtr14`、`poc1/poc2/res1/res2`） |
| 8 | 数组容量 | `ltfHistory` 的裁剪（`shift` 头部）与回滚（`pop` 尾部）顺序不能颠倒 |
| 9 | `barstate` 守卫 | `line/label/table` 的重复创建一律加 `barstate.islast` 或「同 bar 先删后建」 |
| 10 | 死代码 | 删除不再使用的 `var`、参数、分支（v1.0 的 `historicalPocs` 就是反面教材） |

### 11.3 常见报错对照表

| 报错 / 现象 | 根因 | 处置 |
|---|---|---|
| `Could not find function ... 'array.resize' (CE10271)` | Pine 无此函数 | 用 `shift/pop/remove` 实现 |
| `Index out of bounds` / `array.insert`（约 15007） | UDT 数组 `slice` 后继续 `push` | 改头部 `shift()` 裁剪，见 §4.1 |
| 越画越粗、`max_boxes_count` 报超限 | 同 bar 每 tick 重复 `box.new/label.new` | 同 bar 先删后建 / 加 `barstate` 守卫 |
| 成交量成倍放大、POC 越盘中越离谱 | 实时 tick 重复灌入 LTF 数据 | 检查 `ltfBaseSize` 锚点与 `pop` 回滚分支 |
| 第一档支撑时有时无 | POC 生成当根就被判「已测试」 | 保留 `bar_index > p.endBar` 约束 |
| 评级总是四星半 | F3 基准用了 `poc1` | 改 `leftPocObj.price`，见 §4.7 |
| 分布图整片消失 | 500 对象配额被回收 | 调小 `maxBoxes` / 缩短图表范围 |
| 警报下拉框里找不到条目 | 用的是 `alert()` 不是 `alertcondition()` | 选「任何 alert() 函数调用」 |
| 长历史区间 POC 精度骤降 | `request.security_lower_tf` 历史深度限制 | 缩短图表区间或提高 `ltfSelect` |

### 11.4 提交与推送方式（本机无 git CLI 时）

本仓库历史上采用 **GitHub Data API** 直接提交，流程固定：

1. `GET /repos/{owner}/{repo}/git/ref/heads/main` → 父提交 sha
2. `GET /repos/{owner}/{repo}/git/commits/{parent}` → `base_tree` sha
3. 对每个文件 `POST /git/blobs`（`content` 用 base64，`encoding=base64`）
4. `POST /git/trees`（`base_tree` + `tree[]`，每项 `mode=100644`、`type=blob`、`path`、`sha`）
5. `POST /git/commits`（`message`、`tree`、`parents:[父 sha]`）
6. `PATCH /git/refs/heads/main`（`sha`=新提交、`force=false`）
7. `GET .../contents/{path}` 或 `raw.githubusercontent.com` 回读核对 sha 与内容

**提交信息模板**

```
docs(AA波段分布图): v2.3 —— 修复 LTFBar 数组 slice 后 push 越界

- 池位裁剪回退为头部 shift()，上限默认 15000 → 10000
- 同步重写 README：版本变更记录 + 维护日志 + AI 维护 SOP
验证：796 行括号配平、无 slice/resize 实调用、plots 8/64
回退：v2.2 存在同类越界隐患，勿直接回退；需将 slice 段替换为 shift 段
```

> ⚠️ 凭据安全：PAT 属敏感信息，**禁止写进 README、代码注释或提交信息**。若曾在对话中明文暴露，任务结束后请到 GitHub 设置里轮换。

### 11.5 破坏性改动禁区

- 不得覆盖或删除 `AA波段分布图（微观择时）`（v1.0 基线）与任何历史版本文件。
- 不得把 `tpAtrMult` / `targetAtrMult` / `slAtrMult` 的**相对关系**改坏（止损倍数必须 ≥ 入场倍数）。
- 不得移除 POC 失效判定的时间约束或改回插针判定。
- 不得把 `enableAvwapFilter` 默认改为 `true`（会改变历史评级口径，用户明确要求「非必选仅默认关闭」）。
- 不得在单次提交中混入多个版本的改动。

---

## 附：关键常数一览

| 常数 | 值 |
|---|---|
| 名义箱高 | `ATR(14) / 10` |
| 最大箱数 | 20（可调 10–150） |
| 零成交量替身值 | `1.0` |
| `ltfHistory` 容量 | 10000（可调 1000–20000） |
| 未测试 POC 上限 | 多头 10 条 + 空头 10 条 |
| 止盈贴身阈值 | `0.5 × ATR(14)` |
| AVWAP 阻力止盈贴线 | `2 × syminfo.mintick` |
| 胜率满分 | 100（25 + 25 + 30 + 20） |
| 绘图对象配额 | box 500 / line 500 / label 500，plot 类 8/64 |
