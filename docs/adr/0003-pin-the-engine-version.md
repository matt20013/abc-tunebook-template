# 0003. Pin the engine to an exact version

- **Status:** Accepted, recorded retrospectively
- **Decided:** February 2026
- **Reasoning:** Inferred

## Context

Tunebooks are copies of this template, so their owners should not see output change because the engine did. The engine offers exact versions and floating tags such as `v1`.

## Decision

Use an exact version: `matt20013/abc_docker@v1.4.0`.

## Consequences

- A tunebook uses the same engine release until its owner changes the version.
- Fixes to the engine do not arrive automatically.
- Do not switch to `@v1` for now. As of v1.4.0 there is no engine image with that tag, so the build would fail. See the [engine's ADR 0005](https://github.com/matt20013/abc_docker/blob/master/docs/adr/0005-release-please-and-version-matched-images.md).
