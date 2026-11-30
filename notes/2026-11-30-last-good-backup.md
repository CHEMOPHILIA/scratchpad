# A new backup candidate is not the new last-known-good

2026-11-30 · **Draft**

A backup file's existence does not establish that it is intact and restorable. Keep the last verified recovery point until the candidate passes independent checks.

```python
def promote(candidate_verified, restore_checked, last_good):
    if candidate_verified and restore_checked:
        return "PROMOTE_CANDIDATE"
    return last_good
```

**Implemented idea:** Hash-based backup checking, restoration tests, and withholding promotion when verification is incomplete.

**Limit:** Equal checksums of two copies do not establish remote durability or a successful end-to-end restore.
