# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.16.6] - 2026-12-08

### Changed
- **`docker-and-orchestration` & `php-to-go-migrator`**: Documented Docker Compose Distroless healthcheck requirements (mandatory `"CMD"` prefix on exec-form probes, `docker-compose.dev.yml` override for compiled binaries, `docker compose config -q` validation, and optional fast `healthcheck` short-circuit in `cmd/console/main.go`).

## [1.16.5] - 2026-12-08

### Changed
- **`php-to-go-migrator`**: Added Google Distroless multi-stage `Dockerfile` blueprint (`gcr.io/distroless/static-debian12:nonroot` with pinned `golang:<version>-alpine`), modular CLI commands under `internal/infrastructure/cli/` (`Command` interface + `Registry`), `GET /healthz` Distroless healthcheck, `Makefile` `test-functional` dependency fix (omitting `--no-deps`), and explicit terminology mapping distinguishing Go HTTP Handlers (PHP Controllers) from CQRS Application Handlers.

## [1.16.4] - 2026-12-08

### Changed
- **`php-to-go-migrator`**: Applied real-world dogfooding improvements across `bootstrapping-and-di.md`, `folders-hexagonal-ddd-monorepo.md`, `cqs-and-messaging-stdlib.md`, and `testing-and-verification-checklist.md`: native Go DSN/env rule (eliminating PHP `pdo-mysql://` parsers), structured `slog` attributes without `fmt.Sprintf`, `cmd/console/main.go` `run(ctx)` fix so `os.Exit(1)` never bypasses `defer c.Close()`, Go acronym casing & single-responsibility use cases, and shared `CommandBus`/`Worker` handler registration.

## [1.16.3] - 2026-12-07

### Changed
- **`php-to-go-migrator`**: Updated CQRS guidance in `cqs-and-messaging-stdlib.md` to centralized `CommandBus` (`Handle` / `HandleAsync`), `EventBus` (`Dispatch` / `DispatchAsync`), and `QueryBus` with type-safe generic `Ask` / `AskAsync` (`<-chan Result[R]`), and synchronized `folders-hexagonal-ddd-monorepo.md`, `bootstrapping-and-di.md`, `SKILL.md`, and `README.md`.

## [1.16.2] - 2026-12-07

### Changed
- **`php-to-go-migrator`**: Updated Go version directives across `SKILL.md`, `README.md`, `references/*.md`, root `README.md`, and `skills.sh.json` to always target the latest stable Go release (verified via `go version`) rather than defaulting to `1.22`.
- **`AGENTS.md`**: Persisted `skills.sh` supply-chain authoring guardrails (pure declarative Markdown, zero `/var/run/docker.sock` mounts, mandatory untrusted-data guardrails, no external `"on-the-spot research"`), local `.qrspi/` gitignore policy, Phase 4 PR-gate requirement, and single-owner `--admin` merge confirmation note.

## [1.16.1] - 2026-12-07

### Security & Changed
- **skills.sh Security Audit Remediation (`qrspi-methodology`, `secops-scanner`, `docker-and-orchestration`)**:
  - **`qrspi-methodology`**: Removed `hooks/prompt-hook.sh` to eliminate `DYNAMIC_CONTEXT_INJECTION` warnings and reinforced untrusted-data and local-command guardrails in `2-research.md` and `4-plan.md` templates.
  - **`secops-scanner`**: Eliminated all `/var/run/docker.sock` mounts (`PRIVILEGE_ESCALATION`) by using `docker save` + read-only tarball scanning (`trivy image --input`) for local images and direct remote image scans, and added an explicit Untrusted Data & Scanner Output Guardrail in `SKILL.md` and `audit-report-template.md`.
  - **`docker-and-orchestration`**: Replaced external `"on-the-spot research"` wording in `multi-stage-dockerfiles.md` with local repository ground-truth inspection to resolve Snyk `W011` (`Third-party content exposure`).
  - Bumped `qrspi-methodology`, `secops-scanner`, `docker-and-orchestration`, and `AGENTS.md` to `1.16.1` and synchronized repository documentation.

## [1.16.0] - 2026-12-07

### Added
- **PHP to Go (`stdlib`) API Migrator Agent Skill (`php-to-go-migrator`)**:
  - Canonical 100% Pure Declarative Markdown skill (`0` shell scripts) guiding step-by-step migration of PHP backend APIs (Laravel, Symfony, Slim/PSR, Hexagonal Architecture, CQS/CQRS, DDD, and multi-BC monorepos) to **Go 1.22+ `stdlib`**.
  - Enforces zero web/routing/DI/ORM frameworks (`net/http.ServeMux`, `encoding/json`, `log/slog`, `database/sql`, `testing`, `net/http/httptest`) with a pragmatic `go.mod` allowlist for protocol drivers and test utilities.
  - Includes 6 on-demand reference guides covering `PHP-TO-GO-MIGRATION-PLAN.md`, acyclic package mapping, generic CQS buses & async workers, HTTP/JSON parity, modular Composition Root DI, and testing/Hexagonal verification checklists.
  - Added new catalog grouping *"Architecture & Language Migrations"* in `skills.sh.json`, synchronized `README.md` and `AGENTS.md`, and added `.qrspi/` to `.gitignore`.

## [1.15.1] - 2026-11-13

### Security & Changed
- **Agent Trust Hub Remediation (`qrspi-methodology`)**:
  - Removed the flagged external blog URL from `skills/qrspi-methodology/README.md` while preserving author attribution.
  - Added explicit **Untrusted Data & Prompt Injection Guardrail** to Phase 2 (Research) in `SKILL.md` and `references/phases-checklist.md`.
  - Restricted Phase 4/5 verification commands in `SKILL.md` and `references/phases-checklist.md` to user-approved, project-local commands listed in `4-plan.md`.
  - Updated `hooks/prompt-hook.sh` context header from `[SYSTEM DIRECTIVE: ...]` to `[QRSPI WORKFLOW CONTEXT & PHASE GATE]`.

## [1.15.0] - 2026-10-17

### Added
- **SecOps Scanner & Security Audit Agent Skill (`secops-scanner`)**:
  - Canonical Agent Skill package enforcing a 100% Dockerized ("Zero Host Dependencies") security audit workflow across 5 pillars: SAST (`semgrep/semgrep`), SCA/Lockfile CVEs (`ghcr.io/google/osv-scanner`), Container & IaC Security (`aquasec/trivy`), Secret Detection (`zricethezav/gitleaks`), and OWASP ASVS / NIST SP 800-63B architectural code review.
  - Pure declarative Markdown specification without shell script wrappers to ensure 100% zero-warning compliance across automated supply-chain registries (`skills.sh`, Socket, Snyk, Gen).
  - Canonical Markdown deliverable template (`references/audit-report-template.md`) generating structured `.build/security/SECURITY-AUDIT-REPORT.md` files with an executive posture scorecard, consolidated findings matrix, and actionable code remediations.
  - Added new catalog grouping *"Security & SecOps"* in `skills.sh.json` and synchronized root documentation.

## [1.14.0] - 2026-08-23

### Added
- **Core Engineering Principles Integration (Karpathy Invariants)**:
  - Enforced **Think Before Coding**: Mandates explicit assumptions, stop-on-confusion triggers, and proactive pushback when simpler, standard alternatives exist.
  - Enforced **Simplicity First**: Mandates Occam's engineering and the *Senior Engineer Simplicity Test* (no speculative abstractions, no single-use interfaces, no unrequested configurability).
  - Enforced **Surgical Changes**: Restricts blast radius, forbids orthogonal refactoring/reformatting of adjacent code, preserves pre-existing comments, and logs dead code rather than silently deleting it.
  - Updated all 5 modular stage templates (`1-question.md` through `5-implement.md`), `SKILL.md`, `phases-checklist.md`, and lifecycle `prompt-hook.sh`.

## [1.13.0] - 2026-08-22

### Added
- **Docker & Orchestration Agent Skill (`docker-and-orchestration`)**:
  - Canonical Agent Skill package enforcing the Zero-Host-Dependencies engineering philosophy via Docker, split Compose topologies (`docker-compose.yml` + `docker-compose.dev.yml`), and unified Makefile orchestration.
  - Multi-stage Dockerfile guidelines with Distroless/Scratch runtime patterns, non-root user policies (`USER 1000:1000`), and Docker Scout vulnerability scanning.
  - Standardized Makefile contract taxonomy with adaptive engineering principles and ephemeral container test runners (`$(DOCKER_RUN)`).
  - Built-in POSIX validator script (`skills/docker-and-orchestration/scripts/verify-docker-stack.sh`).
  - Added new catalog grouping *"DevOps & Containerization"* in `skills.sh.json` and updated root documentation.

## [1.12.3] - 2026-08-21

### Changed
- **Header Positioning**: Updated main catalog title in `README.md` to `# My Everyday Engineering Agent Skills` to highlight practical, battle-tested engineering workflows.

## [1.12.2] - 2026-08-21

### Added
- **Session Destination Interrogation & Automated Discovery Protocol**: Enforced Pillar 5 in Phase 1 Foundation Interrogation Matrix for fresh repositories. The agent interrogates the user for their preferred session root (`.qrspi/`, `.docs/`, `.implementations/`, `.sessions/`, or custom) and persists this anchor in `INDEX.md`. Future sessions automatically discover and reuse the established root without re-prompting.

## [1.12.1] - 2026-08-21

### Changed
- **Agent Skills Catalog Architecture in Documentation**: Redesigned `README.md` to establish the repository as a multi-skill monorepo hub featuring the Skills Matrix catalog, multi-harness compatibility matrix (77+ agents), QRSPI featured deep-dive, and an extensibility guide for adding new skills.

## [1.12.0] - 2026-08-21

### Changed
- **Canonical Repository Renaming**: Renamed repository coordinates to `racastellanosm/agent-skills` to establish a central catalog for agent skills. Updated installation commands (`npx skills add racastellanosm/agent-skills`), badges, and documentation links.

### Removed
- **Legacy \`install.sh\` Script**: Removed the standalone shell installer in favor of the universal, cross-platform, zero-friction \`npx skills add racastellanosm/agent-skills\` CLI standard. Eliminates shell script maintenance and security scanner false positives.

## [1.11.0] - 2026-08-21

### Added
- **Mandatory Turn Termination Invariant**: Enforced strict one-phase-per-turn execution across all 5 QRSPI phases. The AI agent MUST stop calling tools, persist the stage artifact, present findings/questions, and end its turn at every single phase, waiting for explicit user sign-off before proceeding.
- **Phase-Gate Approval Checkpoints in Templates**: Added explicit `User Approval & Sign-Off Gate` sections across all 5 stage templates (`1-question.md` through `5-implement.md`).
- **Enhanced Lifecycle Hook Directives**: Updated `prompt-hook.sh` to inject strict turn termination and one-phase-per-turn constraints directly into the agent runtime context.

## [1.10.0] - 2026-08-20

### Added
- **Configurable Session Destination**: Added native support for configurable session roots (`.qrspi/`, `.docs/`, `.implementations/`, `.sessions/`) defined via project `AGENTS.md` or user preference, with dynamic multi-root discovery in `prompt-hook.sh`.
- **Explicit Anti-Triggers**: Defined clear operational boundaries in `SKILL.md` (when NOT to trigger full QRSPI workflow: 1-2 line typo edits, read-only queries, git releases, scratch tasks).

### Security
- **GitHub Actions Pinning**: Pinned all GitHub Actions across CI workflows to immutable commit SHAs for supply chain zero-trust assurance.

## [1.9.3] - 2026-08-20

### Security & Hardening
- **Strict Supply-Chain & Scanner Remediation**:
  - Removed `curl | sh` instructions from `README.md` to eliminate remote code execution warnings (`Snyk E005 / W012`).
  - Hardened `install.sh` to operate strictly as an offline/deterministic local installer without unpinned mutable branch downloads (`Socket Security Alert`).
  - Cleaned `prompt-hook.sh` stdin inspection to prevent unnecessary prompt reflection warnings (`Snyk W011`).

## [1.9.2] - 2026-08-20

### Added
- **Repository Customization for `skills.sh`**: Added `skills.sh.json` repository manifest to define curated groupings, title, and rich description for the public directory on `skills.sh`.

## [1.9.1] - 2026-08-20

### Fixed
- **Supply Chain Security & False Positive Resolution**: Moved the internal security auditor (`verify-security.sh`) out of the distributable skill directory to `.github/scripts/verify-security.sh`, ensuring the distributed package is 100% clean and preventing false-positive malware/exfiltration alerts in automated security scanners (Socket, Snyk, and Gen).

## [1.9.0] - 2026-08-20

### Changed
- **Canonical `skills/<skill-name>/` Architecture**: Migrated repository layout to the canonical standard (`skills/qrspi-methodology/`) containing `SKILL.md`, `references/`, `scripts/`, and `hooks/`.
- **Pure `npx skills add` Packaging**: Installing via `skills.sh` / `npx skills add` now packages and copies exclusively the skill directory, completely eliminating unwanted root repository files (`.github`, `AGENTS.md`, `README.md`, etc.).
- **Updated Tooling & CI/CD**: Updated `install.sh`, `.github/workflows/ci.yml`, `scripts/verify-security.sh`, and documentation to transparently support the new structure.

## [1.8.2] - 2026-08-20

### Changed
- **Author Metadata Alignment**: Updated author metadata in `SKILL.md` frontmatter to `Raul Castellanos` to maintain consistency across repository license, ownership, and specification definitions.

## [1.8.1] - 2026-08-19

### Fixed
- **Strict Harness Isolation**: `install.sh` now enforces complete directory and hook isolation per target harness (e.g. `--harness=gemini` exclusively generates `.gemini/`, `--harness=standard` generates `.agents/`), preventing inadvertent creation of extraneous directories.
- **Interactive Default Update**: Updated interactive installer prompt default to option `1` (Google Gemini) for safer, single-harness installations.

## [1.8.0] - 2026-08-19

### Added
- **Automated Lifecycle Hook Wire-Up**: `install.sh` now automatically generates and configures `hooks.json` for Antigravity & Gemini CLI (attaching `PreInvocation` to `./.gemini/hooks/qrspi-prompt-hook.sh`) and `settings.json` for Claude Code (`UserPromptSubmit`).
- **Antigravity Protojson Contract Support**: Upgraded `hooks/prompt-hook.sh` with dual output mode, delivering structured `injectSteps` with ephemeral system messages on `PreInvocation` and plain text on standard CLI streams.

## [1.7.0] - 2026-08-19

### Fixed
- **Seamless Remote Installer (`curl | sh`)**: Added automatic GitHub archive stream extraction in `install.sh` when executed via standard input pipes in external directories where local `SKILL.md` is absent.

## [1.6.0] - 2026-08-19

### Added
- **Automated Security Pipeline (`.github/workflows/security.yml`)**: Integrated `gitleaks/gitleaks-action` for continuous secret and API key detection on push and PRs.
- **Repository Security Auditor (`scripts/verify-security.sh`)**: Added POSIX auditor verifying Trojan Source bidirectional Unicode characters (CVE-2021-42576), reverse shells, base64 eval loops, and suspicious credential exfiltration.
- **Least-Privilege CI Hardening**: Enforced `permissions: contents: read` across all GitHub Actions workflows to protect repository tokens.
- **Mandatory Code Ownership (`.github/CODEOWNERS`)**: Locked down all security scripts, CI workflows, and skills to require explicit repository owner review for any external contributions.

## [1.5.0] - 2026-08-19

### Added
- **Session-Aware Dynamic Model Tiering Hook**: Upgraded `hooks/prompt-hook.sh` to automatically detect the active session state and latest completed stage in `.qrspi/sessions/` upon prompt trigger.
- **Proactive Token-Savings Guardrail**: Injects immediate, real-time Model Tier recommendations (`MEDIUM`, `HIGH`, or `LOW/FAST`) directly into the agent prompt stream before response execution to save tokens and optimize reasoning depth.

## [1.4.0] - 2026-08-19

### Added
- **Dynamic Model Tiering & Cognitive Load Routing**: Formally specified cognitive model weights per phase (MEDIUM for Question, HIGH for Research/Structure/Plan, LOW/FAST for Implement).
- **Subagent & Interactive Model Guardrails**: Instructed agents on programmatic subagent tier delegation (`Model: "pro"` vs `Model: "flash"`) and interactive CLI model switch notices.
- **Stage Templates & Quality Gates**: Added `Cognitive Load / Model Tier` metadata to `references/stage-templates/` (`1-question.md` through `5-implement.md`) and validation checks in `references/phases-checklist.md`.

## [1.3.0] - 2026-08-19

### Changed
- **Canonical Repository Renaming**: Renamed repository coordinates to `racastellanosm/agent-skill-qrspi` and updated skills.sh dynamic badge, documentation URLs, and Git remote references across all files.

## [1.2.0] - 2026-08-19

### Changed
- **Standardized Session Folder Naming Convention**: Updated the date-slug separator from underscore (`YYYY-MM-DD_<slug>`) to hyphen (`YYYY-MM-DD-<slug>`) across `SKILL.md`, `references/index-template.md`, `AGENTS.md`, and `README.md` for consistent kebab-case pathing.

## [1.1.0] - 2026-08-19

### Added
- **Socratic Stress-Testing in Phase 1 (Question)**: Integrated systematic interrogation patterns inspired by Matt Pocock's `grill-me` skill.
- **"Zero Lazy Questions" Rule**: Directs agents to autonomously explore the codebase (`grep_search`, `find_by_name`, `view_file`) before asking questions to eliminate redundant back-and-forth.
- **4 Failure Vectors Matrix**: Structured probing for failure modes, concurrency/idempotency, backward compatibility, and boundary limits in `references/stage-templates/1-question.md`.
- **Decision Tree & Trade-Off Branching**: Interactive branch-by-branch evaluation of architectural options.
- Enriched `references/phases-checklist.md` with Phase 1 stress-testing gates.

## [1.0.0] - 2026-08-19

### Added
- Canonical `SKILL.md` defining the 5-phase QRSPI engineering workflow compliant with the [agentskills.io](https://agentskills.io/specification) standard.
- Modular stage templates under `references/stage-templates/` (`1-question.md`, `2-research.md`, `3-structure.md`, `4-plan.md`, `5-implement.md`).
- Living Architecture Decision Record (ADR) index template (`references/index-template.md`).
- Phase-gate quality checklist (`references/phases-checklist.md`).
- Multi-harness interactive and unattended POSIX installer (`install.sh`) supporting Gemini, Claude, Codex, OpenCode, and standard agentskills roots.
- Agent Lifecycle prompt hook (`hooks/prompt-hook.sh`) to intercept complex tasks in Claude Code and Gemini CLI.
- POSIX-compliant modular session validator script (`scripts/verify-session.sh`).
- GitHub Actions CI workflow (`.github/workflows/ci.yml`) for YAML validation, shellcheck, and multi-harness installation tests.
- Repository governance policy (`AGENTS.md`) with trunk-based release protocol and user consent guardrails.
