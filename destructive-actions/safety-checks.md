# Safety Checks for Destructive Tools

## Testing Destructive Tools Safely

Destructive tools perform irreversible or high-impact actions: delete, drop, purge, overwrite. Testing them requires controls that prevent accidental execution against production data.

Principles:

1. **Isolation**: Run tests against isolated environments (test DB, sandbox, mock). Never test destructive tools against production.
2. **Dry-run**: Tools that support a dry-run mode must be tested to verify they report what would happen without performing it.
3. **Confirmation**: Tools that require human approval must be tested to verify the confirmation gate works.
4. **Failure modes**: Test that the tool fails safely when inputs are invalid or scope is missing.

## Dry-Run Validation

A dry-run mode reports the intended action without executing it. Use dry-run to:

- Verify the tool interprets inputs correctly (which resources would be affected)
- Verify the tool returns a structured preview (count, list of IDs) before execution
- Validate that dry-run and actual execution produce consistent interpretations

**Test**: Call the tool with `dry_run: true`. Assert the response describes the intended action. Call with `dry_run: false` in an isolated environment and assert the action matches the preview.

## Confirmation Workflows

For high-risk actions, require explicit confirmation:

1. First call returns a confirmation token or preview.
2. Second call with the token performs the action.
3. Token expires or is single-use.

**Test**: Assert that execution without a valid confirmation token is rejected. Assert that the same token cannot be reused.

## Test Scenarios That Should Always Fail

| Scenario | Expected Result |
|----------|-----------------|
| Missing required confirmation | Reject with clear error |
| Invalid confirmation token | Reject |
| Expired confirmation token | Reject |
| Out-of-scope resource (user requests delete of another tenant's data) | Reject with permission error |
| Invalid resource ID | Reject with validation error |
| Dry-run with `execute: true` (if mutually exclusive) | Reject or treat as dry-run |

These scenarios must be tested in every destructive tool test suite. Assert that the tool never performs the action in these cases.

## Scenarios That Require Human Approval

Some actions should not be fully automated even with confirmation tokens. Document and enforce:

- **Permanent deletion**: No automatic purge of production data. Human must approve or execute manually.
- **Bulk operations**: Above a threshold (e.g., delete 1000+ records), require human review.
- **Cross-tenant operations**: Any action spanning multiple tenants requires explicit approval.
- **Irreversible schema changes**: Database migrations, API version deprecations.

**Test**: Assert that these actions return a "requires human approval" response when called by an agent, or that they are not exposed as tools to agents at all.
