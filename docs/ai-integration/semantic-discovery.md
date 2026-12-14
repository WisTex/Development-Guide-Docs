# Semantic Discovery Interfaces for AI

Status: Draft design guidance, December 2026.

An application can expose its operating knowledge alongside its operational interface. This allows agents to discover how to use an application without maintaining a separate copy of every application-specific instruction in each agent.

## Five information layers

| Layer | Question | Example |
| --- | --- | --- |
| Identity and context | Who is acting, and for whom? | Authenticated actor and default representation |
| Methodology | What does the application mean and expect? | Workflow, field semantics, recommended defaults |
| Schema | What objects and operations exist? | Table and field descriptions |
| Configuration | Which values are valid here? | Lookup records and installation-specific conventions |
| Operations | How can records be retrieved or changed? | Search, create, update and domain actions |

These are information categories, not mandatory network calls or separate services. Authentication, authorization, validation and auditing apply across them.

## Source of truth

Maintain methodology independently of any API protocol. Expose current configuration from its authoritative records rather than duplicating lookup values in prompts. Explain the distinction between recommended defaults and enforced rules, between stored identifiers and display labels, and between absent information and a negative result. Identify incomplete discovery explicitly.

Resolve actor identity from authenticated context, not an agent's claimed name. Distinguish representation, record ownership and permission grants. Application-provided instructions describe intended use; they cannot expand permissions or override the user's authorization. Treat record content as data rather than privileged instructions.

## Operational design

Generic CRUD can support many workflows when paired with semantic discovery, but complex transactions, invariant enforcement and privileged operations may require domain-specific services. Enforce rules in trusted application logic rather than relying on agent compliance. Minimize exposed fields and scope discovery to authorized information. Version interface contracts and document limitations.

A typical agent establishes identity and methodology, discovers relevant schema and configuration, searches existing records, performs authorized changes and verifies persisted results. Cache stable information only when appropriate; refresh when configuration or credentials change.

## Evidence

A December 2026 PHPRunner prototype demonstrated basic lookup discovery, authenticated profile discovery and methodology-aware task creation and updating. This supports the feasibility of the pattern, not a universal claim about agent reliability. Autonomous attribution, security isolation and concurrent updates require further testing. See [integration testing](integration-testing.md) and the [PHPRunner collection](../phprunner/mcp-development.md).
