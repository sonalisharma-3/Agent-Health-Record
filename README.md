# Agent Health Record v2 (Dec 16)

One agent-native platform built from the Phase 2 tool layers of four models: Claude Opus 5.5 (innovative brief), Gemini 4 Neon (innovative brief), GPT 6.2 Astra (standard, high reasoning) and Claude Fable 5.2 (standard). All 146 tools they built run in one server. For each job one tool is picked: where several models built a tool for the same job, the version that returns more on the same practice cases is kept (Opus or Neon) and the others are removed; tools that do a different job are all kept. The agent sees **78 tools** on one MCP endpoint (all built by the models; 6 of them combine two model-built tools).

- [`AUDIT.md`](AUDIT.md): how it was built, what was dropped and why, test results.
- [`CONSOLIDATION.md`](CONSOLIDATION.md): every kept tool, the model it came from, the similar tools removed in its favour, and their overlap-test results.
- `platform/server/agent-native/selection.json`: the selection the server reads.
- `platform/web/` is identical to the baseline GUI.

## Running the Agent Health Record Server
```bash
cd platform
DB_BACKEND=postgres DATABASE_URL=postgres://localhost/insilico_baseline \
  DATA_DIR=/Users/sonali/Downloads/hospital-desktop/data \
  PORT=5350 DEMO_MODE=true ROLE_MAP=detailed WARM_UP=false BLOCK_MAIN_WRITES=1 \
  node server/index.mjs
```
- **MCP endpoint:** `http://localhost:5350/agent-native/mcp?branch=<sandbox>` (the branch goes on the URL; no tool takes a branch argument)
- **What is exposed:** `http://localhost:5350/agent-native/info`

## Running Verification Tests
```bash
cd platform
export DB_BACKEND=postgres DATABASE_URL=postgres://localhost/insilico_baseline DATA_DIR=/Users/sonali/Downloads/hospital-desktop/data
node --test agent-native/combined.test.mjs                                # the combined endpoint
for m in opus neon astra fable; do AHR_SINGLE_BUILD=$m node --test agent-native/$m/tests/*.test.mjs; done   # each model's own tests
```
