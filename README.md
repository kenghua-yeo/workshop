# Workshop

A collection of hands-on materials for building, running, and evaluating AI
agents — three parallel agent-harness implementations, a library of sample
agent jobs, an MCP client/server tutorial, and notes on related tooling
(Goose, OGX/Llama Stack) and model pricing.

## Contents

| Folder | What it is |
|--------|-----------|
| [`agent-harness/`](agent-harness) | Three interchangeable, file-based agent platforms — same folder model (`agent/` → `input/` → `output/`), different SDK underneath. Each has a web UI with live log streaming plus a headless/container mode. |
| [`agent-jobs/`](agent-jobs) | A library of ready-to-run job definitions (`instruction.md` + sample `input/`) for the harnesses above — log analysis, Ansible lint/security scanning, CVE explanation, RHEL/Windows incident remediation, and more. |
| [`agent-tools/`](agent-tools) | A 5-stage MCP (Model Context Protocol) tutorial: single tool → multi-tool discovery → multiple servers → an LLM-powered chat client → bearer-token auth. |
| [`goose/`](goose) | Notes and links for running [Goose](https://github.com/aaif-goose/goose) (incl. the Red Hat variant) as a CLI/TUI agent. |
| [`ogx-stack/`](ogx-stack) | Notes, scripts, and OpenShift manifests for running the [OGX](https://github.com/ogx-ai/ogx) model gateway (Llama Stack-based), including a sample Nginx sidecar auth proxy. |
| [`AI-Model-Cost-June-2026.csv`](AI-Model-Cost-June-2026.csv) / `.xlsx` | Reference pricing sheet (context window, max output, capabilities, $/1M tokens) across providers/models as of June 2026. |

## Agent Harnesses

Three implementations of the same pattern — drop task instructions in
`agent/instruction.md`, payload files in `input/`, run the agent, collect
results from `output/` — each built on a different agent SDK:

| Harness | SDK | Providers |
|---------|-----|-----------|
| [`adk-agent`](agent-harness/adk-agent) | Google Agent Development Kit (via LiteLlm) | Anthropic, OpenRouter, OpenAI-compatible |
| [`claude-agent`](agent-harness/claude-agent) | Anthropic `claude-agent-sdk` | Anthropic, OpenRouter, OpenAI-compatible |
| [`pydantic-agent`](agent-harness/pydantic-agent) | [Pydantic AI](https://github.com/pydantic/pydantic-ai) | Anthropic, OpenAI, OpenRouter, Gemini, Groq, Mistral, OpenAI-compatible (Ollama/vLLM) |

All three expose the same seven scoped tools (`list_input_files`,
`read_input_file`, `write_output`, `append_output`, `list_output_files`,
`run_command`, `web_fetch`), ship a Containerfile plus OpenShift/Kubernetes
deployment manifests, and mark the same three workshop exercise stubs
(custom tools, a guardrail agent, a skill loader). See each folder's README
for quick-start, environment variables, and deployment steps.

## Agent Jobs

Each subfolder under [`agent-jobs/`](agent-jobs) pairs an `agent/instruction.md`
with sample `input/` files, ready to drop into any of the harnesses above:

- `analyse-titanic-csv`, `log-analysis` — data/log analysis
- `ansible-lint-validation`, `ansible-playbook-builder`, `ansible-playbook-scan` — Ansible authoring, linting, and security scanning
- `diagnostic-data-gathering`, `product-lifecycle-advisor`, `redhat-cve-explainer`, `support-severity-analyzer` — Red Hat-focused skills (paired with `SKILL-*.md` files)
- `rhel-log-remediation`, `rhel-service-failure-recovery`, `windows-rdp-access-failure`, `windows-sql-server-recovery` — incident log triage and remediation
- `ascii-jpeg-art`, `use-redhat-skills` — misc/demo jobs

Root-level `SKILL-sensitive-info.md` (PII pattern matching) and
`SKILL-web-browser.md` (Playwright-based web automation) are reusable skills
referenced by several jobs.

## Getting Started

Pick a harness, install its dependencies, set an API key, and run:

```bash
cd agent-harness/claude-agent
uv sync
export ANTHROPIC_API_KEY="sk-ant-..."
python web_app.py   # http://localhost:8080
```

Then point `agent/` and `input/` at one of the [`agent-jobs/`](agent-jobs)
examples, or write your own `instruction.md`.
