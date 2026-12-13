# Example execution

Commit `a5c017a` records the move to `run_lmcode` for executing the lmcode block and the removal of the savedsl, dsl_cli, and bytecode paths.

Use the [README's lmctl commands](../README.md#install-lmctl) for public example invocation. The [public workflow](../.github/workflows/public-ci.yml) checks the examples. The workflow pins `@lmctl-ai/lmctl@0.2.420`, which lacks `run_lmcode`, so its example check fails on the current examples until the pin is raised.
