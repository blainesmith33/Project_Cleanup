# Project Cleanup

Project_Cleanup is the durable control repository for the overall project and repository reconciliation effort. It records and coordinates:

- project inventory;
- repository reconciliation;
- comparison of local and GitHub state;
- recovery of local-only work;
- duplicate-repository cleanup;
- repository-directory normalization;
- project governance and continuity cleanup; and
- progress tracked through the master action list.

Potentially destructive cleanup operations must be based on recorded reconciliation evidence rather than assumptions. This repository preserves that evidence and the decisions derived from it.

The current baseline consists of the master action list and the dated reports in `reports/`, and recovery manifests in `recovery/`.
