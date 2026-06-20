# Verified Pitfalls — Delegate Multi-Model

> All pitfalls below were hit during implementation and verified.
> Read before installing or troubleshooting.

---

## Pitfall 1: Gateway restart is NOT enough — need full stop/start

`hermes gateway restart` gracefully drains sessions. During drain, the old
Python process may persist for minutes. Module changes to `delegate_tool.py`
won't take effect until a COMPLETELY NEW process starts.

**Fix:**
```bash
systemctl --user stop hermes-gateway
sleep 2
rm -f ~/.hermes/hermes-agent/tools/__pycache__/delegate_tool*.pyc
systemctl --user start hermes-gateway
sleep 4
```

Then verify with a NEW session (not a resumed one — old sessions have
the old module loaded in memory).

---

## Pitfall 2: `anyOf` in JSON tool schema breaks LLM parameter passing

When the top-level `model` parameter used `anyOf` (accepting string OR object),
the LLM could DESCRIBE the parameter correctly but would NOT pass it in the
actual tool call. The parameter appeared as `null` on every invocation.

**Root cause:** OpenAI-style tool calling has poor support for `anyOf` in
function parameter schemas. The LLM sees it but doesn't use it.

**Fix:** Use `"type": "string"` only. All three formats (model name, provider/model,
object dict) are handled in Python code, not in schema validation:
- `"mimo-v2.5-pro"` → auto-detect provider via `_guess_provider_for_model()`
- `"xiaomi/mimo-v2.5-pro"` → split on `/` in task loop
- `{"provider": "xiaomi", "model": "mimo-v2.5-pro"}` → dict handled in code

---

## Pitfall 3: Result metadata shows parent model, not child model

`delegate_task()` results always show the PARENT model in metadata:
```json
{"model": "deepseek-v4-pro", ...}
```

This does NOT mean the child ran on DeepSeek. The metadata reflects the
parent process, not the child. To verify which model was actually used,
check the agent log:
```bash
grep "provider=xiaomi model=mimo" ~/.hermes/logs/agent.log
```

---

## Pitfall 4: Single-task mode model forwarding is code-complete but LLM-unreliable

The code correctly forwards the top-level `model` parameter to single-task mode:
```python
elif goal:
    task = {"goal": goal, ...}
    if model is not None:
        task["model"] = model      # ← code is correct
```

However, the LLM's tool-calling rarely passes `model` as a top-level parameter.
It describes model in text but omits it from the tool call.

**Workaround:** Use `tasks` array mode (batch) for reliable per-task model override:
```python
delegate_task(tasks=[{"goal": "...", "model": "xiaomi/mimo-v2.5-pro"}])
```

Or use programmatic calls (not through LLM tool-calling) — e.g. from
`execute_code` in the multi-model-debate orchestrator.

---

## Pitfall 5: Old sessions cache the module

Even after gateway restart, existing/resumed sessions have the old
`delegate_tool.py` module loaded in their Python process memory.
Changes only take effect in FRESH sessions.

**Verification:**
```bash
python3 -c "from tools.delegate_tool import _resolve_per_task_credentials; print('OK')"
```
If this fails (ImportError), the session is using old code.
