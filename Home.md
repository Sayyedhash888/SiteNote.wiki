# Welcome to the SiteNote Wiki

Welcome to the **SiteNote** project wiki! SiteNote is a self-hostable website review notebook designed to bridge the gap between human reviewers, developers, and autonomous coding agents.

---

## 🚀 Quick Navigation

- **[Product Overview](https://github.com/Sayyedhash888/SiteNote#sitenote)** — Key capabilities, modes (Zephyr vs. Slate), and visual feedback flow.
- **[Two-Minute Guided Walkthrough](https://github.com/Sayyedhash888/SiteNote#two-minute-guided-walkthrough)** — Hands-on steps for reviewing public sites and local apps.
- **[Architecture & Design Principles](https://github.com/Sayyedhash888/SiteNote#architecture)** — Separating preview sandboxes, WebSocket relay transport, and DOM anchoring.
- **[Model Context Protocol (MCP) Integration](https://github.com/Sayyedhash888/SiteNote#mcp-tool-reference)** — Complete documentation of the 25 MCP tools enabling coding agents to read, claim, and resolve notes.
- **[Installation & Self-Hosting Guide](https://github.com/Sayyedhash888/SiteNote#run-and-deploy)** — Local Node.js startup, Cloudflare Workers deployment, and Clerk authentication setup.

---

## 🛠️ Key Architectural Concepts

### 1. Separation of Live Preview vs. Saved Evidence
A fundamental design principle of SiteNote is that **live browsing and historical review evidence must be kept separate**:
* Local apps remain behind a secure outbound WebSocket bridge (`public/bridge.js`).
* Public URLs embed directly or render through on-demand Cloud Render isolated workers.
* When a site changes or blocks capture, SiteNote preserves the reviewer's original draft and annotation metadata so evidence is never overwritten.

### 2. Dual Review Modes
| Mode | Audience | Storage & Access |
| :--- | :--- | :--- |
| **Zephyr** | Client & Team Reviews | Shareable client links with zero-signup guest annotations, decision tracking (Looks good / Needs more work), and owner moderation. |
| **Slate** | Private & Agent Development | In-memory temporary notebooks or saved private notebooks accessible to developers and Model Context Protocol (MCP) agents. |

### 3. Native Model Context Protocol (MCP) Server
SiteNote exposes a standard `sitenote-mcp.cjs` stdio server that enables AI tools (such as Codex, Claude, or custom coding agents) to:
* Discover active notebooks (`list_notebooks`).
* Inspect reported bugs, annotations, and crops (`get_note_context`, `get_annotation_snapshot`).
* Claim issues with time-limited leases (`claim_note`).
* Directly record code fixes and submit visual evidence (`resolve_note`).

---

## 📊 Project Status & Milestones

* **Current Release:** `v0.6.0` (Latest Snapshot: `4c5b2f1`)
* **Tests:** 137/137 automated unit and UI browser tests passing.
* **Showcase Video:** Available at `https://sitenote.dpdns.org` and release assets.
* **Deployments:** Production Cloudflare Worker live at `https://sitenote.dpdns.org`.

---

*For issues, feature requests, or contributions, please refer to [AGENTS.md](https://github.com/Sayyedhash888/SiteNote/blob/master/AGENTS.md) or open an issue on the repository.*
