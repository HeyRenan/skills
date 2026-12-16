---
name: mr-test
description: Reads a GitLab merge request, plans a few happy and non-happy path tests for what code reading cannot prove (visual and behavior), and runs them in a browser with minimal tokens. Use when the user asks to test, QA or validate an MR.
argument-hint: <mr url or number> [--auto] [--full]
---

# MR test

Input: $ARGUMENTS. No MR given: use the MR of the current branch.

`--auto` skips the plan approval. `--full` removes the 6-test cap.

No subagents. Never read what a previous step already answered.

## 1. Read
- MR description, then changed file list with stats.
- Diff only of files that change rendering or behavior. Skip lockfiles, build output, minified files.
- Linked Wrike task: read its acceptance criteria.

## 2. Plan
- Max 6 tests, ranked by risk, about 2 happy and 4 non-happy (empty, long content, missing media, duplicates, mobile, wrong input).
- Only visual or runtime behavior. If reading the code proves it, it is not a test.
- Nothing visual or behavioral in the MR: say so and stop.
- Show one line per test: type, action, expected result. Wait for approval unless `--auto`.

## 3. Prepare
- Run `gitlab-mr-setup` only if the branch is not checked out and built.
- Missing content: create one temporary page holding all scenarios, on the local environment only. Never create data on staging or production.

## 4. Run
- Follow `ui-check`: DOM and computed-style assertions, batched in as few calls as possible.
- Screenshot only on failure or when visual judgement is required, cropped to the element.
- `figma-compare` only if the MR or task links a design.

## 5. Report
- ✅ one line per passing test.
- ❌ steps, expected, actual, cropped screenshot.
- ⚠️ could not test, with the reason.
- Delete the temporary content, even if a test failed.
- Post on the MR only if the user approves, via `gitlab-mr-comment`.
