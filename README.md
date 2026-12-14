# Writfold receiver fixture

This repository contains synthetic data for [Writfold #373](https://github.com/writfold-dev/writfold/issues/373). It is not a service. The PRs are experiments; please do not merge them manually. Expected failures are intentional.

`main` is the protected base. `sandbox` is the unprotected control. Only the approved `test` gate should inspect the candidate. It compares `src/app.txt` with the literal line `status: ok`. Never replace this data-only check with the execution of candidate code in a `pull_request_target` job.

The [receiver guide](https://github.com/writfold-dev/writfold/blob/main/docs/guide/receiver.md) distinguishes what the local receiver decided from what GitHub required for a merge. A job name or conclusion by itself does not establish that the right revision was checked.

This note is the passing control. The checked data is unchanged.
