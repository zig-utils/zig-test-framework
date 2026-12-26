---
name: test-framework-development
description: Develop or integrate zig-test-framework — Jest/Vitest/Bun-inspired Zig testing with matchers, lifecycle hooks, mocks, snapshots, fake timers, coverage, watch mode, sharding, randomized order, and JSON event protocol. Use when editing src/*.zig, tests/*_test.zig, docs/*.md, or running test-hooks, test-mocks, test-snapshots, test-time, and examples.
---

# zig-test-framework development

`zig-test-framework` exports the `zig_test_framework` Zig module and CLI runner
with Jest/Vitest/Bun ergonomics. Check `.zig-version` and `TOOLCHAIN.md` for
the active Zig toolchain pin.

## 1. Architecture map

- Core runner & discovery: [`src/lib.zig`](../../../src/lib.zig), [`src/suite.zig`](../../../src/suite.zig), [`src/pipeline.zig`](../../../src/pipeline.zig), [`src/discovery.zig`](../../../src/discovery.zig), [`src/test_loader.zig`](../../../src/test_loader.zig), [`src/cli.zig`](../../../src/cli.zig), [`src/config.zig`](../../../src/config.zig)
- Assertions, mocks, snapshots & timing: [`src/assertions.zig`](../../../src/assertions.zig), [`src/matchers.zig`](../../../src/matchers.zig), [`src/mock.zig`](../../../src/mock.zig), [`src/snapshot.zig`](../../../src/snapshot.zig), [`src/async_support.zig`](../../../src/async_support.zig)
- Execution & reporting: [`src/parallel.zig`](../../../src/parallel.zig), [`src/sharding.zig`](../../../src/sharding.zig), [`src/random_order.zig`](../../../src/random_order.zig), [`src/coverage.zig`](../../../src/coverage.zig), [`src/memory_profiler.zig`](../../../src/memory_profiler.zig), [`src/reporter.zig`](../../../src/reporter.zig), [`src/event_protocol.zig`](../../../src/event_protocol.zig)
- Reference docs: [`docs/`](../../../docs/) (`execution-pipeline.md`, `json-event-protocol.md`, `lifecycle-hooks.md`, `mocks.md`, `snapshots.md`, `dates-and-times.md`, `randomized-order.md`, `retries-and-repeats.md`, `watch-mode.md`)

## 2. Invariants

- **Deterministic reproducibility:** Randomized test ordering must be fully
  reproducible from its seed (`src/random_order.zig`, `docs/randomized-order.md`).
- **Versioned event protocol:** Preserve backward compatibility for
  `src/event_protocol.zig` and keep `docs/json-event-protocol.md` updated.
- **Portable listener wakeup & immutable snapshots:** Keep watch-mode/UI wakeups
  portable across macOS/Linux/Windows and support immutable reference strings in
  snapshot comparisons (`src/snapshot.zig`).

## 3. Verification commands

```bash
zig build test --summary all
zig build test-hooks
zig build test-mocks
zig build test-snapshots
zig build test-time
zig build examples
```

## 4. Commit conventions

- Push small conventional commits directly to `origin/main` as the human author,
  with no `Co-Authored-By` trailers.
