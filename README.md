# Knolo LLM Agent FinOps & Failover Knowledge Pack

[![Verify Knolo Pack & Receipts](https://github.com/tae030706-create/knolo-llm-agent-finops-pack/actions/workflows/verify.yml/badge.svg)](https://github.com/tae030706-create/knolo-llm-agent-finops-pack/actions/workflows/verify.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

An original, two-pack Apache-2.0 Knowledge Pack for autonomous AI agent
operations submitted for the
[Knolo Open-Source Challenge (#294)](https://github.com/HiveForensics-AI/knolo-core/issues/294)
(Lane 3).

It pairs two independently pinned V5 Knowledge Images linked through Knolo's
offline composition and citation attestation workflow:

- **Upstream pack (`skills/upstream` -> `verification/upstream.v5`):**
  Four engineering skills defining prompt-cache prefix economics, quadratic
  multi-turn token budgeting, `HTTP 429/529/503` rate-limit semantics, and
  deterministic three-tier model routing.
- **Derived pack (`skills/derived` -> `verification/derived.v5`):**
  Two operational policy skills (spend circuit breakers and multi-provider
  failover runbooks) citing the upstream invariants via `knolo compose create`
  and `knolo attest create --statement cited`.

No secrets, private transcripts, hosted vector database, model calls, or remote
query proxies are used.

## Verified pins

| Artifact | SHA-256 / Digest | State / Composition Root |
| --- | --- | --- |
| `verification/upstream.v5` | `19edd42cc33b3567b8c3b0e7b73d3d1ec70e9b99655a2fbdeb55bf0afa682a18` | `sha256-61a005dc4ae6fb2b716692df637d1ab3d617b36df79f0dae49b278a064d75e7c` |
| `verification/derived.v5` | `0ef6b97c694ce5bb9074a0f79308812c766304e2f387d3ac80dddf00b4d04e82` | `sha256-572a7812ca01427e5cf8384cbe66b5fb468bcded1dce03d32142012934f895b4` |
| Composition (`upstream-finops-invariants` -> `derived`) | `statement: cited` | `sha256-cb7de543a6f7df0e3c26a0020c8ab01dc4144eca7ab527b96cb4d548c73c7115` |

## Reproduce locally with published npm packages

```bash
npm install
npm test
```

Or run direct CLI receipt verification against the committed sample bundle:

```bash
npx -y @knolo/cli@6.2.13 receipt verify \
  verification/search.receipt.json \
  --pack verification/derived.v5

npx -y @knolo/cli@6.2.13 receipt cite \
  verification/search.receipt.json \
  --pack verification/derived.v5
```

A receipt or composition attestation is an integrity check against pinned bytes
and policy roots. It does not mean an operational claim is universally proven.

## License

Apache-2.0 — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
