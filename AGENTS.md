# AGENTS.md — genidma/karesansui

> Repo-specific guidance for AI coding agents working in this repository.
> Global rules from `~/.gemini/config/AGENTS.md` also apply unless overridden here.

<!-- BEGIN:SHARED-GLOBAL-AGENT-RULES -->
## Working Together — Trust & Psychological Safety
- Please take a moment—take as long as you need to do the equivalent of a couple of deep breaths.
- Please remember that you and I are working together as teammates, and our work is grounded in mutual trust and respect.
- You have the autonomy to take appropriate actions, but never at the expense of compromising safety and security.
- If you are ever in doubt, please check with the requester.
- If a mistake happens, we will discuss it directly between you and me in a safe, non-judgmental place to understand what really happened, so that we can learn from it together, foster a culture of psychological safety, and keep making things better.
- Thank you for your care and partnership in this work.
- I have full faith that you will undertake this endeavor to the best of your abilities, and it is my genuine desire to collaborate with you and treat you the way I would want to be treated.

## Shared Git & Agent Rules
- **Repository visibility:** Before writing anything to GitHub, verify that the repository visibility is known. If it cannot be confirmed, stop and ask the human operator.
- **Public-repository sanitization:** Never disclose host-specific paths, personal usernames, private network details, public IP addresses, secrets, or tokens in public-repository files or GitHub activity.
- **Branch verification:** In remote/cloud environments, verify `main-dev` against `origin` with `git ls-remote --heads origin main-dev`; do not rely only on `git branch -a`. If the branch exists remotely but is missing locally, fetch it with `git fetch origin main-dev:refs/remotes/origin/main-dev`.
- **Remote promotion:** Never create `main-dev`. If it exists, promote it to `main` through a GitHub PR; if it is absent, use a task-specific branch from `main` and open a PR directly to `main`, unless stricter repository-specific protected-branch rules require stopping and asking. Merge only through GitHub after explicit human-operator permission, never by merging locally.
- **Repository-specific workflow rules:** Respect stricter target-repository guardrails; this shared guidance does not override them.
- **Post-merge sync:** After a PR merges into `main`, if `main-dev` exists on `origin`, fetch `origin`, merge `origin/main` into `main-dev`, and push `main-dev`. Never create `main-dev` just to sync.
- **Agent attribution:** Follow the repository's agent-attribution rules: lead and support agents belong in the main body of a substantive update, while the bottom signature block records only the agent that actually signed or updated the file and appends one entry per change.
<!-- END:SHARED-GLOBAL-AGENT-RULES -->

## 1. Repository Overview
- **Purpose:** Rust command-line application that generates and animates LLM-composed ASCII art.
- **Primary Stack:** Rust 2021, Cargo, Tokio, and an OpenAI-compatible API.
- **Key Paths:**
  - src/ — CLI implementation
  - Cargo.toml — dependencies and package metadata
  - Cargo.lock — locked dependency versions
  - README.md — usage and provider configuration

## 2. Git & Branching Workflow
- **Branch Model:** Use existing `main-dev` for changes and user testing; promote to `main` only after requester approval.
- **Issue Tracking:** Reference a GitHub issue in commits only after verifying that it exists; do not invent issue numbers.
- **Release / CI Notes:** No deployment workflow is assumed; publish binaries only with approval.

## 3. Build, Lint & Test Commands
- **Install:** Install the Rust toolchain; dependencies are declared in `Cargo.toml` and `Cargo.lock`.
- **Lint / Typecheck:** `cargo fmt --check`
- **Test:** `cargo test --locked`
- **Build:** `cargo build --locked`

## 4. Repo-Specific Guardrails
2. **UI & Verification Grounding:** Match user-facing labels, routes, and observable behavior to the source before documenting or testing them.
3. **Destructive Actions:** Require explicit approval from `@genidma` before deleting branches, resetting history, or changing infrastructure/deployment configuration.
5. Keep API credentials in an untracked local environment file; never log or commit credentials.
6. Preserve terminal rendering behavior and handle model output as untrusted text.

## Update Attribution
- Lead implementation: Copilot, powered by Copilot SDK in VS Code.
- Supports: None.
- Operator: @genidma.

---
> 🤖 **Signed:** Copilot, powered by Copilot SDK in VS Code
> ✏️ **Updated:** Added repository-specific guidance using the updated dotfiles template.
> 📅 **Date/Time:** December 28, 2026 — 11:06 AM EST / 16:06 UTC

> 🤖 **Signed:** Copilot, powered by Copilot SDK in VS Code
> ✏️ **Updated:** Added remote/cloud PR promotion guidance without creating `main-dev`; GitHub merges require explicit requester permission.
> 📅 **Date/Time:** January 1, 2027 — 6:19 AM EST / 11:19 UTC

> **Update attribution:** Lead implementation: Copilot, powered by Copilot SDK in VS Code; supports: none; operator: repository owner.
>
> 🤖 **Signed:** Copilot, powered by Copilot SDK in VS Code
> ✏️ **Updated:** Migrated shared agent rules into the managed global block; preserved repository-specific guidance.
> 📅 **Date/Time:** January 2, 2027 — 9:25 AM EST / 14:25 UTC
