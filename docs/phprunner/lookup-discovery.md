# Programmatic Lookup Discovery in PHPRunner

**Status:** Draft; basic table-backed discovery verified in a PHPRunner 11.4 prototype.

A generated API may expose stored identifiers without explaining their display labels. PHPRunner project metadata can help an AI discover the relationship and retrieve the actual lookup records.

## Discovery algorithm

1. Describe the requested source table through the generated MCP context, applying its accessibility checks.
2. Construct ProjectSettings using the canonical table name returned by the description.
3. Iterate the described fields, optionally restricting to a requested field.
4. Read getLookupTable($field), getLinkField($field) and getDisplayField($field).
5. Describe the target table through the same context. Omit inaccessible targets and require list permission.
6. Check that both stored-value and display fields appear in the target description.
7. Return mappings containing lookup_table, value_field and display_field, plus an indication that discovery is incomplete.

Retrieve actual values using authorized list operations. Write stored identifiers rather than display labels.

## Multi-select lookups

A lookup mapping identifies the source of choices. It does not establish how a multi-select control encodes a set of values. In the tested PHPRunner 11.4 configuration, multiple numeric IDs were stored in a single text field as `2,5,9`, without spaces. Confirm the format for each control before writing. Compare whole values after splitting the string so that `2` cannot match `12`.

Test the UI and API separately. See [lookup validation and edit behavior](api-field-handling.md#lookup-validation-and-edit-behavior).

## Limitations

This approach does not resolve manual lists, page-specific overrides, multi-select storage, filters, dependencies or display expressions. Stale lookup metadata may exist for ordinary fields; checking the actual configured control type remains an improvement. A missing mapping is not proof that no lookup exists. The generated describe operation is not a stronger field-level security boundary than the underlying API. Avoid returning inaccessible metadata.

See [MCP development](mcp-development.md) and [API security](api-security.md).
