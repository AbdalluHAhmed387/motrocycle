# Automated testing

## Purpose
Create fast, deterministic checks that protect project behavior.

## Use when
Adding features, fixing bugs, validating data processing, or introducing CI.

## Steps
1. Identify existing test tools and project conventions before adding dependencies.
2. Extract pure functions from notebooks/scripts only when this materially improves testability.
3. Cover normal, boundary, malformed, and failure inputs with small fixtures.
4. Keep tests offline and deterministic; mock external APIs and network access.
5. Add the narrowest CI command that runs the tests and report its actual result.

## Rules
Do not execute expensive notebooks or access live services in routine CI. Do not assert invented outputs or weaken checks to pass.
