# Vincent AI — project foundation

Status: design and audit phase. This directory contains public, non-sensitive engineering documentation.

## Mission

Build a private, cloud-hosted assistant platform with two distinct agents:
- **Arthur**: supervisory coordinator, policy interpreter, project continuity and reporting.
- **Vincent**: operational agent that performs only explicitly permitted work.

The owner is the final authority. Neither agent may grant itself permissions, change the hierarchy, bypass approval, or treat a model response as authorization.

## Non-negotiable boundaries

1. The service runs in an isolated cloud environment, not on the owner's personal computer.
2. No access to personal devices, local files, desktop, webcam, microphone, home network, personal browser, or peripherals.
3. External services are unavailable unless separately connected and explicitly scoped.
4. Financial, irreversible, security-sensitive, public-facing, and permission-changing actions require owner approval unless a narrowly defined rule is later approved.
5. Enforcement must live in deterministic application code and provider-side permissions, not only in prompts.
6. Secrets and private user data must never be committed to this public repository.

## Proposed logical architecture

- Private web application (responsive for iPhone and desktop) and approved messaging interface.
- Authentication and session management.
- Control plane: owner identity, roles, scopes, approvals, audit events and policy evaluation.
- Arthur supervisory service.
- Vincent operational runtime.
- Tool broker with allowlisted connectors and isolated execution.
- Persistent data layer for conversations, projects, memory, documents and audit records.
- Encrypted backups and tested restore procedures.

The diagram and technology choices remain provisional until the security and feasibility review is complete.

## Current implementation rule

Do not deploy, connect real accounts, add credentials, enable host-level tools, or perform live actions during this phase. First audit the upstream runtime and document the threat model.