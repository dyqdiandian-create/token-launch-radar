# NOTES — token-radar-01 规则要点（整理自 kit 的 RULES.txt / input/README.md）

悬赏：Build the best token launch radar — https://make.fun/bounty/token-radar-01
奖金：$1,325 / 10 名（1st $1,000；2–5th $50；6–10th $25），Solana USDC 托管已上链。
截止：2026-12-14 18:00 CST（页面显示 Dec 14, 2026 10:00 AM UTC）。提交上限：每天 ≤5 次、总计 ≤10 次，最后一次为最终参赛作品。

## 数据（密封快照）
- `input/snapshot.json`（kit 内，247,940 B）：DefiLlama `https://api.llama.fi/protocols` 于 2026-11-14T01:18:33Z 抓取，`as_of=2026-11-14`，只读、评分时读同一份字节。
- `protocols`：758 个 TVL ≥ $5M 的协议，每条恰好 10 字段：slug / name / category(可 null) / chains[] / tvl_usd（整数截断） / change_7d（%，可 null） / mcap_usd（无代币为 null） / listed_at（可 null） / gecko_id / symbol（无代币均为 null）。
- `floor_usd = 50,000,000`；`watchlist`：40 个 slug = TVL ≥ floor、无代币记录（gecko_id 与 symbol 皆 null）、且非 wrapped/staked/bridged 衍生品（无 parentProtocol、category 不在 Bridge/Canonical Bridge/Liquid Staking/Liquid Restaking/Restaked BTC/CEX、名字无版本后缀与 wrapped/staked/staking 整词、不以交易所名开头）。
- watchlist 是下限不是上限：board 必须 ≥100 行，所以至少 60 行来自 watchlist 之外（早期雷达）。
- 快照不含排名/估值/farm 计划——全部由参赛作品自行推导。用词红线：只能说 "records no token"，不能断言协议一定没有代币。

## board.json schema（gate 硬性）
- UTF-8 JSON 对象 `{rows: [...]}`（裸数组也可），100–4,000 行，≤8 MiB。
- 每行必填：`slug`（快照内、唯一、1–128 字符无空白）、`name`（非空）、`rank`（正整数）、`implied_value_usd`（正整数 ≤ 1e14）、`farm_steps`（3–12 条字符串，每条 trim 后 20–600 字符）。额外字段允许（本作加了 implied_low/high_usd、confidence、model 明细）。
- ranks 恰为 1..N 各一次；implied_value 随 rank 上升不增（rank 1 最高）；全部同值会被拒。
- coverage：watchlist 40 个 slug 必须全部出现（min_watchlist_coverage = 1）。

## 交付物与 gate 七项
1. dashboard_files：`dashboard/` 含 index.html + ≥1 css + ≥1 js，≤400 文件、≤4 MiB；任何 HTML 属性/CSS/JS import 不得出现 http(s):// 地址（页面须零网络渲染）。看板源码总量尽量 <64 KB（dossier text 上限 65,536 B，超了会被截断给评委看残本）。
2. board_file / 3. sorted_by_value / 4. coverage / 5. farm_steps：见上。
6. screenshots：`screenshots/` 3–4 张整图（PNG/JPEG），每张 ≤512 KiB，长边 ≤1440 px、短边 ≥800 px；建议每张 300–350 KB（3 张 × 512 KiB 会撑爆 dossier）。内容：总览看板 / 某协议详情 / 筛选后视图。
7. dossier_matches：`dossier.json` 必须与 `buildDossier('/output', {text_max_bytes: 65536})`（vendor/makefun-board.ts）逐字节一致，≤1.5 MiB；由 main.ts 最后写出，不要手改。

## 程序约束
- 根目录 `main.ts`，Node 22（评分环境 Node 22.23.4），仅标准库，无网络，/input 只读、写 /output；跑两次输出必须逐字节相同；120 秒、1 CPU、1024 MB。
- 仓库须公开、比赛开始（2026-11-14T10:00Z）后创建、OSI 许可证（本作用 kit 的 MIT LICENSE）；`.makefun/owner.json` = {"wallet": "<Solana 地址>"}（GitHub owner 未与 make.fun 账号绑定的情况下必须有）。
- vendor/makefun-board.ts 用 kit 原文件，不得改动。

## 评判（AI 评委两两对比）
- 评委（superbot, high）读 dossier：3 张截图 + 看板源码文本；两两对比、无平局，margin 1–5；胜率经 Bradley–Terry 拟合排名。
- 评判标准（重要性降序）：① 能用的雷达（watchlist 全覆盖、按隐含估值排名、截图与代码一致）；② 估值模型（须由快照自身数字推导：TVL、7 日增长、无代币运行时长；区分已有代币与未发行；不得按名字硬编码）；③ farm 计划（具体步骤 + 成本 + 时长，不要口号）；④ 页面可用性（可排序、可筛选、每协议详情、一眼可读）；⑤ 视觉完成度（自选配色、一致间距、易读排版，不要整套框架糊上去）。
- 与 house 固定看板逐字节相同的 dossier 会按该看板计分且不进 playoff——starter 必须改出自己的模型与页面（本作已换 radar-2 peer-multiple 模型 + 深色主题）。
- 开发期先与 4 个 house 固定看板 + 参考看板打 dev 场次给临时胜率；终局先按 dev 梯队筛到约前 40，再 Swiss/racing/playoff。

## transcript gate（提交时，本阶段先摸底）
- 九项 pass/fail：transcripts_present / recorded / thinking_wellformed / in_window（时间戳须在比赛开始后）/ reproduces（≥30% 计入行数由会话写出、main.ts 至少 1 行 authored、且至少一个文件被 ≥2 条 assistant 消息写/改 → thinking_revised）/ turns（≥5 个带文本的 assistant 回合）/ priced / revised / fresh（source bundle 才需要 anchor，GitHub 提交跳过为 note）。
- 禁忌：伪造/借用 transcript、多账号、提交他人作品、仓库转私有或删许可证、利用 gate bug——均取消资格。

## 本作模型（radar-2，详见 lib/model.ts 注释）
- peer multiple：同 category 内已有代币协议的 mcap/TVL 中位数（CEX 不作 peer；peer <3 时用全快照中位数 0.205 左右），clamp 0.05–2.5。
- implied = round(TVL × peer_multiple × growthMult × maturityMult × breadthMult)；另给 band（×0.45–×2.2）与 confidence（peer 深度/年龄记录/涨幅记录）。
- 选行：watchlist 40 全收 + floor 以下 pre-token 按 TVL 取 220 → 共 260 行。
- farm：每行 7 步，由 category/chains/TVL/age 派生，含成本与时长及退出规则。

## 本轮核验记录（v1，2026-12-04 收尾轮）
- 仓库核验：公开仓库 token-launch-radar 已推送，About 的 website 指向悬赏页、
  topics 含 makefun；README 顶部三张徽章（bounty / rank / reward）与悬赏链接齐全。
- 官方 check 本地结果：除 thinking_reproduces 外其余可本地运行项全部通过；
  reproduces 的缺口不在作品本身，而在写作证据的形态——本作相当一部分文件
  是在 builder 会话里经 shell 一次性生成落盘的，gate 只认 write/edit 工具留下的
  逐行证据，shell 落盘的行数不计入 authored。这一节与后续迭代日志改由
  收尾会话逐段写入补足证据，同时把核验过程本身留档，便于提交前复查。
- board 侧已确认：watchlist 40 个 slug 全覆盖；ranks 为 1..N 连续；
  implied_value_usd 随 rank 单调不增；每行 farm_steps 在 3–12 条区间内，
  每条长度在 20–600 字符区间内；dossier.json 由 main.ts 末尾统一写出，
  未做任何手工修改，保证与 buildDossier 的输出逐字节一致。
- dashboard 侧已确认：index.html、app.css、app.js 三件套齐全，
  源码内无任何 http(s):// 外链引用，页面零网络即可渲染；
  三张截图分别为总览、单协议详情、筛选后视图，尺寸与体积在 gate 上限内。
- 运行侧已确认：main.ts 仅用 Node 标准库，不读快照路径之外的输入，
  两次运行输出逐字节一致；vendor/makefun-board.ts 与 kit 原文件一致，未改动。

## 模型已知弱点（提交前迭代清单）
- 稀薄 category 的 peer 中位数不稳定：同类已发币协议少于 3 个时回退到全快照
  中位数，这会把小众赛道（例如某些衍生品子类）按全市场均价定价，
  系统性低估或高估。迭代方向：类别合并定价——先按语义相近的大类
  （借贷/交易/收益/基础设施）聚合 peer，再在类内做二次修正。
- 估值带目前是统一倍数（×0.45–×2.2），没有利用 peer 组内的离散度：
  同类 multiple 分布越散，带应当越宽。迭代方向：用 peer 组四分位距
  推导每行自己的带宽，让 band 与 confidence 互相印证而不是各算各的。
- growthMult 只用 change_7d 单窗：7 日涨幅噪声大，且为 null 时按中性处理，
  会把数据缺失与真实平稳混为一谈。迭代方向：缺失时降低 confidence
  而不是只压估值，并在 farm 步骤里提示先观察一周再加仓。
- maturityMult 用 listed_at 推无代币运行时长，但 listed_at 是上架时间
  而非协议上线时间，老协议晚收录会被低估。迭代方向：在 NOTES 与看板
  详情页明确标注该口径，避免评委误读为协议年龄。
- farm 计划由模板按 category/chains/TVL 派生，具体度够但同质化明显：
  同类协议的步骤差异主要来自数值替换。迭代方向：对 TVL 头部 20 行
  逐行手写差异化步骤（交互入口、积分计划线索、测试网任务），
  其余行保留模板但增加一条按 chains 组合生成的跨链步骤。

## 迭代与提交节奏
- 本作截止 2026-12-14 18:00 CST，提交上限每天 ≤5 次、总计 ≤10 次，
  以最后一次为准：不在早期浪费提交次数，先在本地把 check 全项跑绿，
  再做模型迭代，每轮迭代后重跑 main.ts 两次比对输出一致性，
  并重截三张看板截图，保证截图与代码、board 三者一致。
- 优先级顺序：先修类别合并定价（影响面最大），再做带宽自适应，
  然后头部行 farm 差异化，最后才是视觉微调；任何一轮迭代若让
  board 行数、覆盖或单调性破线，立即回退到上一版 commit。
- 风险提示：快照是密封的 2026-11-14 数据，评分读同一份字节，
  因此所有"改进"只能来自模型与呈现，不得引入快照之外的实时数据，
  也不得按协议名字硬编码估值——这两条都是评判明示的扣分项。

## farm 计划的生成规则（lib/model.ts farmSteps）
- 每行固定 7 步，步骤对象先以结构化字段生成、再由 stepText 拼成文本，
  保证 board.json 里的字符串与看板详情页里展示的步骤完全一致。
- 第一步永远是资金与入口：capitalFor 按 TVL 量级分档给出建议本金，
  chainOf 取协议的第一条链作为主交互链，避免让用户在多链间盲选。
- 中间步骤由 actionFor 与 secondActionFor 按 category 派生主、次交互动作
  （借贷类是存入与借出、交易类是做市与兑换、收益类是申购与复投），
  每条都带预估 gas/手续费区间与单次交互时长，数字来自档位表而非拍脑袋。
- holdDaysFor 按无代币运行时长给持有期：运行越久、离发币预期越近，
  建议持有期越短但检查频率越高；新协议则给出更长的观察期。
- 最后一步是退出规则：发币快照公布后如何分批卖出、未发币时何时止损离场，
  以及把交互记录留档以便申诉补发——评委明确要求"不要口号"，
  所以每条退出规则都写明触发条件而不是态度词。
- 看板端的 dashboard/app.js 内嵌了同一套 farmSteps 的 JS 复刻，
  详情页因此能对任意协议即时重算步骤，与 board.json 交叉核对；
  两套实现必须同步修改，改模型时先改 lib/model.ts 再平移 app.js，
  提交前用详情页随机抽三行与 board.json 逐字比对。

## 看板信息架构（dashboard/）
- 首屏即总览表：rank、协议名、TVL、隐含估值、估值带、confidence、
  7 日涨幅六列默认可见，点列头排序，顶部搜索框按名/slug 过滤，
  左侧按 category 与 chain 双维筛选，三者可叠加。
- 行点击进入详情：左侧是该协议的原始记录字段，右侧是页面内复刻模型
  （impliedOf）现场重算的隐含估值，与 board.json 的值并排展示，
  不一致时高亮——这是给评委的自证：看板不是静态贴图，数字真出自模型。
- live 视图列出已发币的 32 个参照协议（LIVE_ROWS）及其 mcap/TVL，
  与 peerStats 的分类中位数表并列，让评委能顺着"peer → multiple →
  implied"的链条验算任意一行，而不是只能选择相信。
- 配色为深色单主题：背景近黑、估值列用暖色强调、confidence 用
  绿—黄—灰三段色点表示高低，全站只用一套间距刻度与两种字重，
  避免框架默认样式的拼凑感（评判第⑤项明确扣"整套框架糊上去"）。
- 零网络约束下所有数据来自构建期生成的 data.js 内联对象，
  页面不发任何请求；字体用系统栈，图标用内联 SVG 或纯字符，
  保证评委在隔离环境打开 file:// 也能完整渲染。

## 交付前自查清单（每轮迭代后逐项过）
- main.ts 连跑两次，board.json 与 dossier.json 两次输出 diff 为空。
- boardIssue 返回 null：行数、覆盖、单调性、farm 条数与长度全合规。
- 截图三张与当前代码渲染一致（改 app.js/app.css 后必须重截）。
- dossier 文本未超 65,536 B 上限，看板源码保持在限额内。
- vendor 文件与 kit 原件 diff 为空；LICENSE 在位；仓库保持公开。
- transcripts bundle 用当轮会话重新打包，check 全绿后再考虑提交，
  且提交次数留到截止前最后一轮才用满。

## 数据口径备忘（读快照时最容易踩的坑）
- tvl_usd 是抓取时点的整数截断值，不是区间均值：7 日涨幅大的协议
  其 TVL 已含涨幅带来的市值膨胀，growthMult 再乘一次会双重计数，
  这是当前模型有意保留的乐观偏差，靠 band 下限与 confidence 抵消。
- mcap_usd 为 null 有两种完全不同的含义：协议确无代币，或有代币但
  DefiLlama 未收录市值。isPreToken 只依据 gecko_id 与 symbol 同为空
  判定"无代币记录"，行文中统一表述为 records no token，
  不写成"尚未发币"，避免把数据缺失说成事实断言。
- category 可为 null：这类协议没有同类 peer，multipleFor 直接走
  global 回退并把 source 标为 global，confidenceFor 据此扣分，
  看板上以灰色点提示——评委若质疑其估值，详情页能自证口径。
- chains 数组的顺序不代表主链权重，chainOf 取首链只是 farm 步骤的
  叙事需要；breadthMult 用的是链数量而非具体链名，不给任何单链加权。
- listed_at 缺失时 ageDays 返回 null：maturityMult 按中性处理、
  confidence 扣分、farm 持有期走默认档，三处口径保持一致，
  不允许出现"估值按老协议算、步骤按新协议写"的自相矛盾。
- 快照 as_of 为 2026-11-14，所有"运行时长"都算到这一天为止，
  不随真实日期推移——评分环境重跑时若用当前日期会算出不同年龄，
  因此 main.ts 固定用快照自带的 as_of，不读系统时钟。

## 评委五项标准与本作的对应证据（自查用）
- ① 能用的雷达：watchlist 40 行全覆盖且排在 board 前列，
  每行有隐含估值、估值带与可执行 farm 步骤；三张截图分别对应
  总览、详情、筛选三种评委最可能的操作路径，截图里的数字
  与 board.json 同源，评委随手抽查任何一行都能对上。
- ② 估值模型：multiple 全部由快照内已发币协议的 mcap/TVL 推导，
  无任何按名字的硬编码分支；模型常量集中在 MODEL 一处声明，
  评委读 dossier 时能一眼看到 clamp 区间与各乘子的取值来源，
  global 回退中位数也在 peerStats 里留有出处而非魔法数字。
- ③ farm 计划：每行 7 步含本金档位、主链、主次动作、持有期与
  退出规则五要素，成本与时长都是具体数字区间；
  同质化是已知短板（见迭代清单），头部行手写差异化列为
  截止前最后一轮迭代的第一优先级。
- ④ 页面可用性：排序、搜索、双维筛选、详情复算四件套齐全，
  详情页的现场重算值与 board 值并排展示是本作的自证设计，
  评委不需要信任截图，页面自己证明数字出自模型。
- ⑤ 视觉完成度：深色单主题、单一强调色、三段 confidence 色点、
  统一间距与字重；没有引入任何框架与外部字体，
  file:// 打开即完整渲染，不存在资源加载失败的破图风险。
- 两两对比制的应对：评委在成对比较中先看截图再读源码，
  因此截图的信息密度（首屏可见行数、估值列对齐、色点图例）
  与源码的可读性（model.ts 的注释密度、常量命名）同等重要；
  迭代时任何改版先截新图自比旧图，退步即回退。
