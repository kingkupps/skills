---
name: fill-in-blanks
description: Find every `FILL(claude)` marker, resolve any ambiguity with the user, fill in the code, suggest missing test cases, then review the touched code for bugs and simplifications.
disable-model-invocation: true
---

# Fill in Blanks

The user has left `FILL(claude)` comments where they want code written. Each marker is a comment whose instruction follows the marker on the same line and may continue on the comment lines directly after it:

```ts
function fetchWithRetry(url: string): Promise<Response> {
    // FILL(claude): retry up to 3 times with exponential backoff.
    // Only retry on network errors and 5xx, never on 4xx.
}
```

The instruction is the spec, and the surrounding code is its context: the enclosing signature, types, callers, and neighboring code all narrow what the instruction means.

## 1. Find the markers

If the user passed paths, search only those. Otherwise, search the changed files first: the modified, added, renamed, and untracked files that `git status` reports. Skip deleted files, and for renames search the new path. Don't compare against a base branch, since the work may sit on a stacked branch.

```sh
git status --porcelain --untracked-files=all | grep -Ev '^.?D' | sed 's/^...//; s/.* -> //' | xargs grep -Hn 'FILL(claude)'
```

If the changed files hold no markers, search the whole repo with `git grep -n --untracked 'FILL(claude)'`. Ignore matches inside this skill's own files and any other text that mentions the marker rather than using it.

List every marker found with its `file:line` and instruction before going further. If there are none, say so and stop.

## 2. Understand every marker

Read each marker in context before filling any of them: the enclosing function or block, the rest of the file, the types and functions it touches, its callers, and any tests for it. Read the glossary and decision records per the `project-documentation` skill if the repo has them. Note markers that depend on each other, such as one filling a function another calls.

Sort the markers into **clear** (one reasonable implementation, or the differences don't matter) and **ambiguous**. A marker is ambiguous when reasonable readings would produce behavior the user would notice: unspecified error handling, edge cases with more than one sensible answer, a choice between existing utilities or patterns, unclear scope, or an instruction that conflicts with the surrounding code.

Finding facts is your job, never the user's: look up how the codebase already does something rather than asking. The decisions are the user's.

## 3. Ask until every marker is clear

Ask about all ambiguous markers before filling anything, since one answer often settles several markers. Use `AskUserQuestion` in batched rounds, at most 4 questions per call. Name the marker by `file:line` and quote its instruction in each question, because the user may see only the question dialog. Put your recommended option first with "(Recommended)" in its label, and give each option a one-line tradeoff. Ask follow-up rounds until no marker is ambiguous.

## 4. Fill

Fill markers in dependency order. For each one:

- If a test for it is also marked `FILL(claude)`, follow the `tdd` skill: fill the test first, run it and watch it fail for the right reason, then fill the code until it passes.
- Otherwise fill the code directly.
- Match the surrounding code's conventions, and reuse existing utilities and types rather than writing parallel ones.
- Stay within what the instruction asks. If filling it properly needs a change elsewhere (a new parameter, a changed signature, a shared helper), make the smallest such change and call it out in the summary.
- Delete the marker comment once filled. Keep any part of the instruction that explains non-obvious rationale as a regular comment; drop the rest.

Run the project's tests and type checker when done, and fix what the fills broke. Summarize each filled marker in a line or two, with its `file:line`.

## 5. Suggest missing test cases

For each filled marker that wasn't itself a test, compare its behavior against the existing tests and list the cases most likely worth covering that aren't covered: error paths, boundary values, the edge cases settled in step 3, and branches the fill added. Rank them by value, give each a one-line note on what bug it would catch, and skip cases that only re-check the obvious. Say so plainly if coverage already looks sufficient.

Ask which cases to write, then write the chosen ones per the `tdd` skill. A test of code that already exists can't be watched failing first, so check instead that it would fail if the behavior it covers were broken.

## 6. Review and suggest improvements

Review every file that had a marker. Also look beyond those files for broader changes that would make the filled code simpler, such as an existing helper that could absorb new logic, a type that would remove a guard, or a caller that could be restructured to make a fill unnecessary.

Report findings ranked most severe first, in three groups:

- **Bug fixes**: incorrect behavior, in the filled code or code around it.
- **Simplifications**: the same behavior with less code or fewer concepts.
- **Improvements**: anything else worth changing, such as naming, error messages, or performance.

Give each finding its `file:line`, the problem in a sentence or two, and the suggested change, with a short code excerpt where it helps. Mark findings in code the user didn't ask to fill as such. Ask which to apply, apply the chosen ones, and rerun tests.

Finish by running the project's formatters, linters, and other static-analysis tools.
