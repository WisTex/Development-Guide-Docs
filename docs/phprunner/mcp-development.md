# PHPRunner 11.4: Developing MCP Interfaces

**Status:** Draft; experimental findings from December 2026. Not official vendor documentation.

## Overview

PHPRunner 11.4 provides generated MCP table actions and custom actions. A useful AI interface combines generic record operations with semantic discovery tools explaining application conventions.

## Generated interface

In the tested configuration, the generated endpoint supported list_tables, describe_table, list_records, get_record, insert_record and update_record. Delete was not enabled. Available operations depend on configuration and permissions. The generated implementation uses REST API login, table permissions, record restrictions and Before/After events. Do not assume every deployment exposes the same tools.

Custom actions are authored in the PHPRunner editor. The generated usercode/mcp_actions.php returns an associative array of action definitions. Each definition has a description, inputSchema, optional requires permissions, annotations and handler accepting arguments and the MCP context. For example:

```php
$actions["example_status"] = array(
    "description" => "Explain an application convention.",
    "inputSchema" => array(
        "type" => "object",
        "properties" => (object)array(),
        "additionalProperties" => false
    ),
    "requires" => array(),
    "annotations" => array(
        "readOnlyHint" => true,
        "destructiveHint" => false,
        "idempotentHint" => true,
        "openWorldHint" => false
    ),
    "handler" => function($args, $mcp) {
        return array("status" => "Example only");
    }
);
```

This illustrative editor fragment assumes an existing actions array and return statement. An empty requires array is appropriate only for information available to every authenticated caller. Table-specific tools should declare appropriate permissions or perform equivalent dynamic checks. Annotations are not security controls. Custom handlers must enforce their own record-level authorization.

The inspected generated context supports requires mappings from table names to permission letters (including S for list access). It also provides callTableAction for invoking generated table operations. In the tested implementation, callTableAction("describe", array("table" => $table)) applies generated table accessibility checks. It depends on generated table actions being enabled.

## Semantic discovery

Provide concise, machine-readable explanations of application concepts, field meanings, workflow conventions, recommended defaults, and authenticated actor context. Prefer actual lookup records for configurable classifications rather than duplicating their definitions in tool descriptions. Keep application methodology independently documented. Generic CRUD plus semantic discovery can reduce the need for a separate tool for every workflow, but business rules and authorization must still be enforced by trusted application logic.

## Validation

Test discovery, writes, read-back, permission boundaries and realistic agent workflows separately. A successful tool response is not proof that every requested field persisted. See [field handling](api-field-handling.md) and [security](api-security.md).

## References

- [PHPRunner 11.4 release](https://xlinesoft.com/blog/2026/11/12/version-11-4/)
- [Vendor MCP experiment announcement](https://xlinesoft.com/blog/2026/09/10/experimenting-with-mcp-support-in-phprunner/)

The implementation observations above derive from inspected generated code and controlled integration tests, not a guarantee of behavior in other releases.
