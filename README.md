<h1 align="center">BOL — The infrastructure is the network.</h1>

<p align="center">
BOL's goal is verifiable storage across independently owned machines—designed for AI teams and regulated businesses that need trustworthy data integrity, storage evidence, and auditable durability.
</p>

<p align="center">
  <a href="https://iambol.com">Official website</a> ·
  <a href="#whats-in-this-repository">What's here</a> ·
  <a href="docs/dev_journal/2026-12-12_customer_application_authentication.md">Latest engineering journal</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#get-involved">Get involved</a> ·
  <a href="LICENSE">MIT License</a>
</p>

**STORE → DISTRIBUTE → VERIFY → PROVE → RECOVER**

BOL is an early-stage, MIT-licensed prototype. It is **not production-ready**. This checkout contains a single-machine control-plane prototype with simulated storage nodes.

Storage-path security hardening is incomplete. Don't expose this prototype to untrusted users or use it with sensitive data.

> **Read this first:** this repository contains BOL's public control-plane prototype. The later Phase 12–14 work described in the [development journals](docs/dev_journal/) — the authenticated Node Agent, possession challenges and durability assessment — is **not included in this checkout**. Those journals describe work done outside this repository; you cannot reproduce it from this code.

## Why BOL?

Independent machines can contribute storage. Coordinating them takes more than recording where copies are supposed to exist.

BOL's core idea is to keep two questions apart:

- **Desired durability:** how many copies does policy require?
- **Provable durability:** which copies does the evidence actually support?

A replica record alone does not prove a node still has the bytes. Storage is the current focus; content delivery, distributed compute and AI infrastructure are longer-term goals.

## Who it's for

BOL's intended first market is teams that need to prove their stored data, not just store it:

- **AI teams** storing training datasets and model checkpoints that must stay intact and auditable.
- **Regulated businesses** that answer to auditors about the integrity and durability of their data.

This is a target market, not a commercially available or compliance-certified product.

BOL's possession challenges (documented in the journals; not in this checkout) verify **stored bytes**: that a node returned the expected content when challenged. It does not establish where training data originated, whether a model was trained on it, or the physical location or continuous custody of a copy. Dataset provenance requires additional systems.

## What's in this repository

A single FastAPI control node backed by PostgreSQL. It runs everything on one machine and simulates nodes as database records and local folders.

| Area | What the code does |
| --- | --- |
| Nodes | Register nodes, heartbeats, online/offline status, capacity reports, simulated node failure and failover. |
| Files and chunks | Upload files, split them into chunks, place chunks on nodes, rebuild files from chunks. |
| Replicas | Create and materialize chunk replicas across nodes. |
| Integrity | SHA-256 checksums per chunk, verify files/chunks, simulate corruption, rebuild corrupt chunks from replicas. |
| Encryption | Fernet encryption of uploaded files before chunking, and decryption on download. |
| Validators | Read-only database checks for orphans, duplicates, primaries and healthy copies (`validators/`, `scripts/`). |
| Auth | One shared API key (`X-API-Key` header) on every endpoint. |

Not in this repository: a separate node agent, real network transfer between machines, possession challenges, freshness policy, schedulers or automatic repair.

## Quick start

Read the security warning at the top of this README before running locally.

Controlled private testing of the full BOL network happens only in a separately verified, isolated environment and requires explicit approval. This prototype is not a test network for outside participants.

Requires Python 3.10+ and PostgreSQL.

```bash
pip install -r requirements.txt
cp .env.example .env        # then set DB_* and BOL_API_KEY
uvicorn app:app --reload
curl -H "X-API-Key: <your key>" http://127.0.0.1:8000/
```

Tables are created on startup if they don't exist.

Run the smoke tests (no database needed; the connection is mocked):

```bash
pip install -r requirements-dev.txt
pytest
```

## Known limitations

- Single control node; "nodes" are simulated on one machine.
- Encryption keys are stored in the same database as the file records. Don't use this for real secrets.
- One shared API key; no per-node identity in this code.
- Test coverage is a small smoke suite only.
- No automated scheduling, renewal or repair.

## Customer application milestone

BOL is developing its customer application separately alongside infrastructure security hardening. The customer application is not included in this public prototype checkout. In a controlled local environment, it displayed synthetic file listings scoped to the signed-in account. The founder first signed in successfully with a test account on December 10. Controlled local authentication and synthetic account isolation verification were accepted on December 12. Hosted deployment and live-storage integration remain future work. The first 20 invited testers remain the objective for a future controlled private beta.

## Development journals

The [journals](docs/dev_journal/) record the project's design work phase by phase, including later work (Phases 12–14D) whose code is not public. Treat them as design notes and progress reports, not as documentation for this checkout.

## Explore the network vision

**Concept simulation—not a live or certified network.** Statistics are simulated, and depicted failover behavior illustrates the intended architecture rather than delivered Phase 14 automatic repair.

[![BOL network concept visualization](bol-network-visualizer.png)](https://bol-network-visualizer.asirpal11.chatgpt.site)

[Open the interactive concept visualization](https://bol-network-visualizer.asirpal11.chatgpt.site)

**Next public visual asset:** a sanitized possession-challenge demonstration showing BOL's byte measurement, historical proof and the unconfigured freshness limit. This is the highest-priority planned visual.

## Roadmap

| Stage | Description |
| --- | --- |
| Public prototype (this repo) | Single-node control plane: chunking, replicas, checksums, encryption, simulated failover |
| Phases 11–14D | Documented in journals; code not public |

### Engineering roadmap

BOL follows a seven-stage engineering plan. The stages overlap, and a stage is only marked complete when there is evidence for it.

| # | Stage | Status |
| --- | --- | --- |
| 1 | Architecture audit | In progress |
| 2 | Documentation | Ongoing |
| 3 | Security hardening | **Current focus** |
| 4 | Possession freshness and renewal | Planned |
| 5 | Adversarial certification for controlled deployment | Planned |
| 6 | Release preparation | Planned |
| 7 | Controlled first deployment | Planned |

Adversarial certification and release preparation both come before any deployment. The earlier [Phase 14D closeout](docs/dev_journal/2026-10-22_phase14d_certification_infrastructure.md) was bounded engineering verification, not stage 5. Automated repair is a later goal and isn't part of the freshness and renewal stage.

### The broader direction

**Storage → Verified possession → AI datasets & model checkpoints → Automated recovery → Broader distributed infrastructure**

Automated repair is a later goal and isn't part of the current work.

Storage is today's foundation. The interoperability direction spans **AWS, Azure, GCP, on-premises and BOL-native infrastructure**. S3 compatibility is one planned interface, not BOL's platform identity or a delivered integration claim. Content delivery, edge infrastructure, distributed compute, AI inference and broader AI infrastructure remain longer-term goals.

BOL explores voluntary participation by independent operators using existing hardware. Future concepts include a dedicated BOL Node OS, purpose-built devices and compensation for verified contributions. These are vision items, not current product or earnings promises.

Distribution, resilience, security, simplicity and participation guide that work.

## Follow the engineering

- [December 12 — Customer Application Foundation and End-to-End Authentication Verification](docs/dev_journal/2026-12-12_customer_application_authentication.md)
- [November 23 — Security Hardening Checkpoint](docs/dev_journal/2026-11-23_security_hardening_checkpoint.md)
- [November 12 — Engineering Operating Procedure](docs/dev_journal/2026-11-12_engineering_operating_procedure.md)
- [Phase 14D — Certification Infrastructure](docs/dev_journal/2026-10-22_phase14d_certification_infrastructure.md)
- [Phase 14C — Bounded Remote Possession Measurement](docs/dev_journal/2026-09-28_phase14c_remote_measurement_campaign.md)
- [Phase 14C — First Real Remote Possession Challenge](docs/dev_journal/2026-09-23_phase14c_real_remote_possession.md)
- [Phase 14 — Durability & Possession Assurance](docs/dev_journal/2026-09-20_phase14_durability_possession_assurance.md)
- [Phase 13 — Verified Replication Trust](docs/dev_journal/2026-09-19_phase13_verified_replication_trust.md)
- [Phase 12 — Replica Verification](docs/dev_journal/2026-09-19_phase12_replica_verification_complete.md)
- [Phase 12 — Node Agent Storage Protocol](docs/dev_journal/2026-09-18_phase12_node_agent_storage_protocol.md)
- [Phase 11 — Replica Trust](docs/dev_journal/2026-09-11_phase11_replica_trust.md)
- [All development journals](docs/dev_journal/)
- [Architecture](docs/architecture.md)

Whitepaper: in development.

## Get involved

**⭐ Star BOL to support the project and help others discover it.**

- Follow the development journals and choose your preferred GitHub notification settings.
- Explore the architecture and raise focused questions through [GitHub Issues](https://github.com/adityasirpal/BOL/issues).
- Suggest documentation improvements or discuss the scope of a proposed contribution before starting substantial work.

## Engineering Credits

- [Aditya Sirpal](https://github.com/adityasirpal) — Founder, CEO & Lead Engineer.
- [OpenAI Codex](https://github.com/codex) — AI-assisted engineering.
- [Anthropic Claude](https://github.com/claude) — AI-assisted engineering.

Building the Future of the Internet.

## License

BOL's public repository is licensed under the [MIT License](LICENSE).

> The Internet connected people.
>
> Cloud computing connected applications.
>
> BOL explores connecting infrastructure itself.
