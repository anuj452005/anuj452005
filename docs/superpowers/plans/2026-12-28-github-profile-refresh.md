# GitHub Profile Refresh Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the generic GitHub profile with an evidence-backed engineering portfolio and make ReCall's key documentation easier to reach.

**Architecture:** The username profile repository owns the public portfolio content, while the existing ReCall repository retains project documentation. Validation uses Markdown linting, link checks, repository diff review, and ReCall's existing checks for the test-count claim.

**Tech Stack:** GitHub Flavored Markdown, Git, markdownlint-cli2, Python link validation, npm, TypeScript, Vitest, Wrangler.

**Spec:** `docs/superpowers/specs/2026-12-28-github-profile-refresh-design.md`

## Global Constraints

- Use only verified experience, project capabilities, and metrics.
- Keep the presentation concise and GitHub-compatible.
- Preserve ReCall's complete setup, deployment, security, and testing sections.
- Do not publish or change GitHub account settings without authentication.

## Review Focus

- Broken repository, demo, profile, or contact links: extract and request every public URL.
- Unsupported project claims: compare summaries with the source repositories and run ReCall's checks.
- Stale test count: compare the profile and README badge with the Vitest summary.
- Excess decoration or inaccessible images: lint the Markdown and inspect the final diff.
- Accidental application changes: confirm each repository diff contains only intended documentation.

---

### Task 1: Build the engineering profile

**Files:**

- Modify: `README.md`

**Interfaces:**

- Consumes: public profile biography and the ReCall, Apex CLI, and SANKET repository documentation.
- Produces: the public GitHub profile landing page.

- [ ] **Step 1: Replace the generic README**

  Add concise positioning, ReCall as the flagship project, two additional project summaries, four skill categories, compact competitive-programming/contact links, and at most one statistics card. Remove the icon wall, profile-view counter, and Heroku streak image.

- [ ] **Step 2: Validate the profile document**

  Run markdownlint and a public-link checker. Expect zero lint errors and no broken profile-owned links.

### Task 2: Improve ReCall discovery and verify claims

**Files:**

- Modify: `../project5-always-on-agent/README.md`

**Interfaces:**

- Consumes: the existing ReCall README anchors and deployed demo links.
- Produces: quick navigation from the project introduction.

- [ ] **Step 1: Add quick navigation**

  Link Demo, Architecture, Local Setup, Testing, and Security near the beginning without removing existing documentation.

- [ ] **Step 2: Verify documentation and engineering claims**

  Run markdownlint on both changed READMEs, `npm run typecheck`, `npm test`, and `npm run build` in ReCall. Expect zero lint/type/build failures and a passing test summary matching the displayed count.

- [ ] **Step 3: Audit both repository diffs**

  Confirm every approved design item maps to content and no application files changed. Report any unapplied GitHub metadata or pin changes separately.
