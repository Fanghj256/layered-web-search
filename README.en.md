[中文](README.md) | **English**

![Layered Web Search · Escalate only when needed, verify against primary sources](assets/readme/hero-en.webp)

# Layered Web Search

An agency's original notice can settle a question about its document number. Before publishing the application deadline, check for extensions and corroborate the date. Whether to apply is a personal decision.

[`AGENTS.md`](AGENTS.md) tells an AI agent when to search and how much evidence to gather. The agent loads [`web-research`](skills/web-research/SKILL.md) only when the question calls for a full investigation.

![Answer directly when no search is needed. Leave judgment and exploration to people. For facts, choose a light check or full research. Use Exa search, full text, a browser or a site-specific tool as needed. Cite and label each claim.](assets/readme/workflow-en.svg)

## Quick start

These steps apply to all workspaces in ZCode 3.x. Run the Bash commands from the repository root. See the [setup guide](docs/setup-guide.md) for other clients, browser setup and troubleshooting.

1. **Install the rules.** If you already have `~/.zcode/AGENTS.md`, skip the copy command and merge the `联网搜索` section into your existing file. The rules are in Chinese.

   ```bash
   mkdir -p ~/.zcode
   cp -i AGENTS.md ~/.zcode/AGENTS.md
   ```

2. **Install the research skill.** The default instructions are in Chinese. For English, use `skills/web-research/SKILL.en.md` as the source and keep the destination filename `SKILL.md`.

   ```bash
   mkdir -p ~/.zcode/skills/web-research
   cp -i skills/web-research/SKILL.md ~/.zcode/skills/web-research/SKILL.md
   ```

3. **Connect Exa MCP.** Merge the [example](examples/config/zcode-mcp.json) entry for `exa` into `mcp.servers` in `~/.zcode/cli/config.json`. Keep any existing servers. Replace the placeholder with a key from the [Exa dashboard](https://dashboard.exa.ai) and keep it local. For rate-limited anonymous access, remove the entire `headers` field and the comma before it.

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

4. **Start a new session.** In **Settings → MCP**, check that `exa` is connected and all three tools listed above are available. Pick a specific notice and ask for its document number. Then ask for the deadline, starting the prompt with `联网搜索`. The first query should stop after checking the source. The second should run the full workflow and return labeled claims with links.

## Core architecture

**Choose the depth of verification first, then the tools.** For a single fact that one authoritative source can settle, search once and check the source. Use the full workflow for material you plan to publish, facts that inform decisions, quotas, deadlines, fees, literature citations or conflicting accounts.

| Layer | Tool | When to use it |
| --- | --- | --- |
| ① Search | `web_search_exa` | Start with one or two broad queries. Use snippets to locate original sources. |
| ② Full text | `web_fetch_exa` | Check figures, document numbers, dates and quotes in the original text. For gaps, refine the search by organization, date or domain with `web_search_advanced_exa`. |
| ③ Browser fallback | `ego-browser` or `playwright-cli` | If dynamic rendering or a login requirement blocks the fetch, choose a session based on how much you trust the site. |
| ④ Site-specific access | `gh`, `curl` or a dedicated API | Go directly to `gh search code` for code or to the site's API for structured data. |

Full research starts by establishing the date and time range. Cross-check key facts against **at least two independent sources**. Give each claim a source link, the period it covers and a label of **Verified**, **Unverified** or **Freshness unknown**. Report disagreements and flag any original text you could not verify. Follow the user's current format and length requirements. Keep the labels unless the user explicitly asks to omit them.

### Why the browser fallback is split into two tools

**Would you open this page while signed in to your own accounts?** The first two layers work without either browser tool.

- **③a `ego-browser`** shares your local browser's cookies and login state. Use it on trusted sites where you may need to take over for a QR code or CAPTCHA.
- **③b `playwright-cli`** uses an isolated, in-memory profile by default and clears it on close. Use it for unfamiliar short links or untrusted pages to keep your everyday accounts separate.

Both browsers run locally. If a remote fetch fails because the source is only available on your intranet or VPN, a local browser may still reach it.

### What to leave to people

An agent can check whether a version shipped or a fix was merged. To decide whether a project fits your needs, read its issue discussions and commit history yourself. When looking for people, inspiration or comparable projects, explore community discussions and contributors' past work firsthand.

## Soft and hard triggers

With the default **soft trigger**, the model follows `AGENTS.md` to choose the depth of research. The phrase `联网搜索` calls for the full workflow. In long sessions, the model may miss a cue.

A **hard trigger** inserts the workflow instructions directly. Run [`/research`](examples/commands/research.md) manually or configure the [keyword hook](examples/hook/research-trigger.py) to insert them whenever `联网搜索` appears. Either approach can send a simple lookup through the full workflow.

In a small test, one model ran the same task four times per trigger. The task included a simple lookup. Relative to a baseline without the strategy, token use rose **24%** with the soft trigger and **43%** with the hard trigger. The sample is too small to predict costs on other tasks.

## Repository layout

| Path | Purpose |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | Standing rules with five screening questions and seven categories |
| [`skills/web-research/SKILL.md`](skills/web-research/SKILL.md) · [`SKILL.en.md`](skills/web-research/SKILL.en.md) | Full workflow and English reference translation |
| [`examples/config/zcode-mcp.json`](examples/config/zcode-mcp.json) | Exa MCP configuration template for ZCode |
| [`examples/commands/research.md`](examples/commands/research.md) | Optional `/research` command |
| [`examples/hook/research-trigger.py`](examples/hook/research-trigger.py) | Optional keyword hook |
| [`docs/配置教程.md`](docs/配置教程.md) · [`docs/setup-guide.md`](docs/setup-guide.md) | Installation, verification, troubleshooting, other clients and removal |

## Cost

`AGENTS.md` loads at session start. The full skill loads on demand. Exa charges depend on searches and pages fetched. Check [Exa pricing](https://exa.ai/pricing) for rates and free allowances.

## License and credits

Released under the [MIT License](LICENSE). The four-layer approach draws on a public post by 黑猫道.
