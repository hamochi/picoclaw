# PicoClaw Security Audit & Architecture Breakdown

**Date:** 2026-02-27
**Scope:** Full codebase review — 227 Go source files
**Focus:** Calling-home / data exfiltration, secret handling, injection vulnerabilities, architecture

---

## Architecture Overview

PicoClaw is an ultra-lightweight AI agent written in Go, designed to run on minimal hardware ($10 devices, <10 MB RAM). It bridges multiple messaging platforms to LLM providers, giving users a personal AI assistant accessible from Telegram, Discord, Slack, WeChat, and more.

### Component Map

```
┌──────────────────────────────────────────────────────────┐
│                     cmd/picoclaw/main.go                 │
│                     (CLI entry point)                    │
└────────────────────────┬─────────────────────────────────┘
                         │
          ┌──────────────┼──────────────────┐
          ▼              ▼                  ▼
   ┌─────────────┐ ┌──────────┐    ┌──────────────┐
   │  Config      │ │  Auth    │    │  Gateway     │
   │  pkg/config/ │ │  pkg/auth│    │  (HTTP API)  │
   └──────┬──────┘ └──────────┘    └──────────────┘
          │
          ▼
   ┌─────────────────────────────────────────────┐
   │              Agent Loop (pkg/agent/)         │
   │  ┌─────────────┐  ┌───────────────────┐     │
   │  │ Registry    │  │ Context Builder   │     │
   │  │ (agents)    │  │ (system prompt +  │     │
   │  │             │  │  skills + memory) │     │
   │  └──────┬──────┘  └───────────────────┘     │
   │         │                                    │
   │         ▼                                    │
   │  ┌─────────────┐  ┌───────────────────┐     │
   │  │ Session Mgr │  │ LLM Providers     │     │
   │  │ (history,   │  │ (OpenAI, Claude,  │     │
   │  │  summary)   │  │  Gemini, etc.)    │     │
   │  └─────────────┘  └───────────────────┘     │
   └─────────────────────┬───────────────────────┘
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
   ┌────────────┐ ┌──────────┐  ┌────────────────┐
   │ Tools      │ │ Channels │  │ Services       │
   │ (exec,     │ │ (Telegram│  │ (heartbeat,    │
   │  file I/O, │ │  Discord,│  │  cron, health, │
   │  web, i2c, │ │  Slack,  │  │  skills)       │
   │  spi, etc) │ │  etc.)   │  │                │
   └────────────┘ └──────────┘  └────────────────┘
```

### Key Components

| Component | Path | Role |
|---|---|---|
| **Entry Point** | `cmd/picoclaw/main.go` | CLI with subcommands (gateway, auth, skills, cron, etc.) |
| **Config** | `pkg/config/` | JSON config + env var overrides. Supports 18+ LLM providers |
| **Agent Loop** | `pkg/agent/loop.go` | Core message→LLM→tool loop. Handles routing, sessions, summarization |
| **Agent Registry** | `pkg/agent/registry.go` | Multi-agent support with binding rules (channel→agent routing) |
| **Providers** | `pkg/providers/` | LLM adapters: OpenAI-compat, Anthropic, Antigravity (Google), Claude CLI, Codex CLI, GitHub Copilot |
| **Tools** | `pkg/tools/` | AI-callable tools: exec, read/write/edit files, web search/fetch, I2C, SPI, spawn, message |
| **Channels** | `pkg/channels/` | 12 messaging platforms: Telegram, Discord, Slack, WhatsApp, Feishu, DingTalk, QQ, LINE, OneBot, WeCom, WeComApp, MaixCam |
| **Skills** | `pkg/skills/` | Plugin system: discovery via ClawHub registry, GitHub install, local loading |
| **Session** | `pkg/session/` | Conversation history persistence with auto-summarization |
| **Bus** | `pkg/bus/` | Internal pub/sub for inbound/outbound message routing |
| **Heartbeat** | `pkg/heartbeat/` | Periodic task runner driven by HEARTBEAT.md |
| **Auth** | `pkg/auth/` | OAuth2 + PKCE for OpenAI, Google Antigravity. Token storage |
| **Health** | `pkg/health/` | HTTP health/readiness endpoints |

### Data Flow

1. **Inbound**: Channel receives message → publishes to `bus.InboundMessage`
2. **Routing**: Agent loop consumes message → resolves agent via binding rules + session routing
3. **LLM Call**: Agent builds context (system prompt + history + summary + skills) → calls LLM provider
4. **Tool Execution**: LLM requests tool calls → agent executes tools → feeds results back to LLM
5. **Response**: Final LLM text → published to `bus.OutboundMessage` → delivered to channel

---

## Security Findings

### CRITICAL Issues

#### 1. Embedded Google OAuth Client Secret in Source Code
**File:** `pkg/auth/oauth.go:47-50`
**Severity:** CRITICAL

```go
clientID := decodeBase64("MTA3MTAwNjA2MDU5MS10bWhzc2luMmgyMWxjcmUyMzV2dG9sb2poNGc0MDNlcC5hcHBzLmdvb2dsZXVzZXJjb250ZW50LmNvbQ==")
clientSecret := decodeBase64("R09DU1BYLUs1OEZXUjQ4NkxkTEoxbUxCOHNYQzR6NnFEQWY=")
```

The Google OAuth client ID and client secret are base64-encoded (not encrypted) and embedded directly in the source. Anyone can decode these trivially. While this pattern is common in open-source CLI tools (and Google's OAuth for "installed apps" considers client secrets non-confidential), it still enables:
- Impersonation of PicoClaw in OAuth flows
- Potential abuse of the associated Google Cloud project quotas

**Note:** The comment says "same client credentials used by OpenCode antigravity plugin," suggesting this is a shared/borrowed credential, which amplifies the risk.

#### 2. Plaintext Credential Storage
**File:** `pkg/auth/store.go:41-75`
**Severity:** HIGH

Auth credentials (access tokens, refresh tokens) are stored in `~/.picoclaw/auth.json` as **plaintext JSON** with only `0600` file permissions. While the file permissions are correct, there is:
- No encryption at rest
- No OS keychain integration (macOS Keychain, Linux Secret Service, Windows Credential Manager)
- Any process running as the same user can read all tokens

#### 3. Config File Contains API Keys in Plaintext
**File:** `pkg/config/config.go`
**Severity:** HIGH

The config file stores all API keys (OpenAI, Anthropic, Telegram bot token, Discord token, Feishu app secret, DingTalk client secret, QQ app secret, WeChat corp secret, Slack tokens, LINE channel secret, OneBot access token, etc.) as plaintext JSON. The file is saved with `0600` permissions, but:
- All channel secrets and LLM API keys are in one file
- No support for external secret management (Vault, env-only, etc.)
- Backup/copy of config.json exposes everything

#### 4. Secrets Logged in WeChat App Error Handlers
**File:** `pkg/channels/wecom_app.go:283-307`
**Severity:** CRITICAL

```go
logger.WarnCF("wecom_app", "Signature verification failed", map[string]any{
    "token":         c.config.Token,           // SECRET LOGGED
    ...
})
logger.DebugCF("wecom_app", "Attempting to decrypt echostr", map[string]any{
    "encoding_aes_key": c.config.EncodingAESKey, // SECRET LOGGED
    ...
})
```

The WeCom App verification token and AES encryption key are logged verbatim in warning/debug messages. These secrets appear in log files readable by anyone with access to the system.

---

### HIGH Issues

#### 4. Shell Command Execution — Deny-Pattern Bypass
**File:** `pkg/tools/shell.go:27-70, 258-312`
**Severity:** HIGH

The shell tool uses regex-based deny patterns to block dangerous commands. This approach is fundamentally bypassable:
- **Encoding bypass**: `\x72\x6d` for `rm`, Unicode variants
- **Path bypass**: `/usr/bin/rm` or `$(which rm)` — wait, `$()` is blocked, but `/usr/bin/rm -rf /` is NOT blocked
- **Alias/script bypass**: A script in the workspace named `cleanup.sh` containing `rm -rf /` would bypass all patterns
- **Variable bypass**: While `${}` and `$()` are blocked, `env` variable manipulation through other means is possible
- **Encoding bypass**: `base64 -d <<< "cm0gLXJmIC8=" | sh` — `<<` heredoc IS blocked, but other encoding methods exist

The `restrictToWorkspace` check uses string-based path matching on the command text, which is easy to evade with symlinks, environment variables, or indirect references.

**Positive**: The deny list is configurable and can be disabled/extended. The tool does have a timeout (60s default).

#### 5. No SSRF Protection on Web Fetch Tool
**File:** `pkg/tools/web.go:558-664`
**Severity:** HIGH

The `web_fetch` tool only validates that the URL scheme is `http` or `https`. It does **not** block:
- Internal network requests (`http://169.254.169.254/` — cloud metadata)
- Localhost requests (`http://localhost:18790/` — the gateway itself)
- Private network ranges (`http://10.0.0.1/`, `http://192.168.1.1/`)

An LLM being prompted to fetch internal URLs could expose cloud credentials, internal services, or create request loops.

#### 6. Skill Installation from Arbitrary GitHub Repos
**File:** `pkg/skills/installer.go:35-77`
**Severity:** HIGH

`InstallFromGitHub` takes a `repo` string and fetches `SKILL.md` from it. The repo path is used directly with `filepath.Base()` to create the skill directory, but:
- No verification of skill content integrity (no signatures, no checksums)
- Skills are markdown files that become part of the LLM system prompt — a **prompt injection** vector
- Any GitHub repo can be installed as a skill
- While ClawHub has moderation (`IsMalwareBlocked`, `IsSuspicious` flags), GitHub direct installs bypass this entirely

---

### MEDIUM Issues

#### 7. Hardcoded Fallback Project ID
**File:** `pkg/providers/antigravity_provider.go:605`
**Severity:** MEDIUM

```go
projectID = "rising-fact-p41fc" // Default fallback (same as OpenCode)
```

A hardcoded Google Cloud project ID is used as fallback. This could lead to:
- Unintended billing to someone else's project
- Shared quota exhaustion across all PicoClaw users

#### 8. Weak Random Number Generation
**File:** `pkg/providers/antigravity_provider.go:758-764`
**Severity:** MEDIUM

```go
func randomString(n int) string {
    const letters = "abcdefghijklmnopqrstuvwxyz0123456789"
    b := make([]byte, n)
    for i := range b {
        b[i] = letters[rand.Intn(len(letters))]
    }
    return string(b)
}
```

Uses `math/rand` instead of `crypto/rand` for generating request IDs. While these IDs aren't security-critical, using predictable randomness is a bad pattern.

#### 9. Health Server Has No Authentication
**File:** `pkg/health/server.go`
**Severity:** MEDIUM

The health/readiness endpoints expose uptime and component check status without any authentication. If bound to `0.0.0.0`, this is network-accessible. The data is low-sensitivity but could aid reconnaissance.

#### 10. MaixCam Default Binds to 0.0.0.0
**File:** `pkg/config/defaults.go:55`
**Severity:** MEDIUM

```go
MaixCam: MaixCamConfig{
    Host: "0.0.0.0",
    Port: 18790,
}
```

The MaixCam channel and several webhook endpoints (WeCom, LINE) default to binding on all interfaces, which could expose them to the network.

#### 11. JWT Claims Extracted Without Signature Verification
**File:** `pkg/auth/oauth.go:523-548`
**Severity:** MEDIUM

`parseJWTClaims` decodes the JWT payload without verifying the signature. This is used to extract account IDs. While the tokens come from a trusted OAuth flow, any man-in-the-middle could inject claims.

---

### LOW Issues

#### 12. Error Messages May Leak Sensitive Data
**File:** `pkg/providers/antigravity_provider.go:124-128`

Error responses from API calls are logged with full response bodies, which could contain tokens or sensitive error context.

#### 13. Brave API Error Body Printed to Stdout
**File:** `pkg/tools/web.go:118`

```go
fmt.Printf("Brave API Error Body: %s\n", string(body))
```

Raw API error responses are printed to stdout, which could include API keys in error messages from misconfigured proxies.

#### 14. OpenAI Client ID Hardcoded
**File:** `pkg/auth/oauth.go:34-40`

The OpenAI OAuth client ID is hardcoded. This is standard practice for public OAuth clients but worth noting.

---

## What The Code Does NOT Do (Positive Findings)

### No Hidden Telemetry / Call-Home
After thorough review, **PicoClaw does NOT phone home**:
- No analytics, crash reporting, or usage tracking code
- No hardcoded exfiltration endpoints
- The heartbeat service is **local-only** — it reads `HEARTBEAT.md` from the workspace and sends scheduled prompts to the LLM, then delivers responses to the user's last active channel. It does NOT send data to PicoClaw's servers.
- The health server only exposes `/health` and `/ready` with basic status info
- All outbound HTTP connections are user-configured (LLM API endpoints, search APIs, channel APIs)

### Well-Implemented Security Measures

1. **Zip Slip Protection** (`pkg/utils/zip.go`): Defense-in-depth path traversal checks + symlink rejection + file size limits
2. **Sandbox Filesystem** (`pkg/tools/filesystem.go`): Uses Go 1.21+ `os.Root` for strict workspace confinement with symlink resolution
3. **Atomic File Writes** (`pkg/fileutil/`): All config/credential/state writes use atomic rename with fsync — good for flash storage reliability
4. **Shell Deny Patterns** (`pkg/tools/shell.go`): While bypassable, the defaults block a wide range of dangerous patterns and the feature is configurable
5. **Auth File Permissions** (`pkg/auth/store.go`): Credentials saved with `0600` permissions
6. **Config File Permissions** (`pkg/config/config.go`): Config saved with `0600` permissions
7. **Download Size Limits** (`pkg/utils/download.go`): Downloads are size-limited and streamed to temp files
8. **Response Size Limits** (`pkg/skills/clawhub_registry.go`): API responses are read with `io.LimitReader`
9. **Tool Iteration Limits** (`pkg/config/defaults.go`): Default max 50 tool iterations prevents infinite loops
10. **Workspace Restriction** (`pkg/config/defaults.go`): `restrict_to_workspace: true` by default
11. **Channel Allow Lists**: Every channel supports `allow_from` to restrict which users can interact
12. **Subagent Allowlists** (`pkg/tools/spawn.go`): Spawn tool checks agent allowlist before delegating

---

## Summary

| Category | Finding Count | Worst Severity |
|---|---|---|
| Calling Home / Telemetry | **0 issues** | N/A — Clean |
| Secret Handling | 4 issues | CRITICAL |
| Injection / Bypass | 2 issues | HIGH |
| Network Safety (SSRF) | 1 issue | HIGH |
| Supply Chain (Skills) | 1 issue | HIGH |
| Auth / Crypto | 3 issues | MEDIUM |
| Info Disclosure | 2 issues | LOW |

**Bottom Line:** PicoClaw does **not** phone home or exfiltrate data. The main security concerns are around **plaintext secret storage**, **shell command safety bypass potential**, **SSRF on web_fetch**, and **unsigned skill installation**. These are typical for an early-stage open-source project, and the README itself warns that "PicoClaw is in early development and may have unresolved network security issues."
