# cc-wf-studio Development Guidelines

Last updated: 2026-03-04 | Current version: 3.9.1

## Project Overview

**Claude Code Workflow Studio** is a VSCode extension that provides a visual workflow editor
for Claude Code Slash Commands, Sub Agents, Agent Skills, and MCP Tools. Users design
workflows on a React Flow canvas in a Webview panel; the Extension Host persists them as
JSON files, executes Claude Code CLI for AI generation/refinement, and integrates with
Slack and MCP servers.

Repository: <https://github.com/breaking-brake/cc-wf-studio>
Publisher: `breaking-brake` | License: AGPL-3.0-or-later | VSCode engine: `^1.80.0`

---

## Technology Stack

### Extension Host (Node.js / CommonJS)
| Concern | Technology |
|---|---|
| Language | TypeScript 5.3 (strict mode) |
| Runtime | Node.js via VSCode Extension Host |
| CLI execution | `nano-spawn` ^2.0.0 (cross-platform; replaced child_process for Windows compat) |
| MCP SDK | `@modelcontextprotocol/sdk` ^1.24.3 |
| Slack API | `@slack/web-api` ^7.13.0 |
| Schema format | `@toon-format/toon` ^1.4.0 (reduces AI prompt tokens ~23%) |
| Bundler | Vite 7 (`vite.extension.config.ts`) |
| Linter/Formatter | Biome 2.3.8 |

### Webview (React / ESM)
| Concern | Technology |
|---|---|
| Language | TypeScript 5.3 |
| UI framework | React 19 + React DOM 19 |
| Visual canvas | React Flow (reactflow) ^11.10.0 |
| State management | Zustand ^5.0.9 |
| UI components | Radix UI primitives |
| Icons | Lucide React |
| Product tour | driver.js |
| Bundler | Vite 7 (`src/webview/vite.config.ts`) |
| Unit tests | Vitest 4 |

### Code Quality (Biome `biome.json`)
- Indent: 2 spaces
- Line width: 100 characters
- Quotes: single
- Trailing commas: ES5
- Semicolons: always
- Import organization: on (Biome assist)

---

## Project Structure

```text
cc-wf-studio/
├── src/
│   ├── extension/                  # Extension Host (Node.js)
│   │   ├── extension.ts            # Activation entry point, global log(), URI handler
│   │   ├── webview-content.ts      # Generates HTML for the Webview panel
│   │   ├── commands/               # Message handlers (one file per feature area)
│   │   │   ├── open-editor.ts      # Creates WebviewPanel, routes ALL WebviewMessages
│   │   │   ├── save-workflow.ts    # SAVE_WORKFLOW handler
│   │   │   ├── load-workflow.ts    # LOAD_WORKFLOW handler
│   │   │   ├── load-workflow-list.ts
│   │   │   ├── export-workflow.ts  # EXPORT_WORKFLOW → .claude/agents|commands/*.md
│   │   │   ├── workflow-refinement.ts  # REFINE_WORKFLOW, CANCEL_REFINEMENT
│   │   │   ├── skill-operations.ts # BROWSE_SKILLS, CREATE_SKILL, VALIDATE_SKILL_FILE
│   │   │   ├── mcp-handlers.ts     # LIST_MCP_SERVERS, GET_MCP_TOOLS, etc.
│   │   │   ├── slack-share-workflow.ts
│   │   │   ├── slack-import-workflow.ts
│   │   │   ├── slack-connect-manual.ts
│   │   │   ├── slack-connect-oauth.ts
│   │   │   ├── slack-description-generation.ts
│   │   │   ├── workflow-name-generation.ts
│   │   │   └── (ai-generation.ts — note: not present, handled via refinement-service)
│   │   ├── services/               # Business logic (stateless where possible)
│   │   │   ├── claude-code-service.ts      # Executes Claude Code CLI via nano-spawn
│   │   │   ├── refinement-service.ts       # Streaming AI workflow refinement
│   │   │   ├── refinement-prompt-builder.ts
│   │   │   ├── schema-loader-service.ts    # Loads/caches workflow-schema.json
│   │   │   ├── skill-service.ts            # Scans SKILL.md files
│   │   │   ├── skill-relevance-matcher.ts  # Keyword scoring for Skill selection
│   │   │   ├── skill-file-generator.ts     # Creates SKILL.md files
│   │   │   ├── file-service.ts             # Workspace file I/O
│   │   │   ├── export-service.ts           # Converts workflow → .claude/*.md files
│   │   │   ├── mcp-sdk-client.ts           # MCP SDK connection + tool discovery
│   │   │   ├── mcp-cache-service.ts        # In-memory MCP server/tool cache
│   │   │   ├── mcp-cli-service.ts          # `claude mcp list` CLI wrapper
│   │   │   ├── mcp-config-reader.ts        # Reads Claude MCP config files
│   │   │   ├── slack-api-service.ts        # @slack/web-api wrapper
│   │   │   ├── slack-oauth-service.ts      # OAuth flow management
│   │   │   ├── slack-description-prompt-builder.ts
│   │   │   ├── workflow-name-prompt-builder.ts
│   │   │   ├── terminal-execution-service.ts  # Run as Slash Command in VSCode terminal
│   │   │   ├── ai-metrics-service.ts       # A/B schema format metrics
│   │   │   └── yaml-parser.ts              # SKILL.md frontmatter parsing
│   │   ├── utils/
│   │   │   ├── validate-workflow.ts        # AI-generated workflow validation
│   │   │   ├── workflow-validator.ts       # File-based workflow validation
│   │   │   ├── migrate-workflow.ts         # Schema version migrations
│   │   │   ├── sensitive-data-detector.ts  # Detects secrets in workflow content
│   │   │   ├── path-utils.ts
│   │   │   ├── schema-parser.ts            # Toon schema parsing
│   │   │   ├── slack-error-handler.ts
│   │   │   ├── slack-message-builder.ts
│   │   │   └── slack-token-manager.ts      # VSCode SecretStorage wrapper
│   │   ├── i18n/
│   │   │   ├── i18n-service.ts
│   │   │   ├── translation-keys.ts
│   │   │   └── translations/ (en, ja, ko, zh-CN, zh-TW)
│   │   └── types/
│   │       ├── slack-integration-types.ts
│   │       └── slack-messages.ts
│   ├── shared/                     # Types shared between Extension Host and Webview
│   │   └── types/
│   │       ├── workflow-definition.ts  # Core data model (NodeType enum, Workflow, etc.)
│   │       ├── messages.ts             # ExtensionMessage / WebviewMessage union types
│   │       ├── mcp-node.ts             # MCP server/tool reference types
│   │       └── ai-metrics.ts
│   └── webview/                    # React Webview application
│       ├── index.html
│       ├── package.json            # Separate npm workspace (react, reactflow, zustand)
│       ├── vite.config.ts
│       └── src/
│           ├── main.tsx            # React entry point; acquires vscode API handle
│           ├── App.tsx             # Root component
│           ├── stores/
│           │   ├── workflow-store.ts   # Zustand store: nodes, edges, active workflow
│           │   └── refinement-store.ts # Zustand store: chat history, AI state
│           ├── services/
│           │   ├── vscode-bridge.ts        # postMessage wrappers (Promise-based)
│           │   ├── ai-generation-service.ts
│           │   ├── refinement-service.ts
│           │   ├── mcp-service.ts
│           │   ├── skill-browser-service.ts
│           │   ├── slack-integration-service.ts
│           │   └── workflow-service.ts
│           ├── components/
│           │   ├── WorkflowEditor.tsx  # React Flow canvas wrapper
│           │   ├── Toolbar.tsx         # Save, Export, AI Generate, Run buttons
│           │   ├── NodePalette.tsx     # Drag-and-drop node palette
│           │   ├── PropertyOverlay.tsx # Node property editor panel
│           │   ├── nodes/              # Custom React Flow node components
│           │   │   ├── StartNode.tsx, EndNode.tsx, PromptNode.tsx
│           │   │   ├── SubAgentNode.tsx, SubAgentFlowNode.tsx
│           │   │   ├── AskUserQuestionNode.tsx
│           │   │   ├── IfElseNode.tsx, SwitchNode.tsx, BranchNode.tsx (legacy)
│           │   │   ├── SkillNode.tsx
│           │   │   └── McpNode/McpNode.tsx
│           │   ├── dialogs/            # Modal dialogs
│           │   │   ├── RefinementChatPanel.tsx   # AI chat sidebar
│           │   │   ├── McpNodeDialog.tsx          # MCP wizard (creation)
│           │   │   ├── McpNodeEditDialog.tsx      # MCP wizard (editing)
│           │   │   ├── SkillBrowserDialog.tsx
│           │   │   ├── SkillCreationDialog.tsx
│           │   │   ├── SlackShareDialog.tsx
│           │   │   ├── SubAgentFlowDialog.tsx
│           │   │   └── ConfirmDialog.tsx
│           │   ├── chat/               # Chat UI components (for RefinementChatPanel)
│           │   ├── common/             # Shared UI primitives
│           │   ├── mcp/                # MCP-specific UI (server list, tool list, params)
│           │   ├── mode-selection/     # MCP node mode wizard steps
│           │   └── toolbar/
│           ├── hooks/                  # Custom React hooks
│           ├── i18n/                   # Webview i18n (same 5 locales as extension)
│           ├── contexts/
│           ├── constants/
│           ├── types/
│           └── utils/
├── resources/
│   ├── workflow-schema.json        # AI prompt schema (JSON format, ~16KB)
│   └── workflow-schema.toon        # AI prompt schema (toon format, generated, ~23% smaller)
├── contracts/                      # JSON Schema contracts (extension ↔ webview API)
│   ├── extension-webview-messages.schema.json
│   ├── mcp-cli.schema.json
│   └── workflow-mcp-node.schema.json
├── specs/                          # Feature specifications (one dir per feature)
│   └── 001-*/  (spec.md, plan.md, tasks.md, data-model.md, etc.)
├── docs/
│   ├── schema-maintenance.md
│   └── release-automation.md
├── scripts/
│   └── generate-toon-schema.ts     # Converts workflow-schema.json → .toon format
├── .specify/                       # Speckit AI workflow templates
├── .claude/commands/               # Claude Code slash commands (speckit.*)
├── biome.json                      # Linter + formatter config
├── tsconfig.json                   # Extension Host TypeScript config
├── vite.extension.config.ts        # Extension bundle config
├── .releaserc.json                 # Semantic Release config
└── CLAUDE.md                       # This file
```

---

## Core Data Model

### Node Types (`src/shared/types/workflow-definition.ts`)

```typescript
enum NodeType {
  Start         = 'start',
  End           = 'end',
  Prompt        = 'prompt',
  SubAgent      = 'subAgent',
  AskUserQuestion = 'askUserQuestion',
  IfElse        = 'ifElse',       // 2-branch conditional
  Switch        = 'switch',       // N-branch conditional
  Branch        = 'branch',       // LEGACY — kept for backward compat only
  Skill         = 'skill',        // Claude Code Skill integration
  Mcp           = 'mcp',          // MCP tool integration
  SubAgentFlow  = 'subAgentFlow', // Reference to a nested sub-agent flow
}
```

### Workflow JSON Schema
- Stored in `.vscode/workflows/*.json`
- `schemaVersion`: `"1.0.0"` (legacy), `"1.1.0"` (Start/End/Prompt), `"1.2.0"` (SubAgentFlow)
- Max 50 nodes per workflow; Sub-Agent Flows max 30 nodes
- Conversation history embedded in `workflow.conversationHistory` (max 20 iterations)
- Sub-agent flows stored in `workflow.subAgentFlows[]` (same file)

### Key Validation Rules
| Rule | Value |
|---|---|
| Node name | 1–50 chars, `[a-zA-Z0-9_-]` |
| Workflow name | 1–100 chars |
| Skill name | 1–64 chars, `[a-z0-9-]` |
| MCP node name | 1–64 chars, `[a-z0-9-]` |
| SubAgent prompt | 1–10,000 chars |
| SubAgent description | 1–200 chars |
| AskUserQuestion options | 2–4 options |
| Switch/Branch branches | 2–10 |

---

## Extension ↔ Webview Communication

All communication uses `postMessage`. Types are defined in `src/shared/types/messages.ts`.

### Pattern
```typescript
// Webview → Extension
vscode.postMessage({ type: 'SAVE_WORKFLOW', requestId, payload: { workflow } });

// Extension → Webview
panel.webview.postMessage({ type: 'SAVE_SUCCESS', requestId, payload: { filePath, timestamp } });
```

### Key Message Types

**Webview → Extension (`WebviewMessage`)**
| Message | Trigger |
|---|---|
| `SAVE_WORKFLOW` | User clicks Save |
| `EXPORT_WORKFLOW` | User clicks Export |
| `LOAD_WORKFLOW_LIST` | Panel opens |
| `LOAD_WORKFLOW` | User selects workflow |
| `REFINE_WORKFLOW` | User submits chat message |
| `CANCEL_REFINEMENT` | User cancels AI refinement |
| `BROWSE_SKILLS` | User opens Skill browser |
| `CREATE_SKILL` | User creates a new Skill |
| `LIST_MCP_SERVERS` | MCP node dialog opens |
| `GET_MCP_TOOLS` | User selects MCP server |
| `SHARE_WORKFLOW_TO_SLACK` | User shares to Slack |
| `IMPORT_WORKFLOW_FROM_SLACK` | Deep link import |
| `RUN_AS_SLASH_COMMAND` | User clicks Run button |

**Extension → Webview (`ExtensionMessage`)**
| Message | Meaning |
|---|---|
| `LOAD_WORKFLOW` | Send workflow data to canvas |
| `SAVE_SUCCESS` / `ERROR` | Save result |
| `REFINEMENT_PROGRESS` | Streaming chunk during AI refinement |
| `REFINEMENT_SUCCESS` | Final refined workflow |
| `REFINEMENT_FAILED` / `REFINEMENT_CANCELLED` | Error/cancel |
| `MCP_SERVERS_RESULT` | MCP server list |
| `MCP_TOOLS_RESULT` | MCP tool list for server |
| `SKILL_LIST_LOADED` | Available Skills |
| `SHARE_WORKFLOW_SUCCESS` / `SENSITIVE_DATA_WARNING` | Slack share result |

---

## Key Services Reference

### Extension Host

| Service | Responsibility |
|---|---|
| `claude-code-service.ts` | Executes `claude` CLI via `nano-spawn`; supports streaming (for refinement) and one-shot (for generation/naming). Tracks active processes by `requestId` for cancellation. |
| `refinement-service.ts` | Builds prompts with conversation history; calls `executeClaudeCodeCLIStreaming()`; parses streaming JSON chunks; validates refined workflow. |
| `schema-loader-service.ts` | Loads `workflow-schema.json` or `workflow-schema.toon`; in-memory cache; respects `cc-wf-studio.ai.schemaFormat` setting. |
| `skill-service.ts` | Scans `~/.claude/skills/` (personal) and `.claude/skills/` (project); returns `SkillReference[]`. |
| `skill-relevance-matcher.ts` | Token-based cosine-like relevance scoring. Threshold: 0.3. Max 20 skills sent to AI. |
| `mcp-sdk-client.ts` | Connects to MCP servers using `@modelcontextprotocol/sdk`; lists tools and schemas. |
| `mcp-cache-service.ts` | TTL-based in-memory cache for MCP server/tool lists (invalidated by `REFRESH_MCP_CACHE`). |
| `export-service.ts` | Converts workflow nodes to `.claude/agents/*.md` and `.claude/commands/*.md` files. |
| `file-service.ts` | Workspace-relative file I/O; creates `.vscode/workflows/` directory as needed. |
| `slack-api-service.ts` | Wraps `@slack/web-api`; uploads workflow JSON as file; posts message with "Import to VS Code" button. |
| `terminal-execution-service.ts` | Opens VSCode terminal and runs workflow as a Claude Code slash command. |
| `sensitive-data-detector.ts` | Scans workflow JSON for secrets (API keys, tokens, etc.) before Slack sharing. |

### Webview

| Service | Responsibility |
|---|---|
| `vscode-bridge.ts` | Promise-based wrappers around `postMessage` with `requestId` correlation and 10s timeout. |
| `workflow-store.ts` | Zustand store: React Flow nodes/edges, active workflow, Sub-Agent Flow edit state, interaction mode (pan/selection), minimap visibility. |
| `refinement-store.ts` | Zustand store: chat messages (with loading/error states), streaming text accumulation, model selection. |

---

## Development Workflow

### Build Commands

```bash
# Full production build (runs generate:toon → build:webview → build:extension)
npm run build

# Development build (no minification)
npm run build:dev

# Generate toon schema from JSON schema
npm run generate:toon

# Watch mode (extension only)
npm run watch

# Watch mode (webview only — use alongside watch for hot reload)
npm run watch:webview
```

### Code Quality (run in this order before committing)

```bash
npm run format   # Biome: auto-fix formatting
npm run lint     # Biome: check for linting issues
npm run check    # Biome: combined lint + format verification
npm run build    # Verify TypeScript compilation
```

### Running Tests

```bash
# Webview unit tests (Vitest)
npm run test:unit         # = cd src/webview && npm run test

# VSCode integration tests
npm run test:integration  # = vscode-test

# Full test suite
npm run test
```

**Testing policy**: Unit/integration tests cover webview utilities. All feature changes
require manual E2E testing in the VSCode Extension Development Host (`F5`).

---

## Commit Message Guidelines

Keep messages simple for the squash-merge workflow.

### Format
```
<type>: <subject>

- bullet: what changed
- bullet: what changed
```

### Types
| Type | Semantic Release effect |
|---|---|
| `feat:` | Minor version bump |
| `fix:` | Patch version bump |
| `improvement:` | Patch version bump |
| `perf:` | Patch version bump |
| `docs:`, `refactor:`, `chore:`, `style:`, `test:`, `build:`, `ci:` | No release |

### Rules
- Subject: ≤50 chars, imperative mood, no trailing period
- Body: 3–5 bullets max describing **what** changed
- Put **why** and **how** in the PR description, not the commit
- No code blocks, no checkbox lists, no multi-paragraph explanations

---

## Automated Release Process

Releases are fully automated via Semantic Release triggered by pushes to `production`.

**Steps**: Semantic Release analyzes commits → bumps version → updates
`package.json`, `src/webview/package.json`, `src/webview/package-lock.json`,
`CHANGELOG.md` → creates GitHub release → builds and uploads `.vsix` →
merges back to `main`.

**Do not manually update version numbers.** If necessary, update all three
package files together and run `cd src/webview && npm install`.

---

## Code Style Conventions

1. **No `any` types** — `noImplicitAny: true` in tsconfig
2. **No unused vars/params** — enforced by tsconfig + Biome
3. **Shared types only in `src/shared/`** — never import Extension Host types into Webview
4. **All errors logged** to the "Claude Code Workflow Studio" Output Channel via `log()`
5. **i18n everywhere** — user-facing strings must go through the i18n service (5 locales: en, ja, ko, zh-CN, zh-TW)
6. **ISO 8601 timestamps** — all `timestamp` fields in payloads use ISO 8601 strings
7. **requestId correlation** — all async webview↔extension messages include `requestId`
8. **Skill names**: lowercase, hyphens, numbers only — `[a-z0-9-]`
9. **Node names**: alphanumeric + `_-` — `[a-zA-Z0-9_-]`

---

## Configuration Settings (`package.json` contributes)

| Setting | Default | Description |
|---|---|---|
| `cc-wf-studio.ai.schemaFormat` | `"toon"` | Schema format for AI prompts. `"toon"` reduces tokens ~23%. |
| `cc-wf-studio.ai.collectMetrics` | `false` | Log A/B metrics for schema format comparison. |

---

## File Paths Reference

| Purpose | Path |
|---|---|
| Saved workflows | `.vscode/workflows/*.json` |
| Exported slash commands | `.claude/commands/*.md` |
| Exported sub-agents | `.claude/agents/*.md` |
| Project skills | `.claude/skills/*.md` |
| Personal skills | `~/.claude/skills/*.md` |
| Workflow schema (JSON) | `resources/workflow-schema.json` |
| Workflow schema (toon) | `resources/workflow-schema.toon` |
| Output channel name | `"Claude Code Workflow Studio"` |

---

## Architecture Sequence Diagrams

### Architecture Overview

```mermaid
flowchart TB
    subgraph VSCode["VSCode Extension"]
        subgraph ExtHost["Extension Host (Node.js)"]
            Commands["Commands<br/>src/extension/commands/"]
            Services["Services<br/>src/extension/services/"]
            Utils["Utilities<br/>src/extension/utils/"]
        end
        subgraph Webview["Webview (React 19)"]
            Components["Components<br/>src/webview/src/components/"]
            Stores["Zustand Stores<br/>src/webview/src/stores/"]
            WVServices["Services<br/>src/webview/src/services/"]
        end
    end
    subgraph External["External Services"]
        FS["File System<br/>.vscode/workflows/"]
        CLI["Claude Code CLI"]
        Slack["Slack API"]
        MCP["MCP Servers"]
    end

    Webview <-->|postMessage| ExtHost
    ExtHost --> FS
    ExtHost --> CLI
    ExtHost --> Slack
    ExtHost --> MCP
```

### Workflow Save Flow

```mermaid
sequenceDiagram
    actor User
    participant Toolbar as Toolbar.tsx
    participant Bridge as vscode-bridge.ts
    participant Cmd as save-workflow.ts
    participant FS as file-service.ts
    participant Disk as .vscode/workflows/

    User->>Toolbar: Click Save
    Toolbar->>Bridge: saveWorkflow(workflow)
    Bridge->>Cmd: postMessage(SAVE_WORKFLOW)
    Cmd->>Cmd: validateWorkflow()
    Cmd->>FS: ensureDirectory()
    FS->>Disk: mkdir -p
    Cmd->>FS: writeFile()
    FS->>Disk: write JSON
    Cmd->>Bridge: postMessage(SAVE_SUCCESS)
    Bridge->>Toolbar: resolve Promise
    Toolbar->>User: Show notification
```

### AI Workflow Refinement Flow (Streaming)

```mermaid
sequenceDiagram
    actor User
    participant Panel as RefinementChatPanel.tsx
    participant Store as refinement-store.ts
    participant Cmd as workflow-refinement.ts
    participant Svc as refinement-service.ts
    participant CLI as claude-code-service.ts

    User->>Panel: Enter refinement request
    Panel->>Store: addMessage(userMessage)
    Panel->>Store: addLoadingAiMessage()
    Panel->>Cmd: postMessage(REFINE_WORKFLOW)
    Cmd->>Svc: refineWorkflow(workflow, history, onProgress)
    Svc->>Svc: buildPromptWithHistory()
    Svc->>CLI: executeClaudeCodeCLIStreaming()

    Note over CLI,Panel: Streaming Phase
    loop For each chunk
        CLI->>Svc: onProgress(chunk)
        Svc->>Cmd: Parse chunk & extract text
        Cmd->>Panel: postMessage(REFINEMENT_PROGRESS)
        Panel->>Store: updateMessageContent()
        Store->>Panel: Update UI in real-time
        Panel->>User: Display AI response progressively
    end

    CLI-->>Svc: Refined workflow JSON
    Svc->>Svc: validateRefinedWorkflow()
    Svc-->>Cmd: result
    Cmd->>Panel: postMessage(REFINEMENT_SUCCESS)
    Panel->>Store: updateWorkflow() & updateMessageContent()
    Store->>Store: updateConversationHistory()
    Store->>Panel: Update canvas & chat
    Panel->>User: Show refined workflow
```

### Slack Workflow Share Flow

```mermaid
sequenceDiagram
    actor User
    participant Dialog as SlackShareDialog.tsx
    participant Cmd as slack-share-workflow.ts
    participant Detector as sensitive-data-detector.ts
    participant API as slack-api-service.ts
    participant Slack as Slack API

    User->>Dialog: Select channel
    User->>Dialog: Click Share
    Dialog->>Cmd: postMessage(SHARE_WORKFLOW_TO_SLACK)
    Cmd->>Detector: detectSensitiveData(workflow)
    alt Sensitive data found
        Cmd->>Dialog: postMessage(SENSITIVE_DATA_WARNING)
        Dialog->>User: Show warning dialog
        User->>Dialog: Confirm override
        Dialog->>Cmd: postMessage(SHARE with override flag)
    end
    Cmd->>API: uploadFile(workflow.json)
    API->>Slack: files.upload
    Slack-->>API: file_id
    Cmd->>API: postMessage(channel, blocks)
    API->>Slack: chat.postMessage
    Slack-->>API: permalink
    Cmd->>Dialog: postMessage(SHARE_SUCCESS)
    Dialog->>User: Show permalink
```

### Slack Workflow Import Flow (Deep Link)

```mermaid
sequenceDiagram
    actor User
    participant SlackMsg as Slack Message
    participant URI as VSCode URI Handler
    participant Ext as extension.ts
    participant Cmd as slack-import-workflow.ts
    participant API as slack-api-service.ts
    participant Store as workflow-store.ts

    User->>SlackMsg: Click "Import to VS Code"
    SlackMsg->>URI: vscode://cc-wf-studio/import?fileId=...
    URI->>Ext: handleUri(uri)
    Ext->>Cmd: postMessage(IMPORT_WORKFLOW_FROM_SLACK)
    Cmd->>API: downloadFile(fileId)
    API->>SlackMsg: files.info + download
    SlackMsg-->>API: workflow JSON
    Cmd->>Cmd: validateWorkflow()
    Cmd->>Store: postMessage(IMPORT_SUCCESS)
    Store->>Store: deserializeWorkflow()
    Store->>User: Display on canvas
```

### MCP Server/Tool Discovery Flow

```mermaid
sequenceDiagram
    actor User
    participant Dialog as McpNodeDialog.tsx
    participant Cmd as mcp-handlers.ts
    participant Cache as mcp-cache-service.ts
    participant SDK as mcp-sdk-client.ts
    participant MCP as MCP Server

    User->>Dialog: Open MCP Node config
    Dialog->>Cmd: postMessage(LIST_MCP_SERVERS)
    Cmd->>Cache: getCachedServers()
    alt Cache miss
        Cmd->>SDK: listServers()
        SDK->>MCP: Initialize connection
        MCP-->>SDK: Server list
        SDK-->>Cmd: servers[]
        Cmd->>Cache: cacheServers()
    end
    Cmd->>Dialog: postMessage(MCP_SERVERS_LIST)

    User->>Dialog: Select server
    Dialog->>Cmd: postMessage(GET_MCP_TOOLS)
    Cmd->>SDK: getTools(serverId)
    SDK->>MCP: tools/list
    MCP-->>SDK: tools[]
    Cmd->>Dialog: postMessage(MCP_TOOLS_LIST)
    Dialog->>User: Show available tools
```

---

## Feature Notes

### AI Skill Node Generation
- Relevance threshold: 0.3 (lower = more recall, 0.5 was too strict)
- Max 20 Skills sent to AI prompt (prevents timeout)
- Project scope preferred over personal when duplicate names exist
- Missing Skills → `validationStatus: 'missing'` (not an error, just a warning)
- **Lesson**: Do not expose user controls that claim to restrict AI behavior — AI generation is non-deterministic and the AI may include Skills regardless of prompt exclusions.

### AI Workflow Generation
- Timeout: 90 seconds
- Schema format: `toon` by default (23% fewer tokens than JSON)
- Schema is cached in memory by `schema-loader-service.ts`
- Validated by `validate-workflow.ts` before sending to Webview
- `resources/workflow-schema.json` is included in the VSIX (not in `.vscodeignore`)

### MCP Node Modes
Three configuration modes for MCP nodes:
1. `manualParameterConfig` — user fills in all parameters explicitly
2. `aiParameterConfig` — user provides a description; AI fills in parameters at runtime
3. `aiToolSelection` — AI selects which MCP tool to use from a list of available tools

### Sub-Agent Flow
- Nested workflows stored in `workflow.subAgentFlows[]` in the same JSON file
- Reference nodes (`SubAgentFlowNode`) appear on the main canvas
- The `SubAgentFlowDialog` temporarily replaces the main canvas for editing
- `mainWorkflowSnapshot` in `workflow-store` saves/restores main canvas state

### Windows Compatibility
- Extension Host uses `nano-spawn` instead of raw `child_process.spawn` for Claude CLI execution
- This resolved cross-platform issues (Issue #79)

### Schema Maintenance
- When adding a new node type: update `workflow-definition.ts`, `workflow-schema.json`, `workflow-schema.toon` (regenerated via `npm run generate:toon`), and `validate-workflow.ts`
- See `docs/schema-maintenance.md` for the full synchronization checklist
