# Untestable Tool Designs

## Tool Designs That Cannot Be Reliably Tested

Some tool designs resist reliable testing. Avoid them.

### Free-Form Command Tools

**Pattern**: A tool that accepts arbitrary text and passes it to a shell, interpreter, or external system.

Example: `execute_command(command: string)` runs `command` as a shell command.

**Why it is untestable**:

- Input space is unbounded. Cannot enumerate valid or invalid inputs.
- Output is unstructured. Cannot assert on shape or semantics.
- Side effects are unknown. Any command can do anything.
- Security is impossible to enforce. Injection, privilege escalation, data exfiltration.

**Alternative**: Expose discrete, parameterized tools (e.g., `list_files(path)`, `read_file(path)`). Each has a bounded input schema and predictable output.

### Hidden Side Effects

**Pattern**: A tool that performs mutations or external calls not documented in its contract.

Example: `get_user(id)` also updates a "last accessed" timestamp or sends analytics.

**Why it is untestable**:

- Tests assume read-only behavior. Hidden writes cause test pollution and flakiness.
- Agents cannot reason about side effects they do not know about.
- Idempotency is broken. "Read" tools that write are not idempotent.

**Alternative**: Document all side effects. Split reads and writes into separate tools. If a read must have side effects, document and test them explicitly.

### Overloaded Tool Behavior

**Pattern**: A single tool that behaves differently based on input, with many modes and branches.

Example: `manage_resource(action, id, ...)` where `action` can be create, read, update, delete, list.

**Why it is hard to test**:

- Each action has different inputs, outputs, and side effects. One schema cannot adequately describe all.
- Contract is unclear. Agents and testers must infer behavior from documentation.
- Failure modes multiply. Each branch needs its own test coverage.

**Alternative**: Split into separate tools (`create_resource`, `get_resource`, `update_resource`, `delete_resource`). Each has a focused contract.

### Unbounded Output

**Pattern**: A tool that returns arbitrarily large or unbounded results.

Example: `search(query)` returns all matching records with no limit.

**Why it is problematic**:

- Tests cannot assert on full output. Sampling is insufficient.
- Agents receive oversized context. Performance and token limits suffer.
- Pagination or streaming is missing. No deterministic way to consume results.

**Alternative**: Require `limit` and `offset` (or cursor). Document max limit. Return pagination metadata.

### Implicit Context Dependencies

**Pattern**: A tool that relies on session state, prior tool results, or ambient context not passed as arguments.

Example: `get_next_item()` returns the "next" item based on internal cursor. No argument specifies which item.

**Why it is untestable**:

- Replay is impossible. Order of calls matters, but the contract does not specify it.
- Tests cannot isolate the tool. Must set up entire session state.
- Agents cannot reason about dependencies. Hidden coupling causes misuse.

**Alternative**: Pass explicit arguments. `get_item(cursor)` or `get_item(index)`. Context is explicit in the contract.

### Non-Deterministic Output Without Structure

**Pattern**: A tool that returns different results for the same input, with no way to assert equivalence.

Example: `generate_report()` returns a free-form report. Content varies by run.

**Why it is untestable**:

- Cannot assert on exact output. Cannot detect regressions.
- Replay testing fails. Baseline comparison is meaningless.

**Alternative**: Return structured data. If human-readable output is needed, generate it from structured data. Test the structure.
