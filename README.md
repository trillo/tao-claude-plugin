# Trillo SRE Copilot (Claude Code plugin)

Investigate a **Trillo Observability** deployment without leaving Claude Code.
Install the plugin, sign in to your Trillo AOS account, and Claude becomes an
**SRE investigation copilot**: "why did fleet X degrade at 2am?" becomes a
conversation.

Trillo Observability applications discover, monitor, govern, and optimize a fleet
— of AI agents or AI infrastructure — from its OpenTelemetry data. This plugin
exposes the deployment's **investigation tools** and ships the **runbooks** that
teach Claude how to investigate the fleet.

## What it does

The plugin registers one MCP server (**`sre`**, on Trillo AOS) and ships
investigation skills. From a Claude Code session you can:

- **Triage incidents** — find findings, read a failure cluster's blast-radius /
  spread, classify **code vs deployment vs dependency**, see impacted agents.
- **Drill the evidence** — execution span skeletons, correlated logs, dependency
  topology, baselines, location + executive health.
- **File a report** — one write: `writeInvestigationReport`, which appears in the
  Trillo Observability product UI alongside the platform's own agent analyses.

It is **read-only against the fleet** (the single exception is the investigation
report) and follows a **structure-not-payload** rule — tools return incident
*shape* (findings, clusters, topology, span skeletons), never raw prompts or model
outputs — so nothing sensitive leaves your boundary.

The `sre:sre-overview` skill walks Claude through the flow; see the
**[User Guide](docs/user-guide.md)** for the full walkthrough.

## Documentation

- **[User Guide](docs/user-guide.md)** — install & authenticate, a worked first
  investigation, the runbook catalog, reading the report, and troubleshooting
  (plus an admin appendix for enabling the plugin).
- **Runbooks** — the investigation skills under [`skills/`](skills/):
  `reliability-incident-triage`, `cost-spike-investigation`,
  `latency-regression-drilldown`, `drift-confirmation`, `canary-go-no-go`.

## Relationship to the authoring plugin

`trillo-claude-plugin` is for **authoring** Trillo AOS apps (Trillo AI / Designer,
read-write). This plugin is for **investigating** a deployed Trillo Observability app (Trillo AOS
runtime, read-only + report). Different audience, different tools; installed
independently.

## Prerequisites

- A **Trillo AOS account** with access to the Trillo Observability deployment, and an RBAC role
  (admin / auditor / user / owner) that scopes what you can see.
- Claude Code (recent version with plugin support).

## Install

Install the plugin (runbooks/skills), then register the `sre` MCP server for your observability app.
The target app rides the OAuth **client id** (`sre-claude-code-<appName>`, a public identifier — not
a secret), and the MCP URL is your Trillo AOS deployment + `/api/v2.0/mcp`.

**1. Install the plugin:**

```bash
claude plugin marketplace add trillo/sre-claude-plugin
```

```bash
claude plugin install sre
```

**2. Connect it to your app** — replace `<appName>` with your Trillo Observability app's name and
`<your-aos-host>` with your deployment, then paste the whole (single-line) command. `--scope user`
makes `sre` available in **every** project you code in (drop it for current-project-only):

```bash
claude mcp add --scope user --transport http --client-id "sre-claude-code-<appName>" --callback-port 8090 sre "https://<your-aos-host>/api/v2.0/mcp"
```

**3. Start Claude Code** (the previous commands only edit config — this opens a session; run it in the same folder):

```bash
claude
```

**4. Authenticate:** inside the Claude Code session (not the shell), run `/mcp` → **sre** → **authenticate**. A browser opens to sign in, then redirects back; `/mcp` should then show **sre** connected.

**Why the CLI and not the plugin's `.mcp.json`:** Claude Code does not expand variables inside the
`oauth` block of `.mcp.json`, so the target app can't be parameterized there. Registering via the
CLI lets you put the app directly into the client id (a public identifier, not a secret). See the
[User Guide](docs/user-guide.md) §4.

## Configuration

Two values go directly into the `claude mcp add` command (step 2 above) — no env vars to set:

- **app name** — your Trillo Observability app's name, in the client id `sre-claude-code-<appName>`
  (app names differ per customer/version). It selects which app AOS authenticates you against.
- **MCP URL** — your Trillo AOS deployment + `/api/v2.0/mcp`
  (e.g. `https://aos.trillo.ai/api/v2.0/mcp`, or your dev / self-hosted host).

## Status

v0.5.0. The tool surface and all six skills (`sre-overview` + five runbooks) are
aligned directly with the live Trillo Observability server functions (`camelCase`). Two runbooks (`drift-confirmation`,
`canary-go-no-go`) run a partial flow until their platform features ship; the
report write-path lights up once the Trillo Observability app implements it.
