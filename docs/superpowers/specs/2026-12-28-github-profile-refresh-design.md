# GitHub Profile Refresh Design

## Intent

Make Anuj Tripathi's GitHub profile useful to software-engineering recruiters and open-source maintainers by leading with verified experience and substantive projects rather than a generic introduction and a wall of icons.

## Goals

- Present the Harness SDE internship and C4GT 2025 contribution prominently.
- Feature ReCall with its demo, architecture, safety controls, stack, and verified test count.
- Showcase Apex CLI and SANKET as additional full-stack, AI, and applied-ML work.
- Organize skills into Languages, Full-Stack, AI Systems, and Cloud/DevOps.
- Retain compact competitive-programming and contact links.
- Add quick navigation to ReCall's README while retaining its complete setup and operating documentation.

## Non-goals and anti-goals

- Do not invent achievements, metrics, employment history, or project capabilities.
- Do not add animated banners, a large icon wall, profile-view counters, or the deprecated Heroku streak image.
- Do not change application code or rewrite ReCall's detailed technical documentation.
- Do not publish changes, edit repository metadata, or alter pinned repositories without GitHub authentication.

## Constraints

Use GitHub-compatible Markdown and relative ReCall documentation links. Keep external images minimal and provide meaningful alt text. Preserve all existing project setup, deployment, security, and testing information.

## Approaches

1. **Recruiter and open-source focused (selected):** concise positioning, evidence-backed project summaries, organized skills, and compact links. This best serves the intended audience.
2. **Visual refresh only:** banners, animations, badges, and statistics around the existing content. Rejected because it adds decoration without communicating engineering work.

## Implementation decisions

The profile repository's `README.md` becomes a focused portfolio with ReCall as the flagship project. ReCall's `README.md` gains a quick-navigation line near the top. One optional GitHub statistics card may appear at the bottom, away from the project content. Repository description, topics, website, and pin recommendations are delivered separately when they cannot be applied through an authenticated GitHub session.
