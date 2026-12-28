# Visual GitHub Profile Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publish an original editorial visual system for the GitHub profile and add FlowForge and the real-time chat application to the featured work.

**Architecture:** Original local SVG assets carry all visual styling within GitHub's Markdown constraints. The README supplies semantic alt text, independent project links, concise copy, and accessible text equivalents.

**Tech Stack:** GitHub Flavored Markdown, SVG, Python XML validation, macOS `sips`, markdownlint-cli2, GitHub Markdown API.

**Spec:** `docs/superpowers/specs/2026-12-28-visual-github-profile-design.md`

## Global Constraints

- Do not copy reference-profile artwork or text.
- Do not use generic badges, stat cards, animation, gradients, or external image services.
- Keep FlowForge unlinked unless a real public repository URL is known.
- Preserve all verified existing project and contact links.
- Make every visual asset readable on light and dark GitHub themes.

## Review Focus

- Missing or broken local artwork: validate every README image path and parse every SVG.
- Unsafe SVG behavior: reject scripts, event handlers, and external asset references.
- Unreadable cards: render all assets to PNG and inspect composition and text sizing.
- Generic or unsupported copy: audit each statement against the supplied resume or public repositories.
- GitHub rendering differences: submit the finished README to GitHub's GFM API and inspect returned image/link markup.

---

### Task 1: Create the original visual system

**Files:**

- Create: `assets/profile-header.svg`
- Create: `assets/project-recall.svg`
- Create: `assets/project-flowforge.svg`
- Create: `assets/project-realtime-chat.svg`
- Create: `assets/project-apex.svg`
- Create: `assets/project-sanket.svg`
- Create: `assets/profile-footer.svg`

**Interfaces:**

- Produces: seven local, accessible SVG assets referenced by the profile README.

- [ ] **Step 1: Run the baseline asset test**

  Assert that the seven assets, SVG title/description elements, and required view boxes are present. Expect failure because none exists.

- [ ] **Step 2: Draw the seven assets**

  Implement the editorial palette, original line art, project-specific diagrams, readable typography, and accessible metadata without scripts or external resources.

- [ ] **Step 3: Validate and visually inspect the artwork**

  Parse every SVG, reject active/external content, convert each to PNG with `sips`, and inspect every rendered card.

### Task 2: Rebuild the profile around the artwork

**Files:**

- Modify: `README.md`

**Interfaces:**

- Consumes: the seven assets from Task 1.
- Produces: the visual GitHub profile front page.

- [ ] **Step 1: Run the baseline content test**

  Assert that the README references every asset and includes FlowForge, Real-Time Chat, ReCall, Apex CLI, SANKET, the expanded toolbox, and natural introductory copy. Expect failure on the existing README.

- [ ] **Step 2: Implement the visual README**

  Add the full-width header, concise personal copy, ReCall feature, four-project grid, expanded skills, competitive-programming links, contact links, and footer.

- [ ] **Step 3: Verify the public profile document**

  Run markdownlint, local asset checks, public-link checks, and GitHub GFM rendering. Expect zero lint errors, no missing assets, no broken project links, and all artwork present in the returned HTML.

- [ ] **Step 4: Audit and commit**

  Review every requirement and visual, run `git diff --check`, and commit only the intended README, SVG, design, and plan files on `github-profile-refresh`.
