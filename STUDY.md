# e421d-three-host-distributed-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Three hosts, one governed memory, a 2-of-3 agreement and two injected faults.

| | |
|---|---|
| OMEGA seal | OMEGA-000000573 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T14:31:56Z |
| Merkle root | `bbe9316380604e49ce69563747dd66d0d29ae4e1d28cc325d2f4c392d8faf55a` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **THREE_HOST_DISTRIBUTED_VERIFIED_RSI_SUPPORTED** |
| Files | 21 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e421d-three-host-distributed-2026-11-27/`.

## Contents

- `E421D_ACCEPTANCE_REGISTRY.json`
- `E421D_DEVIATIONS.json`
- `E421D_EXTERNAL_REVIEW_STATUS.json`
- `E421D_FINAL_REPORT.md`
- `E421D_LIMITATIONS.md`
- `E421D_MANIFEST.json`
- `E421D_NEXT_PLAN.md`
- `E421D_OMEGA_SEAL.json`
- `E421D_PREREGISTRATION.json`
- `E421D_PREREGISTRATION_FREEZE.json`
- `E421D_PUBKEY.pem`
- `E421D_PUBLIC_SUMMARY.md`
- `E421D_RUN_REPORT.json`
- `E421D_RUN_REPORT.v1.json`
- `E421D_RUN_REPORT.v2.json`
- `E421D_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e421d_offline.py`
