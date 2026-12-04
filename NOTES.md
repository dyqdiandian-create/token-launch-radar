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
