---
name: tdd
description: Test-driven development rules for writing tests and the red-green loop. Use when implementing a feature, fixing a bug, adding or changing tests, or deciding where and how to test code.
user-invocable: false
---

# Test-Driven Development

TDD is the red -> green loop. This skill covers what makes that loop produce tests worth keeping. For project-specific approaches, tooling, and test commands, read `docs/agents/testing.md` if it exists.

## What a good test is

Tests verify behavior through public interfaces, not implementation details. Code can change entirely; tests shouldn't. A good test reads like a specification ("user can checkout with valid cart") and survives refactors because it doesn't care about internal structure.

## Seams: where tests go

A **seam** is where a module's interface lives: a place you can alter or observe behavior without editing inside the module. Callers and tests cross the same seam, so tests live at seams, never against internals.

**Feature work: test only at pre-agreed seams.** Before writing any test, propose the seams under test, each with a one-line note on what it catches and what it misses, and confirm them with the user. Agreeing seams up front puts testing effort on critical paths and complex logic instead of every edge case. When the shape of the interface itself is in question, propose one or more interfaces with a one-line tradeoff each and confirm the choice before proceeding.

**Bug fixes skip the confirmation.** See [Bug fixes](#bug-fixes).

## Rules of the loop

- **Red before green.** Write the failing test first, then only enough code to pass it. Don't anticipate future tests or add speculative features.
- **Watch it fail for the right reason.** Run the test and check the failure is the missing behavior, not a typo, import error, or broken setup. A test you haven't seen fail proves nothing.
- **One slice at a time.** One seam, one test, one minimal implementation per cycle. Each test is a tracer bullet that responds to what the last cycle taught you.
- **Refactoring is not part of the loop.** It belongs to the review stage, not the red -> green cycle.

## Bug fixes

1. Write a regression test at the seam where the bug is observable to a caller.
2. Run it and confirm it fails because of the bug, reproducing the reported symptom.
3. Fix the code with the minimal change that makes it pass.

If the bug can't be reproduced at a public seam, tell the user rather than testing internals.

## Anti-patterns

- **Implementation-coupled**: mocks internal collaborators, tests private methods, or verifies through a side channel (querying the database instead of using the interface). The tell: the test breaks on a refactor that didn't change behavior.
- **Tautological**: the assertion recomputes the expected value the way the code does (`expect(add(a, b)).toBe(a + b)`), so it passes by construction. Expected values must come from an independent source of truth: a known-good literal, a worked example, the spec.
- **Horizontal slicing**: writing all tests first, then all implementation. Bulk tests verify imagined behavior, test the shape of things rather than user-facing behavior, and commit to test structure before you understand the implementation.

## Mocking

Mock only at system boundaries, as a last resort. Never mock the code under test or anything within your control. Prefer real instances of databases and common services in integration tests. When a boundary must be replaced, use a fake implementation rather than a mocking library, and share a fake across tests once it is used in three or more places.

## Test arrangement

Use arrange-act-assert, separated by one blank line:

```typescript
test('user sees only their assets', async () => {
    await writeAssets([
        {id: '1', user: 'A', value: 100},
        {id: '2', user: 'B', value: 200},
    ]);

    const got = await fetchAssets({user: 'A'});

    expect(got).toEqual([{id: '1', user: 'A', value: 100}]);
});
```

Use parameterized tests when several cases share one shape:

```typescript
test.for([
    {input: 'a@b.co', want: true},
    {input: 'a@', want: false},
])('isEmail($input) -> $want', ({input, want}) => {
    expect(isEmail(input)).toBe(want);
});
```
