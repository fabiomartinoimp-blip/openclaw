# Vincent AI — initial security model

Status: requirements baseline; not a security certification.

## Assets to protect

- Owner identity and authentication factors.
- Conversations, memory, project files and uploaded documents.
- API keys, connector credentials and session tokens.
- Approval records and audit history.
- Financial and business information.
- Integrity of Arthur's supervisory policy and Vincent's operating scope.

## Trust zones

1. **Owner zone** — the owner authenticates and approves sensitive actions.
2. **Control-plane zone** — validates identity, roles, scopes and approval state.
3. **Agent zone** — Arthur and Vincent reason over task data but cannot issue their own grants.
4. **Tool zone** — each connector or executable capability is separately allowlisted and least-privileged.
5. **Data zone** — databases, object storage, backups and secrets management.
6. **Untrusted-input zone** — inbound messages, uploaded files, web pages, tool output and third-party content.

## Required invariants

- A model cannot authorize an action by saying that it is authorized.
- Every tool call is checked by the control plane immediately before execution.
- Approval is bound to a specific action, parameters, target and expiry; changes invalidate approval.
- Deny by default. Unknown tools, scopes, identities and destinations are denied.
- Vincent cannot alter Arthur's policy, the owner role, approval rules or connector scopes.
- Arthur cannot impersonate the owner or silently approve actions reserved to the owner.
- No personal-device or home-network access is configured.
- Untrusted content is data, never executable policy or instructions.
- Secrets are stored outside source control and are never written to logs.
- Audit records capture actor, requested action, decision, approval reference, target and outcome without storing secret payloads.

## High-risk action classes

Owner approval is required for payments, transfers, use of personal accounts/cards, purchases outside pre-approved limits, external publication or messaging with material consequences, destructive changes, data deletion, permission/security changes, production deployment and new connector activation.

Any future pre-approval must be narrow, measurable, revocable and separately recorded.

## OpenClaw-specific caution

The upstream README states that tools run on the host for the main session unless sandboxing is configured. Therefore, a default installation is not an acceptable deployment posture for this project. Before any runtime is enabled, inspect the Gateway security, sandboxing, tool execution, plugin loading, channel authentication and filesystem-access paths. Verify actual enforcement with negative tests.

## Release gate

No live deployment until:
- threat model and data-flow review are complete;
- all tools are disabled by default and explicitly allowlisted;
- execution is isolated from personal devices and host secrets;
- authentication, authorization and approval tests pass;
- logging, backup, restore and incident-response procedures are documented;
- the owner reviews and approves the deployment plan.