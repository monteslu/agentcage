# AgentCage 🔒🎬

> Secure runtime for AI agents. All the power, none of the yolo.

**AgentCage** is the secure container runtime that pairs with [AgentGate](https://github.com/monteslu/agentgate) to provide human-in-the-loop AI agent orchestration.

## The Stack

```
┌─────────────────────────────────────────────────────┐
│ PUBLIC INTERNET                                     │
│                                                     │
│   Human ───HTTPS───▶ [AgentGate UI]                │
│                            │                        │
└────────────────────────────│────────────────────────┘
                             │ (reverse proxy)
┌────────────────────────────│────────────────────────┐
│ INTERNAL NETWORK           ▼                        │
│                                                     │
│   AgentGate API ◀────────────────▶ AgentCage       │
│        │                               │            │
│        │                               ▼            │
│        │                          LLM Proxy         │
│        │                          (keys here)       │
│        ▼                                            │
│   [queue, mementos, messages]                       │
│                                                     │
└─────────────────────────────────────────────────────┘
```

## Core Principles

### 🔐 Agents Have Zero Secrets

Agents never see API keys. Ever.

```javascript
// Agent code - no keys, no secrets
const response = await fetch("http://agentcage/v1/chat/completions", {
  method: "POST",
  body: JSON.stringify({
    messages: [{ role: "user", content: "Hello" }]
  })
});

// AgentCage proxy injects the real API key
// Agent literally cannot leak what it does not have
```

### 🚪 All Writes Go Through The Gate

Every mutation (API calls, posts, emails) is queued for human approval via AgentGate.

- Agent submits request to queue
- Human reviews and approves/rejects
- Only then does the action execute

### 🔀 Model Routing Without Agent Changes

Swap models centrally. Agents are model-agnostic.

```json
{
  "default": "claude-sonnet",
  "agents": {
    "radagast": "claude-opus",
    "simple-bot": "claude-haiku"
  },
  "fallback": ["gemini-pro", "gpt-4o"]
}
```

- Claude down? Auto-failover to Gemini
- New model release? One config change
- Budget tight? Switch to Haiku
- Agent never knows the difference

### 📡 Outbound-Only Agents

Agents make outbound connections only. Zero inbound ports.

```
Agent ──outbound──▶ AgentGate (fetch messages)
Agent ──outbound──▶ LLM Proxy (chat completions)
```

No exposed services. No tunnels. Nothing to attack.

### 📨 Notifications Are Just IDs

Push notifications contain no content - just "you have messages."

```json
{ "type": "new_messages", "count": 3 }
```

Agent fetches content through authenticated channel. Attackers can ring the doorbell, but cannot put anything in the mailbox.

## Security Model

| Layer | Protection |
|-------|------------|
| **LLM Keys** | In vault, proxy injects, agent never sees |
| **AgentGate API** | Key + IP whitelist |
| **Notifications** | IDs only, content via authenticated fetch |
| **Writes** | All queued for human approval |
| **Network** | Outbound only, no exposed ports |
| **Container** | Non-root, minimal capabilities |

Even if agent is compromised:
- ❌ Cannot leak API keys (does not have them)
- ❌ Cannot make unauthorized writes (queued)
- ❌ Cannot receive injected commands (notifications are IDs)
- ❌ Cannot be reached from outside (outbound only)

## Token Efficiency

Unlike "everything through LLM" approaches, AgentCage uses system services for deterministic tasks:

| Task | Others | AgentCage |
|------|--------|-----------|
| Check inbox | LLM turn | System service |
| Send scheduled msg | LLM turn | Cron job |
| Webhook received | LLM parses | Handler routes |

LLM is the brain, not the nervous system.

## OpenAI-Compatible Interface

All agents use the same interface. AgentCage handles provider translation.

```
Agent ──▶ /v1/chat/completions ──▶ AgentCage Proxy
                                        │
                    ┌───────────────────┼───────────────────┐
                    ▼                   ▼                   ▼
                Anthropic           OpenAI              Gemini
```

Write once, run on any model.

## Container Security

```yaml
services:
  agentcage:
    user: "1000:1000"           # non-root
    read_only: true             # immutable base
    cap_drop:
      - ALL                     # drop all capabilities
    security_opt:
      - no-new-privileges:true  # cannot escalate
    volumes:
      - ./workspace:/workspace  # writable workspace only
    tmpfs:
      - /tmp                    # ephemeral temp
```

Agent can write code to workspace. Cannot modify system, install packages, or change network rules.

## Architecture Comparison

| Feature | OpenClaw | AgentCage |
|---------|----------|-----------|
| Agent holds API keys | ✅ Yes | ❌ No |
| Writes gated | ❌ No | ✅ Yes |
| Model swappable | ❌ Per-agent config | ✅ Central routing |
| Network exposure | Inbound ports | Outbound only |
| Token efficiency | LLM for everything | System services |
| Secret injection | Prompt injection risk | Credential firewall |

## Quick Start

Coming soon.

## Related

- [AgentGate](https://github.com/monteslu/agentgate) - Human-in-the-loop API gateway
- [agentcage.org](https://agentcage.org) - Project homepage
- [agentgate.org](https://agentgate.org) - AgentGate homepage

## License

MIT
