# GitHub Copilot Instruction Files Adoption Guide

**Short answer:** use repository instruction files as the primary adoption pattern. Enterprise managed plugins are useful, but mainly for **Copilot CLI governance and distribution of approved agents, skills, hooks, and MCP configs**--not as the main way to share repo/project instruction files.

## Customer-ready guidance: GitHub Copilot Instruction Files adoption

### Recommended operating model

| Need | Recommended asset | Store here | Why |
|---|---|---|---|
| Repo-wide standards | `copilot-instructions.md` | `.github/copilot-instructions.md` | Automatically applies broad project context, coding standards, build/test guidance, and team conventions. |
| Language/path-specific rules | `*.instructions.md` | `.github/instructions/<name>.instructions.md` | Use `applyTo` frontmatter for file-specific rules, e.g. TypeScript, Terraform, tests, workflows. |
| Agent-oriented repo workflow | `AGENTS.md` | repo root or relevant folder | Good for build/test/PR workflow notes for coding agents. Avoid duplicating repo instructions. |
| Reusable hands-on prompts | `*.prompt.md` | `.github/prompts/<name>.prompt.md` | Best for enablement exercises and repeatable workflows in supported IDEs. |
| Persona-based assistants | Custom agents | `.github/agents/<agent>.md` or enterprise `.github-private/agents` | Good for Architecture Reviewer, QA Strategist, DevOps/IaC Reviewer, etc. |
| Repeatable advanced workflows | Skills | `.github/skills/<skill>/SKILL.md` | Use for governed multi-step workflows with bundled scripts/resources. |
| Enterprise CLI distribution | Enterprise managed plugins | `.github-private/.github/copilot/settings.json` | Good for approved CLI marketplaces and auto-installing plugins, agents, skills, hooks, MCP configs. |

Primary sources:

- [GitHub custom instructions docs](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions)
- [Copilot CLI custom instructions](https://docs.github.com/en/copilot/how-tos/copilot-cli/add-custom-instructions)
- [Custom instructions support matrix](https://docs.github.com/en/copilot/reference/custom-instructions-support)
- [Copilot customization cheat sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet)

## How teams should create instruction files

### 1. Start with repo-wide instructions

Create:

```text
.github/copilot-instructions.md
```

Recommended sections:

```markdown
# Project Overview

Briefly describe what this repository does and who maintains it.

## Architecture and Folder Structure

- `src/`: application code
- `tests/`: automated tests
- `.github/workflows/`: CI/CD pipelines
- `infra/`: infrastructure as code

## Coding Standards

- Prefer clear, maintainable code over clever implementations.
- Follow existing project conventions before introducing new patterns.
- Add or update tests for changed behavior.

## Build, Test, and Validation

- Run `<build command>` before opening a PR.
- Run `<test command>` for changed components.
- Use `<lint command>` for formatting and static analysis.

## Security and Reliability

- Do not hardcode secrets or credentials.
- Validate external input.
- Prefer explicit error handling over silent fallbacks.
```

GitHub recommends including project overview, folder structure, coding standards, tools, libraries, frameworks, and version context in custom instructions: [About customizing Copilot responses](https://docs.github.com/en/copilot/concepts/prompting/response-customization).

### 2. Add path-specific instructions for specialized work

Create files like:

```text
.github/instructions/typescript.instructions.md
.github/instructions/tests.instructions.md
.github/instructions/github-actions.instructions.md
.github/instructions/terraform.instructions.md
```

Example:

```markdown
---
applyTo: "**/*.test.ts,**/*.spec.ts"
---

# Test Standards

- Use the existing test framework and helpers.
- Follow Arrange, Act, Assert.
- Test edge cases and failure paths, not only happy paths.
- Prefer descriptive test names that explain expected behavior.
```

Path-specific files use `applyTo` frontmatter and live under `.github/instructions/`: [repository instructions docs](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions).

## Persona examples

### Developer

```markdown
---
applyTo: "src/**/*"
---

# Developer Coding Standards

- Follow existing patterns before adding new abstractions.
- Keep functions focused and readable.
- Prefer explicit types and meaningful names.
- Add tests for changed behavior.
- Do not introduce new dependencies without a clear reason.
```

### QA / Test Engineer

```markdown
---
applyTo: "tests/**/*,**/*.test.*,**/*.spec.*"
---

# QA and Test Automation Standards

- Cover success, failure, edge, and boundary cases.
- Use fixtures/builders instead of duplicated setup.
- Mock external systems consistently.
- Avoid brittle timing-based assertions.
- Name tests by behavior, not implementation detail.
```

GitHub's customization library includes a testing automation example: [Testing automation](https://docs.github.com/en/copilot/tutorials/customization-library/custom-instructions/testing-automation).

### DevOps / Platform

```markdown
---
applyTo: ".github/workflows/**/*,infra/**/*,**/*.bicep,**/*.tf,**/*.yaml,**/*.yml"
---

# DevOps and IaC Standards

- Use least-privilege permissions.
- Never hardcode secrets.
- Pin third-party GitHub Actions where appropriate.
- Add timeouts to long-running jobs.
- Prefer reusable modules and existing pipeline templates.
- Validate infrastructure changes with the project's standard IaC tools.
```

GitHub provides a GitHub Actions instruction example: [GitHub Actions helper](https://docs.github.com/en/copilot/tutorials/customization-library/custom-instructions/github-actions-helper).

### Architecture

```markdown
---
applyTo: "src/**/*,docs/architecture/**/*"
---

# Architecture Guidance

- Preserve existing architectural boundaries.
- Avoid introducing cross-layer dependencies.
- Prefer simple, observable, testable designs.
- Document significant design decisions as ADRs.
- Identify tradeoffs when proposing architectural changes.
```

For deeper persona behavior, use a **custom agent** instead of only an instruction file. GitHub custom agents are specialized agent profiles with prompt, tools, and optional MCP configuration: [About custom agents](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-custom-agents).

## How to use instructions effectively

1. Keep repo-wide instructions broad and stable.
2. Put technology-specific rules into `.github/instructions/*.instructions.md`.
3. Use prompt files for repeatable enablement tasks, not always-on standards.
4. Use custom agents when a persona needs specialized behavior or tool access.
5. Use skills for repeatable workflows with bundled scripts/resources.
6. Avoid conflicting guidance across personal, organization, repo, path-specific, and `AGENTS.md` files.

Important precedence: **personal instructions > repository instructions > organization instructions**. GitHub recommends avoiding conflicting instruction sets: [response customization docs](https://docs.github.com/en/copilot/concepts/prompting/response-customization).

## Common mistakes to avoid

| Anti-pattern | Better approach |
|---|---|
| One giant `copilot-instructions.md` | Split into repo-wide plus path-specific files. |
| Vague rules like "write good code" | Use specific, testable guidance. |
| External links as the only source of standards | Copy the relevant standards into the instruction file. |
| Conflicting `AGENTS.md` and `copilot-instructions.md` | Assign each file a clear purpose. |
| Secrets or internal credentials in instructions | Never include secrets; reference approved secure patterns. |
| Expecting instructions to enforce policy | Use CI, linters, branch protection, and code review for enforcement. |
| Assuming all surfaces support all file types | Check the support matrix before choosing an artifact. |

GitHub notes Copilot is non-deterministic and may not follow instructions perfectly every time: [About customizing Copilot responses](https://docs.github.com/en/copilot/concepts/prompting/response-customization).

For Copilot code review, keep files concise: GitHub documents that code review reads only the first **4,000 characters** of any custom instruction file, and long files can degrade behavior: [code review custom instructions tutorial](https://docs.github.com/en/copilot/tutorials/use-custom-instructions) and [GitHub blog guidance](https://github.blog/ai-and-ml/github-copilot/unlocking-the-full-power-of-copilot-code-review-master-your-instructions-files/).

## Reusable resources to circulate

| Resource | Link |
|---|---|
| GitHub Docs: repository custom instructions | https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions |
| GitHub Docs: Copilot CLI custom instructions | https://docs.github.com/en/copilot/how-tos/copilot-cli/add-custom-instructions |
| GitHub Docs: support matrix | https://docs.github.com/en/copilot/reference/custom-instructions-support |
| GitHub Docs: customization cheat sheet | https://docs.github.com/en/copilot/reference/customization-cheat-sheet |
| GitHub Docs: customization library | https://docs.github.com/en/copilot/tutorials/customization-library |
| GitHub Blog: instruction files for Copilot code review | https://github.blog/ai-and-ml/github-copilot/unlocking-the-full-power-of-copilot-code-review-master-your-instructions-files/ |
| Awesome GitHub Copilot examples | https://github.com/github/awesome-copilot |
| Awesome Copilot instructions catalog | https://github.com/github/awesome-copilot/blob/main/docs/README.instructions.md |
| AGENTS.md open format | https://github.com/agentsmd/agents.md |
| VS Code customization guide | https://code.visualstudio.com/docs/copilot/guides/customize-copilot-guide |

Caution: `github/awesome-copilot` is a community collection. GitHub's README disclaimer says customizations are not verified, endorsed, or guaranteed; inspect and vet anything before enterprise reuse.

## Hands-on enablement exercises

### Exercise 1: Create a repo instruction file

Prompt:

```text
Analyze this repository and draft a concise .github/copilot-instructions.md file that documents project purpose, architecture, build/test commands, coding standards, and validation expectations. Keep it broadly applicable and avoid task-specific instructions.
```

### Exercise 2: Split language-specific rules

Prompt:

```text
Review .github/copilot-instructions.md and identify any language-specific guidance that should move into .github/instructions/*.instructions.md files with applyTo frontmatter. Propose the split and explain why.
```

### Exercise 3: QA instruction file

Prompt:

```text
Create a path-specific instruction file for tests in this repository. Include expectations for test naming, fixtures, mocking, edge cases, and failure-path coverage.
```

### Exercise 4: DevOps instruction file

Prompt:

```text
Create a .github/instructions/github-actions.instructions.md file for workflow YAML. Include security, least privilege, caching, timeout, secret handling, and maintainability expectations.
```

### Exercise 5: Architecture review agent

Prompt:

```text
Draft a custom agent profile for an architecture reviewer that can analyze repository structure, identify boundary violations, suggest ADR updates, and avoid modifying code unless explicitly asked.
```

### Exercise 6: Validate adoption

Prompt:

```text
Using the current repository, show which Copilot customization files exist, what scope each one applies to, and where instructions may conflict or be too long.
```

## Enterprise managed plugins recommendation

Enterprise managed plugins are a **good use case for sharing CLI-ready governed bundles**, but they are **not the best primary mechanism for instruction files**.

Use them for:

- Approved Copilot CLI plugin marketplaces.
- Auto-installing enterprise-standard CLI plugins.
- Distributing custom agents, skills, hooks, and MCP configurations to CLI users.
- Baseline CLI governance across enterprise users.

Do not use them as the primary mechanism for:

- Repository coding standards.
- Code review guidance.
- IDE Chat behavior.
- GitHub.com Chat repository context.
- Cloud agent repo-specific build/test guidance.

The changelog says enterprise admins can configure plugin marketplaces and auto-install plugins through `.github-private/.github/copilot/settings.json`: https://github.blog/changelog/2026-05-06-enterprise-managed-plugins-in-github-copilot-cli-are-now-in-public-preview/.

The docs confirm this is public preview and CLI-focused: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/configure-enterprise-plugin-standards.

## Recommended rollout plan

1. Create a central **Grid Copilot Enablement Catalog** repo with vetted templates.
2. Include starter files for `copilot-instructions.md`, `AGENTS.md`, persona `*.instructions.md`, prompt files, and selected custom agents.
3. Require teams to copy/adapt templates into each repository via PR.
4. Add ownership and review cadence for instruction files.
5. Keep instruction files concise and single-purpose.
6. Use enterprise managed plugins only for CLI-distributed agents, skills, hooks, and MCP configurations.
7. Treat skills, hooks, scripts, and MCP configs as governed code that requires security review.

## Rubber-duck critique summary

The Opus 4.7 critique agreed with the core recommendation: **repo-resident instruction files should be the primary pattern; enterprise plugins are secondary for CLI distribution/governance**.

It also highlighted three important refinements: make the surface support matrix explicit, avoid duplicated/conflicting guidance between `AGENTS.md` and `copilot-instructions.md`, and treat long instruction files, skills, hooks, and MCP configs as governance risks that need review.
