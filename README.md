# RTR-3 — partitioning does not recover a bounded library

**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

Sealed evidence bundle: `rtr3-partitioning-2026-12-04`.

- OMEGA seal: **OMEGA-000001961** (ALLOWED)
- Merkle root: `None`

## Verify

```bash
cd bundle
python3 -I verify_rtr3_offline.py .
```

The verifier imports no CAIN code. A seal certifies re-verification at sealing time; it is not an
external review. See `bundle/LIMITATIONS.md` and `bundle/MANIFEST.json`.
