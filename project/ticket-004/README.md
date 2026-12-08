# Ticket 004: Add goal.yaml for governed Python release lifecycle

- **ID**: ticket-004
- **Owner**: unresolved:human
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-08

## Goal and scope

Add canonical `goal.yaml` declaring `versioning.files` (`VERSION`, `pyproject.toml:version`), `governance.delivery.require_goal_a: true`, and `strategies.python` publishing configuration to satisfy `wellmanifest/python` `PYTHON-GOAL-001`. Linked GitHub issue: `dockuri/urirun-connectors-toolkit#4`.

## Acceptance criteria

- [x] AC-01: `goal.yaml` passes `wellman.python_pack_checker.check_python_pack` with zero findings.
- [x] AC-02: `./project/governance-check.sh` passes cleanly (`GOV-PASS`).

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.
