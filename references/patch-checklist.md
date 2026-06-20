# Delegate Multi-Model — Patch Checklist

> 逐条 patch 指令。每条包含精确的 old_string 和 new_string。
> 按顺序执行，每完成一条验证一条。共 7 条。

**目标文件：** `~/.hermes/hermes-agent/tools/delegate_tool.py`

---

## Patch 1/7: 函数签名 — 添加 model 参数

**位置：** `delegate_task()` 函数定义

<old_string>
def delegate_task(
    goal: Optional[str] = None,
    context: Optional[str] = None,
    toolsets: Optional[List[str]] = None,
    tasks: Optional[List[Dict[str, Any]]] = None,
    max_iterations: Optional[int] = None,
    acp_command: Optional[str] = None,
    acp_args: Optional[List[str]] = None,
    role: Optional[str] = None,
    parent_agent=None,
) -> str:
</old_string>

<new_string>
def delegate_task(
    goal: Optional[str] = None,
    context: Optional[str] = None,
    toolsets: Optional[List[str]] = None,
    tasks: Optional[List[Dict[str, Any]]] = None,
    model: Optional[Dict[str, Any]] = None,
    max_iterations: Optional[int] = None,
    acp_command: Optional[str] = None,
    acp_args: Optional[List[str]] = None,
    role: Optional[str] = None,
    parent_agent=None,
) -> str:
</new_string>

---

## Patch 2/7: 单任务构造 — 转发顶层 model 到 task

**位置：** `elif goal and isinstance(goal, str) and goal.strip():`

<old_string>
    elif goal and isinstance(goal, str) and goal.strip():
        task_list = [
            {"goal": goal, "context": context, "toolsets": toolsets, "role": top_role}
        ]
</old_string>

<new_string>
    elif goal and isinstance(goal, str) and goal.strip():
        task = {"goal": goal, "context": context, "toolsets": toolsets, "role": top_role}
        if model is not None:
            task["model"] = model
        task_list = [task]
</new_string>

---

## Patch 3/7: 任务循环 — per-task model 解析 + 顶层 fallback

**位置：** `for i, t in enumerate(task_list):` 循环内，`effective_role` 之后

<old_string>
            effective_role = _normalize_role(t.get("role") or top_role)
            child = _build_child_agent(
                task_index=i,
                goal=t["goal"],
                context=t.get("context"),
                toolsets=t.get("toolsets") or toolsets,
                model=creds["model"],
                max_iterations=effective_max_iter,
                task_count=n_tasks,
                parent_agent=parent_agent,
                override_provider=creds["provider"],
                override_base_url=creds["base_url"],
                override_api_key=creds["api_key"],
                override_api_mode=creds["api_mode"],
</old_string>

<new_string>
            effective_role = _normalize_role(t.get("role") or top_role)
            task_model_cfg = t.get("model")
            if isinstance(task_model_cfg, dict):
                task_creds = _resolve_per_task_credentials(task_model_cfg, creds)
            elif isinstance(task_model_cfg, str) and task_model_cfg.strip():
                cfg_str = task_model_cfg.strip()
                if "/" in cfg_str:
                    parts = cfg_str.split("/", 1)
                    task_creds = _resolve_per_task_credentials(
                        {"provider": parts[0].strip(), "model": parts[1].strip()},
                        creds,
                    )
                else:
                    task_creds = _resolve_per_task_credentials(
                        {"model": cfg_str}, creds
                    )
            elif model is not None:
                if isinstance(model, dict):
                    task_creds = _resolve_per_task_credentials(model, creds)
                elif isinstance(model, str) and model.strip():
                    cfg_str = model.strip()
                    if "/" in cfg_str:
                        parts = cfg_str.split("/", 1)
                        task_creds = _resolve_per_task_credentials(
                            {"provider": parts[0].strip(), "model": parts[1].strip()},
                            creds,
                        )
                    else:
                        task_creds = _resolve_per_task_credentials(
                            {"model": cfg_str}, creds
                        )
                else:
                    task_creds = creds
            else:
                task_creds = creds
            child = _build_child_agent(
                task_index=i,
                goal=t["goal"],
                context=t.get("context"),
                toolsets=t.get("toolsets") or toolsets,
                model=task_creds["model"],
                max_iterations=effective_max_iter,
                task_count=n_tasks,
                parent_agent=parent_agent,
                override_provider=task_creds["provider"],
                override_base_url=task_creds["base_url"],
                override_api_key=task_creds["api_key"],
                override_api_mode=task_creds["api_mode"],
</new_string>

---

## Patch 4/7: 新增 _guess_provider_for_model() + _resolve_per_task_credentials()

**位置：** 在 `_resolve_delegation_credentials()` 函数之后，`_load_config()` 之前

<old_string>
def _load_config() -> dict:
</old_string>

<new_string>
def _guess_provider_for_model(model, fallback_provider=None):
    """Guess which provider offers the given model name."""
    if not model:
        return fallback_provider
    m = str(model).lower()
    PATTERNS = [
        (("mimo-", "mimo"), "xiaomi"),
        (("glm-", "glm", "chatglm", "cogview"), "zai"),
        (("deepseek-", "deepseek"), "deepseek"),
        (("kimi-", "kimi", "moonshot"), "kimi"),
        (("minimax-", "minimax", "abab"), "minimax"),
        (("qwen", "qwq", "qwen-"), "dashscope"),
    ]
    for prefixes, provider in PATTERNS:
        if any(m.startswith(p) or p in m for p in prefixes):
            return provider
    return fallback_provider


def _resolve_per_task_credentials(task_model_cfg, fallback_creds):
    """Resolve per-task model/provider. Returns fallback_creds on any failure."""
    provider = str(task_model_cfg.get("provider") or "").strip() or None
    model = str(task_model_cfg.get("model") or "").strip() or None

    if not provider and not model:
        return dict(fallback_creds)

    if not provider:
        provider = _guess_provider_for_model(model, fallback_creds.get("provider"))

    if not provider:
        return dict(fallback_creds)

    try:
        from hermes_cli.runtime_provider import resolve_runtime_provider
        runtime = resolve_runtime_provider(requested=provider, target_model=model)
    except Exception:
        return dict(fallback_creds)

    api_key = runtime.get("api_key", "")
    if not api_key:
        return dict(fallback_creds)

    return {
        "model": model or runtime.get("model") or fallback_creds.get("model"),
        "provider": runtime.get("provider"),
        "base_url": runtime.get("base_url"),
        "api_key": api_key,
        "api_mode": runtime.get("api_mode"),
    }


def _load_config() -> dict:
</new_string>

---

## Patch 5/7: Schema 顶层 — 添加 model 参数

**位置：** `DELEGATE_TASK_SCHEMA["parameters"]["properties"]` 中，`"toolsets"` 之后

<old_string>
                    "['terminal', 'file', 'web'] for full-stack tasks."
                ),
            },
            "tasks": {
</old_string>

<new_string>
                    "['terminal', 'file', 'web'] for full-stack tasks."
                ),
            },
            "model": {
                "type": "string",
                "description": "Model name or provider/model for the subagent (e.g. 'mimo-v2.5-pro' or 'xiaomi/mimo-v2.5-pro'). Used for single-task (goal) mode, or as default for tasks without their own model field. Provider auto-detected from model name."
            },
            "tasks": {
</new_string>

---

## Patch 6/7: Schema tasks.items — 添加 model 字段

**位置：** `tasks.items.properties` 中 `"role"` 字段之后

<old_string>
                        "role": {
                            "type": "string",
                            "enum": ["leaf", "orchestrator"],
                            "description": "Per-task role override. See top-level 'role' for semantics.",
                        },
                    },
</old_string>

<new_string>
                        "role": {
                            "type": "string",
                            "enum": ["leaf", "orchestrator"],
                            "description": "Per-task role override. See top-level 'role' for semantics.",
                        },
                        "model": {
                            "type": "string",
                            "description": "Model name or provider/model for this specific task (e.g. 'mimo-v2.5-pro' or 'xiaomi/mimo-v2.5-pro'). Provider auto-detected from model name. Falls back to top-level or delegation config if not set."
                        },
                    },
</new_string>

---

## Patch 7/7: Registry handler — 传递 model 参数

**位置：** `registry.register()` 的 handler lambda 中

<old_string>
        tasks=args.get("tasks"),
        max_iterations=args.get("max_iterations"),
</old_string>

<new_string>
        tasks=args.get("tasks"),
        model=args.get("model"),
        max_iterations=args.get("max_iterations"),
</new_string>
