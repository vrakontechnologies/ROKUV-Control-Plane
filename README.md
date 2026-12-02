<div align="center">

# ROKUV

**The Deterministic Transaction Control Plane for Autonomous Software.**

*Autonomy, with control.*

[Control Plane](https://rokuv-cp.web.app) · [Install GitHub App](https://github.com/apps/rokuv-control-plane) · [Documentation](https://rokuv-cp.web.app/docs) · [Pricing](https://rokuv-cp.web.app/pricing) · [Privacy](https://rokuv-cp.web.app/privacy)

</div>

---

## Why ROKUV?

Autonomous coding agents (**Cursor**, **Claude Desktop**, **Windsurf**, **OpenCode**) can write code quickly — but giving an agent a raw GitHub token lets a single bad command delete remote branches or mutate repositories without recovery.

**ROKUV** sits between your coding agent and GitHub:

1. **Flow** — Agents invoke ROKUV over MCP (`npx rokuv mcp`) using scoped, tenant-bound Personal Access Tokens (`rkv_pat_...`). Raw GitHub App credentials never leave the server.
2. **Control** — Deterministic policies allow, deny, or pause mutations in `WAITING_APPROVAL` for two-phase human sign-off.
3. **Commit & Exact-SHA Recovery** — Before destructive actions (e.g. `github.branch.delete`), ROKUV captures an immutable recovery anchor (`refs/rokuv/recovery/{transactionId}`) pointing to the exact original commit SHA and seals a SHA-256 Merkle audit receipt.

---

## Quickstart

### 1. Install the GitHub App
Install the **ROKUV Control Plane** app on your GitHub account or organization:
- https://github.com/apps/rokuv-control-plane

### 2. Provision an Agent PAT
Sign in at https://rokuv-cp.web.app, create or select your workspace, and generate a scoped Agent PAT (`rkv_pat_...`) under **Agents** or **Settings → Security**.

### 3. Configure MCP (Cursor / Claude Desktop / Windsurf)
```json
{
  "mcpServers": {
    "rokuv": {
      "command": "npx",
      "args": ["-y", "rokuv", "mcp"],
      "env": {
        "ROKUV_API_URL": "https://rokuv.onrender.com/api",
        "ROKUV_API_KEY": "rkv_pat_<your-agent-token>"
      }
    }
  }
}
```

Or run the interactive CLI setup:
```bash
npx rokuv setup
```

---

## Documentation & Support

- **Operator Manual**: https://rokuv-cp.web.app/docs
- **Changelog**: https://rokuv-cp.web.app/changelog
- **Bug Reports & Feature Requests**: Open an issue in this repository.
- **Built by**: [Vrakon Technologies](https://vrakon-technologies.web.app) ([vrakontechnologies@gmail.com](mailto:vrakontechnologies@gmail.com))
