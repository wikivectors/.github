<p align="center">
  <a href="https://wikivectors.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://wikivectors.com/brand/wikivectors-logo-dark-640w.png">
      <img alt="WikiVectors" src="https://wikivectors.com/brand/wikivectors-logo-640w.png" width="260">
    </picture>
  </a>
</p>

<h3 align="center">Current English Wikipedia for AI apps and coding agents</h3>

<p align="center">
  Semantic + keyword search, cited answers, batch claim checks, infobox facts, data tables, and hourly edits — every result with its Wikipedia URL, exact revision permalink (<code>oldid</code>), and CC BY-SA 4.0 attribution.
</p>

<p align="center">
  <a href="https://wikivectors.com/#try">Try it free (no key)</a> ·
  <a href="https://wikivectors.com/#get-key">Get a free key (1,000/mo)</a> ·
  <a href="https://wikivectors.com/docs/first-call">Docs</a> ·
  <a href="https://wikivectors.com/docs/mcp">MCP Setup</a> ·
  <a href="https://wikivectors.com/docs/frameworks">Frameworks</a> ·
  <a href="https://wikivectors.com/guides/wikipedia-search-benchmark">Weekly Benchmark</a> ·
  <a href="https://wikivectors.com/status">Status</a>
</p>

---

## Quickstart

### Coding Agents & MCP (17 AI tools)

Auto-configure Claude Code, Claude Desktop, Cursor, VS Code, Codex, Gemini CLI, OpenCode, Pi, Copilot CLI, OpenClaw, Hermes, Windsurf, Kiro, LM Studio, Goose, Zed, or Cline with one command:

```bash
npx wikivectors init
# or without Node.js:
uvx wikivectors init
```

- **Hosted OAuth MCP (recommended):** `https://wikivectors.com/mcp/connect`
- **Hosted Direct MCP:** `https://wikivectors.com/mcp` (`Authorization: Bearer $WIKIVECTORS_KEY`, or keyless tries for `search_wikipedia` & `get_pages`)
- **Official MCP Registry ID:** [`com.wikivectors/search`](https://registry.modelcontextprotocol.io/v0.1/servers/com.wikivectors%2Fsearch/versions/latest) (11 MCP tools, 5 prompts, 5 resource templates, live title completions)

### SDKs

```bash
pip install wikivectors
npm install wikivectors
go get github.com/wikivectors/wikivectors-go
```

### REST API

```bash
curl -s https://wikivectors.com/v1/search \
  -H "Authorization: Bearer $WIKIVECTORS_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "What causes the northern lights?", "limit": 5}'
```

---

## Repositories

### SDKs, CLIs & Examples

| Repository | What it provides |
|---|---|
| [`wikivectors-python`](https://github.com/wikivectors/wikivectors-python) | Python SDK, `uvx wikivectors` CLI & stdio MCP server, plus 18 framework integrations (LangChain, LlamaIndex, CrewAI, Pydantic AI, DSPy, Haystack, Google ADK, Strands, Agno, AutoGen, LiveKit, Pipecat, CAMEL-AI, Claude Agent SDK, and more) |
| [`wikivectors-js`](https://github.com/wikivectors/wikivectors-js) | Zero-dependency JS/TS SDK, `npx wikivectors` CLI & stdio MCP server, plus 14 framework integrations (Vercel AI SDK, LangChain.js, LlamaIndex.TS, Mastra, OpenAI Agents, TanStack AI, VoltAgent, Genkit, Google ADK, LiveKit, Claude Agent SDK, and more) |
| [`wikivectors-go`](https://github.com/wikivectors/wikivectors-go) | Zero-dependency Go client, `tools` (OpenAI/Anthropic/Gemini), plus submodules for LangChainGo, Google ADK for Go, CloudWeGo Eino, and Firebase Genkit for Go |
| [`examples`](https://github.com/wikivectors/examples) | Runnable Python, Node.js, and Go apps: cited answers, batch fact-checking, grounding Ollama/LM Studio/OpenAI models, framework agents, and page edit watchers |

### Coding Agent Plugins, Extensions & Skills

| Repository | Target Client |
|---|---|
| [`skills`](https://github.com/wikivectors/skills) | Portable Agent Skill (`npx skills add wikivectors/skills`) for Claude Code, Codex, Cursor, and compatible agents |
| [`wikivectors-claude-plugin`](https://github.com/wikivectors/wikivectors-claude-plugin) | Claude Code plugin & marketplace (OAuth MCP, `/wikivectors:*` slash commands, citation skill) |
| [`wikivectors-codex-plugin`](https://github.com/wikivectors/wikivectors-codex-plugin) | OpenAI Codex plugin & marketplace (OAuth MCP, `$ask-wikipedia` and workflow skills) |
| [`wikivectors-cursor-plugin`](https://github.com/wikivectors/wikivectors-cursor-plugin) | Cursor plugin (OAuth MCP, `.mdc` citation rules, slash commands) |
| [`wikivectors-copilot-plugin`](https://github.com/wikivectors/wikivectors-copilot-plugin) | GitHub Copilot CLI plugin (Agent Plugins 1.0, OAuth MCP, `wikipedia-fact-checker` agent) |
| [`wikivectors-gemini-extension`](https://github.com/wikivectors/wikivectors-gemini-extension) | Gemini CLI extension (OAuth MCP, `/wiki:*` commands, `GEMINI.md` citation rules) |
| [`wikivectors-kiro-power`](https://github.com/wikivectors/wikivectors-kiro-power) | Kiro Power & Agent Plugins 1.0 package (OAuth MCP, 6 on-demand skills) |
| [`opencode-wikivectors`](https://github.com/wikivectors/opencode-wikivectors) | OpenCode plugin (V2 & V1, OAuth/Bearer/keyless MCP, `/wiki-*` commands) |
| [`pi-wikivectors`](https://github.com/wikivectors/pi-wikivectors) | Pi Coding Agent package (OAuth/Bearer/keyless MCP, `/wiki-*` prompt templates) |
| [`openclaw-wikivectors`](https://github.com/wikivectors/openclaw-wikivectors) | Native OpenClaw plugin (8 Wikipedia tools with keyless free tries & citation skill) |
| [`hermes-wikivectors`](https://github.com/wikivectors/hermes-wikivectors) | Native Hermes Agent Python plugin (8 Wikipedia tools with keyless free tries & skill) |
| [`wikivectors-mcpb`](https://github.com/wikivectors/wikivectors-mcpb) | Claude Desktop `.mcpb` bundle (zero dependencies, OS Keychain key storage, 11 MCP tools & 5 prompts) |

### AI App Platforms & Desktop Tools

| Repository | Platform |
|---|---|
| [`wikivectors-dify`](https://github.com/wikivectors/wikivectors-dify) | Dify plugin (6 Wikipedia tools: search, answer, check claims, page, infobox facts, tables) |
| [`wikivectors-langflow`](https://github.com/wikivectors/wikivectors-langflow) | Langflow extension package `lfx-wikivectors` (6 components & agent tools) |
| [`wikivectors-open-webui`](https://github.com/wikivectors/wikivectors-open-webui) | Open WebUI Python Tool & MCP setup (one-paste URL import, live status & citations) |
| [`wikivectors-anythingllm`](https://github.com/wikivectors/wikivectors-anythingllm) | AnythingLLM Custom Agent Skill & Streamable HTTP MCP config |
| [`wikivectors-raycast`](https://github.com/wikivectors/wikivectors-raycast) | Raycast extension (Ask Wikipedia with cited answers & Search Wikipedia by meaning) |

---

## Pricing & Trust

- **Free tier:** 1,000 calls/month, no credit card required ([get a key](https://wikivectors.com/#get-key)), plus a keyless try box on [wikivectors.com](https://wikivectors.com/#try).
- **Pay-as-you-go:** $2 per 1,000 calls (prepaid credits from $10, never expire).
- **Hourly fresh:** Follows live English Wikipedia edits within the hour ([live status](https://wikivectors.com/status)).
- **Grounded & attributed:** Every passage comes straight from English Wikipedia with its URL, exact revision permalink, and CC BY-SA 4.0 attribution. WikiVectors never invents or alters facts.
