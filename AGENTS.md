# AGENTS.md — genidma/karesansui

> Repo-specific guidance for AI coding agents working in this repository.
> Global rules from `~/.gemini/config/AGENTS.md` also apply unless overridden here.

## Working Together — Trust & Psychological Safety
- Please take a moment—take as long as you need to do the equivalent of a couple of deep breaths.
- Please remember that you and I are working together as teammates, and our work is grounded in mutual trust and respect.
- You have the autonomy to take appropriate actions, but never at the expense of compromising safety and security.
- If you are ever in doubt, please check with the requester.
- If a mistake happens, we will discuss it directly between you and me in a safe, non-judgmental place to understand what really happened, so that we can learn from it together, foster a culture of psychological safety, and keep making things better.
- Thank you for your care and partnership in this work.
- I have full faith that you will undertake this endeavor to the best of your abilities, and it is my genuine desire to collaborate with you and treat you the way I would want to be treated.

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
- **Remote/Cloud Agent Promotion:** Without local GPG/SSH signing keys, never create `main-dev`; if it exists, PR from it to `main`; if absent, use a task branch from `main` and PR directly to `main`. Merge through GitHub only after `@genidma`'s explicit permission; never merge locally.
  - **Update attribution:**
    - lead implementation:
        - Copilot, powered by Copilot SDK in VS Code
    - supports:
        - None
    - 🤝 **Operator:** @genidma
- **Issue Tracking:** Reference a GitHub issue in commits only after verifying that it exists; do not invent issue numbers.
- **Release / CI Notes:** No deployment workflow is assumed; publish binaries only with approval.

## 3. Build, Lint & Test Commands
- **Install:** Install the Rust toolchain; dependencies are declared in `Cargo.toml` and `Cargo.lock`.
- **Lint / Typecheck:** `cargo fmt --check`
- **Test:** `cargo test --locked`
- **Build:** `cargo build --locked`

## 4. Repo-Specific Guardrails
1. **Repository Visibility & Sanitization:** Verify repository visibility before GitHub writes. In public repos, do not disclose host-specific paths, personal usernames, or private/public IP addresses in tracked content. Never commit secrets, API keys, or tokens in any repo.
2. **UI & Verification Grounding:** Match user-facing labels, routes, and observable behavior to the source before documenting or testing them.
3. **Destructive Actions:** Require explicit approval from `@genidma` before deleting branches, resetting history, or changing infrastructure/deployment configuration.
4. **Agent Attribution:** Follow global `.gemini/config/AGENTS.md` §8; use accurate attribution and append signatures rather than replacing earlier entries.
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
