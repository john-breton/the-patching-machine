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
