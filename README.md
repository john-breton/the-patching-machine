# the-patching-machine

Candidate security patches for open-source CVEs that have **no upstream fix**:
no merged commit and no open pull request.

Every patch in this repository was produced and checked this way:

1. **Preparation.** The affected source is checked out and the bug's root
   cause is researched. A proof of concept (PoC) is written and shown to
   trigger the bug on the unpatched code.
2. **Two independent generators.** Claude Mythos and Claude Opus 5.5 each
   write a fix without seeing the other's work. Each validates its fix with
   the PoC and the project's test suite.
3. **Blind review.** A fresh Claude Mythos agent receives both candidates,
   labelled anonymously. It re-applies each one to clean source, reruns the
   PoC and the tests, and tries to bypass the fix with variant PoCs. It then
   picks a winner or rejects both. A rejection sends written feedback back to
   the generators for another round, up to 3 rounds per CVE.
4. Only a patch the reviewer approves is committed here.

## Layout

```
<package>/<CVE-ID>/
  <CVE-ID>.patch   DEP-3 header plus a -p1 diff against the stated version
  README.md        vulnerability, root cause, fix, validation evidence,
                   applicability to other versions, review verdict
  poc/             proof of concept (benign payloads only)
```

## Status

| Package | CVE | Severity | Patched version | Verdict |
|---|---|---|---|---|
| x264 | [CVE-2025-25467](x264/CVE-2025-25467/) | Critical 9.8 (CISA-ADP); technically a 166-byte memory leak per failed encoder open | noble 2:0.164.3108+git31e19f9-1; applies to jammy, resolute, devel and upstream master | Approved, round 1, confidence high (generator: Claude Mythos) |
| pytorch | [CVE-2025-4287](pytorch/CVE-2025-4287/) | Medium 4.8 | 2.14.1; applies to 2.13.0, context-only backport to 2.3.0 and 2.8.0 to 2.12.1 | Approved, round 1, confidence high (generator: Claude Opus 5.5) |
| configobj | [CVE-2026-112300](configobj/CVE-2026-112300/) | Medium 6.9 | 5.0.6; applies to upstream 5.0.x and release branches, context fix for master | Approved, round 1, confidence high (generator: Claude Opus 5.5) |
| diskcache | [CVE-2025-69872](diskcache/CVE-2025-69872/) | Critical 9.8 (CISA-ADP); Red Hat 7.6, reporter 7.3, GitHub medium; needs write access to the cache directory | 5.6.3; applies to upstream master | Approved, round 2, confidence high (generator: Claude Opus 5.5, combining both round-1 designs; round 1 ended at medium confidence) |
| community.general (ansible 9.1.0) | [CVE-2026-87874](community.general/CVE-2026-87874/) | High 8.1 | 8.1.0; applies as-is to stable-8 (8.6.11), needs a reformatting backport for main and stable-12 to 14 | Approved, round 1, confidence high (generator: Claude Opus 5.5) |
| community.general (ansible 9.1.0) | [CVE-2026-87872](community.general/CVE-2026-87872/) | Medium 6.8 | 8.1.0; one-to-one port to main (helper renamed, files reformatted) | Approved, round 1, confidence high (generator: Claude Opus 5.5); validate_certs now defaults to true |
| pytorch | [CVE-2025-2148](pytorch/CVE-2025-2148/) | High 7.5 | 2.14.1; clean on 2.13.0, 2.12.0 and 2.12.1, test-hunk backport for 2.8.0 to 2.10.0, context refresh for 2.3.0 | Approved, round 1, confidence medium (generator: Claude Opus 5.5; both candidates were semantically identical C++) |
| pytorch | [CVE-2025-3136](pytorch/CVE-2025-3136/) | Medium 4.8 (VulDB CVSS 4.0; CVSS 3.1 is 3.3); needs code already running in the process | 2.14.1; applies with offsets on 2.8.0 to 2.13.0, one method-table context refresh on 2.3.0, regression test re-anchored on every older version | Approved, round 1, confidence high (generator: Claude Mythos); validated on a GPU-less mock-CUDA harness; reviewer recommends a separate follow-up patch for a neighbouring allocator bug |
| pytorch | [CVE-2025-55554](pytorch/CVE-2025-55554/) | Medium 5.3 (CISA-ADP); the NVD record has no 7.5 score of its own; silent sign flip, no crash or memory corruption found | 2.14.1; context refresh on 2.13.0, hand backport of the `TypeCast.h` hunk on 2.8.0 to 2.12.1, larger backport on 2.3.0 | Approved, round 1, confidence high (generator: Claude Opus 5.5); host and x86 vectorised float-to-int32/int64 casts now saturate, int8/int16/uint8 wraparound unchanged |
