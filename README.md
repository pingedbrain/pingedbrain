<a href="https://lisandropintos.dev"><img src="./assets/ping.svg" width="100%" alt="$ ping pingedbrain: Lisandro Pintos, cloud and platform engineer in Buenos Aires" /></a>

<p align="center">
  <a href="https://lisandropintos.dev"><img src="https://img.shields.io/badge/lisandropintos.dev-0d1117?style=for-the-badge&logo=astro&logoColor=2dd4bf" alt="Website" /></a>
  <a href="https://www.linkedin.com/in/lisandropintoss/"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=2dd4bf" alt="LinkedIn" /></a>
  <a href="https://github.com/ministackorg/ministack/pulls?q=is%3Apr+author%3Apingedbrain+is%3Amerged"><img src="https://img.shields.io/badge/ministack-15_PRs_merged-0d1117?style=for-the-badge&logo=amazonwebservices&logoColor=2dd4bf&labelColor=0d1117&color=1f6f66" alt="ministack PRs" /></a>
</p>

I build developer tools for AWS and the agents that run on top of it: local emulators, fault injection, agent protocols, and infra that doesn't page you at 3am.

#### 🦀 [rig-contrib](https://github.com/pingedbrain/rig-contrib): Rig, extended

Nine companion crates for [Rig](https://github.com/0xPlaygrounds/rig), the Rust LLM framework, all on crates.io and versioned with Rig:

| Crate | What it does |
|---|---|
| [`rig-a2a`](https://crates.io/crates/rig-a2a) | Serve Rig agents over A2A (v1.0 and v0.3 for Strands), call remote A2A agents as tools |
| [`rig-ag-ui`](https://crates.io/crates/rig-ag-ui) | Serve Rig agents over AG-UI for CopilotKit and other clients, with frontend tools |
| [`rig-mcp-server`](https://crates.io/crates/rig-mcp-server) | Serve Rig agents and tools over MCP, stdio or Streamable HTTP |
| [`rig-multiagent`](https://crates.io/crates/rig-multiagent) | Swarms that hand off work and graphs of agents: streamed, human-in-the-loop, resumable |
| [`rig-agentcore`](https://crates.io/crates/rig-agentcore) | Run a Rig agent on AWS Bedrock AgentCore Runtime |
| [`rig-agentcore-tools`](https://crates.io/crates/rig-agentcore-tools) | Run Python, JS and TS in AgentCore Code Interpreter, not on the host |
| [`rig-otel`](https://crates.io/crates/rig-otel) | OpenTelemetry in one call: spans, GenAI metrics, cross-process traces |
| [`rig-evals`](https://crates.io/crates/rig-evals) | Evaluate agents: datasets, LLM judges, pass-rate gates for CI, JUnit reports |
| [`rig-web`](https://crates.io/crates/rig-web) | Web fetch and search tools (Tavily, Brave, SearXNG) behind an SSRF guard |

#### 🧭 Now building: [baqueano](https://github.com/pingedbrain/baqueano)

AI agents **inside** Nextflow pipelines, in your own cloud account, with evals and lineage. [`baqueano-lineage`](https://crates.io/crates/baqueano-lineage) reads Nextflow's lineage store, [`baqueano-mcp`](https://crates.io/crates/baqueano-mcp) exposes it to agents as read-only MCP tools, and [`baqueano-replay`](https://crates.io/crates/baqueano-replay) records model calls once so PR tests need no API keys. <sub>Work in progress · [site](https://lisandropintos.dev/baqueano/)</sub>

#### 📡 Latest pings
<!--PINGS:START-->
- [`pingedbrain/rig-contrib`](https://github.com/pingedbrain/rig-contrib/pull/116) chore: release 0.47.12
- [`pingedbrain/rig-contrib`](https://github.com/pingedbrain/rig-contrib/pull/115) fix(rig-multiagent): document checkpoint write failures and in-place agent tools
- [`pingedbrain/rig-contrib`](https://github.com/pingedbrain/rig-contrib/pull/114) fix(rig-ag-ui): compute accepted frontend tools once, drop header copy
- [`pingedbrain/rig-contrib`](https://github.com/pingedbrain/rig-contrib/pull/112) fix(rig-web): fail on HTML conversion errors, fix error kinds, add must_use and README doctests
- [`pingedbrain/rig-contrib`](https://github.com/pingedbrain/rig-contrib/pull/113) fix(rig-evals): bound the AgentCore query, run every sink, cap spans visibly
<!--PINGS:END-->

<sub>Updated daily by a GitHub Action from my merged PRs.</sub>

#### ⚙️ Stack

<img src="https://skillicons.dev/icons?i=py,rust,go,ts,aws,terraform,kubernetes,docker,postgres,githubactions,linux,neovim&perline=12" alt="Python, Rust, Go, TypeScript, AWS, Terraform, Kubernetes, Docker, Postgres, GitHub Actions, Linux, Neovim" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pingedbrain/pingedbrain/output/snake-dark.svg?v=1" />
  <img src="https://raw.githubusercontent.com/pingedbrain/pingedbrain/output/snake.svg?v=1" alt="Snake eating my contribution graph" width="100%" />
</picture>
