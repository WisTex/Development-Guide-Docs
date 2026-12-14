# PHPRunner API and MCP Security

**Status:** Draft; experimental PHPRunner 11.4 findings, December 2026. Not a security certification.

Generated MCP uses REST authentication and permission mechanisms in the inspected implementation. Table availability, page availability, operation permissions and record restrictions affect generated actions. Custom handlers are responsible for their own authorization. Read-only annotations are descriptive, not enforcement.

## Deployment baseline

Use separate credentials for distinct actors, restrict accessible tables and operations, and test with synthetic data before exposing sensitive records. Keep authentication fields, secrets and unrelated records outside the interface. Disable unnecessary delete access and detailed errors. Review logging for sensitive field values. UI hiding, search/export configuration and logging changes do not prove API field isolation: generated REST fields may include fields absent from designer pages.

## Authenticated profile discovery

Security::currentUserData() returned the authenticated user identifier in the tested application, but omitted newly added profile fields. A custom action resolved the authenticated numeric ID and queried only explicitly allowed profile columns for that ID. Never accept an arbitrary target ID for a self-profile action; do not return password hashes, tokens or API keys. Fail if identity cannot be established. Adapt table and field names to the application. A direct database query bypasses generic table access checks and must enforce its own narrow scope.

Organizational hierarchy, default representation, ownership and authorization are separate. A profile relationship is not a delegation grant. Client-assigned creator/updater fields are not server-enforced audit history.

## Test boundaries

Verify authorized and unauthorized list/get/insert/update operations, cross-owner access, hidden fields, synthetic secrets in responses/logs/errors, custom actions and credential revocation. Read back records independently after attempted writes. Test concurrent changes and nullable field clearing. Do not treat successful CRUD as proof of production security.

Vendor reference: [REST API security](https://xlinesoft.com/phprunner/docs/rest-api-security.htm).
