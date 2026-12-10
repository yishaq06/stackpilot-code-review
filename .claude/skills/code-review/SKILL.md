---
name: code-review
description: Review a diff, branch, PR or file in a Laravel, Flutter or React project for the bugs AI agents and humans ship most often, ranked BLOCKER, MAJOR, MINOR, NIT. Use when asked to review code, a commit, a PR or "my changes".
---

<!-- StackPilot Free v1.0 · skill: code-review · https://whop.com/stackpilot-f697 -->

# Review code like a senior dev

1. Get the change. If the user named nothing, review `git diff` plus staged changes. If that is empty, review the last commit (`git show HEAD`).
2. Read the whole diff before writing anything.
3. Detect the stack from the files: `composer.json` or `*.php` → Laravel. `pubspec.yaml` or `*.dart` → Flutter. `package.json` with `react` or `*.tsx`/`*.jsx` → React. Use every checklist that matches.
4. Check the areas below. Only report real problems in the changed code.

## Any stack
- **BLOCKER** Secrets, tokens or passwords in code, logs or responses.
- **BLOCKER** User input reaching SQL, HTML, shell commands or file paths without validation or escaping.
- **MAJOR** Errors swallowed silently (empty `catch`, ignored promise or Future).
- **MAJOR** New behaviour with no test, or no test for the failure case.

## Laravel
- **BLOCKER** A route or action with no policy, gate or `authorize()` check. Records fetched by id without scoping to the current user (IDOR).
- **BLOCKER** `$request->all()` passed to `create()` or `update()`, or `$guarded = []`.
- **MAJOR** N+1 queries: relations used in loops, Blade `@foreach` or API Resources without `with()`.
- **MAJOR** Multi-step writes without `DB::transaction()`.

## Flutter
- **BLOCKER** `BuildContext` used after `await` without a `mounted` check.
- **BLOCKER** Controllers, streams, timers or animation controllers that are never disposed.
- **MAJOR** Network calls, parsing or controller creation inside `build()`.
- **MAJOR** `!` on values that can be null, or unchecked `as` casts on JSON.

## React
- **BLOCKER** `useEffect` with missing dependencies, stale closures, or no cleanup for subscriptions, timers and fetches.
- **BLOCKER** `dangerouslySetInnerHTML` with unsanitised content, or secrets shipped in the client bundle.
- **MAJOR** Index keys on lists that reorder, filter or insert.
- **MAJOR** `any`, unsafe `as` casts, or API data used without validation.

## Output format
For each finding:
```
[BLOCKER|MAJOR|MINOR|NIT] path/to/file:LINE
Problem: one sentence.
Fix: the code or the exact change.
```
End with one verdict line: "Ready to merge", "Merge after fixes" or "Needs rework", then the top three fixes.
Do not pad the review. If an area is clean, say nothing about it.

---
This is the free StackPilot sample: 4 to 5 checks per stack.
The full StackPilot packs have 20+ checks per stack, project rules for Claude Code, Cursor, Copilot and Codex, and 14 more skills: https://whop.com/stackpilot-f697
