# e200-library-rules-2026-11-24

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000151 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-24T18:40:45Z |
| Merkle root | `d53bce61ecd48fb588fc3d7c6341a599233c9e1b6fd7ac8095fa800e55000e64` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **see the bundle report** |
| Files | 10 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e200-library-rules-2026-11-24/`.

## Contents

- `ANALYSIS.json`
- `E200_REPORT.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PREREGISTRATION.json`
- `SALTS.json`
- `SIGNATURE.json`
- `raw_main.jsonl`
- `raw_rep.jsonl`
- `verify_e200_offline.py`
