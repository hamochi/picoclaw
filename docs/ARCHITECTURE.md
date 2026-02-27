# PicoClaw Architecture Document

## Table of Contents

1. [Overview](#1-overview)
2. [Design Philosophy](#2-design-philosophy)
3. [Project Structure](#3-project-structure)
4. [System Architecture](#4-system-architecture)
5. [Core Subsystems](#5-core-subsystems)
   - 5.1 [Configuration System](#51-configuration-system)
   - 5.2 [Message Bus](#52-message-bus)
   - 5.3 [Agent System](#53-agent-system)
   - 5.4 [Provider Layer](#54-provider-layer)
   - 5.5 [Channel System](#55-channel-system)
   - 5.6 [Tool System](#56-tool-system)
   - 5.7 [Skills System](#57-skills-system)
   - 5.8 [Session Management](#58-session-management)
   - 5.9 [Routing System](#59-routing-system)
   - 5.10 [Memory System](#510-memory-system)
   - 5.11 [Cron Service](#511-cron-service)
   - 5.12 [Heartbeat Service](#512-heartbeat-service)
   - 5.13 [Device Service](#513-device-service)
   - 5.14 [State Management](#514-state-management)
6. [Data Flow](#6-data-flow)
7. [Configuration Reference](#7-configuration-reference)
8. [Build System](#8-build-system)
9. [Deployment](#9-deployment)
10. [Security Considerations](#10-security-considerations)

---

## 1. Overview

PicoClaw is an ultra-lightweight personal AI assistant written in Go, inspired by [nanobot](https://github.com/HKUDS/nanobot). It is designed to run on extremely resource-constrained hardware — as little as $10 single-board computers with less than 10MB of RAM — while providing a fully agentic AI experience with tool use, multi-channel messaging, scheduled tasks, persistent memory, and extensible skills.

**Key characteristics:**

- **Language**: Go 1.25+ with CGO disabled (`CGO_ENABLED=0`) for maximum portability
- **Binary size**: Single static binary, cross-compiled for x86_64, ARM64, RISC-V, LoongArch, ARMv7
- **Memory footprint**: <10MB RAM at runtime
- **Boot time**: ~1 second
- **License**: MIT

The project is maintained by [Sipeed](https://github.com/sipeed) and the PicoClaw community.

---

## 2. Design Philosophy

### 2.1 Ultra-Lightweight by Default

Every design decision prioritizes minimal resource usage. The codebase avoids heavy frameworks, uses Go's standard library where possible, and employs zero-copy patterns. CGO is disabled to produce fully static binaries with no dynamic library dependencies.

### 2.2 Single Binary, Zero Dependencies

PicoClaw compiles to a single static binary with no runtime dependencies. Configuration is a single JSON file. The workspace is a flat directory of markdown files. There is no database — all state is persisted via atomic JSON file writes with `fsync` for flash storage reliability.

### 2.3 Multi-Provider, Multi-Channel

The architecture is designed around two key abstractions:
- **Providers**: Any LLM backend (OpenAI, Anthropic, Groq, Ollama, local vLLM, etc.) exposed through a unified `LLMProvider` interface
- **Channels**: Any messaging platform (Telegram, Discord, Slack, WhatsApp, DingTalk, Feishu, LINE, QQ, WeCom, OneBot, MaixCam) exposed through a unified `Channel` interface

### 2.4 Agentic Architecture

PicoClaw implements a full ReAct-style agent loop: the LLM can call tools, receive results, and iterate until it produces a final answer. Tools include file I/O, shell execution, web search, cron scheduling, message sending, hardware I2C/SPI, sub-agent spawning, and skill discovery/installation.

### 2.5 Flash-Storage Safe

All file writes use an atomic write pattern (temp file + fsync + rename) via the `fileutil.WriteFileAtomic` utility. This prevents data corruption on SD cards and flash storage, which is critical for embedded deployments.

---

## 3. Project Structure

```
picoclaw/
├── cmd/picoclaw/                    # CLI entry point and subcommands
│   ├── main.go                      # Application entry point (cobra root command)
│   └── internal/                    # CLI subcommand implementations
│       ├── helpers.go               # Shared CLI helpers (config loading, version)
│       ├── agent/                   # `picoclaw agent` - direct agent interaction
│       ├── auth/                    # `picoclaw auth` - OAuth login/logout/status
│       ├── cron/                    # `picoclaw cron` - cron job management
│       ├── gateway/                 # `picoclaw gateway` - main long-running daemon
│       ├── migrate/                 # `picoclaw migrate` - config migration
│       ├── onboard/                 # `picoclaw onboard` - interactive setup wizard
│       ├── skills/                  # `picoclaw skills` - skill management
│       ├── status/                  # `picoclaw status` - system status
│       └── version/                 # `picoclaw version` - version info
│
├── pkg/                             # Core library packages
│   ├── agent/                       # Agent loop, registry, context builder, memory
│   ├── auth/                        # OAuth, PKCE, token store
│   ├── bus/                         # Message bus (pub/sub between channels and agent)
│   ├── channels/                    # Channel implementations (Telegram, Discord, etc.)
│   ├── config/                      # Configuration loading, defaults, migration
│   ├── constants/                   # Shared constants (channel names, etc.)
│   ├── cron/                        # Cron job scheduling service
│   ├── devices/                     # USB device monitoring (Linux)
│   ├── fileutil/                    # Atomic file write utility
│   ├── health/                      # HTTP health check server
│   ├── heartbeat/                   # Periodic heartbeat service
│   ├── logger/                      # Structured logging
│   ├── migrate/                     # Config/workspace migration logic
│   ├── providers/                   # LLM provider implementations
│   │   ├── anthropic/               # Native Anthropic Messages API provider
│   │   ├── openai_compat/           # OpenAI-compatible HTTP provider
│   │   └── protocoltypes/           # Shared protocol types
│   ├── routing/                     # Message routing (agent selection, session keys)
│   ├── session/                     # Conversation session persistence
│   ├── skills/                      # Skill loading, registry, ClawHub integration
│   ├── state/                       # Persistent workspace state (last channel, etc.)
│   ├── tools/                       # Tool implementations (exec, file, web, etc.)
│   ├── utils/                       # HTTP retry, string utils, media handling
│   └── voice/                       # Voice transcription (Groq Whisper)
│
├── workspace/                       # Default workspace template
│   ├── AGENT.md                     # Agent personality/instructions
│   ├── IDENTITY.md                  # Agent identity definition
│   ├── SOUL.md                      # Agent behavioral guidelines
│   ├── USER.md                      # User profile/preferences
│   ├── memory/MEMORY.md             # Long-term memory store
│   └── skills/                      # Built-in skills (github, hardware, etc.)
│
├── config/config.example.json       # Example configuration file
├── docker/                          # Docker build files
├── docs/                            # Documentation
├── Makefile                         # Build system
├── .goreleaser.yaml                 # Release automation
└── go.mod                           # Go module definition
```

---

## 4. System Architecture

### 4.1 High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        PicoClaw Gateway                             │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    Channel Manager                            │   │
│  │  ┌──────────┐ ┌─────────┐ ┌───────┐ ┌────────┐ ┌────────┐  │   │
│  │  │ Telegram  │ │ Discord │ │ Slack │ │ WeChat │ │MaixCam │  │   │
│  │  └────┬─────┘ └────┬────┘ └───┬───┘ └───┬────┘ └───┬────┘  │   │
│  │       │             │          │          │          │         │   │
│  └───────┼─────────────┼──────────┼──────────┼──────────┼────────┘   │
│          │             │          │          │          │             │
│          ▼             ▼          ▼          ▼          ▼             │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                     Message Bus                               │   │
│  │          Inbound Channel ◄──── ────► Outbound Channel         │   │
│  └──────────────────┬──────────────────────┬────────────────────┘   │
│                     │                      ▲                         │
│                     ▼                      │                         │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                     Agent Registry                            │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐              │   │
│  │  │  Agent A    │  │  Agent B    │  │  Agent C    │             │   │
│  │  │ (default)   │  │ (research)  │  │ (hardware)  │             │   │
│  │  └──────┬─────┘  └──────┬─────┘  └──────┬─────┘              │   │
│  │         │               │               │                     │   │
│  │  ┌──────┴───────────────┴───────────────┴──────────────┐     │   │
│  │  │              Route Resolver                          │     │   │
│  │  │   (7-level priority: peer > guild > team > ...)      │     │   │
│  │  └─────────────────────────────────────────────────────┘     │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                     │                                                │
│                     ▼                                                │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                     Agent Loop (per agent)                    │   │
│  │                                                               │   │
│  │  1. Route message → resolve agent + session key               │   │
│  │  2. Load session history + summary                            │   │
│  │  3. Build messages (system prompt + context + history)         │   │
│  │  4. ┌─────────────── LLM Iteration Loop ──────────────────┐  │   │
│  │     │  Call LLM Provider ──► Parse Response                │  │   │
│  │     │       │                     │                        │  │   │
│  │     │       │              Has tool calls?                 │  │   │
│  │     │       │              ├── No ──► Return final answer  │  │   │
│  │     │       │              └── Yes ─► Execute tools ──┐    │  │   │
│  │     │       │                                         │    │  │   │
│  │     │       └─────────── Append results ◄─────────────┘    │  │   │
│  │     │                    Loop again                         │  │   │
│  │     └──────────────────────────────────────────────────────┘  │   │
│  │  5. Save session                                              │   │
│  │  6. Maybe summarize (if context exceeds threshold)            │   │
│  │  7. Publish response to outbound bus                          │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                     │                                                │
│                     ▼                                                │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                   LLM Provider Layer                          │   │
│  │                                                               │   │
│  │  ┌────────────────┐  ┌──────────────────┐  ┌──────────────┐  │   │
│  │  │ Factory Provider│  │Anthropic Provider │  │ Fallback     │  │   │
│  │  │ (model_list     │  │(native Messages   │  │ Chain        │  │   │
│  │  │  routing)       │  │ API, caching)     │  │ (cooldown)   │  │   │
│  │  └────────────────┘  └──────────────────┘  └──────────────┘  │   │
│  │  ┌────────────────┐  ┌──────────────────┐  ┌──────────────┐  │   │
│  │  │ OpenAI-Compat  │  │ Claude CLI       │  │ GitHub       │  │   │
│  │  │ HTTP Provider   │  │ Provider         │  │ Copilot      │  │   │
│  │  └────────────────┘  └──────────────────┘  └──────────────┘  │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ Cron Service  │  │ Heartbeat    │  │ Device       │              │
│  │ (scheduled    │  │ Service      │  │ Service      │              │
│  │  tasks)       │  │ (proactive   │  │ (USB         │              │
│  │               │  │  checks)     │  │  monitoring) │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐                                 │
│  │ Health Server │  │ Voice        │                                 │
│  │ (HTTP /health│  │ Transcriber  │                                 │
│  │  /ready)     │  │ (Groq        │                                 │
│  │              │  │  Whisper)    │                                 │
│  └──────────────┘  └──────────────┘                                 │
└─────────────────────────────────────────────────────────────────────┘
```

### 4.2 Startup Sequence

The `picoclaw gateway` command (`cmd/picoclaw/internal/gateway/helpers.go:gatewayCmd`) orchestrates the startup:

1. **Load configuration** from `~/.picoclaw/config.json` (with env var overrides)
2. **Create LLM provider** via `providers.CreateProvider(cfg)` — resolves model_list, creates FactoryProvider
3. **Create message bus** — buffered channels (capacity 100) for inbound/outbound messages
4. **Create agent loop** — instantiates AgentRegistry, registers tools, creates FallbackChain
5. **Setup cron service** — loads `workspace/cron/jobs.json`, registers CronTool with agents
6. **Setup heartbeat service** — configures periodic HEARTBEAT.md-driven checks
7. **Create channel manager** — initializes enabled channels (Telegram, Discord, etc.)
8. **Attach voice transcriber** — if Groq API key available, enables Whisper transcription
9. **Start all services** — cron, heartbeat, device monitoring, channels, health server, agent loop
10. **Wait for SIGINT** — graceful shutdown on Ctrl+C

---

## 5. Core Subsystems

### 5.1 Configuration System

**Package**: `pkg/config`

**Files**: `config.go`, `defaults.go`, `migration.go`

The configuration system is centralized in a single `Config` struct that is loaded from `~/.picoclaw/config.json`. Every field supports both JSON configuration and environment variable overrides via `env` struct tags (using `caarlos0/env`).

#### Config Loading Pipeline

```
config.json → JSON Unmarshal → Env Override → Auto-migrate legacy providers → Validate → *Config
```

1. `DefaultConfig()` provides sensible defaults for all fields
2. `LoadConfig(path)` reads JSON, unmarshals over defaults, applies env vars
3. **Auto-migration**: If `model_list` is empty but legacy `providers` section exists, it auto-converts to `model_list` format
4. **Validation**: Ensures all `model_list` entries have required `model_name` and `model` fields

#### Key Config Sections

| Section | Purpose |
|---------|---------|
| `agents.defaults` | Default model, workspace, max_tokens, temperature, tool iterations |
| `agents.list` | Named agent definitions (each with own model, workspace, skills) |
| `bindings` | Rules mapping channel/peer/guild to specific agents |
| `session` | Session scoping (per-channel-peer, identity links) |
| `model_list` | Model-centric provider configuration with protocol prefixes |
| `channels` | Per-channel configuration (tokens, webhooks, allow lists) |
| `tools` | Tool configuration (web search, exec deny patterns, skills registries) |
| `heartbeat` | Heartbeat enable/interval |
| `devices` | USB device monitoring |
| `gateway` | Health server host/port |

#### Model Configuration

The `model_list` is the primary way to configure LLM providers. Each entry specifies:

```json
{
  "model_name": "gpt4",           // User-facing alias
  "model": "openai/gpt-5.2",     // protocol/model-identifier
  "api_key": "sk-...",           // Authentication
  "api_base": "https://..."     // API endpoint
}
```

**Protocol prefixes** determine which provider implementation to use:
- `openai/` — OpenAI-compatible HTTP API
- `anthropic/` — Anthropic Messages API (native, with caching)
- `antigravity/` — Google Cloud Code Assist (OAuth)
- `claude-cli/` — Claude Code CLI subprocess
- `codex-cli/` — Codex CLI subprocess
- `github-copilot/` — GitHub Copilot (gRPC/stdio)
- `groq/`, `zhipu/`, `gemini/`, `ollama/`, `deepseek/`, `mistral/`, etc. — OpenAI-compatible

**Load balancing**: Multiple entries with the same `model_name` enable round-robin load balancing via an atomic counter (`rrCounter`).

### 5.2 Message Bus

**Package**: `pkg/bus`

**Files**: `bus.go`, `types.go`

The message bus is the central nervous system of PicoClaw. It decouples channels from the agent loop using two buffered Go channels:

```go
type MessageBus struct {
    inbound  chan InboundMessage   // capacity: 100
    outbound chan OutboundMessage  // capacity: 100
    handlers map[string]MessageHandler
}
```

#### Message Types

**InboundMessage** (channel → agent):
```go
type InboundMessage struct {
    Channel    string            // "telegram", "discord", "system", etc.
    SenderID   string            // User identifier
    ChatID     string            // Chat/conversation identifier
    Content    string            // Message text
    Media      []string          // Media attachments (URLs)
    SessionKey string            // Pre-set session key (for cron/direct)
    Metadata   map[string]string // Routing metadata (peer_kind, guild_id, etc.)
}
```

**OutboundMessage** (agent → channel):
```go
type OutboundMessage struct {
    Channel string  // Target channel name
    ChatID  string  // Target chat identifier
    Content string  // Response text
}
```

#### Flow Pattern

1. Channels call `bus.PublishInbound(msg)` when they receive a user message
2. The agent loop calls `bus.ConsumeInbound(ctx)` (blocking select)
3. After processing, the agent calls `bus.PublishOutbound(msg)`
4. The channel manager's `dispatchOutbound` goroutine calls `bus.SubscribeOutbound(ctx)` and routes to the correct channel's `Send()` method

Internal channels ("cli", "system", "subagent") are silently skipped by the outbound dispatcher.

### 5.3 Agent System

**Package**: `pkg/agent`

**Files**: `loop.go`, `instance.go`, `registry.go`, `context.go`, `memory.go`

#### AgentInstance

Each `AgentInstance` is a fully self-contained agent with:

| Field | Purpose |
|-------|---------|
| `ID` | Unique identifier (normalized to lowercase) |
| `Model` | LLM model identifier |
| `Fallbacks` | Fallback model list for resilience |
| `Workspace` | Filesystem path for this agent's data |
| `MaxIterations` | Maximum tool-call iterations per request (default: 50) |
| `MaxTokens` | Maximum output tokens (default: 32768) |
| `Temperature` | LLM temperature (default: 0.7) |
| `Provider` | LLM provider interface |
| `Sessions` | Session manager (history + summaries) |
| `ContextBuilder` | Builds system prompts from workspace files |
| `Tools` | Tool registry (per-agent tool set) |
| `Candidates` | Fallback candidates (primary + fallback models) |

**Workspace resolution**: Each agent gets its own workspace directory. The default agent uses `~/.picoclaw/workspace`; named agents use `~/.picoclaw/workspace-{id}` unless explicitly configured.

#### AgentRegistry

The `AgentRegistry` manages multiple agent instances:

- If no agents are configured in `agents.list`, an implicit "main" agent is created
- Each agent gets its own tool registry, session manager, and context builder
- The registry wraps a `RouteResolver` for message-to-agent routing

#### AgentLoop

The `AgentLoop` is the core event processing loop:

```
ConsumeInbound → Route → Build Context → LLM Iteration Loop → Save Session → PublishOutbound
```

**LLM Iteration Loop** (`runLLMIteration`):

1. Build tool definitions from the agent's tool registry
2. Call the LLM provider with messages + tools
3. If no tool calls: return the content as the final answer
4. If tool calls present:
   - Normalize tool calls
   - Append assistant message (with tool calls) to conversation
   - Execute each tool via `ToolRegistry.ExecuteWithContext`
   - Append tool results to conversation
   - Loop back to step 2
5. Maximum iterations controlled by `MaxIterations` (default: 50)

**Error Recovery**: If the LLM returns a context window error, the loop performs emergency compression (drops oldest 50% of conversation history) and retries up to 2 times.

**Summarization**: After each response, if the session history exceeds 20 messages or 75% of the estimated context window, a background goroutine summarizes the conversation using the LLM itself. Multi-part summarization splits large histories into batches.

#### ContextBuilder

The `ContextBuilder` assembles the system prompt from workspace files:

```
System Prompt = Identity + Bootstrap Files + Skills Summary + Memory Context
```

- **Identity**: Core agent instructions with workspace paths
- **Bootstrap files**: `AGENTS.md`, `SOUL.md`, `USER.md`, `IDENTITY.md`
- **Skills summary**: XML listing of available skills with paths
- **Memory context**: Long-term `MEMORY.md` + recent 3 days of daily notes

**Caching**: The system prompt is cached and invalidated via mtime checks on source files. This avoids redundant file I/O on every request (fixes issue #607). The cache tracks file existence changes (creation/deletion) and content modifications for both flat files and the recursive skills directory.

**Provider-compatible output**: The system prompt is structured with `SystemParts` (content blocks with `cache_control`) for Anthropic's prompt caching, while maintaining a flat `Content` string fallback for OpenAI-compatible providers.

### 5.4 Provider Layer

**Package**: `pkg/providers`

**Files**: `types.go`, `factory.go`, `factory_provider.go`, `fallback.go`, `cooldown.go`, `error_classifier.go`, `http_provider.go`, plus protocol-specific files

#### LLMProvider Interface

```go
type LLMProvider interface {
    Chat(ctx context.Context, messages []Message, tools []ToolDefinition, model string, options map[string]any) (*LLMResponse, error)
    GetDefaultModel() string
}
```

This is the single abstraction that all provider implementations satisfy. The `options` map carries provider-specific parameters (`max_tokens`, `temperature`, `prompt_cache_key`, etc.).

#### Provider Creation

Two paths exist for creating providers:

1. **Legacy path** (`resolveProviderSelection`): Reads the deprecated `providers` section and `agents.defaults.provider` field
2. **Modern path** (`CreateProviderFromConfig`): Reads `model_list` entries with `protocol/model` format

The `CreateProvider(cfg)` function in `factory.go` orchestrates this:
- First tries to create a `FactoryProvider` from `model_list`
- Falls back to legacy provider resolution if `model_list` is empty

#### FactoryProvider

The `FactoryProvider` is a meta-provider that routes `Chat()` calls to the correct underlying provider based on the model name:

1. Looks up the `ModelConfig` for the given model name (with round-robin for duplicates)
2. Creates or caches the appropriate protocol-specific provider
3. Delegates the `Chat()` call with the resolved model ID (protocol prefix stripped)

#### Provider Implementations

| Provider | Protocol | Implementation |
|----------|----------|----------------|
| OpenAI-compatible HTTP | `openai/`, `groq/`, `zhipu/`, etc. | `http_provider.go` — generic OpenAI Chat Completions API |
| Anthropic native | `anthropic/` | `anthropic/provider.go` — uses `anthropic-sdk-go`, supports prompt caching |
| Antigravity | `antigravity/` | `antigravity_provider.go` — Google Cloud Code Assist with OAuth |
| Claude CLI | `claude-cli/` | `claude_cli_provider.go` — spawns Claude Code CLI as subprocess |
| Codex CLI | `codex-cli/` | `codex_cli_provider.go` — spawns Codex CLI as subprocess |
| GitHub Copilot | `github-copilot/` | `github_copilot_provider.go` — uses Copilot SDK (gRPC/stdio) |
| Claude Auth | N/A (legacy) | `claude_provider.go` — Anthropic with OAuth token refresh |
| Codex Auth | N/A (legacy) | `codex_provider.go` — OpenAI with OAuth token refresh |

#### Fallback Chain

The `FallbackChain` provides resilience when primary models fail:

```
Primary Model → (fail) → Fallback 1 → (fail) → Fallback 2 → (fail) → Error
```

Behavior:
- **Cooldown tracking**: Failed providers enter cooldown to avoid repeated failures
- **Error classification**: Errors are classified as `auth`, `rate_limit`, `billing`, `timeout`, `format`, `overloaded`, or `unknown`
- **Retriability**: Format errors (bad request structure) are non-retriable; all others trigger fallback
- **Context cancellation**: User abort immediately stops the chain

### 5.5 Channel System

**Package**: `pkg/channels`

**Files**: `base.go`, `manager.go`, plus per-channel files (`telegram.go`, `discord.go`, etc.)

#### Channel Interface

```go
type Channel interface {
    Name() string
    Start(ctx context.Context) error
    Stop(ctx context.Context) error
    Send(ctx context.Context, msg bus.OutboundMessage) error
    IsRunning() bool
    IsAllowed(senderID string) bool
}
```

#### BaseChannel

All channels embed `BaseChannel`, which provides:
- **Allow-list enforcement**: Each channel has an `allow_from` list; empty means "allow all"
- **Sender ID matching**: Supports compound IDs (`id|username`), with/without `@` prefix
- **Message publishing**: `HandleMessage()` constructs an `InboundMessage` and publishes to the bus

#### Supported Channels

| Channel | Protocol | Notes |
|---------|----------|-------|
| Telegram | Long polling via `telego` | Voice transcription support |
| Discord | WebSocket via `discordgo` | Mention-only mode, voice support |
| Slack | Socket Mode via `slack-go` | App token + bot token, voice support |
| WhatsApp | WebSocket bridge | Connects to external bridge service |
| Feishu (Lark) | SDK via `oapi-sdk-go` | Supports 32-bit and 64-bit builds |
| DingTalk | Stream SDK | Stream-based connection |
| QQ | Bot API via `botgo` | QQ official bot platform |
| LINE | Webhook HTTP server | Runs local HTTP server for webhook |
| OneBot | WebSocket | Supports QQ/WeChat via OneBot protocol |
| WeCom Bot | Webhook HTTP server | Enterprise WeChat group bots |
| WeCom App | Webhook HTTP server | Enterprise WeChat custom apps |
| MaixCam | HTTP server | Sipeed MaixCam hardware integration |

#### Channel Manager

The `Manager` coordinates all channels:
- `initChannels()`: Creates channel instances based on config (only if `enabled: true` and required fields present)
- `StartAll()`: Starts all channels + launches `dispatchOutbound` goroutine
- `dispatchOutbound()`: Infinite loop consuming from outbound bus, routing to correct channel

### 5.6 Tool System

**Package**: `pkg/tools`

**Files**: `base.go`, `registry.go`, `result.go`, plus per-tool files

#### Tool Interface

```go
type Tool interface {
    Name() string
    Description() string
    Parameters() map[string]any
    Execute(ctx context.Context, args map[string]any) *ToolResult
}
```

Optional interfaces:
- `ContextualTool`: Receives current channel/chatID context
- `AsyncTool`: Supports async execution with completion callbacks

#### ToolResult

```go
type ToolResult struct {
    ForLLM  string  // Content returned to the LLM
    ForUser string  // Content sent directly to the user
    IsError bool    // Whether this is an error result
    Silent  bool    // Suppress user-facing output
    Async   bool    // Tool started async work
    Err     error   // Underlying error
}
```

#### ToolRegistry

The `ToolRegistry` is a thread-safe map of tool name → Tool. Key design choice: tool names are sorted alphabetically when generating definitions, ensuring **deterministic ordering for KV cache stability** — non-deterministic map iteration would invalidate LLM prefix caches.

#### Built-in Tools

**Filesystem tools** (workspace-scoped):
| Tool | Description |
|------|-------------|
| `read_file` | Read file contents (with workspace restriction) |
| `write_file` | Write/overwrite files |
| `edit_file` | Patch files with search-and-replace |
| `append_file` | Append content to files |
| `list_dir` | List directory contents |

**Execution tools**:
| Tool | Description |
|------|-------------|
| `exec` | Execute shell commands with deny-pattern safety |
| `cron` | Schedule/manage recurring tasks |
| `spawn` | Spawn sub-agents for parallel/async work |

**Communication tools**:
| Tool | Description |
|------|-------------|
| `message` | Send messages to specific channels/chats |
| `web_search` | Search the web (Brave, DuckDuckGo, Perplexity, Tavily) |
| `web_fetch` | Fetch and extract content from URLs |

**Hardware tools** (Linux only):
| Tool | Description |
|------|-------------|
| `i2c` | I2C bus communication (read/write registers) |
| `spi` | SPI bus communication |

**Skill tools**:
| Tool | Description |
|------|-------------|
| `find_skills` | Search ClawHub registry for skills |
| `install_skill` | Download and install skills from ClawHub |

#### Exec Tool Security

The `ExecTool` implements a deny-pattern system with ~30 default regex patterns blocking:
- Destructive commands (`rm -rf`, `format`, `dd if=`)
- Privilege escalation (`sudo`, `chmod`, `chown`)
- Fork bombs, command injection (`$(...)`, backticks, pipe to sh/bash)
- Package management (`apt install`, `npm install -g`, `pip install --user`)
- Network piping (`curl | bash`, `wget | bash`)

Custom deny patterns can be added via config. The entire deny-pattern system can be toggled via `tools.exec.enable_deny_patterns`.

### 5.7 Skills System

**Package**: `pkg/skills`

**Files**: `loader.go`, `registry.go`, `clawhub_registry.go`, `search_cache.go`

Skills are markdown-based capability extensions loaded from the filesystem.

#### Skill Structure

Each skill is a directory containing a `SKILL.md` file with optional YAML frontmatter:

```markdown
---
name: github
description: GitHub operations and automation
---

# GitHub Skill

Instructions for using GitHub...
```

#### Skill Loading Priority

Skills are loaded from three locations with priority ordering (first match wins):

1. **Workspace skills**: `~/.picoclaw/workspace/skills/`
2. **Global skills**: `~/.picoclaw/skills/`
3. **Built-in skills**: `./skills/` (relative to binary)

#### ClawHub Registry

PicoClaw integrates with [ClawHub](https://clawhub.ai), an online skill registry:
- `find_skills` tool: Searches ClawHub with caching (max 50 entries, 300s TTL)
- `install_skill` tool: Downloads, validates, and extracts skill zip archives to the workspace
- Concurrency-limited searches (default: 2 concurrent)

### 5.8 Session Management

**Package**: `pkg/session`

**File**: `manager.go`

#### Session Structure

```go
type Session struct {
    Key      string              // Session identifier
    Messages []providers.Message // Conversation history
    Summary  string              // Compressed history summary
    Created  time.Time
    Updated  time.Time
}
```

#### Persistence

Sessions are stored as JSON files in `workspace/sessions/`:
- Filename: session key with `:` replaced by `_` (Windows compatibility)
- Atomic writes: temp file → fsync → rename
- Loaded at startup from existing JSON files

#### Session Operations

| Operation | Description |
|-----------|-------------|
| `AddMessage` | Append simple role/content message |
| `AddFullMessage` | Append message with tool calls and tool call IDs |
| `GetHistory` | Return copy of message history |
| `SetHistory` | Replace message history (deep copy) |
| `GetSummary` / `SetSummary` | Read/write conversation summary |
| `TruncateHistory` | Keep only the last N messages |
| `Save` | Persist session to disk atomically |

### 5.9 Routing System

**Package**: `pkg/routing`

**Files**: `route.go`, `agent_id.go`, `session_key.go`

The routing system determines which agent handles a message and constructs session keys.

#### 7-Level Priority Cascade

When a message arrives, the `RouteResolver` evaluates bindings in this priority order:

1. **Peer binding** — Direct match on `peer.kind` + `peer.id` (e.g., specific user in specific channel)
2. **Parent peer binding** — Match on reply-to/parent peer
3. **Guild binding** — Match on Discord guild ID
4. **Team binding** — Match on Slack team ID
5. **Account binding** — Match on channel account (non-wildcard)
6. **Channel wildcard** — Match on channel with `account_id: "*"`
7. **Default agent** — Falls through to the default agent

#### Session Key Construction

Session keys uniquely identify a conversation context:

```
agent:{agent_id}:{channel}:{peer_kind}:{peer_id}
```

The `DMScope` config controls session isolation:
- `per-channel-peer` (default): Each channel+user pair gets its own session
- `main`: All conversations share one session per agent

**Identity links** allow cross-channel session unification (e.g., same user on Telegram and Discord shares context).

### 5.10 Memory System

**Package**: `pkg/agent` (file: `memory.go`)

PicoClaw has a two-tier memory system:

#### Long-term Memory

- File: `workspace/memory/MEMORY.md`
- The agent is instructed to update this file when something seems memorable
- Loaded into the system prompt on every request

#### Daily Notes

- Files: `workspace/memory/YYYYMM/YYYYMMDD.md`
- Organized by month directory, named by date
- The 3 most recent days are loaded into the system prompt
- Appends include automatic date headers for new days

### 5.11 Cron Service

**Package**: `pkg/cron`

**File**: `service.go`

The cron service provides scheduled task execution.

#### Job Structure

```go
type CronJob struct {
    ID             string       // Crypto-random hex ID
    Name           string
    Enabled        bool
    Schedule       CronSchedule // "at", "every", or "cron" expression
    Payload        CronPayload  // Message + delivery config
    State          CronJobState // Next/last run times, status
    DeleteAfterRun bool         // Auto-delete one-shot tasks
}
```

#### Schedule Types

| Kind | Description | Example |
|------|-------------|---------|
| `at` | One-time execution at specific timestamp | Fire-and-forget reminders |
| `every` | Repeating interval in milliseconds | Periodic checks |
| `cron` | Standard cron expression (via `gronx`) | `"0 9 * * *"` (daily at 9am) |

#### Execution Flow

1. `CronService.runLoop` ticks every 1 second
2. `checkJobs` identifies due jobs (current time >= nextRunAtMS)
3. Jobs are executed outside the lock to prevent blocking
4. After execution, next run time is recomputed
5. One-shot (`at`) jobs are auto-deleted or disabled after execution

### 5.12 Heartbeat Service

**Package**: `pkg/heartbeat`

**File**: `service.go`

The heartbeat service enables proactive AI behavior. At configurable intervals (minimum 5 minutes, default 30 minutes):

1. Reads `workspace/HEARTBEAT.md` for task definitions
2. Constructs a prompt instructing the agent to review tasks
3. Calls the agent's `ProcessHeartbeat` (no session history — each beat is independent)
4. If the agent responds with "HEARTBEAT_OK", the result is silent
5. Otherwise, the response is sent to the **last active user channel** (tracked by the state manager)

A default `HEARTBEAT.md` template is auto-created on first run.

### 5.13 Device Service

**Package**: `pkg/devices`

**Files**: `service.go`, `source.go`, `sources/usb_linux.go`, `sources/usb_stub.go`

Linux-only USB device monitoring:
- Watches `/dev/bus/usb` for device connect/disconnect events
- Publishes device events to the message bus
- Stub implementation for non-Linux platforms (no-op)

### 5.14 State Management

**Package**: `pkg/state`

**File**: `state.go`

Persistent workspace state with atomic saves:

```go
type State struct {
    LastChannel string    // "telegram:123456"
    LastChatID  string
    Timestamp   time.Time
}
```

Stored at `workspace/state/state.json`. Used by the heartbeat service to know where to send proactive messages. Includes automatic migration from legacy `workspace/state.json` location.

---

## 6. Data Flow

### 6.1 Inbound Message Processing

```
User sends message on Telegram
  │
  ▼
TelegramChannel.HandleMessage()
  │ Checks allow_from list
  │ Constructs InboundMessage with metadata (peer_kind, sender_id, etc.)
  │
  ▼
MessageBus.PublishInbound()
  │ Buffered channel (capacity 100)
  │
  ▼
AgentLoop.Run() → bus.ConsumeInbound()
  │
  ▼
AgentLoop.processMessage()
  │ 1. Check for slash commands (/show, /list, /switch)
  │ 2. Route message via AgentRegistry.ResolveRoute()
  │    - Evaluates 7-level binding cascade
  │    - Returns AgentID + SessionKey
  │ 3. Record last channel for heartbeat
  │
  ▼
AgentLoop.runAgentLoop()
  │ 1. Update tool contexts (channel, chatID)
  │ 2. Load session history + summary
  │ 3. Build messages via ContextBuilder.BuildMessages()
  │    - Cached system prompt (identity + bootstrap + skills + memory)
  │    - Dynamic context (time, runtime, session info)
  │    - Optional summary prefix
  │    - Sanitized history
  │    - Current user message
  │ 4. Save user message to session
  │
  ▼
AgentLoop.runLLMIteration()
  │ Loop (max iterations):
  │   1. Build provider tool definitions
  │   2. Call LLM (with fallback chain if configured)
  │   3. On context error: force compression + retry
  │   4. If no tool calls: break with final content
  │   5. If tool calls:
  │      a. Normalize tool calls
  │      b. Execute each tool
  │      c. Append results to messages
  │      d. Continue loop
  │
  ▼
AgentLoop.runAgentLoop() (continued)
  │ 5. Handle empty response (default message)
  │ 6. Save assistant message to session
  │ 7. Maybe trigger summarization (async goroutine)
  │
  ▼
AgentLoop.Run() (continued)
  │ Check if message tool already sent response
  │ If not: PublishOutbound()
  │
  ▼
ChannelManager.dispatchOutbound()
  │ Matches channel name → Channel instance
  │
  ▼
TelegramChannel.Send()
  │ Sends response to user
```

### 6.2 Cron Job Execution

```
CronService.checkJobs() (every 1 second)
  │ Job is due (nextRunAtMS <= now)
  │
  ▼
CronTool.ExecuteJob()
  │ 1. Build prompt from job payload
  │ 2. Call AgentLoop.ProcessDirectWithChannel()
  │
  ▼
Normal agent processing pipeline
  │ Uses "cron:{job_name}" session key
  │ Result delivered via job's configured channel
```

### 6.3 Heartbeat Execution

```
HeartbeatService.executeHeartbeat() (every N minutes)
  │
  ▼
Read HEARTBEAT.md from workspace
  │ Build prompt with current time
  │
  ▼
AgentLoop.ProcessHeartbeat()
  │ No session history (independent execution)
  │ Uses "heartbeat" session key
  │
  ▼
If response != "HEARTBEAT_OK":
  │ Send to last active channel
```

---

## 7. Configuration Reference

### 7.1 Minimal Configuration

```json
{
  "agents": {
    "defaults": {
      "model_name": "gpt4"
    }
  },
  "model_list": [
    {
      "model_name": "gpt4",
      "model": "openai/gpt-5.2",
      "api_key": "sk-your-key"
    }
  ],
  "channels": {
    "telegram": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN",
      "allow_from": ["YOUR_USER_ID"]
    }
  }
}
```

### 7.2 Multi-Agent Configuration

```json
{
  "agents": {
    "defaults": {
      "workspace": "~/.picoclaw/workspace",
      "model_name": "gpt4",
      "max_tokens": 8192,
      "temperature": 0.7,
      "max_tool_iterations": 20
    },
    "list": [
      {
        "id": "main",
        "default": true,
        "name": "General Assistant",
        "model": { "primary": "gpt4", "fallbacks": ["deepseek-chat"] }
      },
      {
        "id": "researcher",
        "name": "Research Agent",
        "workspace": "~/.picoclaw/workspace-research",
        "model": { "primary": "claude-sonnet-4.6" },
        "skills": ["github", "summarize"]
      }
    ]
  },
  "bindings": [
    {
      "agent_id": "researcher",
      "match": {
        "channel": "discord",
        "peer": { "kind": "channel", "id": "research-channel-id" }
      }
    }
  ]
}
```

### 7.3 Load-Balanced Configuration

```json
{
  "model_list": [
    {
      "model_name": "gpt4",
      "model": "openai/gpt-5.2",
      "api_key": "sk-key-1",
      "api_base": "https://api1.example.com/v1"
    },
    {
      "model_name": "gpt4",
      "model": "openai/gpt-5.2",
      "api_key": "sk-key-2",
      "api_base": "https://api2.example.com/v1"
    }
  ]
}
```

Duplicate `model_name` entries are round-robin load balanced automatically.

### 7.4 Environment Variables

Every config field has a corresponding environment variable:

```bash
# Agent defaults
PICOCLAW_AGENTS_DEFAULTS_MODEL_NAME=gpt4
PICOCLAW_AGENTS_DEFAULTS_MAX_TOKENS=8192

# Channels
PICOCLAW_CHANNELS_TELEGRAM_ENABLED=true
PICOCLAW_CHANNELS_TELEGRAM_TOKEN=123456:ABC...

# Tools
PICOCLAW_TOOLS_WEB_BRAVE_API_KEY=BSA...
PICOCLAW_TOOLS_EXEC_ENABLE_DENY_PATTERNS=true

# Gateway
PICOCLAW_GATEWAY_HOST=0.0.0.0
PICOCLAW_GATEWAY_PORT=18790
```

---

## 8. Build System

### 8.1 Makefile Targets

| Target | Description |
|--------|-------------|
| `make build` | Build for current platform |
| `make build-all` | Cross-compile for all supported platforms |
| `make install` | Install to `~/.local/bin` (atomic update) |
| `make test` | Run all Go tests |
| `make lint` | Run golangci-lint |
| `make clean` | Remove build artifacts |

### 8.2 Build Configuration

```makefile
GO = CGO_ENABLED=0 go
GOFLAGS = -v -tags stdjson
LDFLAGS = -ldflags "-X ... -s -w"  # Version injection + strip symbols
```

- **CGO disabled**: Produces fully static binaries
- **stdjson tag**: Uses standard library JSON (no CGO-dependent alternatives)
- **Symbol stripping**: `-s -w` reduces binary size

### 8.3 Supported Platforms

| OS | Architecture | Binary Name |
|----|-------------|-------------|
| Linux | amd64 | `picoclaw-linux-amd64` |
| Linux | arm64 | `picoclaw-linux-arm64` |
| Linux | riscv64 | `picoclaw-linux-riscv64` |
| Linux | loong64 | `picoclaw-linux-loong64` |
| Linux | armv7 | `picoclaw-linux-armv7` |
| macOS | arm64 | `picoclaw-darwin-arm64` |
| Windows | amd64 | `picoclaw-windows-amd64.exe` |

### 8.4 Release Process

Releases are automated via GoReleaser (`.goreleaser.yaml`) and GitHub Actions:
- `build.yml`: CI build on push
- `pr.yml`: PR validation
- `release.yml`: Tag-triggered releases
- `docker-build.yml`: Docker image builds

---

## 9. Deployment

### 9.1 Bare Metal / Embedded

```bash
# Build
make build

# Install
make install

# Configure
mkdir -p ~/.picoclaw
cp config/config.example.json ~/.picoclaw/config.json
# Edit config.json with your API keys and channels

# Run
picoclaw gateway
```

### 9.2 Docker

```bash
cd docker
docker-compose up -d
```

The Docker setup uses:
- `Dockerfile`: Standard build
- `Dockerfile.goreleaser`: Optimized release build
- `entrypoint.sh`: Configuration from environment variables
- `docker-compose.yml`: Service definition

### 9.3 Systemd Service

For production deployments on Linux:

```ini
[Unit]
Description=PicoClaw AI Assistant
After=network.target

[Service]
ExecStart=/home/user/.local/bin/picoclaw gateway
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### 9.4 Health Monitoring

The gateway exposes HTTP endpoints at `{host}:{port}`:
- `GET /health` — Liveness probe
- `GET /ready` — Readiness probe

Default: `http://127.0.0.1:18790/health`

---

## 10. Security Considerations

### 10.1 API Key Management

- Config files use `0o600` permissions (owner read/write only)
- Environment variables override JSON config for sensitive values
- The `providers` section is omitted from serialized config when empty

### 10.2 Channel Access Control

Every channel supports an `allow_from` list:
- Empty list = allow all (open access)
- Non-empty list = whitelist-only (recommended for production)
- Supports numeric IDs, usernames, and compound `id|username` formats

### 10.3 Command Execution Safety

The `ExecTool` implements defense-in-depth:
1. **Workspace restriction**: Commands can be restricted to the workspace directory
2. **Deny patterns**: ~30 regex patterns block destructive/dangerous commands
3. **Custom patterns**: Additional deny patterns configurable via JSON
4. **Toggleable**: Entire deny system can be enabled/disabled

### 10.4 File System Safety

- **Workspace restriction**: File tools enforce workspace boundaries when `restrict_to_workspace: true`
- **Atomic writes**: All state/session/config writes use temp-file + fsync + rename
- **Path traversal prevention**: Session keys are sanitized (no `..`, `/`, `\`, device names)

### 10.5 Authentication

The `pkg/auth` package provides:
- **OAuth 2.0 + PKCE**: For Anthropic and OpenAI authentication
- **Token store**: Encrypted credential storage at `~/.picoclaw/auth/`
- **Token refresh**: Automatic refresh for expiring OAuth tokens

---

*This document describes the architecture of PicoClaw as of the current codebase. For the latest changes, refer to the source code and CHANGELOG.*
