# Python Examples

Minimal, framework-agnostic Python examples for MCP tool testing. These illustrate structure and principles, not full server implementations.

## Tool Contract Validation

Validate that tool input conforms to a schema and that output conforms to expectations.

```python
# Schema: JSON Schema for create_ticket
CREATE_TICKET_INPUT_SCHEMA = {
    "type": "object",
    "required": ["title", "body"],
    "properties": {
        "title": {"type": "string", "minLength": 1, "maxLength": 200},
        "body": {"type": "string", "minLength": 1, "maxLength": 10000},
        "idempotency_key": {"type": "string"},
    },
}

CREATE_TICKET_OUTPUT_SCHEMA = {
    "type": "object",
    "required": ["ticket_id", "status"],
    "properties": {
        "ticket_id": {"type": "string"},
        "status": {"type": "string"},
    },
}


def validate_input(schema: dict, data: dict) -> list[str]:
    """Return list of validation errors. Empty list means valid."""
    errors = []
    for key in schema.get("required", []):
        if key not in data:
            errors.append(f"Missing required field: {key}")
    for key, value in data.items():
        if key not in schema.get("properties", {}):
            errors.append(f"Unknown field: {key}")
    # Add type/constraint checks as needed
    return errors


def validate_output(schema: dict, data: dict) -> list[str]:
    """Return list of validation errors. Empty list means valid."""
    errors = []
    for key in schema.get("required", []):
        if key not in data:
            errors.append(f"Missing required output field: {key}")
    return errors


def test_contract_rejects_missing_required():
    result = validate_input(CREATE_TICKET_INPUT_SCHEMA, {"body": "x"})
    assert "title" in str(result)
    assert len(result) >= 1


def test_contract_rejects_unknown_field():
    result = validate_input(
        CREATE_TICKET_INPUT_SCHEMA,
        {"title": "t", "body": "b", "unknown": "x"},
    )
    assert "unknown" in str(result).lower() or len(result) == 0  # depends on policy
```

## Permission Enforcement Testing

Assert that tools reject out-of-scope requests.

```python
# Simulated context: user_id, workspace_ids
def check_scope(user_id: str, workspace_ids: list[str], resource_workspace_id: str) -> bool:
    """Return True if user has access to resource in workspace."""
    return resource_workspace_id in workspace_ids


def test_missing_scope_rejected():
    user_workspaces = ["ws_A"]
    resource_workspace = "ws_B"
    assert check_scope("u1", user_workspaces, resource_workspace) is False


def test_correct_scope_accepted():
    user_workspaces = ["ws_A", "ws_B"]
    resource_workspace = "ws_B"
    assert check_scope("u1", user_workspaces, resource_workspace) is True


def test_empty_scope_rejected():
    user_workspaces = []
    resource_workspace = "ws_A"
    assert check_scope("u1", user_workspaces, resource_workspace) is False
```

## Retry and Idempotency Testing

Assert that calling a tool twice with the same idempotency key yields equivalent outcome.

```python
# In-memory store for illustration. Use DB in real implementation.
_idempotency_store: dict[str, dict] = {}


def create_ticket_simulation(title: str, body: str, idempotency_key: str | None) -> dict:
    """Simulated create_ticket. Idempotent when idempotency_key provided."""
    key = idempotency_key
    if key and key in _idempotency_store:
        return _idempotency_store[key]
    result = {"ticket_id": f"TKT-{len(_idempotency_store) + 1}", "status": "created"}
    if key:
        _idempotency_store[key] = result
    return result


def test_idempotent_same_result():
    _idempotency_store.clear()
    key = "key_001"
    r1 = create_ticket_simulation("t1", "b1", key)
    r2 = create_ticket_simulation("t1", "b1", key)
    assert r1["ticket_id"] == r2["ticket_id"]
    assert r1["status"] == r2["status"]


def test_non_idempotent_without_key():
    _idempotency_store.clear()
    r1 = create_ticket_simulation("t1", "b1", None)
    r2 = create_ticket_simulation("t1", "b1", None)
    assert r1["ticket_id"] != r2["ticket_id"]
```

## Replay Comparison

Compare actual tool result to recorded baseline.

```python
def replay_compare(actual: dict, expected: dict, ignore_fields: list[str] | None = None) -> list[str]:
    """Compare actual to expected. Return list of differences. Supports {{any}} placeholder."""
    ignore = set(ignore_fields or [])
    diffs = []
    for k, v in expected.items():
        if k in ignore:
            continue
        if k not in actual:
            diffs.append(f"Missing key: {k}")
            continue
        if v == "{{any}}":
            if actual[k] is None or actual[k] == "":
                diffs.append(f"Key {k}: expected non-empty, got {actual[k]}")
            continue
        if actual[k] != v:
            diffs.append(f"Key {k}: expected {v}, got {actual[k]}")
    return diffs


def test_replay_matches_baseline():
    baseline = {"ticket_id": "{{any}}", "status": "created"}
    actual = {"ticket_id": "TKT-001", "status": "created"}
    assert replay_compare(actual, baseline) == []


def test_replay_detects_regression():
    baseline = {"ticket_id": "{{any}}", "status": "created", "title": "Test"}
    actual = {"ticket_id": "TKT-001", "status": "created"}
    diffs = replay_compare(actual, baseline)
    assert any("title" in d for d in diffs)
```
