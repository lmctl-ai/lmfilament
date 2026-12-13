# Build and test

Use Node 24 and the lmctl package to run examples from the public checkout. The [README Build section](../README.md#build) describes prerequisites for the private host build.

```bash
npm install -g @lmctl-ai/lmctl
lmctl autorun examples/ball-stick.lms
```

The [public workflow](../.github/workflows/public-ci.yml) runs on manual dispatch. It installs the compiler and released hosts, checks README links, images, and raw autorun targets, then runs `lmscript --check` on public examples with available hosts. The host installer supplies the workflow's list of unavailable examples. The workflow pins `@lmctl-ai/lmctl@0.2.420`, which lacks `run_lmcode`, so its example check fails on the current examples until the pin is raised.
