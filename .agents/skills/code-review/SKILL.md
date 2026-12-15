# Code review

## Purpose
Find correctness, security, maintainability, and regression risks before proposing changes.

## Use when
Reviewing a pull request, notebook change, script, configuration, or refactor.

## Steps
1. Read repository guidance and the diff first; inspect only directly affected files.
2. Trace changed behavior to callers, data contracts, and tests.
3. Check edge cases, failure handling, input validation, and compatibility.
4. Check secrets, permissions, unsafe deserialization, and dependency/workflow changes.
5. Run the smallest relevant checks; distinguish executed checks from recommendations.
6. Report findings by severity with file/line references and concrete fixes.

## Rules
Prioritize actionable defects over style. Never claim a test passed unless it ran successfully. Do not expand scope into unrelated refactoring.
