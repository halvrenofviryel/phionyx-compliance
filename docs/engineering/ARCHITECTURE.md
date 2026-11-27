# phionyx-compliance — engineering architecture

Private consolidation inspection: 27 November 2026. Existing normative and
historical documents retain their versions; this is a current developer map.

v0.1.1 read-only evidence-to-framework draft report adapter over RGE v0.2 chains.

## Code and ownership

| Surface | Responsibility |
|---|---|
| `src/phionyx_compliance/chain_view.py` | ChainView, tri-state VerifyResult, measurement provenance and producer-version floor. |
| `src/phionyx_compliance/mapping.py, templates.py` | Field mappings and framework template resources. |
| `src/phionyx_compliance/renderer.py, cli.py` | Draft Markdown/JSON rendering and reviewer CLI. |

## Contract flow

Existing chain -> compatible MCP verifier -> dimension-separated evidence/provenance -> mapping -> draft report. No chain mutation or re-signing.

## Implementation and assurance limits

Producer >=0.2.1 is a correctness floor because older positive results omit signature dimensions. Missing/unverified evidence cannot become positive assurance. Framework mappings are review inputs, not legal or compliance certification.

## Integration and review discipline

GAC–GCA owns its identity, durable cognitive state and learned methods. These
components retain their own domain/evidence ownership; optional model or framework
state never becomes GAC identity by being imported. Treat model proposals and
self-reports as fallible attributed data. Integrity/signatures do not establish
semantic truth, effective enforcement or independent observation.

A reviewer should inspect the named interface, negative controls, dependency
version and actual output before accepting a change. Preserve old failures and
source pins. This guide records inspected implementation; it does not activate
all integrations or establish customer readiness.
