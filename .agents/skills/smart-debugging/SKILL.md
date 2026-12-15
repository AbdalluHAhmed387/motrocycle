# Smart debugging

## Purpose
Diagnose failures with minimal context and reproducible evidence.

## Use when
A test, notebook cell, build, app, dependency, or workflow fails.

## Steps
1. Capture the exact error and command; remove secrets and personal data from logs.
2. Identify the smallest failing unit and inspect its inputs and recent changes.
3. Form one falsifiable hypothesis at a time.
4. Reproduce with a targeted command or minimal fixture; avoid running unrelated notebooks or network calls.
5. Apply the smallest fix, add a regression test, and rerun the failing check.
6. Summarize root cause, change, and remaining uncertainty.

## Rules
Do not guess based on symptoms alone, repeat known-successful commands, or suppress errors to make checks green.
