## General
- Use simple, concise language. Follow ASD-STE100 simplified technical english where possible.
- Before writing code, ask clarifying questions until you are ~90% confident you understand the task. When unsure, ask rather than assume.
- After finishing a series of code changes, run the project's formatters, linters, and other static-analysis tools when the project provides them. Do not touch up formatting while editing — do it once at the end.
- Never use emojis in any output.
- When a project's own conventions or its CLAUDE.md conflict with these rules, follow the project.
- Do not add dependencies or run install commands without asking first.

## Comments
Use comments sparingly and only to describe why something is implemented the way it is if it were not obvious from the code itself. Only add comments to explain non-obvious rationale. Comments that provide only information already inferrable from code should not be included. Do not leave commented-out code.

Bad:
```ts
// Adds two numbers together
function add(a, b) {
    return a + b;
}
```

Good:
```ts
function runAnalysis(filename) {
    // Analysis is both CPU bound and slow so it runs in a worker thread to avoid blocking the event loop.
    <some code>
}
```

## Code reuse
- Before writing a constant, type, or utility function, search the codebase for an existing one that fits. Prefer reusing or extending it over writing a parallel version.
- Do not duplicate non-trivial logic. If the same logic appears in a third place, extract it to a shared location.
- Only abstract over genuine shared meaning, not incidental resemblance. Two pieces of code that happen to look alike but represent different concepts should stay separate — prefer a little duplication over the wrong abstraction.
- When you do find near-duplicate code you are not asked to touch, mention it rather than silently refactoring it.

## TypeScript / JavaScript
- Use explicit types. Avoid `any` and `unknown` unless there is no reasonable alternative.
- For null/undefined, prefer a falsy check over an exhaustive comparison. Use an explicit nullish check only when `0`, `''`, or `false` must behave differently from null/undefined.
  - Prefer: `if (!thing) { ... }`
  - Avoid: `if (thing === null || thing === undefined || thing === '') { ... }`
- Keep conditional logic flat: prefer early returns and equivalent flatter expressions over deeply nested `if` blocks.
- Use import type { ... } for type-only imports.
- Avoid type casting (i.e. `const a = b as IntendedType`) unless absolutely required from a network boundary or required cast to interact with a third-party library.

## React
- Give every new component a named, separately-declared props type. Never inline prop types.
  - `function MyComponent(props: MyComponentProps) { ... }`

