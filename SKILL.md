---
name: delegate-multi-model
description: "Patch Hermes delegate_task to support per-task model/provider override. Enables assigning different LLMs to different subagents — delegate multi-model."
version: 1.0.0
category: devops
triggers:
  - "delegate multi-model"
  - "delegate per-task model"
  - "子代理多模型"
  - "delegate多模型"
  - "per-task model override"
  - "启用delegate模型覆盖"
  - "delegate-multi-model"
---

# Delegate Multi-Model Override

Patches Hermes `delegate_task` to support assigning different LLM models/providers
to individual subagent tasks — delegate multi-model.

## What This Enables

```python
# Before: all subagents use parent model
delegate_task(tasks=[{goal: "A"}, {goal: "B"}])

# After: each subagent can use a different model
delegate_task(tasks=[
    {goal: "A", model: "mimo-v2.5-pro"},
    {goal: "B", model: "glm-5.2"},
])
```

Supports 3 model specification formats:
| Format | Example |
|--------|---------|
| Model name only | `"mimo-v2.5-pro"` → provider auto-detected |
| Provider/model | `"xiaomi/mimo-v2.5-pro"` |
| Single-task mode | `delegate_task(goal="...", model="xiaomi/mimo-v2.5-pro")` |

## Installation

Load this skill, then tell Hermes: `安装 delegate multi-model patch`

The agent will read `references/patch-checklist.md` and apply the changes
to `~/.hermes/hermes-agent/tools/delegate_tool.py`.

After installation, restart the gateway:

**CRITICAL: `hermes gateway restart` is NOT enough.** You must fully stop then start
the gateway, and clear Python bytecode cache. See `references/pitfalls.md` for details.

Quick fix:
```bash
systemctl --user stop hermes-gateway
sleep 2
rm -f ~/.hermes/hermes-agent/tools/__pycache__/delegate_tool*.pyc
systemctl --user start hermes-gateway
```

Then test in a NEW session (not a resumed one).

## Verification

```bash
# Test that per-task model override works
hermes chat -q 'Call delegate_task with tasks array. Task 1: model="mimo-v2.5-pro", goal="Reply MIMO_OK". Task 2: model="deepseek-v4-pro", goal="Reply DEEPSEEK_OK"' -m deepseek-v4-pro --yolo
```

Check agent log for `provider=xiaomi model=mimo-v2.5-pro` entries.

## Uninstallation

To revert, restore `delegate_tool.py` from Hermes git or backup:
```bash
cd ~/.hermes/hermes-agent
git checkout tools/delegate_tool.py
```

## Affected File

Only one file is modified: `~/.hermes/hermes-agent/tools/delegate_tool.py`
(~120 lines added/modified across 5 locations)
