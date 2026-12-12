# Source parity: submission fork ↔ InfoTrust product repository

This repository is the AI4Elections submission copy of InfoTrust. It is **not connected to any deployment** and holds no
secrets. The product repository, which stays authoritative, is https://github.com/infotrust-ng/InfoTrust.

| Item | Value |
|---|---|
| Product release commit | `a4d1c0fefe7857784e81ef6f1bb8f00d153cefd0` (branch `release/ai4elections-rc1`) |
| Official template base | `47ea94a` (Rise-Networks-AI-Labs/-AI4Elections-Hackathon `main`) |
| Shared files, byte-identical | 401, listed with SHA-256 in [`source_manifest.sha256`](source_manifest.sha256) |
| Submodules (same commits) | `blockchain/contracts/lib/forge-std` @ `15b2df9`, `blockchain/contracts/lib/openzeppelin-contracts` @ `dbb6104` |

## Verify
```bash
# in this repository: every shared application, test, evaluation and documentation file
sha256sum -c docs/submission/source_manifest.sha256
# against the product repository
git clone https://github.com/infotrust-ng/InfoTrust && cd InfoTrust && git checkout a4d1c0fefe7857784e81ef6f1bb8f00d153cefd0
sha256sum -c /path/to/InfoTrust-AI4Elections/docs/submission/source_manifest.sha256
```

## Expected differences
| Path | Difference | Why |
|---|---|---|
| `README.md` | adds a short "submission copy" notice under the title | repository-specific README information |
| `.gitignore` | InfoTrust rules followed by the template's entries | keeps both repositories' rules |
| `render.yaml` | `autoDeploy: false` on each service | the submission copy must never deploy |
| `docs/HACKATHON_TEMPLATE_README.md` | the template's original `README.md`, moved unchanged | the root README describes the submission |
| `data/`, `docs/0*/`, `notebooks/`, `src/`, `tools/`, `requirements.txt` | official template files, unchanged | template history and structure preserved |
| `docs/submission/SOURCE_PARITY.md`, `source_manifest.sha256` | this record | parity evidence |
| not copied: `multi-agent-orchestrator/`, `AGENTS.md`, `blockchain/AGENT_BRIEF.md` | AI-agent coordination notes and prompts | internal engineering material, no application code |
| not copied: `backend/app/modules/ai/INTEGRATION_RELEASE.md`, `backend/app/modules/ai/QA_PRODUCTION_READINESS.md`, `Docs/*.pdf` | internal engineering reports and team planning documents | internal material; `QA.md` still mentions the readiness report |

No application, test, migration, evaluation, workflow or safety file differs, so behaviour is identical. Other module
notes (for example `backend/app/modules/ai/*.md`) are kept and may mention local development paths.
The InfoTrust Git history is **not** imported: earlier product commits contain the full text of public INEC pages whose
redistribution licence is unconfirmed (see `DATASHEET.md`).
