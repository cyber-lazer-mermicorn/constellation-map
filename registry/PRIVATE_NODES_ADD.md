# Private nodes added 2026-08-31

Add to `registry/nodes.yml` (visibility: private, no url):

```yaml
  - id: control_plane_private
    name: mermicorn-control-plane
    kind: control_plane
    visibility: private
    role: Private governed operations dashboard and provider integrations
    capability: [ops, providers]
    next: No public URL; do not expose in public maps as reachable
  - id: rental_engine
    name: cherry-rental-engine
    kind: vertical
    visibility: private
    role: Host-scoped short-term rental booking, iCal, Stripe, calendar
    capability: [rental, booking]
    next: Keep private until product surface is intentional
  - id: remediation_archive
    name: portfolio-remediation-archive
    kind: ops
    visibility: private
    role: Durable remediation, production rollout, and validation records
    capability: [remediation, validation_records]
    next: Private evidence only; no public leakage
```

Edges:

```yaml
  - {from: control_plane_private, to: command_board, relation: pairs_with, note: "Private ops plane; public command-board is the visible surface"}
  - {from: rental_engine, to: commerce, relation: uses_engine, note: "Private vertical; commerce patterns only in public"}
  - {from: remediation_archive, to: grove, relation: informs_private, note: "Remediation history stays private"}
  - {from: remediation_archive, to: portfolio, relation: supports_private, note: "Validation records for portfolio claims"}
```

Local validate after merge: `python scripts/validate_map.py` → ok (52 nodes, 71 edges).
