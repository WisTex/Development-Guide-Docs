# Testing AI Application Integrations

Status: Draft reusable checklist, December 2026.

Use disposable records, synthetic secrets and distinct test credentials. Record versions, configuration, actor context, intended operations, responses and persisted outcomes without storing credentials.

| Test area | Acceptance criterion |
| --- | --- |
| Identity | Authenticated actor and representation resolved correctly; no secrets returned |
| Discovery | Authorized schema, methodology and configuration available; incomplete results identified |
| Creation | Correct owner, attribution, defaults and classification; no invented data |
| Update | Intended fields change; unrelated data and original creation metadata preserved |
| Cross-actor update | Authorized second actor recorded correctly; ownership and creator preserved |
| Autonomous behavior | Correct conventions applied without field-by-field prompting |
| Value handling | Zero, false, empty, NULL and omitted values tested independently |
| Authorization | Unauthorized reads and writes fail without data disclosure or mutation |
| Secret isolation | Synthetic secrets absent from unauthorized responses, logs and errors |
| Credential lifecycle | Rotation and revocation verified, including existing sessions |
| Concurrency | Conflicts detected or documented; lost-update behavior characterized |
| Recovery | Partial failures and retries handled without unintended duplication |

Verify actual persisted state independently of the tool response. Distinguish client-supplied attribution from server-enforced audit evidence. Test custom handlers separately from generated operations. Run realistic workflows to evaluate duplicate avoidance, classification, preservation of existing information and escalation when instructions are ambiguous.

Record each result as verified, operator-reported, failed, unresolved or not tested. Repeat after changes to schema, permissions, client configuration or application versions. A successful CRUD test does not establish production security.
