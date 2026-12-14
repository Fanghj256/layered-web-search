**中文** | [English](README.en.md)

![分层联网搜索 · 按需升级取证，核实原文后再下结论](assets/readme/hero.webp)

# 分层联网搜索

查一份公告的文号，找到发布机构的原文就能核实。要把报名截止日期写进对外通知，还得查有没有延期公告，并交叉核对日期。至于值不值得报名，留给人判断。

[`AGENTS.md`](AGENTS.md) 让智能体先判断要不要查、查到哪一步。需要完整调研时，再加载 [`web-research`](skills/web-research/SKILL.md)。

![无需联网就直接回答，评价和探索交给人。事实问题分轻核实和完整调研，按需使用 Exa 检索、正文抓取、浏览器或站点专用工具。每条结论附来源链接和核实状态。](assets/readme/workflow-zh.svg)

## 快速开始

以下以 ZCode 3.x 的用户级配置为例。在仓库根目录用 Bash 执行命令，配置对所有工作区生效。其他客户端、浏览器安装和排错见[配置教程](docs/配置教程.md)。

1. **安装判断规则**。如果已有 `~/.zcode/AGENTS.md`，请跳过复制命令，手动合并本仓库的「联网搜索」一节。

   ```bash
   mkdir -p ~/.zcode
   cp -i AGENTS.md ~/.zcode/AGENTS.md
   ```

2. **安装调研技能**。默认用中文版。若要用英文指令，把源文件换成 `skills/web-research/SKILL.en.md`，目标文件名仍为 `SKILL.md`。

   ```bash
   mkdir -p ~/.zcode/skills/web-research
   cp -i skills/web-research/SKILL.md ~/.zcode/skills/web-research/SKILL.md
   ```

3. **接入 Exa MCP**。将[配置示例](examples/config/zcode-mcp.json)中的 `exa` 合并到 `~/.zcode/cli/config.json` 的 `mcp.servers` 下，保留其他服务。把占位符替换为 [Exa 控制台](https://dashboard.exa.ai)生成的密钥，只保存在本机。匿名使用时删除整个 `headers` 字段及其前面的逗号，匿名请求有频率限制。

   ```json
   {
     "mcp": {
       "servers": {
         "exa": {
           "type": "http",
           "url": "https://mcp.exa.ai/mcp?tools=web_search_exa,web_fetch_exa,web_search_advanced_exa",
           "timeoutMs": 60000,
           "headers": { "x-api-key": "YOUR_EXA_API_KEY" }
         }
       }
     }
   }
   ```

4. **新开会话验证**。在「设置 → MCP」确认 `exa` 已连接，检查上面列出的三个工具是否可用。选一份具体公告，先问文号，再用「联网搜索」开头追问截止日期。前者应核对原文后停止，后者应启动完整调研并附来源与状态。

## 核心架构

**查证深度由问题决定，工具按需选择。** 一项事实能由单一权威来源确定时，检索一次并核对来源即可。涉及对外材料、决策依据、名额、截止日期、费用、文献引用或来源冲突时，走完整流程。

| 层级 | 工具 | 何时使用 |
| --- | --- | --- |
| ① 检索 | `web_search_exa` | 用 1–2 个宽泛查询定位原始出处。摘要只作线索。 |
| ② 读正文 | `web_fetch_exa` | 从正文核对数字、文号、日期和引文。有缺口时用 `web_search_advanced_exa` 限定机构、时间或域名再查。 |
| ③ 浏览器兜底 | `ego-browser` 或 `playwright-cli` | 动态渲染或登录要求导致抓取失败时，按站点可信度选择会话。 |
| ④ 站点专用通道 | `gh`、`curl` 或专用 API | 查代码可直接用 `gh search code`，取结构化数据可直接调用站点 API。 |

完整调研先确认日期和时间范围，关键事实至少用**两个独立来源**交叉核对。每条结论附来源链接、适用时间和「已证实 / 未证实 / 时效未知」之一。来源冲突就列出分歧，拿不到原文就说明未能核实。用户当次指定的格式和篇幅优先，除非明确要求去掉标注，否则保留状态。

### 浏览器兜底为什么拆成两个工具

选择依据是**这个页面能否使用你的真实登录态**。前两层无需安装浏览器工具。

- **③a `ego-browser`** 复用本机浏览器的登录态和 Cookie，适合可信站点。需要扫码或验证码时，你可以接手。
- **③b `playwright-cli`** 默认使用独立的内存配置，关闭后清除。陌生短链或不可信页面用这一路，避免带入日常账号。

这两种浏览器都在本机运行。若原文只能通过本机的内网或 VPN 访问，远端抓取失败后可以改用本机浏览器。

### 哪些问题交给人

智能体可以核对某个版本是否发布、某条修复是否合入。要判断项目是否适合自己，建议亲自看 issue 讨论和提交记录。找人、找灵感或找对标项目时，也应由人浏览社区讨论和作者的长期记录。

## 软触发与硬触发

默认用**软触发**。模型按 `AGENTS.md` 分档，看到「联网搜索」就应走完整流程。长会话中模型可能漏判。

**硬触发**适合需要显式注入流程的场景。可手动调用 [`/research`](examples/commands/research.md)，或配置[关键词钩子](examples/hook/research-trigger.py)在命中「联网搜索」时自动注入。两种方式都会让简单查询也走完整流程。

同一模型、同一复合任务，每种方式各跑 4 次。任务中嵌有一次简单查询，相比未配置策略的基线，软触发多用 **24%** 的 token，硬触发多用 **43%**。样本很小，不能据此推算其他任务的成本。

## 文件结构

| 路径 | 用途 |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | 常驻判断规则，含五个自检问题和七类情形 |
| [`skills/web-research/SKILL.md`](skills/web-research/SKILL.md) · [`SKILL.en.md`](skills/web-research/SKILL.en.md) | 完整调研流程与英文参考译本 |
| [`examples/config/zcode-mcp.json`](examples/config/zcode-mcp.json) | ZCode 的 Exa MCP 配置模板 |
| [`examples/commands/research.md`](examples/commands/research.md) | 可选的 `/research` 命令 |
| [`examples/hook/research-trigger.py`](examples/hook/research-trigger.py) | 可选的关键词钩子 |
| [`docs/配置教程.md`](docs/配置教程.md) · [`docs/setup-guide.md`](docs/setup-guide.md) | 安装、验证、排错、其他客户端和卸载步骤 |

## 成本

`AGENTS.md` 随会话加载，完整技能按需加载。Exa 费用取决于检索次数和抓取的页面，费率及免费额度以 [Exa 价格页](https://exa.ai/pricing)为准。

## 许可与致谢

本项目采用 [MIT 许可证](LICENSE)。四层取证思路参考了「黑猫道」的公开分享。
