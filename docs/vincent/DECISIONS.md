# Vincent AI — decision log

## D-001 — Keep the owner as the final authority
**Status:** Accepted requirement  
Arthur supervises Vincent; neither may change its own authority or bypass owner approval.

## D-002 — Separate policy enforcement from the language model
**Status:** Accepted requirement  
A deterministic control plane and tool broker must enforce authorization. Prompt instructions are supplementary only.

## D-003 — Cloud isolation
**Status:** Accepted requirement  
The production system must run in a separate cloud environment and must not access the owner's personal computer or home network.

## D-004 — OpenClaw is a candidate runtime, not yet an approved security boundary
**Status:** Provisional  
The current repository is an OpenClaw fork. Its Gateway, tools, sandboxing, channels and plugin boundaries require review before adoption. The upstream README warns that main-session tools run on the host unless sandboxing is configured.

## D-005 — Keep personal data out of this repository
**Status:** Accepted requirement  
The repository is currently public. Only generic engineering documentation and code may be committed here. Personal memory, business records, documents, credentials and private conversation exports must stay in private storage. Consider changing repository visibility only after owner review; no visibility change is made by this work.

## D-006 — Design first, deploy later
**Status:** Accepted requirement  
No server purchase, paid service, real connector activation or production deployment without a separate explicit owner decision.