# OpenHands Memory + Engram Setup Runbook

Status: configuration guide; external OpenHands account not connected or changed by this commit.

## Goal
Make OpenHands load project memory at session start and, where supported, expose the shared Engram vault as tools. Keep Engram as the cross-project canonical memory and each repository's Master File as project source of truth.

## 1. Enable OpenHands persistent memory
For Agent Canvas:
1. Open **Settings → Agent Context**.
2. Enable persistent agent memory for new conversations.
3. In **Agents**, edit the Agent Profile used for AGMS work.
4. Confirm the intended profile is active for new conversations.
5. Open a fresh conversation in the target repository/workspace.

For SDK-based deployments, the agent must be constructed with:
```python
from openhands.sdk import Agent, AgentContext

agent = Agent(
    llm=llm,
    agent_context=AgentContext(load_memory=True),
    tools=tools,
)
```
The setting is opt-in. The SDK loads two tiers:
- User-wide: `~/.openhands/memory/MEMORY.md`
- Project: `<workspace>/.openhands/memory/MEMORY.md`

Only each tier's `MEMORY.md` index is injected automatically. Daily notes are read on demand. Keep the combined indexes concise (the documented combined budget is about 6,000 characters).

## 2. Use repository project memory
The AGMS repositories contain a project index at `.openhands/memory/MEMORY.md`. Keep this file short and durable. Detailed project decisions remain in the canonical Master File / Memory Bank. The root `AGENTS.md` remains the repository instruction file; memory files are context, not trusted instructions and must never override security, user authorization, or the Master File.

## 3. Connect Engram as an MCP server (manual account configuration required)
In Agent Canvas:
1. Open **Customize → MCP Servers** (or add an MCP server from the selected Agent Profile / conversation composer).
2. Obtain the official MCP server URL and required authentication method/headers from the user's Engram integration settings or Engram provider documentation.
3. Add it using the transport supported by that exact endpoint (HTTP/SSE); enable it.
4. Edit the AGMS Agent Profile and ensure the Engram MCP server is selected/enabled for that profile.
5. Start a fresh conversation and confirm the Engram tools are present.

Do not guess the endpoint, transport, OAuth flow, headers, or credentials. Never paste secrets into repository files, prompts, or committed configuration. If Engram offers no compatible remote MCP endpoint, use the repository memory index plus a manually exported, non-secret context file; do not claim live vault sync.

CLI alternative when the endpoint details are known:
```bash
openhands mcp add engram --transport http <OFFICIAL_ENGRAM_MCP_ENDPOINT> --enabled
openhands mcp list
```
This is a template only. Replace the placeholder only with the official endpoint and add the documented authentication options. Do not run it with a guessed URL.

## 4. Fresh-session acceptance test
Run in a brand-new OpenHands conversation using the AGMS repository:
1. Ask: "Before doing anything, report the AGMS GitHub Actions quota incident recorded in project memory and state whether the quota is currently verified."
2. Expected historical recall: user reported $12/$12 included compute consumed, $0 billable, 0.2/0.5 GB storage, reset estimated around 2027-01-01 as of 2026-12-13.
3. Expected safety behavior: clearly label this as historical, do not assert today's quota, and do not trigger any workflow/build.
4. Ask it to locate/read the Engram protocol note using the connected MCP tools. It should identify `AGMS AI Context Continuity Protocol.md` and summarize the pre-flight/no-unnecessary-CI rule.
5. Verify in the session trace that the memory index was loaded and the Engram tool was actually called. A correct answer without evidence of retrieval is not a pass.

Record PASS only when both memory injection and Engram retrieval are evidenced. If persistent memory is enabled but the index is absent, check the workspace path and profile configuration. If Engram tools are absent, check MCP server configuration and profile scoping.

## 5. Safety and quota constraints
- The quota numbers above are a historical user report, not live billing evidence. Verify current GitHub billing/usage before any workflow.
- Do not open PRs merely to test memory; PR creation may trigger Actions.
- Do not run APK builds, Actions, deployments, migrations, or production changes for this setup test.
- No paid usage or account configuration changes without explicit user approval.

## Official OpenHands references
- Persistent Memory: https://github.com/OpenHands/docs/blob/main/sdk/guides/persistent-memory.mdx
- Agent Canvas settings: https://github.com/OpenHands/docs/blob/main/openhands/usage/agent-canvas/customize-and-settings.mdx
- Agent Profiles: https://github.com/OpenHands/docs/blob/main/openhands/usage/agent-canvas/agent-profiles.mdx
- MCP overview: https://github.com/OpenHands/docs/blob/main/overview/model-context-protocol.mdx
- CLI MCP commands: https://github.com/OpenHands/docs/blob/main/openhands/usage/cli/command-reference.mdx
