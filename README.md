# Jev Lab · TypeSafe Jev 可视化案例

**Jev** 是 TypeSafe 公司的 System One 模型：它读懂自然语言，但不生成文字，只回答你定义好的类型化问题（Choice / Score / Noul），约 100 毫秒返回校准过的概率与置信度，输入 $0.042/Mtok、输出免费。代码掌控流程，Jev 只在需要"常识判断"的节点给出一个可阈值化、可排序、可组合的数字。

本仓库是一套学习材料 + 可运行的 Web 应用：多个场景按学习路径排列，每个场景都展示**发给 Jev 的原始问题、返回的概率、延迟与费用**，以及"如果用 LLM 做同样的事"的成本基线；其中一部分场景把 Jev 与 Claude（经 AWS Bedrock）组合使用。

## 快速开始

```bash
npm install
cp .env.example .env          # 填入 TYPESAFE_API_KEY（https://console.typesafe.ai/keys）
                              # Claude 走 AWS Bedrock：AWS_PROFILE / AWS_REGION 已有默认值
npm run check-env             # 探测 Jev 与 Bedrock 各层级，打印延迟与费用
npm run dev                   # 后端 http://localhost:8787 + 前端 http://localhost:5173
npm run smoke -- p0           # 用真实 API 跑一次三原语示例（场景名 a1…c5 同理）
npm test                      # vitest（shared + server）
```

后端换了端口时，用 `API_PROXY_TARGET=http://127.0.0.1:8788 npm run dev -w @jev/web` 让 Vite 代理指过去。

可选：安装 TypeSafe 的 Claude Code 技能，让编码助手熟悉 Jev 的 API 与模式：

```bash
claude plugin marketplace add typesafe-ai/skills
claude plugin install typesafe@typesafe-ai
```

## 学习路径

| # | 场景 | 证明了什么 | 成本下降（预估 → 实测） |
|---|---|---|---|
| 1 | **A1 原语实验室** ✔ | 三种原语的返回形状；~100ms 可嵌入 UI；字面理解与数数陷阱 | 判断步骤 ≈99% |
| 2 | **A2 工单分流看板** ✔ | speculative fan-out、置信度路由、"判断即数据"（改阈值零推理） | ≈99%，重排额外省 100% |
| 3 | **A4 一致性与校准对比** ✔ | 用自己的数据复现 Jev vs Claude 的稳定性 / 延迟 / 成本 | 实测：Jev 比 Claude 快 9–17×、便宜 200–635× |
| 4 | **B1 护栏 + 模型路由** ✔ | Jev 作为 Claude 前面 1% 成本的分流器与护栏 | 分类步骤 ≈99%（实测 90×）；端到端实测 87% |
| 5 | **B2 引用核验** ✔ | 生成者与检验者分离，用 LLM 千分之几的成本核查引用 | 核验步骤实测 66×（98.5%）；端到端 ≈29% |
| 6 | **A3 文档逐行语义搜索** ✔ | 无 embedding 的检索；Choice 概率和为 1 必须配存在性 Noul | 检索步骤实测 50×（98.0%）；相对向量检索不省钱，优势是零索引与"文档未涉及"判定 |
| 7 | **B3 RAG 段落守门人** ✔ | 证据筛选与提示注入检测；让 LLM 敢于反驳错误前提 | 守门步骤实测 73×（98.6%）；端到端另省生成阶段输入 tokens |
| 8 | **B4 智能家居助手** ✔ | 带概率的 function calling；数字留给正则；高风险动作更高门限 | 纯指令实测 68×（98.5%）；20 条混合流量 ≈ 85% |
| 9 | **C1 作业按细则评分**（教育） ✔ | 行业判断：细则 Noul + 情境 Score，内容与表达分开，低置信度交老师；Claude 反馈由 Jev 核验 | 评分步骤实测 99×（99.0%）；含反馈端到端 ≈ 66% |
| 10 | **C2 患者留言分诊**（医疗） ✔ | 行业判断：分诊可以，诊断不行；红旗硬规则，化验值由代码比较，明示不问 Jev 的问题 | 分诊步骤实测 94×（98.9%）；16/16 泳道命中 |
| 11 | **C3 公告重大性判断**（金融） ✔ | 行业判断：判断文字不判断价格；事件类型 + 重大性 Score 排成待阅列表，明示不问买卖 | 判定步骤实测 87×（98.9%）；15/15 事件类型；15/15 泳道（同批数据调门限后） |
| 12 | **C4 VPP 调度通知与告警**（能源） ✔ | 行业判断：通知 × 站点逐对判断适用性、是否要求行动、是否测试、告警类别；kW / 百分比 / 时间窗由代码解析比较 | 判定步骤实测 79×（98.7%）；36/36 路由（9 题，含防泄漏的 addressed_to_one_site） |
| 13 | **C5 语义音乐盒**（创作） ✔ | 新方向：Jev 不生成音频，只给程序化创作提供语义控制信号；一次请求 7 题（音色 Choice、能量 / 明亮度 / 密度 / 张力 Score、鼓点 / 静音 Noul），浏览器用确定性四小节音序 + Web Audio 合成；手动混音、变奏、WAV 导出零推理 | 参数判断步骤实测 88×（98.9%）；只比 7 个参数的 JSON 输出，不与音频生成模型虚比 |

表中的倍数与百分比都只算"判断步骤"或注明的端到端流程。两个横向专题：

- **成本模型**（[`docs/05-成本模型.md`](docs/05-成本模型.md)）：LLM 基线用 Jev 实际收到的输入 tokens，加每个场景假设的输出 tokens，按 Claude 公开价计算。判断 / 分类 / 核验 / 筛选步骤实测便宜 **50–635×**：A3 每次要读 12k tokens，只有 50×；A4 只读 1.1k，对 Opus 5 达到 635×。倍数主要由每次要读的上下文长度决定。含生成的端到端流程实测省 **29%（B2）/ 47%（B3）/ 85%（B4）/ 87%（B1）**，因为生成仍要 LLM，Jev 只是让生成发生在必要处。Jev 不占优的地方：相对向量检索贵约三个数量级，也永远不如确定性代码（正则、字符串匹配都放在 Jev 之前）。
- **行业场景适用性**（[`docs/06-行业场景适用性.md`](docs/06-行业场景适用性.md)）：只有一条判断标准，"细心读者只凭这段文字、用常识就能下的类型化判断"。判断分三类：文字说了什么，交给 Jev；专业多步推理，Jev 弱；数字 / 物理 / 时间 / 感知，Jev 不能做。按这三类拆解了教育、医疗、金融、能源 VPP、自动驾驶五个行业，对应 C1–C4。另有三条实践规则：进高风险领域前先量准确率；门限附近会漂移，要留灰区给人；代码先行。

## 同类决策模型横向对比

System One（决策模型）是 2026 年 9 月起冒出来的一类模型：读 state + 一组定好答案的类型化问题，返回每个选项的校准概率，不生成文字。Jev 之外还有若干同类，都用同形的 `POST /v1/systemone`。下表把本仓库关注的六款放在一起——**一句话：选 Jev / 微软要托管省心，选 Laya / Strands / vLLM d3 要开源自托管，选 Clef-omni 要开源权重 + 托管 + 多模态（含音频 / 视频）**。逐一深读见各自的对比文档。

| 维度 | **Jev**（TypeSafe） | **Microsoft-Decision-1**（微软） | **Cloudflare Clef-omni** | **Laya**（Convai） | **Strands Decider 2B / Gemma 4**（AWS） | **vLLM d3**（Semantic Router） |
|---|---|---|---|---|---|---|
| 形态 | 闭源托管 API | 闭源托管 API | 开放权重 + 托管 | 开放权重 | 开放权重 | 开放权重 |
| 许可 | 商用托管 | 商用托管（Direct from Azure） | Apache 2.0（Workers AI 托管） | Apache 2.0 | Apache 2.0 | Apache 2.0 |
| 价格（输入 / 输出） | $0.042 / Mtok · 免费 | **同价** $0.042 / Mtok · 免费 | $0.15 / Mtok · 免费（约 Jev 的 3.6×；另有 9B Clef-flash $0.038，已低于 Jev） | 自托管 $0（仅算力） | 自托管 $0（仅算力） | 自托管 $0（仅算力，无官方托管 API） |
| 底座 | 未公开 | Qwen3.5-9B 后训练 | Qwen3-Omni-30B-A3B-Instruct 后训练（30B 总 / 3B 激活 MoE，LoRA） | ModernBERT-large 421M（英文）等 | Qwen3.5-2B-Base 1.9B + pointer 头（10-01 首发）；另有 Gemma 4 四档 E2B / E4B / 12B / 26B-A4B（10 月下旬，只读文本） | Qwen3.8-27B（d3）/ Qwen3.5 各档（0.8B–9B），均带视觉编码器 |
| 上下文窗口 | 每请求 64k | 32,768 | 托管 64,000 | 英文 512 / 多语言 1,024–8,192 | 3,072–4,096 | 未公开 |
| 输入类型 | 文本 | 纯文本 | **文本 / 图像 / 音频 / 视频**（≤ 4 图、≤ 4 段音频各 300s、≤ 2 段视频各 60s） | 文本 | 文本（`--vision` 可读图像，未训练） | 文本 / JSON / 图像（每档均带视觉编码器，≤ 多图各 1.6MP） |
| 运行处 | TypeSafe API / Workers AI / OpenRouter | Foundry / OpenRouter | Workers AI（`@cf/cloudflare/clef-omni`；权重可从 HF 下载自托管，单张 H200≈64GB） | 本机 / 自有 GPU / Docker | 本机 / Mac / CPU / GPU / Docker | 自托管（`vllm-sr serve`，ROCm/CUDA；无托管 API） |
| 零样本准确率 | 第三方 0.727；微软表 82.3% | 微软自测 **83.5%** | 意图分类领先（Banking77 94.8 / CLINC150+OOS 97.7 macro-F1）；推理 / 工作流弱于 Clef（GPQA 47.4 vs Jev 78.3） | 基础 0.362，微调后 0.766 | JevBench **0.779**（180/231）；Gemma 4 档 E4B 81.0% / 12B 86.6% / 26B-A4B **89.6%** | 内测文本榜 64.1（领先 Jev 60.1）、视觉榜 71.6（均自测） |
| 校准（ECE 越低越好 / 分制越高越好） | ECE 0.144 / 0.246（第三方） | 92.2 分（微软表） | Brier 校准训练（label-smoothing + Brier）；具体 ECE 未单列 | 出厂 ECE 0.466，温度校准后 0.081 | ECE **0.072**（出厂即校准） | 未单列（训练同属 System One 校准目标） |
| 延迟 | 第三方 p50 236–276 ms；本仓库本地 0.35–0.8 s | 微软自测 85 ms；OpenRouter 外部 p50 0.19–0.27 s | 自测文本约 130 ms、图像约 150 ms；21s 带声视频约 1.5 s | T4：1 题 33–40 ms；无网络往返 | RTX 3090 单题中位 115 ms；Gemma 4 档单张 H100 中位 102–245 ms | 单张 MI325X：d3 文本 84 ms / 带图 342 ms；小档 21–30 ms |
| 微调 | 不支持 | 不支持（无权重） | 支持（权重 Apache 2.0；Cloudflare 另有 RL 微调平台） | 支持 | 支持（自带技能 + 训练脚本） | 支持（权重 Apache 2.0，`transformers` + `trust_remote_code`） |
| 第三方榜 Decision Index | 60.11（并列第二） | 尚未收录 | 自测领先意图榜；综合 Index 口径随版本变动（Clef 家族 v0.3.1） | — | 21.75（第 84） | 自测 64.1（v0.3.1 文本）/ 视觉 71.6，均为团队内测 |
| 本仓库接入 | 全部场景的基准 | **不接**（闭源 / 付费 / 不能离线回放） | 未接（Workers AI 托管、按量计费，可自托管后复用回放脚本；多模态场景才体现其价值） | B4 实测 3→12/20（`scripts/laya-replay.ts`） | 可复用回放脚本（接口同形） | 未接（需自托管 + `trust_remote_code`，可复用回放脚本；小档适合边缘路由） |
| 详读 | — | [`docs/09`](docs/09-Jev与Microsoft-Decision-1对比.md) | [`docs/11`](docs/11-Jev与Clef-omni对比.md) | [`docs/08`](docs/08-Jev与Laya对比.md) | [`docs/10`](docs/10-Jev与Strands-Decider对比.md) | [`docs/12`](docs/12-Jev与vLLM-d3对比.md) |

怎么选：

- **要成熟度、最高校准、第三方榜位，不绑云厂商** → **Jev**。本仓库所有场景都用它的零样本用法。
- **已在 Azure 上、要 SLA + 统一账单的托管决策模型** → **Microsoft-Decision-1**：和 Jev 同形同价，差别是由 Azure 卖，而非判断质量更强；详见 [`docs/09`](docs/09-Jev与Microsoft-Decision-1对比.md)。
- **要图像 / 音频 / 视频输入，或要"开源权重 + 托管两头占"** → **Cloudflare Clef-omni**：唯一既开放权重（Apache 2.0、可下载自托管）又在 Workers AI 托管、且一次调用就能读**文本 / 图像 / 音频 / 视频**的一款（30B-A3B MoE，基于 Qwen3-Omni）。它在意图分类上领先，但推理 / 工作流弱于纯文本的 Clef，代价是贵约 3.6×（$0.15）。只要文本便宜路由，9B 的 Clef-flash（$0.038）已低于 Jev。详见 [`docs/11`](docs/11-Jev与Clef-omni对比.md)。
- **要开源、要全套尺寸从边缘到服务器一条线铺** → **vLLM d3**（Decision 3.0）：Semantic Router 开源的多模态族，5 档 0.8B→27B 全 Apache 2.0、均带视觉编码器，自测榜领先但无官方托管 API，需 `trust_remote_code` 自托管。小档（d3-lite/nano）适合边缘路由与守卫，27B d3 做高精度判断。详见 [`docs/12`](docs/12-Jev与vLLM-d3对比.md)。
- **数据必须留在内网、要微调、要零边际成本** → 纯开源两款。**Strands Decider 2B**（[`docs/10`](docs/10-Jev与Strands-Decider对比.md)）零样本质量明显高于 **Laya**（[`docs/08`](docs/08-Jev与Laya对比.md)），窗口也更大；Strands 首发 2B 之后又出了 Gemma 4 四档（E2B / E4B / 12B / 26B-A4B），要更高准确率可直接换 12B（86.6%）或 26B-A4B（89.6%），接口与问法不变。Amazon 内部工单系统已用 E4B（SageMaker `ml.g5.xlarge`）替换 Claude Sonnet 4.6，每百万工单从约 $22,200 降到约 $500、单次耗时 −78%，是目前唯一公开的生产替换案例。Laya 的强项是多语言路由与极小的英文检查点。两者都自带与 Jev 同形的 `/v1/systemone`，`scripts/laya-replay.ts` 可近乎原样复用，建议都从 B4 智能家居助手起步。
- **[Strands_Decider 介绍](docs/Strands_Decider_BD_SA_Brief_20261108 2.html)**

> 表中数字除本仓库 B4 实测外均为各家自测或第三方引用，口径不一（尤其延迟不可直接横比：托管含网络往返，自托管在实例内；d3 与 Clef-omni 的榜位多为团队内测）。详见各对比文档的来源标注。Clef-omni 资料：[Cloudflare Workers AI 模型页](https://developers.cloudflare.com/workers-ai/models/clef-omni)、[发布博客](https://blog.cloudflare.com/clef-faster-cheaper-multimodal/)、[HF 模型卡](https://huggingface.co/Cloudflare/clef-omni)；vLLM d3 资料：[HF 合集](https://huggingface.co/collections/vllm-sr/decision-30)、[d3 模型卡](https://huggingface.co/vllm-sr/d3)、[Semantic Router 仓库](https://github.com/vllm-project/semantic-router)。

## 部署到 AWS

在线演示：**https://dsctx8euz6le2.cloudfront.net** （公网模式，见下；需要登录，账号由管理员分配）。

`infra/` 是一个 CDK 栈：S3（私有桶 + OAC）放前端，API Gateway（HTTP API）+ Lambda 跑 Hono 后端，同一个 CloudFront 分发对外。站点和 `/api/*` 都要先经 Cognito 登录（Lambda@Edge，见 [aws-is-how/security/site-auth](https://github.com/liangruibupt/aws-is-how/tree/master/security/site-auth)）；公网模式下 A4 真实实验和花费计数重置关闭、每实例花费上限 $5、直连 API Gateway 会因缺少 CloudFront 注入的校验头而 403。步骤与取舍见 `docs/07-部署.md`：

```bash
echo "ORIGIN_VERIFY_SECRET=$(openssl rand -hex 24)" >> .env
set -a; source .env; set +a
AWS_PROFILE=global_ruiliang npm run deploy      # vite build + cdk deploy
```

## 截图

所有图片在 `docs/screenshots/`。

<table>
  <tr><td align="center" valign="top"><img src="docs/screenshots/home.png" width="420" alt="首页总览（截于前 8 个场景完成时）"><br><sub>首页总览（截于前 8 个场景完成时）</sub></td><td align="center" valign="top"><img src="docs/screenshots/p0-shell.png" width="420" alt="P0 阶段的应用外壳（当时 8 个场景都还在规划中）"><br><sub>P0 阶段的应用外壳（当时 8 个场景都还在规划中）</sub></td></tr>
  <tr><td align="center" valign="top"><img src="docs/screenshots/a1-quickstart.png" width="420" alt="A1 原语实验室：三原语的概率分布、延迟与费用"><br><sub>A1 原语实验室：三原语的概率分布、延迟与费用</sub></td><td align="center" valign="top"><img src="docs/screenshots/a1-counting.png" width="420" alt="A1 数数：逐项问 Noul，由代码求和"><br><sub>A1 数数：逐项问 Noul，由代码求和</sub></td></tr>
  <tr><td align="center" valign="top"><img src="docs/screenshots/a2-board.png" width="420" alt="A2 工单分流看板：10 题一次请求，按置信度分泳道"><br><sub>A2 工单分流看板：10 题一次请求，按置信度分泳道</sub></td><td align="center" valign="top"><img src="docs/screenshots/a2-sliders.png" width="420" alt="A2 阈值滑杆：改门限即重排，零推理"><br><sub>A2 阈值滑杆：改门限即重排，零推理</sub></td></tr>
  <tr><td align="center" valign="top"><img src="docs/screenshots/a3-find.png" width="420" alt="A3 逐行语义搜索：218 行 Choice 定位答案所在行"><br><sub>A3 逐行语义搜索：218 行 Choice 定位答案所在行</sub></td><td align="center" valign="top"><img src="docs/screenshots/a3-absent.png" width="420" alt="A3 存在性 Noul：判定文档未涉及"><br><sub>A3 存在性 Noul：判定文档未涉及</sub></td></tr>
  <tr><td align="center" valign="top"><img src="docs/screenshots/a4-heatmap.png" width="420" alt="A4 一致性与校准：Jev vs Claude 重复 15 轮的热力图"><br><sub>A4 一致性与校准：Jev vs Claude 重复 15 轮的热力图</sub></td><td align="center" valign="top"><img src="docs/screenshots/b1-router.png" width="420" alt="B1 护栏 + 路由：拦截 / 人工 / Sonnet / Opus"><br><sub>B1 护栏 + 路由：拦截 / 人工 / Sonnet / Opus</sub></td></tr>
  <tr><td align="center" valign="top"><img src="docs/screenshots/b2-citations.png" width="420" alt="B2 引用核验：Claude 带引用作答，Jev 逐条核验"><br><sub>B2 引用核验：Claude 带引用作答，Jev 逐条核验</sub></td><td align="center" valign="top"><img src="docs/screenshots/b3-gatekeeper.png" width="420" alt="B3 RAG 守门：四个 Noul 筛证据、拦注入"><br><sub>B3 RAG 守门：四个 Noul 筛证据、拦注入</sub></td></tr>
  <tr><td align="center" valign="top"><img src="docs/screenshots/b3-ungated.png" width="420" alt="B3 对照：不守门直接把 top-10 交给 Claude"><br><sub>B3 对照：不守门直接把 top-10 交给 Claude</sub></td><td align="center" valign="top"><img src="docs/screenshots/b3-false-premise.png" width="420" alt="B3 错误前提：证据不支持时 Claude 敢于反驳"><br><sub>B3 错误前提：证据不支持时 Claude 敢于反驳</sub></td></tr>
  <tr><td align="center" valign="top"><img src="docs/screenshots/b4-home.png" width="420" alt="B4 智能家居：14 个 speculative 问题驱动虚拟房屋"><br><sub>B4 智能家居：14 个 speculative 问题驱动虚拟房屋</sub></td><td align="center" valign="top"><img src="docs/screenshots/c1-grading.png" width="420" alt="C1 作业评分：细则 Noul + 情境 Score，低置信度交老师"><br><sub>C1 作业评分：细则 Noul + 情境 Score，低置信度交老师</sub></td></tr>
  <tr><td align="center" valign="top"><img src="docs/screenshots/c2-triage.png" width="420" alt="C2 患者留言分诊：紧急度 + 红旗 + 科室"><br><sub>C2 患者留言分诊：紧急度 + 红旗 + 科室</sub></td><td align="center" valign="top"><img src="docs/screenshots/c3-filings.png" width="420" alt="C3 公告重大性：事件类型 + 重大性 Score 排成待阅列表"><br><sub>C3 公告重大性：事件类型 + 重大性 Score 排成待阅列表</sub></td></tr>
  <tr><td align="center" valign="top"><img src="docs/screenshots/c4-vpp.png" width="420" alt="C4 VPP：通知 × 站点逐对判断适用性"><br><sub>C4 VPP：通知 × 站点逐对判断适用性</sub></td><td align="center" valign="top"><img src="docs/screenshots/c5-sound-studio.png" width="420" alt="C5 语义音乐盒：雨夜车窗 → 暖弦 62 BPM、无鼓点"><br><sub>C5 语义音乐盒：雨夜车窗 → 暖弦 62 BPM、无鼓点</sub></td></tr>
  <tr><td align="center" valign="top"><img src="docs/screenshots/c5-sound-run.png" width="420" alt="C5 语义音乐盒：夜跑脉冲 → 拨弦 124 BPM、开鼓点"><br><sub>C5 语义音乐盒：夜跑脉冲 → 拨弦 124 BPM、开鼓点</sub></td><td align="center" valign="top"><img src="docs/screenshots/c5-sound-mobile.png" width="160" alt="C5 手机布局"><br><sub>C5 手机布局</sub></td></tr>
  <tr><td align="center" valign="top"><img src="docs/screenshots/cloud-c2.png" width="420" alt="公网 CloudFront 部署上的 C2"><br><sub>公网 CloudFront 部署上的 C2</sub></td></tr>
</table>

## 文档与目录

```
shared/   问题、阈值、权重、成本模型、数据集：唯一的"可审阅处"，前后端共用
server/   Hono API；唯一持有密钥的进程；封装 Jev（缓存 / 限流 / 计费）与 Claude（Bedrock runtime）
          server/.cache/jev/ 是提交到仓库的 Jev 响应缓存
web/      Vite + React 前端：场景页面、请求检视器、费用仪表、成本对比卡
infra/    CDK 栈：S3 + CloudFront + API Gateway + Lambda，Cognito 登录（见 docs/07）
scripts/  check-env（环境探测）· smoke 与 smokes/（每个场景的真实 API 冒烟）· latency-probe · warm-cache
          vendor-datasets（下载公开数据集）· a4-merge-results · verify-c5-browser · laya-replay（Jev vs Laya 回放）
docs/
  00-什么是Jev.md           System One 是什么、能做和不能做什么
  01-三种原语.md            Choice / Score / Noul 的形状与用法
  02-置信度与阈值.md        概率、置信度与门限怎么定
  03-与LLM的差异与局限.md   jaggedness：字面理解、算数、日期、多跳、context rot……
  04-设计模式.md            speculative fan-out、置信度路由、判断即数据、代码先行
  05-成本模型.md            LLM 基线的估算方法、预估表与全部实测回填
  06-行业场景适用性.md      哪些行业判断能交给 Jev，五个行业的拆解
  07-部署.md                AWS 部署步骤、公网模式与取舍
  08-Jev与Laya对比.md       开源 Laya 的对比、场景筛选、B4 实测
  09-Jev与Microsoft-Decision-1对比.md  托管闭源对位物：同形同价，差别在 Azure 分发；本仓库不接它
  10-Jev与Strands-Decider对比.md       开源对位物（AWS，Apache 2.0）：Laya 的更强替身，2B + Gemma 4 四档，可复用回放脚本
  11-Jev与Clef-omni对比.md     开源权重 + 托管 + 多模态（含音频/视频）：多模态是卖点，非判断升级
  12-Jev与vLLM-d3对比.md       全尺寸开源多模态族（0.85B–27B，均带视觉）：边缘到服务器一条线铺
  Strands_Decider_BD_SA_Brief_20261108 2.html    Strands_Decider Briefing
  scenarios/               每个场景（A1–C5）的问题清单、组合逻辑、实测记录；README 是索引
  results/                 A4 实验、C5 浏览器验证、Laya 回放的原始结果 JSON
  screenshots/             上面的截图
  examples/                c5-rain.wav：浏览器合成的 C5 示例音频
  superpowers/             设计稿 specs/2026-09-22-jev-lab-design.md 与实施计划 plans/
```

## 约定

- 演示数据为英文（Jev 英文准确率最高），界面与文档为中文。
- Claude 经 AWS Bedrock runtime 调用，模型层级与价格集中在 `shared/src/pricing.ts`（Sonnet 5 / Opus 5 为主，Sonnet 4.6 / Opus 4.6 作对照，Fable 5.1 可选）。
- `server/.cache/jev/` 中的 Jev 响应缓存会提交到仓库，新 clone 无 key 也能回放演示；A4 实验永远绕过缓存。
- 数据集：GitHub 服务条款（CC0 1.0）、RFC 7519（IETF Trust，保留版权声明），其余为合成数据。
