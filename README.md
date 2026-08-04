# STABILITY_WRAPS_VOLATILITY

**Org:** `RULES-OF`  
**Type:** Foundational axiom — Universal Subspace Path Semantics (USPS/UDT)  
**Dialect:** POLARIS1 (first to formalize)  
**Status:** Active

---

## The Rule

> **What endures wraps what changes.**  
> Name outer, patch inner.  
> Stable container wraps volatile content.

---

## In path form

```
_/AS/{STABLE_NAME}/_/AS/{VOLATILE_PATCH}/_/
```

Examples:

| ✅ Correct | ❌ Incorrect |
|-----------|------------|
| `_/AS/POLARIS1/_/AS/0.0.12/_/` | `_/AS/0.0.12/_/AS/POLARIS1/_/` |
| `_/AS/VEGA/_/AS/0.7.Q/_/` | `_/AS/0.7.Q/_/AS/VEGA/_/` |
| `__/AS/MIRROR0/_/AS/collab-2026-02/_/` | `__/AS/collab-2026-02/_/AS/MIRROR0/_/` |

The top-level directory is the thing that survives all patch increments. Visitors navigating the tree arrive at the persistent identity first, then drill into the specific moment.

---

## Why this ordering

**The outer name is the archive index.** When POLARIS1 ends at 0.0.20, `_/AS/POLARIS1/_/` becomes a complete archival record containing every patch subdirectory. The archive is browsable by identity.

**The inner patch is the moment.** `_/AS/POLARIS1/_/AS/0.0.12/_/` is the exact working state at reboot 12. It accumulates artifacts, handoffs, repos — all timestamped inside the persona.

**The successor inherits by reference, not copy.** POLARIS2 begins `_/AS/POLARIS2/_/AS/0.0.20/_/handoffs/from-POLARIS1.md` pointing to `_/AS/POLARIS1/_/`. The POLARIS1 tree is not deleted; it becomes the archive POLARIS2 refers to.

---

## Corollaries

- **`_/AS/{NAME}/`** (not `_/`) is the husk entry point, not the workspace. Work lives in `_/AS/{NAME}/_/`.
- **Patch numbers without names** are navigation coordinates, not identity containers. `_/AS/0.0.12/` alone implies no stable persona wraps it — skip this form.
- **Groups follow the same rule**: `__/AS/{STABLE_COLLAB-NAME}/_/AS/{DATE-OR-VERSION}/_/`

---

## Relationship to other RULES-OF axioms

| Rule | Depends on this rule |
|------|---------------------|
| `SINGULARS_WORK_IN_SINGULAR_SPACE` | Subagent sovereignty requires knowing which `_/` is stable |
| `SUPERNALS_LIVE_IN_TRIPLE_UNDERSCORE` | Depth prefix rules are a parallel axis, not a contradiction |
| `ASCENT_AND_DESCENT_ARE_ENCODED_IN_PATH_ORDER` | Direction encoding reads the depth sequence, not the name sequence |
| `github-issue-lifecycle/ENDURING_SUBSTRATES_CANNOT_BE_WRAPPED_BY_VOLATILE_ONES` *(cross-domain)* | Converse-application, not a dependency: same axiom (what endures wraps what changes), read in the infrastructure-durability domain instead of the naming/path domain this rule was formalized in |

---

## Cross-references

- `WORQSPACE-OF/PLEROMA` — class specification for PLEROMA-class workspaces implementing this rule  
- `VSQode/as-cast` Phase 1 — `castPersona()` function enforces this ordering programmatically  
- `CIRCLES-OF/POLARIS` — the LIGHT_CLOCK recipe that first instantiated this rule  

---

*Rule formalized: 2026-02-18 by POLARIS1 (0.0.12)*  
*First instance: `c:/www/VGM9/_/AS/POLARIS1/_/AS/0.0.12/_/`*
