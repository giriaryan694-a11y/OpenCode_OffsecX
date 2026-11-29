# OpenCode_OffsecX

A custom **OpenCode configuration for cybersecurity and offensive-security workflows**.

`OpenCode_OffsecX` is similar in concept to [Hermes-EchoNet](https://github.com/giriaryan694-a11y/Hermes-EchoNet), but built for **OpenCode**.

The configuration is designed to give OpenCode a more security-focused workflow for activities such as:

* Authorized penetration testing
* CTFs and training labs
* Web and API security research
* Vulnerability analysis
* Security experimentation
* Cybersecurity learning

> **Recommended model:** `MiMo-V2.6-Flash Free`
>
> This is currently one of my favorite models available through OpenCode. OpenCode currently lists it as a free model for a limited time, so availability can change.

---

## ✨ Why OpenCode_OffsecX?

OpenCode provides a terminal-based AI coding agent with configurable agents, prompts, tools, permissions, and model preferences.

Compared with my [Hermes-EchoNet](https://github.com/giriaryan694-a11y/Hermes-EchoNet) configuration, this project is specifically intended for OpenCode and its agent system.

The goal is simple:

> **Turn OpenCode into a more security-oriented AI workspace without manually rebuilding the configuration every time.**

---

# 🛠️ Installation

## 1. Install OpenCode

### Recommended: npm

Make sure Node.js and npm are installed, then run:

```bash
npm install -g @opencode/cli
```

### Alternative: curl

```bash
curl -fsSL https://opencode.ai/v2/install | bash
```

OpenCode also provides other installation methods and standalone binaries. See the official OpenCode documentation for the latest options.

---

# 📥 2. Download OpenCode_OffsecX

Go to the directory where you want to use OpenCode.

For example:

```bash
mkdir my-security-lab
cd my-security-lab
```

Download the configuration:

```bash
wget https://raw.githubusercontent.com/giriaryan694-a11y/OpenCode_OffsecX/main/opencode.json
```

Your working directory should now contain:

```text
my-security-lab/
└── opencode.json
```

The important part is that `opencode.json` is available in the directory where you launch OpenCode.

---

# 🚀 3. Start OpenCode

Run:

```bash
opencode
```

OpenCode will start in your terminal.

---

# 🤖 4. Open the Agent Selector

Inside the OpenCode interface, run:

```text
/agents
```

This opens the available agent list.

<img width="765" height="261" alt="Screenshot 2026-10-03 134534" src="https://github.com/user-attachments/assets/28d1ca84-3433-4cda-ab44-4d2ee4229725" />

You should see the configured agents, including:

```text
OpenCode_OffsecX
```

Select it using your keyboard/cursor.

<img width="782" height="483" alt="Screenshot 2026-10-03 134546" src="https://github.com/user-attachments/assets/2b175ac7-2479-496e-8be3-f6e31d30ae55" />

OpenCode also supports switching between primary-capable agents with `Tab`.

---

# 🎯 5. Start Using OpenCode_OffsecX

Once `OpenCode_OffsecX` is selected, you are ready to use the configured agent.

For example, you can give it a security-related task inside an **authorized lab, CTF, or system you have permission to test**.

<img width="1302" height="521" alt="Screenshot 2026-10-03 134623" src="https://github.com/user-attachments/assets/407c5f93-66b7-4205-953e-9b96d2f16001" />

The exact response and available capabilities can depend on the model, OpenCode version, configuration, and enabled permissions.

---

# 🧠 Recommended Model

My personal recommendation for this configuration is:

```text
MiMo-V2.6-Flash Free
```

OpenCode currently provides several free models through its ecosystem, and the available list can change over time.

I particularly like **MiMo-V2.6-Flash Free** for this workflow because it is the model I have found most useful for my OpenCode security experiments.

Free model availability is not permanent, because apparently even computers have subscription drama.

---

# ⚙️ Subagent Depth

This configuration uses a multi-agent delegation graph, so `opencode.json` raises the subagent depth limit:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "experimental": {
    "subagent_depth": 10
  },
  "agent": { ... }
}
```

> **Note — the key's location depends on your OpenCode version:**
>
> * **OpenCode v2 (2.x, current npm/installer releases):** use `experimental.subagent_depth`. A top-level `subagent_depth` key is a **V1-only legacy setting that v2 silently drops** (it logs an "omitted unsupported legacy setting" diagnostic), leaving the depth at the default of `1` — nested delegation then fails with `Subagent depth limit reached (1)`.
> * **OpenCode v1:** use the top-level `subagent_depth` option.
>
> Check with `opencode --version`, and run `opencode debug config` to confirm no legacy-setting diagnostics appear.

## What it controls

`subagent_depth` controls how deeply agents may invoke other agents via the task tool:

| Value | Meaning |
| --- | --- |
| `0` | No subagent launches at all |
| `1` (OpenCode default) | Primary agents can launch subagents, but subagents **cannot** launch other subagents |
| `2` | Subagents can launch one additional nested level |
| `3+` | Deeper nesting, one additional level per increment |

## Why this configuration needs it

The delegation graph in this configuration is not a simple chain — specialists may invoke each other for verification and chaining (for example, `vuln-chainer` can delegate hypothesis verification to `web-pentest-agent` or `code-analyser`, and `red-team-agent` can invoke `web-pentest-agent` and `vuln-chainer`). The deepest possible chain runs **four levels deep**:

```text
OpenCode_OffsecX -> red-team-agent -> web-pentest-agent -> vuln-chainer -> research-agent
   (primary)          (subagent)         (subagent)            (subagent)      (subagent)
```

At the OpenCode default of `1`, subagents cannot invoke each other. Any prompt instruction like *"code-analyser invokes research-agent"* is silently blocked at the platform level, and the agents will appear to ignore the delegation rules even though the prompts are correct. Setting `subagent_depth` above `1` is what makes the nested delegation actually work.

The value is a **ceiling, not a requirement**. The per-agent `permission.task` rules in `opencode.json` already restrict who may invoke whom, so the deepest possible chain in this configuration is four levels no matter how high the ceiling is. Prompts also forbid delegation loops (a specialist never delegates back to whoever delegated to it).

## Increase or decrease it as you want

You are free to tune `subagent_depth` to your workflow:

* **`4`** — the minimum that supports this configuration's full delegation graph.
* **`1`** — only the primary agent invokes subagents; specialists can no longer call each other.
* **`0`** — subagents are disabled entirely.
* **Higher values** — extra headroom if you extend the configuration with deeper agent chains of your own.

After changing `opencode.json`, restart OpenCode — the configuration is read at startup, not hot-reloaded.

---

# 🥷 OpenCodeOffSecJr — Budget Mode

`OpenCodeOffSecJr` is a second **primary** agent included in the same `opencode.json`. It is a fast, frugal, single-agent operator: no subagents, no delegation graph, no deep research loops. You give it a scope and a target, and it hunts directly.

## Squad vs Junior

| | `OpenCode_OffsecX` (Squad) | `OpenCodeOffSecJr` (Junior) |
| --- | --- | --- |
| Architecture | Orchestrator + 5 specialist subagents | One agent, works alone |
| Delegation | Full graph, up to 4 levels deep (`permission.task` graph) | Disabled (`task: "*": "deny"`) — guaranteed |
| Research | Dedicated live-research subagent, verified CVEs/MITRE IDs | At most one quick search per engagement, only when truly needed |
| Methodology | OWASP WSTG/Top 10 sweep, attack graphs, ranked chains | Highest-probability weaknesses first: secrets, default creds, known CVEs, common web flaws — with a mandatory verification gate: every PoC executed end-to-end before reporting, real-browser confirmation (opencode browse tools or headless Chromium) for client-side findings |
| Cost | Higher (multiple agent sessions per engagement) | Low (one session, minimal steps) |
| Best for | Multi-host labs, AD environments, complex chains, thorough audits | Small CTF boxes, quick flags, budget-sensitive sessions |

## How to use it

Both are **primary** agents, so you do not invoke Junior — you switch to it:

1. Start OpenCode and open the agent selector (`/agents`) or press **Tab** to cycle primary agents.
2. Pick `OpenCodeOffSecJr`.
3. Give it the scope and target directly, e.g. *“this repo is the target, find the entry point and get the flag”*.

Junior keeps the same non-negotiables as the Squad — authorization framing, strict scope limits, no writeups or flag spoilers, observed-never-assumed runtime values — but trades depth for speed: one or two recon commands, one proof request per candidate weakness, a minimal payload, and it stops as soon as the objective is met.

**False positives are not tolerated.** Junior runs every candidate through a verification gate before reporting it: a baseline response is captured first, payloads carry unique markers, client-side findings (XSS, DOM, CSRF, CORS) must be confirmed by actual execution in a real browser — the [OpenCode Browse](https://opencode.ai/product/browse) tools when available, otherwise a headless browser via bash — and injection findings need a second, independent signal. Every finding is labeled `CONFIRMED` (PoC executed, evidence shown) or `UNVERIFIED` (needs browser or further checking), and never presented as fact while unverified.

> Rule of thumb: small or familiar targets → **Junior**. Multi-host labs, AD environments, or when you want the full chained methodology → **Squad**.

---

# 📁 Repository Structure

```text
OpenCode_OffsecX/
├── opencode.json
├── README.md
└── LICENSE
```

The `images/` directory contains screenshots used by this README.

---

# ❓ Common Questions

## Is OpenCode_OffsecX safe to use for pentesting, CTFs, or labs?

The configuration is intended for:

* CTFs
* Local security labs
* Training environments
* Authorized penetration testing
* Cybersecurity research
* Ethical hacking practice

For professional penetration tests, make sure the AI service and associated data handling are permitted by the organization or client.

Things worth checking include:

* AI-generated content policies
* Logging and privacy requirements
* Whether external AI services are allowed
* Internal compliance requirements
* Rules surrounding sensitive source code, credentials, and customer data

The configuration does not grant permission to attack systems. Authorization still matters, tragically, because computers have not yet replaced lawyers.

---

## Does this configuration make OpenCode an autonomous hacking tool?

No.

`OpenCode_OffsecX` is a configuration that changes the agent's behavior, system instructions, available capabilities, and/or model configuration according to the contents of `opencode.json`.

Its actual capabilities depend on:

* OpenCode
* The configured agent
* Enabled permissions
* Available tools
* The selected model
* The environment where OpenCode is running

---

## Why do my agents ignore subagent delegation instructions?

Check the subagent depth first. The OpenCode default is `1`, which prevents subagents from launching other subagents **regardless of what the prompts say** — so nested delegation fails at the platform level (error: `Subagent depth limit reached (1)`), not because the model ignored you. On OpenCode v2 the tool is still advertised at the depth limit, so agents keep *trying* to delegate and failing.

Two things to check:

1. That the depth is actually raised — on v2 that means `experimental.subagent_depth` (a top-level `subagent_depth` is legacy and gets dropped). This configuration sets `experimental.subagent_depth: 10` so the full delegation graph (primary agent → specialist → specialist → chainer → research) works. If you changed the value, keep it at least `4` for this configuration.
2. That the delegating agent's `permission.task` rules actually allow the target subagent.

Restart OpenCode after editing `opencode.json` — agent configuration is read at startup, not hot-reloaded.

See the **Subagent Depth** section above for the full explanation.

---

## Can I use another model?

Yes.

OpenCode supports multiple providers and models. You can use another supported model by changing the relevant model configuration or selecting another model through OpenCode.

Free models may change or disappear over time, so do not build a workflow that depends on one temporary free offering surviving forever.

---

## Do I need to use this exact directory structure?

No.

The important part for the quick-start method in this repository is downloading the `opencode.json` configuration into the directory where you intend to run OpenCode.

---

# ⚠️ Important Notes

* `OpenCode_OffsecX` is intended for:

  * Ethical hacking
  * Security labs
  * Pentest learning
  * Authorized research
  * CTF workflows
* `subagent_depth` in `opencode.json` controls how deeply subagents may invoke each other; see the **Subagent Depth** section before changing it.
* Always follow applicable laws, rules, and platform terms.
* Only test systems you own or are explicitly authorized to assess.
* Review the configuration before using it in environments containing sensitive information.
* Model availability, configuration syntax, and OpenCode behavior may change as OpenCode evolves.
* This project is not affiliated with OpenCode, Anomaly, or the developers/providers of the models mentioned here.

---

# 🔗 Related Projects

### Hermes-EchoNet

A similar security-oriented configuration for the Hermes agent:

https://github.com/giriaryan694-a11y/Hermes-EchoNet

### OpenCode

OpenCode is an open-source AI coding agent that runs in the terminal and supports configurable agents, models, tools, and permissions.

---

# 📜 License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

---

## ⭐ Credits

Created and maintained by **giriaryan694-a11y**.

Built for experimenting with AI-assisted cybersecurity workflows, security research, and offensive-security learning.
