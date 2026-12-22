# Workflow patches

Changes to `.github/workflows/` that could not be committed directly (the lane that prepared them was not allowed
to write that directory). Apply from the repository root, check, and commit:

```sh
git apply docs/workflow-patches/0001-ci-audit-and-action-bumps.patch
npm run check:workflows
git rm -r docs/workflow-patches
git add .github/workflows && git commit -m "ci: npm audit job; bump pinned actions"
```

## 0001-ci-audit-and-action-bumps.patch

- `ci.yml`: a new `audit` job runs `npm audit --audit-level=high` on the lockfile (no `npm ci`, so no dependency
  code runs; `contents: read` only). It fails the build on a high or critical advisory.
- All three workflows: `actions/setup-node` v7.1.0 → v7.2.0, `actions/download-artifact` v7.0.0 → v8.0.2 (v8 fails
  on a digest mismatch by default), `actions/upload-pages-artifact` v5.0.0 → v5.0.1. Every action stays pinned to a
  full commit SHA with a version comment; `npm run check:workflows` passes on the patched files.
