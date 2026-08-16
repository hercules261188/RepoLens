# RepoLens — Architecture and Recreation Blueprint

> Build spec for recreating **Understand Anything** as **RepoLens**: same architecture, clean identity, clearer and more colorful accessible UI. Retain the upstream MIT license and attribution for adapted code.
> Phase-by-phase build order lives in [Architecture.txt](Architecture.txt).

## 1. Product definition

**RepoLens** turns a repository, Markdown knowledge base, or Figma file into a validated knowledge graph users can explore, search, query, and use for onboarding or change-impact analysis. Audience: developers joining a codebase, reviewers, architects, EMs, PMs, technical writers.

**Promise:** deterministic static analysis supplies verifiable structure; the LLM supplies intent and plain language; a local-first dashboard makes both understandable.

**Principles**

- Local-first, read-only by default; source leaves the machine only via the configured LLM or Figma API.
- JSON is the analysis↔presentation boundary. The dashboard needs no LLM after generation.
- Progressive disclosure: project → layer → container/file → symbol/code.
- Deterministic facts outrank generated interpretation; label confidence and validation repairs.
- Large repos stay usable via batching, aggregation, lazy layout, workers, incremental updates.
- Color encodes meaning; every distinction also carries text, icon, or shape.

## 2. Feature scope

### Required parity (MVP)

| Area | Capability |
|---|---|
| Analyze | Scan code/config/docs/schema/infra; detect languages+frameworks; extract symbols, imports, exports; add LLM summaries, tags, complexity, layers, tours |
| Explore | Overview + layer-detail graph, pan/zoom/minimap, collapsible containers, file tree, breadcrumbs, node details, code/Markdown viewer |
| Find | Fuzzy search over name/summary/tag; optional embedding semantic search; graph path finder |
| Learn | Architecture tour, contextual language lessons, junior/non-technical/experienced personas, generated onboarding guide |
| Change | Incremental analysis from Git changes/fingerprints, stale-graph warning, changed/affected overlay, risk explanation |
| Filter | Node type, edge category, complexity, layer, detail level, functions-in-class view, one-hop focus |
| Alt graphs | Business domain/flow/step view; wiki/article knowledge view |
| Share | Commit graph JSON, standalone LLM-free viewer, export filtered graph as PNG/SVG/JSON |
| Adapt | Dark/light themes, accent choice, responsive mobile layout, keyboard shortcuts, localized UI |

**Phase 2 scope:** Figma design graph · post-commit auto-update hooks and stale detection at session start · subdirectory-scoped analysis and subdomain-graph merging · multi-host installation (§14).

### Improvements over upstream

- First-run **Import Repository** screen: path, privacy mode, language, exclusions, depth, cost estimate.
- Persistent **analysis activity drawer**: phases, batches, warnings, elapsed time, retry.
- **Command palette** (`Ctrl/Cmd+K`) for search, navigation, filters, tours, theme, exports.
- Saved workspaces and recent repos stored locally; never uploaded implicitly.
- Evidence badges separating `Static` / `LLM` / `Inferred` with confidence.
- Commit/branch comparison on an impact timeline, not only a binary overlay.
- Shareable view state in the URL hash (node, layer, filters, viewport) — never the token.

## 3. System context

`Repo → deterministic scanner → analysis orchestrator ↔ configured LLM → .repolens JSON → tokenized local read-only server → React dashboard`. Optional Figma API feeds the orchestrator. Pipeline and dashboard are independently deployable; the only contract is the versioned graph schema plus read-only data endpoints.

## 4. Repository layout

pnpm workspaces, TypeScript ESM strict, Node 20+ (22 LTS recommended).

```text
RepoLens/
├─ repolens-plugin/           # THE SHIPPED WORKSPACE — own nested pnpm-workspace.yaml
│  ├─ .claude-plugin/plugin.json
│  ├─ skills/                 # repolens{,-dashboard,-chat,-diff,-explain,-onboard,-domain,-knowledge,-figma}/SKILL.md
│  ├─ agents/*.md             # prompt contracts (§13)
│  ├─ hooks/                  # post-commit auto-update prompt + hooks.json
│  ├─ src/                    # skill TS: chat, diff, explain, onboard, context-builder
│  └─ packages/
│     ├─ core/                # parsers, schema, graph build, search, freshness, persistence, figma
│     ├─ dashboard/           # React 19 + Vite + Tailwind 4
│     ├─ viewer/              # local read-only HTTP server + bundled dashboard
│     └─ tree-sitter-*-wasm/  # vendored grammars lacking published WASM (Dart, Swift)
├─ .claude-plugin/{marketplace.json,plugin.json} · .cursor-plugin/ · .copilot-plugin/
├─ homepage/                  # Astro landing/docs (dev-only, not shipped)
├─ scripts/ · tests/ · docs/  # generators · skill/install/viewer/bench suites · schemas, ADRs, privacy
├─ install.sh · install.ps1
└─ pnpm-workspace.yaml
```

Boundaries: `core` has no React and no agent-host dependency; the dashboard cannot execute shell commands; the plugin directory is self-contained so a host can consume it without the repo root.

## 5. Analysis architecture

| Deterministic static analysis | LLM semantic analysis |
|---|---|
| Files, languages, AST symbols, imports/exports, line ranges, resolvable inheritance/calls, hashes, Git changes, schema validation | Summaries, tags, intent, complexity rationale, architecture layers, business concepts, tours, language lessons, implicit wiki relations |

Never ask the LLM to rediscover parser facts. Ship pre-resolved import maps and neighbor exports inside each batch.

### Full pipeline

1. **Preflight** — resolve project root (redirect ephemeral worktrees to the main checkout), data dir, plugin/core build, Git commit, language, flags, existing graph.
2. **Ignore setup** — merge built-in exclusions, `.gitignore`, `.repolensignore`, `--exclude`; suggest test/generated/vendor patterns for user approval.
3. **Scan** — enumerate supported files; record language, category, size, framework signals, exports, resolved import map.
4. **Batch** — group by imports and directory cohesion; 20–30 files per batch, ≤5 concurrent analyzers.
5. **Analyze** — parsers first, then LLM enrichment; every batch records its source-file manifest.
6. **Merge** — normalize IDs/aliases, dedupe, recover cross-batch edges from the import map, drop dangling edges, report gaps.
7. **Assembly review** — diff scan manifest against merged graph; repair missing singleton/non-code nodes.
8. **Architecture** — heuristic layer detection, optional LLM naming, drop invalid membership refs.
9. **Tour** — dependency-ordered steps with deterministic layer/topology fallback.
10. **Validate** — schema validation plus safe auto-fixes; full LLM review opt-in (cost, latency).
11. **Save** — atomically write graph → fingerprints → metadata; retain scan manifest; clean scratch safely.
12. **Launch** — start the viewer only after final validation succeeds.

**Context discipline:** agents write batches/manifests/reviews to `intermediate/` and return only paths and counts. Graph content never flows back through host context; intermediate files are deleted after assembly.

### Incremental path

Compare saved commit/hash fingerprints; classify `NO_CHANGE` / `METADATA_ONLY` / `PARTIAL_UPDATE` / `FULL_UPDATE`. A partial update analyzes only changed structural files (unchanged neighbors supplied from the prior graph), removes nodes sourced from changed/deleted files plus incident edges, merges fresh batches, and rebuilds layers/tour only when affected. Write `meta.json` only after `fingerprints.json` succeeds, so a failed baseline cannot masquerade as a fresh graph. A Git hook may trigger this only under explicit `autoUpdate: true`.

### Specialized pipelines

- **Domain** — candidates from an existing graph or light scan; LLM emits domain, flow, ordered step nodes; validate to `domain-graph.json`.
- **Knowledge** — parse Markdown index/wikilinks/categories/backlinks deterministically; article agents extract entities/claims/implicit relations; Louvain clustering; save `kind: "knowledge"`.
- **Figma** — `FIGMA_TOKEN` from environment only; fetch/parse REST data, enrich in batches, save `kind: "design"`; never persist the token.
- **Diff** — map changed paths to nodes, traverse incident edges with bounded depth and weighting, generate risks/tests, write a scratch overlay.
- **Chat / explain / onboard** — retrieve a bounded neighborhood plus source excerpts before prompting; cite node IDs and `filePath:line`.

## 6. Extensible parser system

Registry-driven; third-party analyzers register through a versioned plugin manifest.

```ts
interface LanguageExtractor {
  supports(languageId: string): boolean;
  analyze(source: string, filePath: string): Promise<StructuralAnalysis>;
}

interface StructuralAnalysis {
  functions: FunctionInfo[];  classes: ClassInfo[];
  imports: ImportInfo[];      exports: ExportInfo[];
  sections?: SectionInfo[];   definitions?: DefinitionInfo[];
  services?: ServiceInfo[];   endpoints?: EndpointInfo[];
  steps?: StepInfo[];         resources?: ResourceInfo[];
  references?: ReferenceResolution[];
}
```

Each language config owns extensions/globs, grammar loader, extractor, ignored directories, framework detectors, concept patterns — ~40 configs at parity.

- **Tree-sitter:** TypeScript/JavaScript, Python, Go, Rust, Java, Ruby, PHP, Swift, Kotlin, Scala, C, C++, C#, Dart, Lua.
- **Deterministic parsers:** Markdown, reStructuredText, plaintext, YAML, JSON, TOML, XML, env, CSV, JSON Schema, OpenAPI, GraphQL, Protobuf, SQL, HTML, CSS, Dockerfile, Compose, Kubernetes, Terraform, GitHub Actions, Jenkinsfile, Make, shell, PowerShell, batch.
- **Frameworks by configuration**, never hard-coded branches: React, Next.js, Vue, Express, Django, FastAPI, Flask, Spring, Rails, Gin at minimum.

Use **`web-tree-sitter` (WASM), not native bindings** — native grammars fail to build on darwin/arm64 + Node 24. Vendor a WASM package for any grammar publishing none (Dart, Swift), recording build steps and license.

## 7. Canonical graph contract

Validate at every read/write boundary with Zod; publish a JSON Schema. Start at schema `1.0`; migrations are pure functions.

```ts
interface KnowledgeGraph {
  version: string;
  kind?: "codebase" | "knowledge" | "design";
  project: { name: string; languages: string[]; frameworks: string[];
             description: string; analyzedAt: string; gitCommitHash: string };
  nodes: GraphNode[]; edges: GraphEdge[]; layers: Layer[]; tour: TourStep[];
}

interface GraphNode {
  id: string;                 // stable, namespaced
  type: NodeType; name: string;
  filePath?: string;          // project-relative only
  lineRange?: [number, number];
  summary: string; tags: string[];
  complexity: "simple" | "moderate" | "complex";
  languageNotes?: string;
  domainMeta?: object; knowledgeMeta?: object; figmaMeta?: object;
  evidence?: { source: "static" | "llm" | "inferred"; confidence: number };
}

interface GraphEdge {
  source: string; target: string;
  type: EdgeType;
  direction: "forward" | "backward" | "bidirectional";
  description?: string;
  weight: number;             // 0..1
  evidence?: { source: "static" | "llm" | "inferred"; confidence: number };
}
```

**27 node types** — code `file` `function` `class` `module` `concept`; artifact `config` `document` `service` `table` `endpoint` `pipeline` `schema` `resource`; domain `domain` `flow` `step`; knowledge `article` `entity` `topic` `claim` `source`; design `page` `screen` `component` `componentSet` `instance` `token`.

**38 edge types**, grouped into the categories the UI filters on — structural `imports` `exports` `contains` `inherits` `implements`; behavioral `calls` `subscribes` `publishes` `middleware`; data `reads_from` `writes_to` `transforms` `validates`; dependencies `depends_on` `tested_by` `configures`; semantic `related` `similar_to`; infrastructure `deploys` `serves` `provisions` `triggers` `migrates` `documents` `routes` `defines_schema`; domain `contains_flow` `flow_step` `cross_domain`; knowledge `cites` `contradicts` `builds_on` `exemplifies` `categorized_under` `authored_by`; design `instance_of` `variant_of` `uses_token`.

- IDs are `<type>:<project-relative-path>[#<qualified-symbol>]`; normalize slashes, and case only on case-insensitive filesystems.
- **Reject:** duplicate IDs, invalid enums, out-of-range weights, absolute/traversal paths, missing project metadata, edges/layers/tours referencing nonexistent nodes.
- **Safe repairs:** normalize aliases, clamp weights, drop dangling refs, supply optional arrays. Never silently invent a missing required node.

## 8. Local persistence

Use `.repolens/`; read legacy `.ua/` only through an explicit importer.

```text
.repolens/
├─ knowledge-graph.json    # canonical, safe to commit
├─ domain-graph.json       # optional, safe to commit
├─ meta.json               # commit/hash/version/count/theme
├─ config.json             # autoUpdate, outputLanguage, preferences
├─ fingerprints.json       # structural incremental baseline
├─ .repolensignore         # analysis exclusions
├─ diff-overlay.json       # scratch; do not commit
└─ intermediate/           # manifests/batches/reviews; do not commit
```

Durable writes use a temp sibling plus atomic rename. Recommend Git LFS above 10 MB. Never persist access tokens, LLM keys, source contents, or absolute user paths in committed artifacts.

## 9. Viewer API and security

Read-only, all token-gated: `knowledge-graph.json` · `domain-graph.json` · `diff-overlay.json` · `meta.json` · `config.json` (safe UI config only) · `staleness.json` · `file-content.json?path=…` (bounded source for the code viewer).

- Bind `127.0.0.1`, pick a free port, generate a cryptographically random per-process token, strip it from the URL into `sessionStorage`.
- Require the token on every data/source endpoint; keep it out of localStorage, logs, exported view state, graph JSON.
- Resolve file paths against the project root **and** a graph-derived allowlist; reject absolute paths, NUL bytes, traversal, symlink escape, non-files, oversized files, binaries, unsupported encodings.
- Send CSP, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, frame denial, no permissive CORS, `Cache-Control: no-store` on protected data.
- Render Markdown with raw HTML disabled, sanitize external URLs, never `dangerouslySetInnerHTML` on LLM text.
- The UI cannot mutate files or invoke Git/shell — analysis belongs to the CLI/host boundary.

## 10. Dashboard

```text
┌ Brand / workspace ─ View switcher ─ Lens controls ─ Actions / theme ┐
├ Command search + active filter chips + freshness / analysis status ┤
│  File/layer rail       Interactive graph canvas       Inspector    │
│  (collapsible)         + minimap + zoom controls      / Learn      │
├ Selected-path breadcrumb ─ evidence legend ─ node/edge totals ─────┤
```

**Left rail:** project summary, layers, file tree, saved views. **Center:** canvas with mode switcher `Architecture` / `Code` / `Domain` / `Knowledge` / `Changes`. **Right inspector:** summary, evidence, complexity, relationships, source preview, related tour step, actions. **Top search:** unified fuzzy/semantic results grouped by file, symbol, layer, domain, command. **Mobile:** graph-first with bottom tabs (`Graph`, `Explore`, `Details`); panels become accessible drawers; code opens full-screen.

### Interaction flows

1. **Open** — token validation → graph validation → overview stats and layer map → non-blocking freshness check.
2. **Explore** — select layer → lazy layer layout → select/hover node → inspector → open code at line range → history/back.
3. **Search** — `/` focuses → results show type/path/match reason → selection opens the right layer/container and fits the node.
4. **Tour** — start → navigate to step layer → expand containers → highlight → next/previous by arrow keys.
5. **Impact** — Changes lens → changed red, affected amber, rest dimmed → inspector shows propagation path and risks.
6. **Path finder** — pick source/target → BFS or weighted shortest path → isolate and narrate the chain.
7. **Filter/export** — apply filters → show count and removable chips → export only the visible graph plus filter metadata.

### State model

Zustand, serializable slices where possible: `graph` (graph, ID indexes, layer memberships, validation issues) · `navigation` (view mode, overview/layer level, selected/focused node, history, expanded containers) · `search` · `filters` · `tour` · `change` (diff mode, changed/affected sets) · `layout` (React Flow instance, worker requests, position/size caches) · `preferences` (persona, locale, theme, reduced motion, onboarding).

Build `Map`/`Set` indexes once per graph load; never rescan node/edge arrays during render.

### Rendering and performance

- React Flow for interaction and viewport; layout is disposable UI state, never part of the schema.
- **Architecture overview:** ELK layered layout over layers as aggregated nodes. **Layer detail:** group by meaningful first folder segment, falling back to Louvain communities when one folder holds >70% of nodes.
- **Two-stage ELK:** containers as opaque atoms first, children only on expand; cache real sizes/child positions and re-layout only when estimates differ materially.
- **Knowledge/design:** Louvain plus D3 force in a Web Worker. **Domain:** horizontal ordered domain → flow → step.
- Aggregate parallel/inter-container edges, show counts on hover, expand only when useful.
- Cancel obsolete worker requests on graph/filter revision change; lazy-load code viewer, tours, path finder, help, onboarding.
- **Budgets:** first useful overview <2 s at 5k nodes; 50–60 fps interaction; detail layout off the main thread; no full re-layout for selection or diff styling. Benchmark 1k/5k/10k/25k synthetic graphs for layout time, memory, bundle size, interaction latency.

## 11. Visual design — “Aurora Observatory”

Deep neutral space, luminous categorical color, crisp type, calm motion.

**Type:** `Manrope`/`Inter` UI, `IBM Plex Mono` paths/code, optional `Space Grotesk` headings; host fonts locally. **Shape:** 10 px controls, 14 px cards, full pills, 1 px quiet borders. **Spacing:** 4 px base — 4/8/12/16/24/32/48. **Motion:** 120–180 ms controls, 220–300 ms panels; honor `prefers-reduced-motion`.

| Token | Dark | Light | Use |
|---|---:|---:|---|
| Canvas | `#07111F` | `#F5F7FC` | Graph background |
| Surface | `#0D1B2A` | `#FFFFFF` | Panels/cards |
| Raised | `#13263A` | `#EEF2F8` | Hover/selected surfaces |
| Text | `#F3F7FF` | `#172033` | Primary text |
| Muted | `#91A4BD` | `#607089` | Secondary text |
| Accent | `#7C5CFF` | `#6547E8` | Primary actions/focus |
| Cyan | `#22D3EE` | `#0284C7` | Files/data |
| Green | `#34D399` | `#07875D` | Functions/success |
| Pink | `#F472B6` | `#C24180` | Classes/design |
| Amber | `#FBBF24` | `#B77905` | Modules/warnings/affected |
| Red | `#FB7185` | `#D83A52` | Changed/error |

Give every node type a categorical color but group related types into families. Meet WCAG 2.2 AA for text and controls; graph strokes need ≥3:1 against canvas. Reserve gradients (`violet → cyan`) for branding, progress, selected paths.

**Components** — Nodes are compact cards: colored type rail, icon, name, path, complexity dot, evidence badge; selection adds a 2 px accent ring; diff state adds a pattern/icon. Edges vary by category (solid structural, animated/dashed behavioral only when selected, dotted semantic, thicker highlighted path) and always ship a legend. Layer containers use low-opacity category tints with counts in the header. Empty/loading/error states name the next action. One icon library (Lucide); no emoji as functional icons.

## 12. Accessibility, localization, search

- Full keyboard operation: `?` help, `Esc` unwind, `/` search, arrows tour, `D` diff, `F` filters, `E` export, `P` path finder, `Ctrl/Cmd+K` palette; shortcuts off while typing.
- Visible focus, logical tab order, skip link, labelled icon buttons, dialog focus trap/restore, live regions for loading and result counts.
- Provide a non-canvas list/table view of the current graph and a text description of any highlighted path.
- Never signal node type, complexity, validation level, or diff state by color alone.
- Localize UI strings independently from generated content, plus the README set. Initial locales: English, Simplified Chinese, Traditional Chinese, Japanese, Korean, Russian; architect for any BCP-47 locale and RTL. Format with `Intl`; keep paths and code LTR inside RTL content.
- Fuzzy search via Fuse.js over name, path, summary, tags, with type/layer filters.
- Semantic search optional: versioned embeddings stored separately, normalized vectors, cosine similarity, results clearly labelled. Never present fuzzy results as semantic.
- Chat retrieval combines top hits, one-hop neighborhoods, containing files/layers, and bounded source ranges under enforced token budgets; redact ignored and sensitive files. Answers link node IDs and `filePath:line`, separate evidence from inference, and say when evidence is insufficient.

## 13. CLI and agent contracts

```text
repolens analyze [path] [--full] [--review] [--auto-update|--no-auto-update]
                       [--language <tag>] [--exclude <patterns>] [--privacy local]
repolens dashboard [path] [--port <n>] [--no-open]
repolens ask "How does authentication work?"      repolens diff [--base <ref>] [--head <ref>]
repolens explain <file-or-node-id>                repolens onboard [--persona <role>]
repolens domain [--full]                          repolens knowledge <wiki-directory>
repolens figma <url-or-file-key> [--language <tag>]
repolens doctor [platform]
```

Agent prompts are contracts, not hidden business logic. Each gets explicit input/output paths, schema, coverage requirements, size limits, and failure behavior: `project-scanner` (discovery, language/framework detection, import map) · `file-analyzer` (deterministic facts + enrichment for one batch) · `assemble-reviewer` (coverage, cross-batch edges) · `architecture-analyzer` (layers) · `tour-builder` · `graph-reviewer` (optional expensive review) · `domain-analyzer` / `article-analyzer` / `design-analyzer` · `knowledge-graph-guide` (in-host help).

**Omit `model` from agent frontmatter** so each host falls back to its configured default; `inherit` is Claude-Code-only and other hosts reject it as a literal model id.

## 14. Packaging and installation

Installation is a first-class deliverable. **Four forms, one implementation** — (1) native agent plugin for Claude Code, Cursor, VS Code Copilot, Copilot CLI; (2) host-independent `SKILL.md` folders linked into each agent's skill directory; (3) standalone `repolens` CLI and `repolens-viewer`; (4) pnpm source checkout. All forms call the same scripts and graph contracts — never fork analysis per host.

Use `repolens` consistently for repository, marketplace entry, plugin, skills, package names, commands, storage keys, data directory.

```json
// .claude-plugin/marketplace.json — plugin entries support ONLY name + source
{ "name": "repolens",
  "metadata": { "description": "AI-assisted repository analysis and interactive knowledge graphs" },
  "owner": { "name": "YOUR_ORG" },
  "plugins": [ { "name": "repolens", "source": "./repolens-plugin" } ] }

// .cursor-plugin/plugin.json and .copilot-plugin/plugin.json
{ "name": "repolens", "displayName": "RepoLens", "version": "0.1.0", "license": "MIT",
  "description": "Analyze, visualize, and explain any repository",
  "skills": "./repolens-plugin/skills/", "agents": "./repolens-plugin/agents/" }
```

Every `skills/<name>/SKILL.md` needs valid frontmatter (`name`, `description`, `argument-hint`) and a self-contained contract. A skill resolves its plugin root from the host runtime, the universal plugin link, or its own resolved link target — never by assuming the cwd is the RepoLens checkout. Keep every `plugin.json`/`package.json` version and the viewer release in sync, enforced by a test that also checks installer platform tables. `marketplace.json` carries **no** version.

**Prerequisites:** Git 2.30+, a supported host, Node 20+ (22 LTS recommended). Python 3.10+ only while merge/knowledge helpers remain Python — port to TypeScript before 1.0. Network access only for clone, LLM, Figma, viewer download. Windows uses junctions, so no admin rights. The installer preflights every executable and prints actionable errors before changing anything.

**Paths:** checkout `~/.repolens/repo` (override `REPOLENS_DIR`) · universal plugin link `~/.repolens-plugin` → `…/repolens-plugin` · skill source `…/repolens-plugin/skills` · project data `<project>/.repolens`. `REPOLENS_REPO_URL` overrides the remote for forks, mirrors, offline testing.

**Algorithm:** validate platform and prerequisites → clone, or `git pull --ff-only` an existing valid checkout → discover skill directories dynamically (never a hard-coded list) → create the host target → link per-skill or whole-folder per the table → create `~/.repolens-plugin` → generate host-specific agent config (e.g. Kiro's agent JSON) → print installed skills, paths, restart instructions, invocation prefix, one smoke-test command.

**Safety and idempotence:** `ln -sfn` on Unix, junctions/symlinks detected as reparse points on Windows. Replace only links already targeting RepoLens; refuse to overwrite real files or directories. Quote all paths; no broad recursive deletion. `--update` is only `git pull --ff-only`. Uninstall removes only RepoLens-created links and generated host config, keeping the checkout; a separate explicit purge removes it. A failed install reports completed operations and is safe to rerun.

### Platform table

Keep this in one machine-readable installer source and generate the Unix table, PowerShell table, and README compatibility table from it.

| ID | Host | Skill target | Link style | Invocation |
|---|---|---|---|---|
| `claude` | Claude Code | Native marketplace plugin | Plugin bundle | `/repolens` |
| `copilot-cli` | GitHub Copilot CLI | Native plugin command | Plugin bundle | `/repolens` |
| `cursor` | Cursor | `.cursor-plugin/plugin.json` from checkout | Auto-discovery | `/repolens` or plain language |
| `vscode` | VS Code + Copilot | `~/.copilot/skills/<skill>` | Per skill | `/repolens` or plain language |
| `codex` | Codex | `~/.agents/skills/<skill>` | Per skill | `$repolens` |
| `gemini` | Gemini CLI | `~/.agents/skills/<skill>` | Per skill | `/repolens` |
| `opencode` | OpenCode | `~/.agents/skills/<skill>` | Per skill | `/repolens` |
| `pi` | Pi Agent | `~/.agents/skills/<skill>` | Per skill | `/repolens` or plain language |
| `vibe` | Mistral Vibe | `~/.vibe/skills/<skill>` | Per skill | `/repolens` or plain language |
| `trae` | Trae | `~/.trae/skills/<skill>` | Per skill | `/repolens` or plain language |
| `nanobot` | Nanobot | `~/.nanobot/workspace/skills/<skill>` | Per skill | `/repolens` or plain language |
| `kiro` | Kiro CLI/IDE | `~/.kiro/skills/<skill>` | Per skill + agent JSON | `kiro-cli chat --agent repolens …` |
| `openclaw` · `antigravity` · `hermes` · `cline` · `kimi` | OpenClaw, Antigravity, Hermes, Cline, Kimi CLI | `~/.openclaw/skills/repolens` · `~/.gemini/antigravity/skills/repolens` · `~/.hermes/…` · `~/.cline/…` · `~/.kimi/…` | Whole folder | `/repolens` or plain language |

### Install, verify, share

```bash
# canonical linked-host form (substitute any table ID), then restart the host
curl -fsSL https://raw.githubusercontent.com/YOUR_ORG/RepoLens/main/install.sh | bash -s codex
# review-first alternative for security-conscious environments
git clone https://github.com/YOUR_ORG/RepoLens.git ~/.repolens/repo
less ~/.repolens/repo/install.sh && bash ~/.repolens/repo/install.sh codex
# verify · update · uninstall
test -f ~/.repolens/repo/repolens-plugin/skills/repolens/SKILL.md && readlink ~/.agents/skills/repolens
bash ~/.repolens/repo/install.sh --update
bash ~/.repolens/repo/install.sh --uninstall codex
# Windows: git clone … "$HOME\.repolens\repo"; & "$HOME\.repolens\repo\install.ps1" codex [-Update|-Uninstall codex]
# standalone viewer — no host, no LLM key, no analysis run
npx https://github.com/YOUR_ORG/RepoLens/releases/latest/download/repolens-viewer.tgz /path/to/project
```

Exceptions: **Claude Code** — `/plugin marketplace add YOUR_ORG/RepoLens`, `/plugin install repolens`. **Copilot CLI** — `copilot plugin install YOUR_ORG/RepoLens:repolens-plugin`. **Cursor** — open the checkout so `.cursor-plugin/plugin.json` is discovered, or add the repo URL under Settings → Plugins. **VS Code** — open RepoLens in 1.108+ for workspace discovery, or install personally with `vscode`. **Codex** — `$` marks an explicitly selected skill; where no explicit syntax exists, ask in plain language.

The release asset must be named exactly `repolens-viewer.tgz` — README URLs depend on it. The viewer binds `127.0.0.1`, prints a tokenized URL, and reads `.repolens/` read-only. Its middleware mirrors the dashboard dev server, so repack and re-upload on every release when either the UI or that middleware changes. `repolens-dashboard` pins the tarball to the installed plugin version, falling back to a local Vite build only when the asset is unavailable. Source dev: `corepack enable && pnpm install --frozen-lockfile`, then `pnpm --filter @repolens/core build && pnpm test && pnpm dev:dashboard`.

A successful smoke test reports the resolved project root and asks for ignore/language confirmation or starts Phase 1 — it must not report a missing skill or plugin root. `repolens doctor [platform]` checks runtime versions, checkout integrity, discovery links, plugin root, skill frontmatter, helper scripts, data-directory permissions, and viewer availability without analyzing source or changing anything.

### Troubleshooting contract

| Symptom | Check → Resolution |
|---|---|
| Skill/command not found | Host restarted, link exists → re-run installer for that host, inspect link target, restart |
| `Cannot find RepoLens plugin root` | `~/.repolens-plugin` and skill target → recreate the universal link; never copy `SKILL.md` without its scripts/agents/packages |
| No knowledge graph found | `<project>/.repolens/knowledge-graph.json` → run the analysis skill in that project first |
| Dashboard shows token gate | URL carries the current process token → reopen the printed URL; tokens die with the process |
| Viewer download fails | Network, Node version, asset name → retry or use the pnpm/Vite fallback |
| Installer refuses a path | Target is a real directory, not a link → move/rename or pick another target; never auto-delete |
| Update won't fast-forward | Local commits in the checkout → preserve them, update the fork manually, or use a separate `REPOLENS_DIR` |
| Windows link creation fails | Junction support, local target → use `install.ps1`; report exact path and OS error, no destructive cleanup |
| Analysis unexpectedly expensive | First run, `--full`, `--review` → use the incremental default, narrow scope, add exclusions, or use a local model |

## 15. Observability and failure handling

- Report phase and batch progress without logging source contents or secrets.
- Persist structured warnings at `fatal`, `dropped`, `auto-corrected` levels; surface them in a copyable dashboard banner.
- **Continue** when an optional parser, domain graph, diff overlay, theme, or locale fails. **Stop** on unreadable project root, missing canonical graph, fatal schema error, fingerprint-save failure, unsafe path.
- Time out and retry individual LLM batches with idempotent output filenames; never accept a partial batch unless its manifest proves which files completed.
- Record local metrics: files scanned/skipped, nodes/edges, batch duration, parser/LLM failures, validation fixes, layout time. Telemetry is opt-in and excludes paths, code, prompts, graph text, tokens.

## 16. Testing strategy

| Level | Required coverage |
|---|---|
| Unit | Every extractor/parser, ID normalization, schema aliases/fixes, ignore rules, fingerprint/change classification, search, filters, edge aggregation, layouts |
| Contract | Golden fixtures for graph schema and agent batch I/O; migration test per schema version |
| Integration | Full and incremental analysis of polyglot fixtures; merge recovery; deleted/renamed files; domain/wiki/Figma merge with mocked APIs |
| UI | Graph load/fatal error, token gate, search/navigation, filters, tour, diff, path finder, code path security, mobile drawers, keyboard/focus |
| Security | Traversal/symlink escape, malicious Markdown, token leakage, oversized/binary files, hostile graph strings, CSP |
| Installer | Platform manifest/path matrix; install/update/uninstall/reinstall idempotence on current Windows/macOS/Ubuntu runners; discovery smoke test per host form |
| Performance | Repeatable large-repo and layout benchmarks with regression budgets |

CI gates: format/lint, strict typecheck, unit and integration tests, production builds, schema compatibility, dependency/security audit, accessibility checks, benchmark smoke tests.

## 17. Delivery plan

| Milestone | Scope | Exit criterion |
|---|---|---|
| 1 Graph foundation | Core types, Zod schema, migrations, atomic persistence, ignore filters, registry, TS/Python parsing, graph builder, fuzzy search, fixtures | Deterministic CLI generates and validates a useful graph with no LLM |
| 2 Semantic pipeline | Agent contracts, scan/batch/merge/review, summaries/layers/tours, fingerprints and incremental update, six content locales | Full and partial runs are resumable, validated, coverage-audited |
| 3 Colorful dashboard | Shell and design tokens, architecture/layer graph, file tree, inspector and code viewer, search/filter/focus, theme/locale, responsive and accessible alternatives | 5k-node fixture meets interaction and accessibility budgets |
| 4 Learning and changes | Tours/personas, diff overlay and propagation, path finder, onboarding/explain/chat retrieval, export | End-to-end onboarding and PR-impact journeys pass browser tests |
| 5 Distribution and alt graphs | Secure viewer package, installers/manifests, auto-update hooks, domain/wiki/Figma graphs, website/docs, benchmark reports | Clean-machine install and read-only sharing work on Windows, macOS, Linux |

## 18. Definition of done

- A new user installs it, analyzes a representative polyglot repo, and reaches a useful overview without editing configuration.
- Re-running an unchanged repo does no semantic work; a one-file structural change does a bounded partial update.
- The graph has no duplicate IDs or dangling references; every analyzed file is represented or explicitly reported as skipped.
- Search, layer drill-down, node inspection, source viewing, tour, filters, diff, path finding, and PNG/SVG/JSON export work on desktop and mobile.
- The viewer binds locally, protects all project data with a per-process token, and blocks path escape and unsafe Markdown.
- Core journeys meet WCAG 2.2 AA and stay understandable without color or canvas access.
- The UI meets the 5k-node budget and degrades via aggregation and lazy expansion rather than freezing.
- Installation never overwrites a real user skill directory; uninstall never deletes the checkout or unrelated skills.
- Privacy behavior, LLM data flow, ignore rules, supported languages/files, graph schema, troubleshooting, and licensing are documented.

## 19. Recreation pitfalls

- **Don't** build "the LLM reads every file" — costly, slow, inconsistent, and it loses deterministic relationships.
- **Don't** tie the schema to React Flow node objects or coordinates; layout is disposable UI state.
- **Don't** rewrite the whole graph for a small commit, or mark metadata fresh before fingerprints succeed.
- **Don't** trust LLM IDs and edges — normalize them, verify every reference, keep scan-to-output coverage checks.
- **Don't** return graph content through agent context; write to `intermediate/` and pass paths.
- **Don't** render every symbol up front — aggregate layers/containers and expand lazily.
- **Don't** expose the local server on all interfaces or ship an unrestricted file endpoint.
- **Don't** keep tokens in shareable URLs after bootstrap, or in graph JSON, logs, or persistent browser storage.
- **Don't** use native tree-sitter bindings, or let the dashboard import core's Node-side entry point — import only browser-safe subpaths (`./search`, `./types`, `./schema`).
- **Don't** pin a `model` in agent frontmatter, or add fields to `marketplace.json` plugin entries.
- **Don't** let a vivid palette hurt readability — saturated color is for categories, focus, progress, state.
- **Don't** copy upstream branding. Replace package names, data directories, commands, storage keys, manifests, domains, icons, screenshots, and user-facing strings.

---

**First implementation slice:** schema + TypeScript/Python structural analysis + persisted graph + secure local viewer + one polished architecture overview. This proves the critical analysis → JSON → visualization boundary before adding costly semantic and multi-platform breadth.
