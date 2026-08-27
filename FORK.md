# Handoff: fork context-bench to include NuDox

You are picking this up cold — no memory of how this was decided. Read this whole
file before doing anything.

## Objective

Fork `https://github.com/anymorph-ai/context-bench` and add NuDox as a scored
config, producing numbers that drop into its existing results table:

| Config | Pass rate |
| --- | --- |
| Deepcon | 18/20 |
| Context7 | 13/20 |
| NIA | 11/20 |
| Exa | 5/20 |
| Baseline (no tool) | 0/20 |
| **NuDox** | **?** ← you're producing this |

This is the "fast, cheap, directional" benchmark track. It is explicitly **not**
expected to prove NuDox's real differentiators (version-awareness, hallucination
reduction against real compiler-derived ground truth) — those need the separate
from-scratch benchmark (see `docs/BENCHMARK-CUSTOM-HANDOFF.md`, running in
parallel). This track only needs to produce a fair, honest apples-to-apples
number against the existing table, plus token-cost data if the harness exposes it.

## What context-bench actually does (read the repo, but here's the shape)

- Node/TypeScript project. Layout: `configs/*.json` (MCP client configs),
  `scenarios/*.yaml` (task definitions + oracle reference impls), `harness/`
  (runner + scoring), `sample_workspace/`, `scaffold-template/`.
- 20 scenarios total: 5 framework families × 4 scenarios each — `agno.yaml`,
  `autogen.yaml`, `langgraph.yaml`, `openai-agents.yaml` (all Python packages),
  `openrouter-sdk.yaml` (TypeScript/npm package). Each scenario = "build an
  agentic app using framework X's advanced feature Y," with an oracle reference
  implementation and a list of doc source URLs.
- Each config file (`configs/context7.json`, `configs/nia.json`, etc.) is a
  standard MCP client config shape:
  ```json
  {
    "config_name": "context7",
    "description": "Claude Code + Context7 MCP (stdio)",
    "mcp_servers": {
      "context7": {
        "command": "npx",
        "args": ["-y", "@upstash/context7-mcp"],
        "env": { "CONTEXT7_API_KEY": "${CONTEXT7_API_KEY}" }
      }
    }
  }
  ```
  All existing configs use **stdio** transport (`command`/`args`/`env`).
- Scoring: one "oneshot" tool call per scenario → 3 LLM judges (GPT-5, Grok-4,
  Deepseek-v3.2) score `Completeness` (bool), `Relevance` (bool), `Overall`
  (1–5), `Confidence`, majority vote. A scenario "passes" only if the vote says
  both Completeness and Relevance are true.
- Explicitly does **not** evaluate: whether the implementation matches the
  oracle exactly, code quality, or performance/latency.

## First thing to resolve: transport mismatch

NuDox's MCP server does **not** run over stdio — it's a long-lived HTTP server.
Check `~/.claude.json` → `mcpServers.nudox` for the live local endpoint shape;
as of this writing it looks like:
```json
"nudox": {
  "type": "http",
  "url": "http://127.0.0.1:<port>/mcp",
  "headers": { "Authorization": "Bearer <token>" }
}
```
Port and token are per-run and will differ — read them fresh, don't hardcode
what you find. If the server isn't already running, start it per the main
`README.md` (`nix develop`, then `buck2 run //:server`).

Before writing `configs/nudox.json`, check what MCP transports context-bench's
harness actually supports (look at `harness/` for the MCP client library it
uses — almost certainly `@modelcontextprotocol/sdk`, which does support HTTP/
streamable-HTTP client transports, just not in the same config shape as the
existing stdio examples). You likely need a `type: "http"` / `url` variant in
the config schema rather than `command`/`args`. If the harness genuinely can't
speak HTTP, the fallback is a thin local stdio→HTTP proxy shim — don't reach
for that until you've confirmed the SDK truly can't do it directly.

## Second thing to resolve: NuDox needs an explicit index step

Context7/Nia are pre-indexed at massive scale — a single query "just works."
NuDox is not: you must call its `index` tool with a package URL (e.g.
`pkg:npm/left-pad@1.3.0`, `pkg:pypi/six@1.16.0`) and wait for it to finish
*before* `search`/`read`/`refs` return anything useful for that package. NuDox's
own tool docs describe `index` as "much slower than every other tool here."

Decision to make and document explicitly in your writeup: **pre-index every
scenario-set's target package into NuDox before timing any scenario**, so
cold-index latency doesn't get conflated with retrieval-quality scoring. If you
instead let indexing happen inline during a scored run, say so plainly — don't
let it silently tank NuDox's numbers via a mechanism the other tools don't have.

## Third thing to resolve: this build's Python producer isn't registered

Confirmed directly in this session: `mcp__nudox__index` on `pkg:pypi/six@1.16.0`
failed with "this build has no Python producer registered, so it cannot be
turned into documentation." This matches `docs/CORPUS-SWEEP.md`'s finding
(pypi: 0/22 real lowerings) and `docs/LIMITATIONS.md` (L43, blocked by a
`blake3` version conflict).

4 of the 5 scenario families (`agno`, `autogen`, `langgraph`, `openai-agents`)
are Python packages. **In this build, NuDox will not be able to index them at
all** — that's a build/environment limitation, not a finding about NuDox's
design. You have two honest options:
1. Score NuDox only on the `openrouter-sdk` (TypeScript) scenario set (4/20
   scenarios), and state clearly that the other 16 are N/A due to a known,
   pre-existing build gap — not a capability gap.
2. If you can get a build with the Python producer working, use it, and note
   that you did.

Do **not** report a "0/20 for NuDox" number without this caveat front and
center — it would misrepresent a build limitation as a design failure.

## Steps

1. `git clone https://github.com/anymorph-ai/context-bench` (fork or branch,
   your call) and read `README.md`, `CONTRIBUTING.md`, and the `harness/`
   source directly — don't take this handoff's summary as a substitute for
   reading the actual scoring code.
2. Resolve the transport question (above) and add `configs/nudox.json`.
3. Optionally add `configs/graphify.json` for `yasinyaman/graphify-mcp` —
   but note in your writeup that Graphify has **no dependency/library
   indexing** (it's local-repo-only, tree-sitter + NetworkX + Leiden
   clustering over the checked-out repo). These scenarios are all "build a
   new app using an external framework's docs," which is arguably not a fair
   test of Graphify at all. Flag this rather than silently forcing it into
   the comparison.
4. Pre-index the reachable target package(s) into NuDox (see above).
5. Run the harness for the `nudox` config across the scenarios that are
   actually fair given the Python-producer gap.
6. Report per-scenario Completeness/Relevance/Overall/Confidence, plus the
   same pass-count format as the existing table, so it drops in directly.
7. Write a short caveats section covering: the transport shim (if any), the
   pre-indexing decision, the Python-producer gap and which scenarios were
   skipped/N/A, and a one-line reminder that oneshot/LLM-judge scoring does
   not test NuDox's version-awareness or hallucination-reduction claims (that
   is what the parallel custom-benchmark track is for).

## Deliverable

A forked repo (or branch) with the new config(s), a results table matching
the existing README format, and the caveats section above. Report back the
branch/fork URL and the final numbers.
