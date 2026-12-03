# README Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a concise Chinese README that explains the `news-reporting` Codex skill.

**Architecture:** The repository remains a single-skill package. `README.md` is reader-facing documentation; `SKILL.md` remains the machine-readable skill entrypoint and is not changed.

**Tech Stack:** Markdown, Git, GitHub.

## Global Constraints

- README uses Chinese only.
- Include purpose, scope, core principles, installation/use, and file description.
- Do not add a license, contributor guide, English copy, or dependencies.

---

### Task 1: Publish repository README

**Files:**
- Create: `README.md`
- Inspect: `SKILL.md`

**Interfaces:**
- Consumes: The reporting rules defined in `SKILL.md`.
- Produces: A GitHub-rendered Chinese landing page for repository visitors.

- [ ] **Step 1: Write the expected README content contract**

The document must include the headings `简介`、`适用范围`、`核心原则`、`安装与使用` and `文件说明`; it must identify `SKILL.md` as the core file.

- [ ] **Step 2: Verify the repository does not yet contain README.md**

Run: `Test-Path -LiteralPath README.md`

Expected: `False`.

- [ ] **Step 3: Create README.md with the approved Chinese structure**

Write the project purpose, supported and unsupported use cases, five reporting safeguards, Codex skills-directory installation, automatic/explicit invocation, and the `SKILL.md` file role. Do not alter `SKILL.md`.

- [ ] **Step 4: Verify content contract and renderability**

Run: `rg -n '^## (简介|适用范围|核心原则|安装与使用|文件说明)$|SKILL.md' README.md`

Expected: Every required heading and `SKILL.md` reference appears; Markdown contains no unfinished placeholders.

- [ ] **Step 5: Commit and push**

Run: `git add README.md && git commit -m "Add Chinese README" && git push`

Expected: `main` and `origin/main` point to the new commit.
