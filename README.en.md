# photo-agent

[繁體中文](README.md) | English

Let an AI agent edit your RAW files without letting it damage your photo
library. photo-agent turns photos into a traceable
`analyze → plan → apply → render` workflow; every automated edit lands on an
identity-verified Lightroom Virtual Copy, and source files and Masters stay
unchanged.

## TL;DR

`photo-agent` is a backend-agnostic AI photography workflow agent. It owns the
workflow plus its safety and recovery boundaries; Lightroom is reached through
the external [`lightroom-mcp`](https://github.com/John-owo/lightroom-mcp)
backend, which applies edits and reads back/renders state but does not define
the whole agent. On top of the recoverable single-photo workflow, the current
`0.3.0-alpha.0` adds:

- Bounded closed-loop editing: apply → render → evaluate → refine in small steps.
- Shoot indexing, culling and lighting review, representative orchestration,
  and guarded propagation.
- Geometric local masks (radial and linear) that read back and merge existing
  masks before writing.
- Overnight `batch` runs where Claude Code or Codex judges each image locally,
  ending in a morning report.
- RAW/camera-JPEG pairing across folders, pick/rating filters, v1/v2 copy
  names, and Nikon recipe profiles.

See [Status](#status) for the recorded live Lightroom runs. This is still an
alpha: start with the synthetic example or a non-critical photo.

**New here? [Try the synthetic example](docs/first-run.md)** without Lightroom,
an API key, or your own photos, then share a reproducible issue or workflow question.

## Contents

- [Feature overview](#feature-overview)
- [Architecture and repository boundary](#architecture-and-repository-boundary)
- [Glossary](#glossary)
- [Status](#status)
- [Quick start](#quick-start)
- [Platform and requirements](#platform-and-requirements)
- [Safety guarantees](#safety-guarantees)
- [CLI flags](#cli-flags)
- [Editing and shoot commands](#editing-and-shoot-commands)
- [Codex-local run](#codex-local-run-default)
- [Local masks and overnight batches](#local-masks-and-overnight-batches)
- [Recover an interrupted session](#recover-an-interrupted-session)
- [XMP fallback](#xmp-fallback)
- [References](#references)

## Feature overview

| Area                 | What it does                                                                                          |
| -------------------- | ----------------------------------------------------------------------------------------------------- |
| Durable sessions     | Saves plans, operations, checkpoints, read-back, renders, and recovery evidence                       |
| Provider choice      | Uses a local Codex/Claude Code handoff by default, with mock and explicit OpenAI and Claude API paths |
| Backend choice       | Runs against a deterministic mock backend or a capability-checked Lightroom MCP backend               |
| Closed-loop editing  | Applies bounded edits, renders, evaluates, and stops at configured iteration limits                   |
| Shoot workflow       | Indexes RAW/preview pairs, records culling and lighting review, and groups representative photos      |
| Local masks          | Radial and linear masks that keep the user's own masks and degrade to global edits when needed        |
| Overnight batch      | `batch` creates one session per photo, lets an agent judge each render, resumes, and reports          |
| Shoot preparation    | Pairs RAW and camera JPEGs across folders, filters picks/ratings, names copies, applies recipes       |
| Workflow Copy safety | Keeps Master Develop state unchanged and targets one verified Lightroom Virtual Copy                  |
| Recovery             | Reads backend state after interruption and stops at `REVIEW_REQUIRED` instead of retrying blindly     |
| XMP fallback         | Creates a new sidecar for supported global settings and refuses existing destinations                 |

## Architecture and repository boundary

```text
RAW + preview
      │
      ▼
┌──────────────────────────────────────────────────────────┐
│ photo-agent                                              │
│ session state · safety/recovery · analyze → plan         │
│                         │                                │
│                    apply → render → read-back/evaluate   │
└───────────────┬──────────────────────────┬───────────────┘
                │ provider                 │ backend
                ▼                          ▼
  Codex・Claude Code / mock /     mock / lightroom-mcp
     OpenAI / Claude API
                                             │
                                             ▼
                                  Lightroom catalog / Develop
```

### Relationship to `lightroom-mcp`

| Repository                                                            | Owns                                                                                                                                   | Does not own                                                                          |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [`John-owo/photo-agent`](https://github.com/John-owo/photo-agent)     | Workflow state, safety/recovery policy, semantic plans, closed-loop evaluation, culling, clustering, and shoot orchestration.          | Lightroom catalog transport or the Lightroom Classic plug-in.                         |
| [`John-owo/lightroom-mcp`](https://github.com/John-owo/lightroom-mcp) | The standalone MCP server and Lightroom Classic Lua plug-in: catalog reads/writes, develop settings, checkpoints, and renders/exports. | PhotoAgent's iteration policy, culling decisions, scene grouping, or batch job state. |

PhotoAgent was extracted from the earlier combined Lightroom fork during v0.1.
The dependency is one-way: PhotoAgent may use Lightroom MCP as one backend;
Lightroom MCP remains independently usable by any MCP client and does not depend
on PhotoAgent. The bundled `raw-photo-lightroom-preset` in the older fork is
historical workflow guidance; new workflow-engine development belongs here.

## Glossary

| Term                 | Meaning                                                                                                        |
| -------------------- | -------------------------------------------------------------------------------------------------------------- |
| Closed-loop editing  | Read back or render each edit and evaluate the result before planning another iteration                        |
| Workflow Copy        | The identity-verified Lightroom Virtual Copy that receives automated edits; the Master stays unchanged         |
| `REVIEW_REQUIRED`    | A fail-closed session state that asks for human review when evidence is missing or contradictory               |
| Capability handshake | A preflight that checks backend version, tools, trust boundary, and operation semantics                        |
| Provider             | The component that analyzes a preview and proposes edit intent: Codex/Claude Code, mock, OpenAI, or Claude API |
| Backend              | The component that executes or simulates edits: Lightroom MCP or mock                                          |
| Checkpoint           | Versioned recovery evidence captured before a Develop mutation; it is not Lightroom undo                       |

## Status

> **Alpha/testing only.** The package version is `0.3.0-alpha.0`. Automated
> coverage uses the mock backend and an in-memory fake MCP server. The table
> lists the recorded live Lightroom runs; each one covers only that environment
> and those photos, not every workflow or a new installation.

| Date          | Scope                              | Result                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ------------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-08-30    | Single photo (T09)                 | Live edit, read-back/render, controlled interruption recovery, and the user's `render PASS`. See the [T09 evidence pack](docs/acceptance/t09-clean-clone-and-live-evidence.md).                                                                                                                                                                                                                                                                                                                                                       |
| 2026-11-27    | `batch --limit 3` (3 NEFs)         | Mask write and read-back, v1/v2 copy renaming, Nikon recipe presets, and the agent evaluation handoff all ran; the evaluation flow marked all 3 `ACCEPTED`. Two issues found during the run were fixed; see [WORKLOG](WORKLOG.md).                                                                                                                                                                                                                                                                                                    |
| 2026-11-28–29 | Travel set, 114 photos in 9 series | Claude Code followed this project's safety rules and drove lightroom-mcp directly (not the `batch` command). Every photo got a created and verified Workflow Copy; the final 85-photo pass read back with 0 mismatches, and every Master matched its pre-edit snapshot. One read-back mismatch mid-run stopped at `REVIEW_REQUIRED` without a retry; the cause was an ad-hoc script sending negative values as strings, and the fixed values were re-applied. The user reviewed the 114 exports and gave `render PASS` on 2026-12-01. |

Still unverified: a full overnight `batch` command run on a large shoot,
subjective culling quality, evaluator-to-human agreement, and non-Windows
setups. Start with the synthetic mock example, then a non-critical test photo
after checking your own environment.

## Quick start

The shortest safe path uses the mock provider and backend. It does not contact
OpenAI or Lightroom:

```powershell
git clone https://github.com/John-owo/photo-agent.git
Set-Location .\photo-agent
npm.cmd install
npm.cmd run build
node dist\src\cli.js edit-one `
  --raw 'C:\path\to\photo.NEF' `
  --preview 'C:\path\to\photo.JPG' `
  --backend mock `
  --provider mock
```

Use an explicitly paired RAW and JPEG that you are allowed to process. The
command creates session artifacts only; add `--apply` when you want the mock
backend to exercise the apply path. See [`examples/README.md`](examples/README.md)
for the bundled fixture commands.

## Platform and requirements

| Item                     | Requirement                         | Notes                                                                                      |
| ------------------------ | ----------------------------------- | ------------------------------------------------------------------------------------------ |
| Node.js                  | 24+                                 | Matches `package.json` and CI                                                              |
| Package manager          | npm                                 | Windows examples use `npm.cmd`                                                             |
| Operating system         | Windows is the verified alpha setup | CLI/mock may work elsewhere; Lightroom integration elsewhere is unverified                 |
| Lightroom Classic        | Optional                            | Required only for `--backend lightroom`; test with a non-critical photo first              |
| OpenAI/Anthropic API key | Optional                            | Used only after selecting an OpenAI or Claude API path and allowing cloud preview transfer |

All command examples below are written for Windows PowerShell. `npm.cmd`,
backslash paths, PowerShell environment-variable syntax, and backtick line
continuations are intentional. The Node.js CLI is not deliberately Windows-only,
but non-Windows Lightroom integration has not been validated for this alpha, so
Windows + PowerShell is the supported setup. For CLI/mock use on another
platform, replace `npm.cmd` with `npm`, adapt environment-variable syntax and
path separators, and set `PHOTO_AGENT_LIGHTROOM_MCP_ENTRY` to a
platform-appropriate executable; treat Lightroom use there as unvalidated.

## Safety guarantees

- Never delete, rename, or overwrite any source photo, RAW file, sidecar,
  preview, or export file.
- RAW files and EXIF/GPS metadata are never uploaded. Cloud preview transfer is
  disabled unless `--allow-cloud-preview` is explicitly supplied, and only the
  locally sanitized preview is eligible for transfer.
- The default `--provider codex` path creates a local handoff and does not call
  a visual-model API. The OpenAI and Claude API providers remain explicit
  opt-in paths.
- Local masks are written only to the Workflow Copy. Existing user masks are
  read back and kept, the mask set before and after each write is saved, and
  `restore-masks` can roll it back. When masks cannot be read back, or brush/AI
  masks are present, the run falls back to global adjustments.
- Never blindly retry a Lightroom mutation after a timeout. Read back backend
  state first; if reconciliation is uncertain, stop at `REVIEW_REQUIRED`.
- After an interruption, `recover` only reads back state and reconciles the
  session; it never retries a mutation automatically. It targets the persisted
  Workflow Copy catalog identity when one is known, writes a new immutable
  recovery report for each attempt, and retains operation and Checkpoint
  evidence for review.
- A single-photo apply reads and verifies the Master first, then lazily creates
  one session-marked Workflow Copy only when apply is approved and the plan has
  an executable adjustment. Checkpoints, Develop mutation, read-back, and render
  target only the verified Copy. Dry runs and no-op plans create no Copy;
  Virtual Copy input or uncertain identity stops at `REVIEW_REQUIRED`.
- Before any backend read, checkpoint, mutation, or render on an apply/recover/
  propagation path, PhotoAgent performs a versioned MCP capability handshake.
  It derives the server version, advertised tools, trust boundary, and
  operation-semantics metadata from the connected server; incompatible majors,
  unexpected identity/trust, malformed manifests, and unsupported required
  operations fail closed. Automated coverage uses Mock and an in-memory fake
  MCP server; live Lightroom handshake acceptance remains unverified.
- XMP fallback writes a new sidecar and refuses to overwrite an existing
  sidecar or source file.
- `lightroom-mcp-john` is an external backend checkout; a photo workflow does
  not modify that checkout. Use a non-critical test photo for real Lightroom
  runs.

## Install and verify

Requires Node.js 24+.

```powershell
npm.cmd ci
npm.cmd run check
npm.cmd run lint
npm.cmd test
npm.cmd run build
npm.cmd run example
```

`npm.cmd run example` is the clean-clone smoke path. It generates synthetic
RAW/preview fixtures in a per-run scratch directory under `_agent_workspace`,
runs the documented single-photo workflow with the mock provider/backend,
recovers a simulated interrupted session, verifies an `ACCEPTED` result,
readable render, and recovery artifact, checks that both source fixtures remain
byte-identical, and retains the per-run directory for inspection. Hosted CI supplies its
ephemeral runner directory through `PHOTO_AGENT_EXAMPLE_ROOT`.

## Environment variables

The first four variables are also documented in `.env.example`:

| Variable                          | Purpose                                                                                                            | Default                                            |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------- |
| `OPENAI_API_KEY`                  | Credential for an explicitly selected OpenAI provider, evaluator, or shoot analyzer when cloud preview is allowed. | Unset (empty)                                      |
| `PHOTO_AGENT_OPENAI_MODEL`        | Model name used by OpenAI analysis and evaluation paths.                                                           | `gpt-5.6-terra`                                    |
| `PHOTO_AGENT_LIGHTROOM_MCP_ENTRY` | Executable entry for the local `lightroom-mcp-john` MCP server.                                                    | `D:\photo\lightroom-mcp-john\server\dist\index.js` |
| `PHOTO_AGENT_SESSION_ROOT`        | Root directory for generated session state and renders.                                                            | `.photo-agent\sessions`                            |
| `PHOTO_AGENT_BATCH_ROOT`          | Root directory for `batch` runs (worklist, morning report, per-photo sessions).                                    | `.photo-agent\batches`                             |
| `PHOTO_AGENT_CLAUDE_MODEL`        | Model for the optional Claude API provider/evaluator (credentials come from the Anthropic SDK defaults).           | `claude-opus-5-5`                                  |

## CLI flags

| Flag                                     | Purpose                                                        | Notes                                                            |
| ---------------------------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------- |
| `--backend mock\|lightroom`              | Selects where edits run                                        | Defaults to `mock`                                               |
| `--provider codex\|mock\|openai\|claude` | Selects who proposes edit intent                               | Defaults to local `codex`; OpenAI and Claude are explicit opt-in |
| `--evaluator none\|mock\|openai\|claude` | Selects the closed-loop evaluator                              | Cloud evaluators also require `--allow-cloud-preview`            |
| `--allow-cloud-preview`                  | Allows a sanitized session JPEG to reach a selected cloud path | Never sends RAW or EXIF/GPS metadata                             |
| `--apply`                                | Allows the selected backend to execute the validated plan      | Omit for planning/dry-run behavior                               |
| `--max-iterations 1-10`                  | Bounds closed-loop iterations                                  | Used by edit/resume flows                                        |
| `--analysis-file <JSON>`                 | Supplies schema-validated culling and lighting decisions       | Mutually exclusive with `--analyzer openai`                      |
| `--analyzer openai`                      | Uses the opt-in cloud shoot analyzer                           | Requires `--allow-cloud-preview`                                 |
| `--evaluator handoff`                    | Pauses after each render for an agent-written evaluation       | Resume with `continue` or `batch --resume`                       |
| `--mode interactive\|unattended`         | Mask policy: hold subjective masks or apply them (capped)      | `batch` defaults to `unattended`                                 |
| `--approve-masks <ids\|all>`             | Approves held subjective masks                                 | Interactive mode only                                            |
| `--allow-mask-replace`                   | Writes masks when existing masks cannot be read back           | Workflow Copy only; implied by `unattended`                      |
| `--only-picked` / `--min-rating 0-5`     | `batch` edits only picked or sufficiently rated photos         | Rejected photos are always skipped                               |
| `--limit <N>`                            | `batch` processes only the first N photos                      | Use a small number for a first live run                          |
| `--no-recipe` / `--no-version-names`     | Turns off Nikon recipe presets or v1/v2 copy names             | Both are on by default                                           |

## Editing and shoot commands

Run the deterministic closed loop against fixtures or a non-critical test pair:

```powershell
node dist\src\cli.js edit-one --raw <RAW> --preview <JPEG> --backend mock --provider mock --apply --evaluator mock --max-iterations 3
```

`--evaluator openai --allow-cloud-preview` replaces the mock evaluator with the
opt-in structured visual evaluator. The same consent flag is required when an
OpenAI evaluator is selected on `resume`. Only a fresh sanitized session JPEG is
eligible for transfer; no OpenAI request is made by the default or mock paths.

Create a conservative, read-only shoot report and resume the same durable job set:

```powershell
node dist\src\cli.js shoot --root <SHOOT_DIR> --session-root .photo-agent\shoots --analysis-file <REVIEW_JSON>
node dist\src\cli.js shoot --resume <SESSION_DIR> --analysis-file <REVIEW_JSON>
node dist\src\cli.js shoot --root <SHOOT_DIR> --session-root .photo-agent\shoots --analyzer openai --allow-cloud-preview
```

The optional review file contains schema-validated user/Codex culling and
lighting decisions and is mutually exclusive with `--analyzer openai`. Without
either opt-in source, every image remains `review`. The OpenAI analyzer uses one
structured request per preview asset and only a sanitized session copy. The
shoot command does not write ratings, labels, edits, or source files. See the [v0.2 record](docs/implementation/v0.2.md)
and [v0.3 record](docs/implementation/v0.3.md).

For the v0.1 clean-clone and live-evidence boundary, see [the T09 evidence pack](docs/acceptance/t09-clean-clone-and-live-evidence.md).

## Codex-local run (default)

The default provider does not call a visual-model API. It creates a local
handoff for the current Codex session. Codex can inspect the sanitized preview,
follow the `raw-photo-lightroom-preset` skill, optionally check a real
Lightroom/Camera Raw RAW render, and write a schema-validated intent file.

Start the handoff with an explicitly paired RAW/JPEG:

```powershell
node dist/src/cli.js edit-one `
  --raw 'C:\path\photo.NEF' `
  --preview 'C:\path\photo.JPG' `
  --backend mock `
  --provider codex
```

Read the emitted `codex-analysis-request.md`, inspect the referenced local
image in the active Codex session, and write `codex-intent.json` beside it.
Then resume the validated plan:

```powershell
node dist/src/cli.js resume `
  --session 'C:\path\to\.photo-agent\sessions\<session-id>' `
  --intent-file 'C:\path\to\.photo-agent\sessions\<session-id>\codex-intent.json' `
  --backend mock `
  --apply
```

Use `--backend lightroom` only with a confirmed local MCP connection and a
non-critical test photo. The handoff never uploads the RAW or EXIF/GPS data.

## Local masks and overnight batches

photo-agent can add up to three radial or linear local masks per photo. The
model only describes intent; the deterministic translator writes Lightroom
`MaskGroupBasedCorrections`, merges with existing masks on the Workflow Copy,
caps strength, and degrades to global adjustments (with a recorded reason)
when the backend cannot draw or read masks. `restore-masks` rolls masks back.

`batch --root <DIR>` runs a whole folder overnight. By default Claude Code or
Codex is the visual judge: it reads `worklist.md`, looks at each preview or
render, writes the requested JSON, and runs `batch --resume` until nothing
waits; `report.md` is the morning report.

`batch` also prepares the shoot: it pairs RAW files with camera JPEGs across
nearby folders and ignores JPEGs exported by editors, can limit work to picked
or rated photos, renames each new copy to v1, v2, and so on, and applies a
matching Nikon recipe profile so the starting point resembles the camera JPEG.

Masks and copy renaming need the lightroom-mcp plug-in from its main branch
(mask write, mask read-back, and `rename_virtual_copy` merged on 2026-11-26–27 in
[lightroom-mcp#15](https://github.com/John-owo/lightroom-mcp/pull/15),
[#16](https://github.com/John-owo/lightroom-mcp/pull/16), and
[#17](https://github.com/John-owo/lightroom-mcp/pull/17)). Older backends fall
back to global adjustments and keep the original copy name. See
[docs/masks-and-overnight.md](docs/masks-and-overnight.md)
and the full Traditional Chinese guide
[docs/masks-and-overnight.zh-TW.md](docs/masks-and-overnight.zh-TW.md).

## Mock run

The mock path is safe for tests and does not contact OpenAI or Lightroom. Use
any explicitly paired RAW/JPEG files you are allowed to process:

```powershell
node dist/src/cli.js edit-one --raw 'C:\path\photo.NEF' --preview 'C:\path\photo.JPG' --backend mock --provider mock
```

## Optional API provider/backend run

OpenAI remains available only when explicitly selected. Use a non-critical photo
already imported into Lightroom. The preview is sanitized locally; the RAW is
never uploaded. Explicitly opt in to cloud preview transfer and mutation:

```powershell
$env:OPENAI_API_KEY = '...'
node dist/src/cli.js edit-one `
  --raw 'C:\path\photo.NEF' `
  --preview 'C:\path\photo.JPG' `
  --backend lightroom `
  --provider openai `
  --allow-cloud-preview `
  --apply
```

Set `PHOTO_AGENT_LIGHTROOM_MCP_ENTRY` when the MCP entry is not at the local
default. The command writes all generated state and renders under the session
root; it never writes to the delivery folder or source photo.

## Recover an interrupted session

If the process stops during a backend operation, reconcile the session before
running anything again. Recovery reads the current backend state and moves the
session to `REVIEW_REQUIRED`; it never retries a mutation automatically:

```powershell
node dist/src/cli.js recover `
  --session 'C:\path\to\.photo-agent\sessions\<session-id>' `
  --backend lightroom
```

If Copy creation may have succeeded but no persistent Copy identity was
returned, recovery first reads the recorded Master, then calls the backend's
explicitly read-only `reconcile_workflow_copy` query with the same stable
operation ID and verifies that exactly one persistent Copy identity is returned.
If that read-only capability is unavailable or its evidence is insufficient,
recovery stops at `REVIEW_REQUIRED`; it never calls `create_virtual_copy` again.
When a Copy identity is already recorded, recovery reads that exact catalog ID
and verifies its UUID and Master relationship. Develop mutations and
Checkpoints are never retried. Each run writes a separate JSON report under
`recovery/`, leaving the original Copy, operation, Checkpoint, read-back, and
error artifacts intact. The report parses each iteration's operation intent,
Checkpoint, and saved read-back, then compares the last completed read-back to
the actual Copy state; missing evidence is `insufficient` and mismatches are
`contradictory`.

## XMP fallback

For the supported global develop settings, export a new XMP sidecar from a
validated intent and an explicit current-settings snapshot. Existing files are
never overwritten:

```powershell
node dist/src/cli.js export-xmp `
  --raw 'C:\path\photo.NEF' `
  --intent-file examples\sample-intent.json `
  --current-settings examples\current-settings.json `
  --output .photo-agent\exports\photo.xmp
```

## References

- [AGENTS.md](AGENTS.md) — repository safety and development rules.
- [ROADMAP.md](ROADMAP.md) — project goals and milestones.
- [v0.1 implementation record](docs/implementation/v0.1.md).
- [v0.1–v0.3 direction](docs/implementation/v0.1-v0.3-direction.zh-TW.md).
- [Codex handoff contract](docs/codex-provider.md).
- [Local masks and overnight batches](docs/masks-and-overnight.md).
- [First run and FAQ](docs/first-run.md).
- [CHANGELOG.md](CHANGELOG.md) — release notes.
- [Examples](examples/README.md) — reproducible fixture commands.
- [MIT License](LICENSE).
- [NOTICE.md](NOTICE.md) — `lightroom-mcp-john` third-party provenance.
- Traditional Chinese: [README.md](README.md).
