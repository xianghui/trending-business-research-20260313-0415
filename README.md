# Trending Business Research (Mar 2026): Secretless credentials & policy gateway for AI agents

## Why this is trending (signals)
- **Show HN: OneCLI – Vault for AI Agents in Rust** hit the HN front page (130 points, 41 comments at time of capture). It’s positioned as an “HTTPS proxy + encrypted vault + policy/audit” layer so agents can call tools/services **without ever holding raw API keys**.
  - Source: https://news.ycombinator.com/item?id=47353558
  - Project: https://github.com/onecli/onecli
  - Site: https://onecli.sh

## The core problem
Teams are giving LLM agents broad tool access, often by:
- injecting long-lived API keys into env vars
- mounting kube secrets into agent pods
- storing keys in local config files

This breaks down quickly:
- **Credential sprawl** across agents/workflows
- **Over-privileged keys** (no per-agent least privilege)
- **Poor auditability** (hard to prove what calls happened)
- **Incident response pain** (rotation + blast radius unknown)

## Opportunity thesis
A “policy + identity + secrets” layer purpose-built for agentic systems is becoming table stakes, similar to how:
- service meshes added mTLS + policy + observability for microservices
- API gateways added auth + quotas + logging for public APIs

Agents are essentially “semi-trusted microservices with stochastic behavior.” They need:
- scoped credentials
- allowlists and intent-based policies
- step-up approvals for sensitive actions
- immutable audit logs

## Business idea: Agent Access Gateway (AAG)
### Product concept
A gateway that brokers all outbound calls from agents (HTTP, SaaS APIs, DBs, cloud providers) with:
- **secretless tokens** (placeholders or short-lived, non-exportable creds)
- **fine-grained policy** (host/path/method + semantic intent)
- **human-in-the-loop approvals** (per action class)
- **audit + replay** (trace every tool call, inputs, outputs, redactions)

### Target users (ICP)
1. **SMBs running agents in production** (support, ops automation, sales ops)
2. **AI platform teams** in mid-market/enterprise
3. **Regulated industries** (fintech, healthcare, gov) needing auditability
4. **Agent framework vendors** who want a secure default

### MVP scope (4–6 weeks)
- Drop-in outbound proxy (HTTP/HTTPS)
- Vault-backed secret substitution by destination rule
- Per-agent identity (API token + mTLS option)
- Policy rules: allow/deny + rate limit + time windows
- Audit log with request metadata + redaction

### Differentiators (where to win)
- **Agent-aware policies**: not just host/path; also “what is the agent trying to do?”
- **Approval workflows**: Slack/Teams/Email approvals, with context and diffs
- **Tool adapters**: OpenAI-compatible baseURL, MCP proxying, OpenClaw plugins
- **Safe sandbox mode**: simulate calls, show what *would* have happened

## Market and monetization
### Pricing model
- Open-source core (proxy + vault) to drive adoption
- Paid tiers for:
  - SSO/SAML
  - enterprise policy packs
  - immutable log storage + SIEM integration
  - managed cloud offering
  - compliance reports (SOC2 evidence export)

### Why customers will pay
- reduces breach risk and cleanup costs
- enables faster internal approvals to deploy agents
- centralizes audit and policy for multiple agent frameworks

## Competition / adjacent space
- Secrets managers: HashiCorp Vault, AWS Secrets Manager, 1Password Secrets Automation
- Identity/policy: OPA, Cedar, ZTN/ZTNA vendors
- Agent frameworks with partial solutions: tool permissioning, allowlists

The wedge is **agent-specific brokerage** + **approval/audit**.

## Key risks
- Teams may “just use Vault + OPA” and DIY the rest.
- Proxy approach doesn’t cover non-HTTP actions unless you provide adapters.
- If positioned as security-only, sales cycles can be long—need a dev-friendly wedge.

## Next steps (validation)
- Interview 10 teams running agents in prod: “How do you ship credentials today?”
- Build 3 adapters: OpenAI client baseURL swap, MCP tool proxy, generic HTTPS_PROXY
- Produce a reference SOC2 evidence pack export (huge enterprise pull).

---

Captured: 2026-03-13 (UTC)
