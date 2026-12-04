# ksr18-external-task-bank-2026-12-02

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001628 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-02T04:48:51Z |
| Merkle root | `a1d6e33bbac828de7d6848d280efe856cdc48bb7320b09c0eac9371aa99735da` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **SUPPORTED** |
| Files | 11 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr18-external-task-bank-2026-12-02/`.

## Contents

- `KSR18_FREEZE.json`
- `KSR18_MODEL_TASKS.json`
- `KSR18_PREREGISTRATION.json`
- `KSR18_REPORT.json`
- `KSR18_ROWS.json`
- `KSR18_TAMPER_REPORT.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBKEY.hex`
- `SIGNATURE.json`
- `verify_ksr18_offline.py`
