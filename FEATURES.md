# OpenCode Antigravity Auth - Complete Feature Documentation

**Version:** 1.4.6  
**Last Updated:** February 2026

This document provides a comprehensive overview of **every feature** in the `opencode-antigravity-auth` plugin, including orchestration mechanisms, fallback systems, supported models, and account management.

---

## Table of Contents

1. [Core Features](#core-features)
2. [Authentication & Account Management](#authentication--account-management)
3. [Model Support](#model-support)
4. [Orchestration Features](#orchestration-features)
5. [Fallback Systems](#fallback-systems)
6. [Account Rotation & Load Balancing](#account-rotation--load-balancing)
7. [Quota Management](#quota-management)
8. [Session Recovery](#session-recovery)
9. [Google Search Integration](#google-search-integration)
10. [Thinking Models & Extended Reasoning](#thinking-models--extended-reasoning)
11. [Security Features](#security-features)
12. [Auto-Update System](#auto-update-system)
13. [Account Closure & Ban Detection](#account-closure--ban-detection)
14. [Configuration System](#configuration-system)

---

## Core Features

### 1. **Dual API Access**
The plugin provides access to **two independent Google AI APIs** from a single plugin:

- **Antigravity API** (Google's Unified Gateway)
  - Access to Claude Opus 4.5/4.6 and Sonnet 4.5
  - Access to Gemini 3 Pro and Flash with thinking
  - Single Gemini-style request format for all models
  - Project-based authentication

- **Gemini CLI API** (Google's Developer API)
  - Access to Gemini 2.5 Pro and Flash
  - Access to Gemini 3 Pro and Flash (preview)
  - Separate quota pool from Antigravity

### 2. **Multi-Account Support**
- Add unlimited Google accounts via `opencode auth login`
- Automatic rotation between accounts when rate-limited
- Per-account quota tracking
- Enable/disable specific accounts
- Independent rate limit tracking per model family (Claude vs Gemini)

### 3. **Plugin Compatibility**
Works alongside other OpenCode plugins:
- `oh-my-opencode` - Compatible with custom agent support
- `@tarquinen/opencode-dcp` - Compatible when properly ordered
- Any other OpenCode plugins

---

## Authentication & Account Management

### OAuth 2.0 Flow

**Initial Setup:**
1. User runs `opencode auth login`
2. Plugin launches local HTTP server on port 51121
3. Opens browser to Google OAuth consent screen
4. User authorizes with required scopes:
   - `https://www.googleapis.com/auth/cloud-platform`
   - `https://www.googleapis.com/auth/userinfo.email`
   - `https://www.googleapis.com/auth/userinfo.profile`
   - `https://www.googleapis.com/auth/cclog`
   - `https://www.googleapis.com/auth/experimentsandconfigs`
5. Google redirects to `http://localhost:51121/callback`
6. Plugin exchanges authorization code for refresh token
7. Refresh token stored in `~/.config/opencode/antigravity-accounts.json`

**Environment-Specific Bind Address Detection:**
- **Local development:** Binds to `127.0.0.1` (most secure)
- **WSL/Remote/SSH:** Binds to `0.0.0.0` (cross-network access)
- **OrbStack Docker:** Binds to `127.0.0.1` (required for port forwarding)
- **Custom:** Override via `OPENCODE_ANTIGRAVITY_OAUTH_BIND` environment variable

**Token Management:**
- Access tokens cached in memory
- Automatic refresh when expired (using refresh token)
- Proactive refresh 30 minutes before expiry (configurable)
- Background refresh check every 5 minutes (configurable)
- Token expiry calculated from `expires_in` field

### Account Storage

**File Location:** `~/.config/opencode/antigravity-accounts.json`

**Structure (v3):**
```json
{
  "version": 3,
  "accounts": [
    {
      "email": "user@gmail.com",
      "refreshToken": "1//0abc...",
      "projectId": "my-gcp-project",
      "managedProjectId": "auto-detected-id",
      "enabled": true,
      "fingerprints": [
        {
          "userAgent": "antigravity/1.15.8 windows/amd64",
          "clientMetadata": "{...}",
          "createdAt": 1707000000000
        }
      ]
    }
  ],
  "activeIndex": 0,
  "activeIndexByFamily": {
    "claude": 0,
    "gemini": 0
  }
}
```

**Fields:**
- `email` - Google account identifier
- `refreshToken` - OAuth refresh token (rotated by Google occasionally)
- `projectId` - Optional. User-specified GCP project ID for Gemini CLI
- `managedProjectId` - Auto-detected from OAuth response
- `enabled` - Account availability for rotation (default: true)
- `fingerprints` - Device fingerprint history (max 10, for future use)

**Security:**
- File contains sensitive OAuth tokens
- Treat as password file
- Never commit to version control
- Automatically removed if `invalid_grant` error occurs

### Account Management Commands

Via `opencode auth login` interactive menu:

1. **Add new account(s)** - Adds more Google accounts to the pool
2. **Fresh start** - Deletes existing accounts and starts over
3. **Configure models** - Auto-adds all plugin models to `opencode.json`
4. **Check quotas** - Display remaining quota for each account
5. **Manage accounts** - Enable/disable specific accounts

---

## Model Support

### Antigravity Models

**Claude Models:**
| Model ID | Full Name | Context | Output | Thinking Budget | Image Support |
|----------|-----------|---------|--------|-----------------|---------------|
| `claude-sonnet-4-5` | Claude Sonnet 4.5 | 200K | 64K | N/A | ✅ |
| `claude-sonnet-4-5-thinking` | Claude Sonnet 4.5 Thinking | 200K | 64K | 8K-32K | ✅ |
| `claude-opus-4-5-thinking` | Claude Opus 4.5 Thinking | 200K | 64K | 8K-32K | ✅ |
| `claude-opus-4-6-thinking` | Claude Opus 4.6 Thinking | 200K | 64K | 8K-32K | ✅ |

**Gemini Models (Antigravity):**
| Model ID | Full Name | Context | Output | Thinking Levels | Image Support |
|----------|-----------|---------|--------|-----------------|---------------|
| `gemini-3-pro-high` | Gemini 3 Pro | 1M | 65K | low, high | ✅ |
| `gemini-3-pro-low` | Gemini 3 Pro | 1M | 65K | low, high | ✅ |
| `gemini-3-flash-high` | Gemini 3 Flash | 1M | 65K | minimal, low, medium, high | ✅ |
| `gemini-3-flash-low` | Gemini 3 Flash | 1M | 65K | minimal, low, medium, high | ✅ |

### Gemini CLI Models

| Model ID | Full Name | Context | Output | Thinking | Image Support |
|----------|-----------|---------|--------|----------|---------------|
| `gemini-2.5-flash` | Gemini 2.5 Flash | 1M | 65K | ❌ | ✅ |
| `gemini-2.5-pro` | Gemini 2.5 Pro | 1M | 65K | ❌ | ✅ |
| `gemini-3-flash-preview` | Gemini 3 Flash Preview | 1M | 65K | ✅ | ✅ |
| `gemini-3-pro-preview` | Gemini 3 Pro Preview | 1M | 65K | ✅ | ✅ |

### Model Variants System

OpenCode's native variant system allows dynamic thinking budget configuration:

**Claude Variants:**
```json
"variants": {
  "low": { "thinkingConfig": { "thinkingBudget": 8192 } },
  "max": { "thinkingConfig": { "thinkingBudget": 32768 } }
}
```

**Gemini 3 Variants:**
```json
"variants": {
  "minimal": { "thinkingLevel": "minimal" },
  "low": { "thinkingLevel": "low" },
  "medium": { "thinkingLevel": "medium" },
  "high": { "thinkingLevel": "high" }
}
```

Usage: `opencode run "Hello" --model=google/antigravity-claude-sonnet-4-5-thinking --variant=max`

### Model Family Classification

**Internal Routing:**
- `claude` family: All Claude models (Sonnet, Opus)
- `gemini` family: All Gemini models (2.5, 3 Pro/Flash)

**Separate rate limit tracking** per family enables:
- Claude rate limit doesn't affect Gemini requests
- Independent account rotation per family
- Per-family quota tracking

---

## Orchestration Features

### 1. **Request Flow Orchestration**

**High-Level Flow:**
```
User Request
  ↓
OpenCode Core
  ↓
Plugin Interceptor (fetch override)
  ↓
Account Selection (rotation logic)
  ↓
Token Validation & Refresh
  ↓
Request Transformation (Gemini format)
  ↓
API Call (Antigravity or Gemini CLI)
  ↓
Response Transformation
  ↓
OpenCode Core
  ↓
User
```

**Detailed Request Pipeline:**

1. **Interception** (`plugin.ts`)
   - Intercepts all `generativelanguage.googleapis.com` requests
   - Detects if request is for Google provider
   - Routes to Antigravity preparation

2. **Account Selection** (`accounts.ts`, `rotation.ts`)
   - Determines which account to use based on strategy
   - Checks rate limit status
   - Applies health scoring (hybrid mode)
   - PID-based offset (if enabled)

3. **Token Management** (`auth.ts`, `token.ts`)
   - Validates access token expiry
   - Refreshes if expired or near expiry
   - Caches refreshed tokens
   - Handles `invalid_grant` errors

4. **Request Transformation** (`request.ts`)
   - Model detection from URL
   - System instruction wrapping
   - Thinking config injection
   - Tool schema cleaning
   - Thinking block stripping (Claude)
   - Request envelope wrapping

5. **API Call** (`request.ts`)
   - Endpoint selection (daily → autopush → prod)
   - Header injection
   - Streaming setup (SSE)
   - Error handling

6. **Response Transformation** (`request.ts`)
   - SSE streaming processing
   - Signature caching (thinking blocks)
   - Format conversion (`thought: true` → `type: "reasoning"`)
   - Envelope unwrapping

7. **Error Recovery** (`recovery.ts`, `thinking-recovery.ts`)
   - Tool result missing detection
   - Thinking signature errors
   - Session state recovery

### 2. **Endpoint Fallback Chain**

**Automatic Endpoint Failover:**
```
daily-cloudcode-pa.sandbox.googleapis.com (primary)
  ↓ (if fails)
autopush-cloudcode-pa.sandbox.googleapis.com
  ↓ (if fails)
cloudcode-pa.googleapis.com (production)
```

**Fallback Triggers:**
- Connection timeout
- 5xx server errors
- DNS resolution failures

**Implementation:**
- Attempts endpoints in sequence
- No user intervention required
- Transparent to user
- Logged for debugging

### 3. **Cross-Model Request Sanitization**

**Purpose:** Ensure request compatibility across different model backends (Claude via Vertex AI, Gemini, etc.)

**Transformations:**
- System instruction wrapping: Plain string → `{ parts: [{ text: "..." }] }`
- Tool schema cleaning: Remove unsupported JSON Schema fields
- Model name transformation: `antigravity-gemini-3-flash` → `gemini-3-flash-preview`
- Tool naming validation: Enforce Gemini naming rules

**Schema Cleaning:**
- **Removed fields:** `const`, `$ref`, `$defs`, `$schema`, `$id`, `default`, `examples`, `title` (nested)
- **Transformations:** `const: "value"` → `enum: ["value"]`
- **Kept fields:** `type`, `properties`, `required`, `description`, `enum`, `items`, `anyOf`, `allOf`, `oneOf`

---

## Fallback Systems

### 1. **Dual Quota Fallback (Gemini Models)**

**How It Works:**

For Gemini models, plugin maintains **two independent quota pools per account**:
- **Antigravity quota** (default, primary)
- **Gemini CLI quota** (secondary, fallback)

**Routing Modes:**

**A. Antigravity-First (Default):**
```
Request → Antigravity quota on Account 1
  ↓ (429 rate limit)
Check other accounts for Antigravity quota
  ↓ (all exhausted)
Fallback to Gemini CLI quota on Account 1
  ↓ (429 rate limit)
Try Gemini CLI on Account 2
  ↓ (and so on...)
```

**B. CLI-First (with `cli_first: true`):**
```
Request → Gemini CLI quota on Account 1
  ↓ (429 rate limit)
Check other accounts for Gemini CLI quota
  ↓ (all exhausted)
Fallback to Antigravity quota on Account 1
  ↓ (and so on...)
```

**Configuration:**
- Enable: `quota_fallback: true` in `antigravity.json`
- CLI-first routing: `cli_first: true`

**Model Name Transformation:**
- Antigravity: `gemini-3-flash` → `gemini-3-pro-high`
- Gemini CLI: `gemini-3-flash` → `gemini-3-flash-preview`

**Benefits:**
- Effectively **doubles Gemini quota** per account
- Transparent to user
- Automatic model name mapping
- Independent rate limit tracking

### 2. **Rate Limit Backoff System**

**Reason Classification:**

| Reason | Detection | Backoff Strategy | Example Message |
|--------|-----------|------------------|-----------------|
| `QUOTA_EXHAUSTED` | "exhausted", "quota" | Exponential: 1m → 5m → 30m → 2h | "Your quota will reset after 3s" |
| `RATE_LIMIT_EXCEEDED` | "per minute", "rate limit" | Fixed: 30s | "Too many requests per minute" |
| `MODEL_CAPACITY_EXHAUSTED` | "capacity", "overloaded", 529, 503 | 45s + jitter (±15s) | "Model is overloaded" |
| `SERVER_ERROR` | 500 | 20s | "Internal server error" |
| `UNKNOWN` | Other | 60s | Generic error |

**Backoff Behavior:**
- **QUOTA_EXHAUSTED:** Exponential with attempt count
- **RATE_LIMIT_EXCEEDED:** 30 second wait
- **CAPACITY:** 45s base + random jitter to prevent thundering herd
- **SERVER_ERROR:** 20s soft wait
- **Minimum backoff:** 2 seconds

**Jitter Implementation:**
- Random timing variance: ±maxJitterMs/2
- Prevents synchronized retries across clients
- Applied to capacity exhaustion errors

### 3. **Account Rotation on Rate Limit**

**Immediate Switch (default):**
```
Account 1 → Rate Limited (429)
  ↓ (1 second delay)
Switch to Account 2
  ↓ (if also rate limited)
Switch to Account 3
  ↓ (and so on...)
```

**Sticky Mode:**
```
Account 1 → Rate Limited (429)
  ↓ (wait for retry-after time)
Retry Account 1
  ↓ (if still limited)
Switch to Account 2
```

**Configuration:**
- Immediate switch: `switch_on_first_rate_limit: true` (default)
- Sticky mode: `switch_on_first_rate_limit: false`

### 4. **Empty Response Retry**

**Scenario:** API returns 200 OK but no content/candidates

**Retry Logic:**
- Max attempts: 4 (configurable: `empty_response_max_attempts`)
- Delay between retries: 2000ms (configurable: `empty_response_retry_delay_ms`)
- Logs warning on each retry
- Throws error after max attempts

**Configuration:**
```json
{
  "empty_response_max_attempts": 4,
  "empty_response_retry_delay_ms": 2000
}
```

### 5. **Tool ID Recovery**

**Problem:** Context compaction can cause tool call ID mismatches

**Recovery Strategy:**
1. Detect orphaned `tool_use` IDs without matching `tool_result`
2. Attempt to match by function name
3. Create placeholder `tool_result` if no match found
4. Prevents "tool_use without tool_result" errors

**Configuration:**
- Enable: `tool_id_recovery: true` (default)
- Disable: `tool_id_recovery: false`

### 6. **Soft Quota Protection**

**Purpose:** Prevent full quota exhaustion and Google penalties

**How It Works:**
1. Track quota usage via API (`/v1internal:retrieveUserQuota`)
2. Skip account when usage exceeds threshold (default: 90%)
3. Wait for quota reset if all accounts exceed threshold
4. Fail fast if wait time > `max_rate_limit_wait_seconds`

**Cache Behavior:**
- **Fresh cache:** Apply threshold check
- **Stale cache (older than TTL):** Allow request (fail-open)
- **Cache refresh:** After successful API calls (every 15 min by default)

**Configuration:**
```json
{
  "soft_quota_threshold_percent": 90,
  "quota_refresh_interval_minutes": 15,
  "soft_quota_cache_ttl_minutes": "auto"
}
```

---

## Account Rotation & Load Balancing

### Strategies

#### 1. **Sticky (Single Account)**
- Use same account until rate-limited
- Preserves Anthropic prompt cache
- Best for: 1 account setups

**Implementation:**
```typescript
// Always return activeIndex until rate limited
function selectAccount() {
  return rateLimited[activeIndex] ? findNextAvailable() : activeIndex;
}
```

#### 2. **Round-Robin (Maximum Throughput)**
- Rotate to next account on every request
- Even load distribution
- Best for: 5+ accounts

**Implementation:**
```typescript
// Increment activeIndex after each request
function selectAccount() {
  const current = activeIndex;
  activeIndex = (activeIndex + 1) % accountCount;
  return current;
}
```

#### 3. **Hybrid (Smart Distribution)** 🌟 DEFAULT
- Health score + Token bucket + LRU selection
- Deterministic but intelligent
- Best for: 2-5 accounts

**Components:**

**A. Health Score Tracker**
- Initial score: 70/100
- Success reward: +1
- Rate limit penalty: -10
- Failure penalty: -20
- Recovery: +2 per hour of rest
- Minimum usable: 50/100

**B. Token Bucket**
- Max tokens: 50
- Regeneration: 6 tokens/minute
- Cost per request: 1 token
- Purpose: Rate limiting per account

**C. LRU (Least Recently Used)**
- Track last request time per account
- Prefer accounts with longest rest period
- Helps distribute load evenly

**Selection Algorithm:**
```typescript
function selectHybridAccount(accounts, family) {
  // 1. Filter out rate-limited, disabled, and unhealthy accounts
  const usable = accounts.filter(a => 
    !isRateLimited(a, family) &&
    a.enabled &&
    getHealthScore(a) >= minUsable &&
    hasTokenBucketTokens(a)
  );
  
  // 2. Apply PID offset if enabled
  const startIndex = pidOffsetEnabled ? process.pid % usable.length : 0;
  
  // 3. Score each account
  const scored = usable.map((a, i) => ({
    account: a,
    score: calculateScore(a, i, startIndex)
  }));
  
  // 4. Select best score (deterministic for same inputs)
  return scored.sort((a, b) => b.score - a.score)[0].account;
}

function calculateScore(account, index, startIndex) {
  const healthScore = getHealthScore(account);
  const lruScore = (Date.now() - account.lastUsed) / 1000; // seconds
  const pidOffset = (index - startIndex + accountCount) % accountCount;
  
  return healthScore + (lruScore * 0.1) - (pidOffset * 5);
}
```

**Benefits:**
- Avoids unhealthy accounts automatically
- Distributes load based on account health
- Deterministic (same state → same selection)
- Self-healing (accounts recover over time)

### PID-Based Account Offset

**Purpose:** Distribute different sessions across different starting accounts

**When Enabled:**
```
Session 1 (PID 1234): Starts with Account (1234 % 3) = Account 1
Session 2 (PID 1235): Starts with Account (1235 % 3) = Account 2
Session 3 (PID 1236): Starts with Account (1236 % 3) = Account 0
```

**Use Cases:**
- Running multiple parallel agents (oh-my-opencode)
- Multiple OpenCode sessions simultaneously
- Background tasks + interactive sessions

**Configuration:**
```json
{
  "pid_offset_enabled": true
}
```

### Scheduling Modes

**Purpose:** Control rate limit behavior and account switching

| Mode | Behavior | Best For | Prompt Cache |
|------|----------|----------|--------------|
| `cache_first` (default) | Wait for same account (up to 60s) | Long conversations | ✅ Preserved |
| `balance` | Switch account immediately | Quick tasks, high availability | ❌ Not preserved |
| `performance_first` | Round-robin distribution | Many short requests | ❌ Not preserved |

**Configuration:**
```json
{
  "scheduling_mode": "cache_first",
  "max_cache_first_wait_seconds": 60
}
```

---

## Quota Management

### 1. **Quota Checking**

**Via CLI:**
```bash
opencode auth login
# Select "Check quotas" from menu
```

**Via Script:**
```bash
node scripts/check-quota.mjs                    # All accounts
node scripts/check-quota.mjs --account 2        # Specific account
```

**Information Displayed:**
- Remaining quota fraction per model family
- Quota reset time (ISO 8601)
- Model count in each family
- Account status (enabled/disabled)

**Model Families:**
- `claude` - All Claude models
- `gemini-pro` - Gemini 3 Pro models
- `gemini-flash` - Gemini 3 Flash models

**Example Output:**
```
Account 1: user1@gmail.com

Antigravity Quota:
  Claude: 87% remaining (resets 2026-02-07T15:30:00Z) [3 models]
  Gemini Pro: 45% remaining (resets 2026-02-07T14:20:00Z) [2 models]
  Gemini Flash: 92% remaining (resets 2026-02-07T16:00:00Z) [2 models]

Gemini CLI Quota:
  gemini-2.5-flash: 78% remaining (resets 2026-02-07T15:00:00Z)
  gemini-3-flash-preview: 65% remaining (resets 2026-02-07T14:45:00Z)
```

### 2. **Automatic Quota Refresh**

**Background Refresh:**
- Triggered after successful API requests
- Interval: 15 minutes (default)
- Only refreshes if cache is older than interval
- Non-blocking (doesn't delay requests)

**Manual Refresh:**
- Via "Check quotas" menu option
- Forces immediate refresh
- Updates cache for all accounts

**Cache TTL:**
- Default: `auto` = max(2 × refresh_interval, 10 minutes)
- Custom: Set `soft_quota_cache_ttl_minutes` to fixed value
- Stale cache: Account allowed (fail-open behavior)

**Configuration:**
```json
{
  "quota_refresh_interval_minutes": 15,
  "soft_quota_cache_ttl_minutes": "auto"
}
```

### 3. **Quota-Based Account Selection**

**Soft Threshold Check:**
1. Before selecting account, check cached quota
2. If usage > threshold (default 90%), skip account
3. If cache is stale (older than TTL), allow account
4. If all accounts exceed threshold, wait for earliest reset

**Fail-Fast Behavior:**
- If minimum wait time > `max_rate_limit_wait_seconds` (default 300s)
- Throw error immediately instead of hanging
- User can add more accounts or wait

**Configuration:**
```json
{
  "soft_quota_threshold_percent": 90,
  "max_rate_limit_wait_seconds": 300
}
```

---

## Session Recovery

### 1. **Tool Result Missing Recovery**

**Problem:**
When tool execution is interrupted (ESC key, timeout, crash), OpenCode conversation state becomes invalid:
```
Error: tool_use ids were found without tool_result blocks immediately after
```

**Automatic Recovery:**
1. Plugin detects error via `session.error` event
2. Fetches session messages via `client.session.messages()`
3. Identifies `tool_use` IDs without matching `tool_result`
4. Injects synthetic `tool_result` blocks:
   ```json
   {
     "type": "tool_result",
     "tool_use_id": "toolu_...",
     "content": "Operation cancelled by user"
   }
   ```
5. Sends via `client.session.prompt()`
6. Shows toast notification
7. Optionally auto-resumes with "continue" prompt

**Configuration:**
```json
{
  "session_recovery": true,
  "auto_resume": false,
  "resume_text": "continue"
}
```

**User Experience:**
```
User presses ESC during tool execution
  ↓
Plugin detects error
  ↓
Toast: "Session recovered. Type 'continue' to resume."
  ↓ (if auto_resume: true)
Automatically sends "continue"
```

### 2. **Thinking Block Order Recovery**

**Problem:**
Claude expects thinking blocks at turn boundaries. If conversation starts mid-tool-loop without thinking:
```
Error: Expected thinking but found text
```

**Recovery Strategy:**
1. Detect conversation is in tool loop without thinking at turn start
2. Close corrupted turn with synthetic user message
3. Start fresh turn where Claude can generate new thinking

**Implementation:**
```typescript
function needsThinkingRecovery(messages) {
  const state = analyzeConversationState(messages);
  return state.inToolLoop && !state.hasThinkingAtTurnStart;
}

function closeToolLoopForThinking(messages) {
  return [
    ...messages,
    { role: "user", content: "continue" }
  ];
}
```

### 3. **Thinking Block Signature Management**

**Claude Thinking Strategy:**

**Problem:** OpenCode stores thinking blocks in conversation history, but signatures can become corrupted.

**Solution (Default):** Strip ALL thinking blocks from outgoing requests

**Why This Works:**
- ✅ Zero signature errors (impossible to have invalid signatures)
- ✅ Same quality (Claude sees full conversation, generates fresh thinking)
- ✅ Simpler code (no complex validation/restoration)

**Alternative (Advanced):** Keep thinking blocks with signature caching

**Configuration:**
```json
{
  "keep_thinking": false  // default - strip all thinking
}
```

**With Signature Caching (keep_thinking: true):**
1. Cache signed thinking blocks from responses
2. On subsequent requests, inject cached thinking before tool_use
3. Only inject for **first** assistant message after user message
4. Store in disk cache for persistence across restarts

**Signature Cache:**
- **Memory TTL:** 1 hour (default)
- **Disk TTL:** 48 hours (default)
- **Write interval:** 60 seconds (background)
- **Location:** `~/.config/opencode/antigravity-signature-cache.json`

---

## Google Search Integration

### Architecture

**Problem:** Gemini API cannot combine `googleSearch` tool with `functionDeclarations` in same request

**Solution:** Implement dedicated `google_search` tool that makes separate API calls

### How It Works

**1. Tool Registration:**
Plugin registers `google_search` tool with OpenCode:
```json
{
  "name": "google_search",
  "description": "Search the web using Google Search...",
  "parameters": {
    "query": "string (required)",
    "urls": "string[] (optional)",
    "thinking": "boolean (optional, default: true)"
  }
}
```

**2. Model Calls Tool:**
```
Model: I need to search for "UEFA Euro 2024 winner"
  ↓
OpenCode: Execute google_search("UEFA Euro 2024 winner")
  ↓
Plugin: Make separate API call with googleSearch tool
```

**3. Separate API Call:**
```typescript
// Request with ONLY googleSearch, no functionDeclarations
{
  "tools": [{ "googleSearch": {} }],
  "contents": [
    { "role": "user", "parts": [{ "text": query }] }
  ],
  "generationConfig": {
    "thinkingConfig": thinking ? { ... } : undefined
  }
}
```

**4. Parse Grounding Metadata:**
```typescript
{
  "groundingMetadata": {
    "webSearchQueries": ["UEFA Euro 2024 winner"],
    "groundingChunks": [
      { "web": { "uri": "https://...", "title": "..." } }
    ],
    "groundingSupports": [
      { "segment": { "text": "..." }, "groundingChunkIndices": [0] }
    ]
  }
}
```

**5. Return Formatted Results:**
```markdown
## Search Results

Spain won Euro 2024, defeating England 2-1 in the final...

### Sources
- [UEFA Euro 2024](https://uefa.com/...)
- [Al Jazeera](https://aljazeera.com/...)

### Search Queries Used
- "UEFA Euro 2024 winner"
```

### Features

**Basic Search:**
```typescript
google_search("What is the weather in Paris?")
```

**URL Context Analysis:**
```typescript
google_search("Summarize this page", ["https://example.com/article"])
```

**Deep Thinking:**
```typescript
google_search("Complex research question", null, true)
```

### API Details

**New API (Gemini 2.0+, Gemini 3):**
```json
{ "tools": [{ "googleSearch": {} }] }
```

**Legacy API (Gemini 1.5 - deprecated):**
```json
{
  "tools": [{
    "googleSearchRetrieval": {
      "dynamicRetrievalConfig": {
        "mode": "MODE_DYNAMIC",
        "dynamicThreshold": 0.3
      }
    }
  }]
}
```

**URL Context (with urls parameter):**
```json
{ "tools": [{ "urlContext": { "urls": ["..."] } }] }
```

---

## Thinking Models & Extended Reasoning

### Claude Thinking Models

**Available Models:**
- `claude-sonnet-4-5-thinking`
- `claude-opus-4-5-thinking`
- `claude-opus-4-6-thinking`

**Thinking Budget:**
- Token-based limit on thinking/reasoning
- Configured via variants or `thinkingConfig`
- Range: 4096 - 32768 tokens

**Configuration:**
```json
{
  "thinkingConfig": {
    "thinkingBudget": 8192,     // Tokens allocated for thinking
    "includeThoughts": true      // Always true
  }
}
```

**Variants:**
| Variant | Budget | Use Case |
|---------|--------|----------|
| `low` | 8192 | Quick reasoning tasks |
| `medium` | 16384 | Balanced thinking |
| `high` | 24576 | Complex problems |
| `max` | 32768 | Maximum reasoning |

**Important:** `maxOutputTokens` must be GREATER than `thinkingBudget`

### Gemini 3 Thinking Models

**Available Models:**
- `gemini-3-pro` (Antigravity)
- `gemini-3-flash` (Antigravity)
- `gemini-3-pro-preview` (Gemini CLI)
- `gemini-3-flash-preview` (Gemini CLI)

**Thinking Levels:**
| Level | Pro | Flash | Description |
|-------|-----|-------|-------------|
| `minimal` | ❌ | ✅ | Minimal thinking, lowest latency |
| `low` | ✅ | ✅ | Light thinking |
| `medium` | ❌ | ✅ | Balanced thinking |
| `high` | ✅ | ✅ | Maximum thinking (default) |

**Configuration:**
```json
{
  "thinkingLevel": "high"
}
```

**Legacy Budget Mapping:**
- ≤ 8192 tokens → `low`
- ≤ 16384 tokens → `medium`
- \> 16384 tokens → `high`

### Thinking Block Handling

**Gemini Response:**
```json
{
  "parts": [
    {
      "thoughtSignature": "ErADCq0DAXLI2nx...",
      "text": "Let me think about this..."
    },
    { "text": "The answer is..." }
  ]
}
```

**Claude Response:**
```json
{
  "parts": [
    {
      "thought": true,
      "text": "Reasoning process...",
      "thoughtSignature": "..."
    },
    { "text": "Final answer..." }
  ]
}
```

**Transformation:**
Plugin converts to OpenCode format:
```json
{
  "type": "reasoning",
  "content": "Reasoning process...",
  "signature": "..."
}
```

---

## Security Features

### 1. **Tool Schema Hardening**

**Claude Tool Hallucination Prevention:**

**Problem:** Claude may hallucinate parameter names from training data instead of using actual schema

**Solution:** Inject parameter signatures into tool descriptions

**Configuration:**
```json
{
  "claude_tool_hardening": true  // default
}
```

**Transformation:**
```json
// Original
{
  "name": "get_weather",
  "description": "Get weather for a location",
  "parameters": { "properties": { "location": {...} } }
}

// Hardened
{
  "name": "get_weather",
  "description": "Get weather for a location\n\nParameters: location (required)",
  "parameters": { ... }
}
```

**Additional Injection:**
System instruction with strict tool usage rules:
```
You MUST use the exact parameter names defined in the tool schemas.
Do NOT use parameter names from your training data.
```

### 2. **JSON Schema Sanitization**

**Purpose:** Prevent API errors from unsupported schema features

**Allowlist Approach:**
- **Kept:** `type`, `properties`, `required`, `description`, `enum`, `items`
- **Removed:** `const`, `$ref`, `$defs`, `default`, `examples`, `additionalProperties`, `$schema`, `title`

**Transformations:**
```json
// Before
{ "const": "email" }
// After
{ "enum": ["email"] }
```

**Empty Object Schema:**
```json
// Before
{ }
// After
{ "type": "object", "properties": { "reason": { "type": "string" } } }
```

### 3. **Token Security**

**Refresh Token Protection:**
- Stored in `antigravity-accounts.json`
- File permissions: User-only read/write
- Never logged in debug output
- Automatically cleared on `invalid_grant`

**Access Token Caching:**
- In-memory only (never written to disk)
- Expires after 3600 seconds
- Cleared on token refresh
- Cleared on plugin shutdown

### 4. **MCP Tool Name Validation**

**Gemini API Rules:**
- Must start with letter or underscore
- Allowed: `a-zA-Z0-9_.:- `
- Max length: 64 characters
- NOT allowed: slashes, spaces

**Plugin Validation:**
```typescript
function isValidToolName(name: string): boolean {
  return /^[a-zA-Z_][a-zA-Z0-9_.:- ]{0,63}$/.test(name);
}
```

**Error Example:**
```
Invalid function name: 123_tool
  ↓
Plugin error: "Tool name must start with letter or underscore"
```

---

## Auto-Update System

### How It Works

**Update Check:**
1. Plugin checks npm registry for new version on startup
2. Compares with current version
3. If newer version available, shows toast notification
4. Background check every session

**Cache:**
- Check interval: 24 hours
- Cache location: In-memory only
- No persistent cache (checks on every OpenCode restart)

**Update Installation:**
```bash
# User sees toast
"New version available: 1.4.7 (you have 1.4.6)"

# User runs
opencode plugin install opencode-antigravity-auth@latest
```

**Configuration:**
```json
{
  "auto_update": true  // default
}
```

**Disable:**
```json
{
  "auto_update": false
}
```

---

## Account Closure & Ban Detection

### Detection Mechanisms

#### 1. **Invalid Grant Error**

**Trigger:** Google revokes refresh token

**Reasons:**
- Password changed
- Security event detected
- Account suspended
- Manual token revocation
- Terms of Service violation

**Detection:**
```typescript
// Token refresh returns error
{
  "error": "invalid_grant",
  "error_description": "Refresh token revoked"
}
```

**Plugin Response:**
1. Logs warning: "Google revoked the stored refresh token"
2. Clears cached tokens
3. Removes account from pool
4. Saves updated accounts file
5. Shows toast: "Removed revoked account - reauthenticate via `opencode auth login`"

**User Action Required:**
```bash
opencode auth login  # Add account again
```

#### 2. **Permission Denied Errors**

**Trigger:** Project access revoked or API disabled

**Example:**
```
403 PERMISSION_DENIED
Permission 'cloudaicompanion.companions.generateChat' denied on resource 
'//cloudaicompanion.googleapis.com/projects/PROJECT_ID/locations/global'
```

**Causes:**
- Google Cloud project suspended
- API quota exhausted
- Account disabled by Google
- Terms of Service violation

**Plugin Response:**
- Shows error message
- Does NOT automatically remove account (might be temporary)
- User can manually disable account via "Manage accounts"

#### 3. **Consistent 401 Unauthorized**

**Trigger:** Access token refresh succeeds but API calls fail

**Possible Causes:**
- Account shadow-banned
- Selective API access revoked
- Project billing disabled

**Plugin Behavior:**
- Records failure in health score
- After multiple failures, account health drops below threshold
- Account automatically skipped in hybrid mode
- User can check via "Check quotas" menu

### Shadow Ban Detection

**What is Shadow Banning:**
- Account appears functional (can login, get tokens)
- API calls fail with various errors
- No explicit "account banned" message

**Indicators:**
1. **Persistent 403 errors** on API calls despite valid tokens
2. **Zero quota remaining** across all models
3. **Consistent failures** after token refresh
4. **Health score drops** to minimum in hybrid mode

**User Verification:**
1. Check quotas via `opencode auth login` → "Check quotas"
2. If all quotas show 0% or error, likely shadow-banned
3. Try accessing Google AI Studio or Vertex AI console
4. Check Google Cloud console for project status

**Recovery:**
- No automatic recovery (Google decision)
- User must contact Google Support or create new account
- Plugin provides "Manage accounts" to disable banned account

### Prevention & Mitigation

**Risk Factors (per README warning):**
- 🚨 Fresh Google accounts - Very high ban risk
- 🚨 New accounts with Pro/Ultra subscriptions - Frequently flagged
- ⚠️ Excessive API usage - May trigger automated flags
- ⚠️ Multiple accounts from same IP - May be detected

**Best Practices:**
1. Use established Google accounts (>6 months old)
2. Don't create accounts specifically for this plugin
3. Don't rely on critical accounts
4. Add multiple accounts for redundancy
5. Monitor health scores in hybrid mode
6. Enable soft quota protection (90% threshold)
7. Use `quota_refresh_interval_minutes` to track usage

**Plugin Features to Reduce Ban Risk:**
- Soft quota threshold (stops before 100% exhaustion)
- Health score tracking (identifies problematic accounts)
- Automatic account rotation (spreads load)
- Request jitter (randomizes timing)
- Fingerprint rotation (varies device signatures)

---

## Configuration System

### Configuration File Locations

**Priority (highest wins):**
1. Project-specific: `.opencode/antigravity.json`
2. User-level: `~/.config/opencode/antigravity.json`
3. Windows: `%APPDATA%\opencode\antigravity.json` (legacy, auto-migrated)

**Environment Variable Override:**
```bash
OPENCODE_CONFIG_DIR=/custom/path opencode
```

### JSON Schema Support

**Schema URL:**
```json
{
  "$schema": "https://raw.githubusercontent.com/NoeFabris/opencode-antigravity-auth/main/assets/antigravity.schema.json"
}
```

**IDE Support:**
- VS Code: Auto-complete, validation
- IntelliJ IDEA: Schema validation
- Any JSON Schema-aware editor

### Environment Variables

**All config options can be overridden:**

| Config Option | Environment Variable |
|---------------|---------------------|
| `quiet_mode` | `OPENCODE_ANTIGRAVITY_QUIET=1` |
| `debug` | `OPENCODE_ANTIGRAVITY_DEBUG=1` (or `2` for verbose) |
| `log_dir` | `OPENCODE_ANTIGRAVITY_LOG_DIR=/path` |
| `keep_thinking` | `OPENCODE_ANTIGRAVITY_KEEP_THINKING=1` |
| `account_selection_strategy` | `OPENCODE_ANTIGRAVITY_ACCOUNT_SELECTION_STRATEGY=round-robin` |
| `pid_offset_enabled` | `OPENCODE_ANTIGRAVITY_PID_OFFSET_ENABLED=1` |
| `scheduling_mode` | `OPENCODE_ANTIGRAVITY_SCHEDULING_MODE=balance` |
| `toast_scope` | `OPENCODE_ANTIGRAVITY_TOAST_SCOPE=all` |

**OAuth Bind Address:**
```bash
OPENCODE_ANTIGRAVITY_OAUTH_BIND=0.0.0.0  # Override auto-detection
```

### Complete Configuration Reference

See [docs/CONFIGURATION.md](docs/CONFIGURATION.md) for all options.

**Minimal Config (Recommended):**
```json
{
  "$schema": "https://raw.githubusercontent.com/NoeFabris/opencode-antigravity-auth/main/assets/antigravity.schema.json"
}
```

**Single Account:**
```json
{
  "account_selection_strategy": "sticky"
}
```

**Power User (5+ accounts):**
```json
{
  "account_selection_strategy": "round-robin",
  "switch_on_first_rate_limit": true,
  "pid_offset_enabled": true,
  "scheduling_mode": "performance_first",
  "quota_fallback": true,
  "soft_quota_threshold_percent": 90
}
```

---

## Additional Features

### 1. **Debug Logging**

**Enable:**
```bash
OPENCODE_ANTIGRAVITY_DEBUG=1 opencode  # Basic logging
OPENCODE_ANTIGRAVITY_DEBUG=2 opencode  # Verbose logging
```

**Or via config:**
```json
{
  "debug": true
}
```

**Log Location:**
Default: `~/.config/opencode/antigravity-logs/`
Custom: Set `log_dir` in config

**Log Files:**
- `antigravity-YYYY-MM-DD.log` - Daily log rotation
- Includes: Request/response, account selection, errors, rate limits

### 2. **Toast Notifications**

**Scope Control:**
- `root_only` (default): Only show for main sessions
- `all`: Show for all sessions including subagents

**Types:**
- Account switching
- Rate limit warnings
- Session recovery
- Quota exhaustion
- Update notifications

**Disable:**
```json
{
  "quiet_mode": true  // Hides most toasts (recovery always shown)
}
```

### 3. **Fingerprint Rotation**

**Purpose:** Vary device signatures to reduce detection

**Fingerprint Components:**
- User-Agent: `antigravity/{version} {platform}/{arch}`
- Client-Metadata: Device type, platform, plugin type

**Rotation:**
- Max 10 fingerprints per account
- Oldest removed when limit reached
- Stored in accounts file

**Generation:**
```typescript
{
  "userAgent": "antigravity/1.15.8 windows/amd64",
  "clientMetadata": JSON.stringify({
    "ideType": "IDE_UNSPECIFIED",
    "platform": "PLATFORM_UNSPECIFIED",
    "pluginType": "GEMINI"
  }),
  "createdAt": 1707000000000
}
```

### 4. **Request Jitter**

**Purpose:** Randomize request timing to avoid predictable patterns

**Configuration:**
```json
{
  "request_jitter_max_ms": 1000  // 0-1000ms random delay
}
```

**Default:** 0 (disabled)

**Use Case:** High-volume API usage where timing patterns might be detected

### 5. **Proactive Token Refresh**

**Background Process:**
1. Check every 5 minutes (configurable)
2. If token expires within 30 minutes (configurable), refresh in background
3. Never blocks user requests
4. Ensures zero-latency token availability

**Configuration:**
```json
{
  "proactive_token_refresh": true,
  "proactive_refresh_buffer_seconds": 1800,
  "proactive_refresh_check_interval_seconds": 300
}
```

---

## Summary

This plugin provides a comprehensive solution for accessing Google AI models through OpenCode with:

✅ **Dual API access** (Antigravity + Gemini CLI)  
✅ **Multi-account management** with intelligent rotation  
✅ **Automatic failover** and quota management  
✅ **Session recovery** from errors  
✅ **Google Search integration** via dedicated tool  
✅ **Extended thinking** for Claude and Gemini 3  
✅ **Security features** (token protection, schema sanitization)  
✅ **Ban detection** and health monitoring  
✅ **Comprehensive configuration** system  

For detailed guides:
- [Architecture](docs/ARCHITECTURE.md) - Internal implementation
- [Configuration](docs/CONFIGURATION.md) - All config options
- [Multi-Account](docs/MULTI-ACCOUNT.md) - Load balancing deep dive
- [Model Variants](docs/MODEL-VARIANTS.md) - Thinking configuration
- [Troubleshooting](docs/TROUBLESHOOTING.md) - Common issues
- [API Spec](docs/ANTIGRAVITY_API_SPEC.md) - Antigravity API reference
