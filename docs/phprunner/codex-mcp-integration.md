# Codex Integration with PHPRunner MCP

**Status:** Draft; December 2026 observed behavior.

The tested PHPRunner MCP endpoint accepted an X-Auth-Token header. A sanitized Codex configuration pattern is:

```toml
[mcp_servers.example_app]
url = "https://example.invalid/path/to/mcp.php"
env_http_headers = { "X-Auth-Token" = "EXAMPLE_APP_API_KEY" }
enabled = true
```

The header mapping references an environment variable, not a literal secret. Adapt the URL to the deployed endpoint and verify the current client configuration format. Do not commit credentials.

## Conversation-specific credentials

In one Codex plugin integration, changing the configured API key affected new conversations while existing conversations continued using the previous key. This allowed two conversations to act as distinct authenticated users against the same endpoint. This is an observed client behavior, not a guaranteed session contract or a claim that every Codex configuration behaves identically.

Discover authenticated actor context before writes. Do not infer identity from a model name, conversation label or current plugin settings. Changing a client configuration is not server-side revocation; revoke old credentials at the service when necessary.

## Verification

Test connection, tool discovery, authenticated actor resolution, creation and updates with separate credentials. Read back ownership and attribution. Distinguish explicitly instructed attribution from autonomous behavior and server-enforced auditing.
