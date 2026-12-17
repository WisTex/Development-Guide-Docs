# PHPRunner REST and MCP Field Handling

**Status:** Draft; observed in a PHPRunner 11.4 prototype, December 2026.

Distinguish database defaults, form-prefilled suggestions, application-assigned values (including event logic), and explicit API inputs. A value prefilled in an interactive form is not necessarily applied by a generated API.

| Input or behavior | Observed result |
| --- | --- |
| Omitted field with database default | Database default applied on insertion |
| Omitted field with form-only default | Form default did not apply |
| Numeric zero | Could be omitted by generated write handling |
| String "0" | Persisted explicit zero in tested integer fields |
| Empty string or NULL | Failed to clear an existing nullable date |
| Modification timestamp | Did not advance automatically in schema without automatic update logic |
| Successful response to restricted update | Record remained unchanged in one test |

The generated description explicitly warns that empty, null, false and numeric zero values are omitted on insert/update. The string-zero workaround is verified for the tested fields, not every type. Clearing fields remains unresolved; do not substitute zero or arbitrary sentinel values for NULL.

Read records back after writes. Compare intended and persisted values, including fields expected to remain unchanged. Report discrepancies. Preserve original creation metadata and use application-maintained modification metadata where available. If the client must supply attribution, distinguish it from independently authenticated audit evidence.

Test database defaults, UI defaults, Before/After events and API writes separately for each relevant field. Do not infer API field availability from designer page visibility. See [API security](api-security.md).

## Lookup validation and edit behavior

In a December 2026 multi-select test, the UI limited selection to existing lookup entries. The generated API accepted a value absent from the lookup table. The value persisted and was visible on display, but the UI discarded it when the record was edited and saved.

A successful API write and a successful read-back alone cannot establish that a later form edit will preserve the value. Verify the full sequence on a disposable record. Compare the stored value before and after saving the UI form.

- Check proposed values against the permitted lookup rows. Account for filters, pagination and access restrictions before declaring a value missing.
- Leave unrelated fields out of updates. Preserve unresolved values and flag them for review.
- Where every writer must enforce lookup membership, validate on the server for each write path. Record visibility rules alone do not enforce this.
- Test each control and configuration before applying this finding elsewhere. See [lookup discovery](lookup-discovery.md#multi-select-lookups).
