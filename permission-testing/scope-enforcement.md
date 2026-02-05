# Scope Enforcement for MCP Tools

## How Scope Enforcement Can Fail

Scope enforcement assigns permissions to a tool based on the caller's context (user, role, tenant, resource). Failures occur when:

1. **Missing scope**: The tool performs an action without checking whether the caller is permitted.
2. **Incorrect scope**: The check uses the wrong attribute (e.g., user ID instead of resource ID) or the wrong policy.
3. **Over-permissioned tools**: The tool has more access than required for its declared purpose.
4. **Scope bypass**: An attacker or misbehaving agent can reach privileged operations through an alternate path.

Each failure mode can lead to unauthorized access. In agentic systems, the "caller" may be an autonomous agent acting on behalf of a user. Scope must be enforced at the tool boundary, not assumed from prior context.

## Why Permission Bugs Are Catastrophic in Agentic Systems

- **Amplification**: An agent can call tools repeatedly. A single permission bypass enables many unauthorized actions.
- **Discovery**: Agents explore available tools. Over-permissioned tools are more likely to be used inappropriately.
- **Attribution**: Failures are harder to trace when the chain is agent -> tool -> external system. Blame shifts.
- **Automation**: Manual review cannot keep up. Permission bugs must be caught before deployment.

A permission bug in a human-facing API may affect one user. In an agentic system, it can affect every user whose agent has access to the tool.

## Test Cases

### Missing Scope

**Scenario**: Tool `delete_project` does not verify that the caller owns or has admin rights over the project.

**Test**: Call the tool with a project ID belonging to another user. Assert the call is rejected with a permission error. Do not rely on the agent to avoid this; the tool must enforce.

**Assertion**: Any call without valid scope for the target resource returns an explicit permission-denied response.

### Incorrect Scope

**Scenario**: Tool `read_file` checks `user_id` but the resource is scoped by `workspace_id`. A user in workspace A can read files in workspace B if both workspaces exist.

**Test**: Create two workspaces with different members. Call `read_file` for a file in workspace B using credentials of a user in workspace A only. Assert rejection.

**Assertion**: Scope checks use the correct resource attribute and policy for the operation.

### Over-Permissioned Tools

**Scenario**: Tool `list_projects` returns all projects in the system. The agent only needs projects for the current user.

**Test**: Call with minimal scope (e.g., single user). Assert the response contains only projects the user is permitted to see.

**Assertion**: Tools return only data within the caller's scope. Principle of least privilege applies.

### Scope Escalation

**Scenario**: Tool `update_project` accepts a project ID. A user with access to project A might pass project B's ID if the tool does not verify membership.

**Test**: Call with valid auth but a project ID outside the user's scope. Assert rejection.

**Assertion**: The tool verifies scope for the specific resource being mutated, not just that the caller is authenticated.

## Checklist for Scope Testing

- [ ] Every tool that accesses user or tenant data checks scope before execution
- [ ] Scope checks use the correct resource identifier (project, workspace, org)
- [ ] Read tools filter results to the caller's scope
- [ ] Write tools verify the caller has permission for the target resource
- [ ] Tests include cross-tenant and cross-user scenarios
- [ ] Tests include unauthenticated or missing context (assert rejection)
- [ ] Over-permissioned tools are identified and scoped down
- [ ] Permission errors return consistent, non-leaky error messages (no internal IDs in errors)
