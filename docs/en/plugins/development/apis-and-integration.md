# Plugin APIs and integration

--8<-- "includes/plugin-development-version.md"

Plugins run inside the Dispatcharr Django application. Use `context["dispatch_task"]` for a plugin's own actions and `context["report_progress"]` for progress. Plugins can use Django models and transactions where appropriate, but should not ask users for the host Dispatcharr URL or credentials to call their own application. Use `context["logger"]` for logs and avoid logging credentials or sensitive user data.

Choose the narrowest integration that fits the work:

1. For another action in your plugin, declare the action and use `dispatch_task`. See [Runtime and events](runtime-and-events.md#long-running-work).
2. To request an approved first-party background task, use `dispatch_internal_task` as shown below.
3. For data access that needs Django models, use the application models and transactions where appropriate. Those internals can change, so test against the Dispatcharr versions your plugin supports.

If HTTP is genuinely necessary, use Django's `reverse()` to build internal URLs, set a short timeout, and declare `outbound_network` for manifest version 2 or later.

Normal ORM work in `run()` and `stop()` is cleaned up by Dispatcharr. Threads or greenlets started by a plugin must close their own database connections when they finish. Keep expensive work out of lifecycle hooks and use the background queue where appropriate.

## Python execution context

Dispatcharr passes a context dictionary to plugin hooks. The available keys depend on the hook:

| Key | Action `run`, page `handle_ui_request`, and `stop` | `get_fields` | Leadership hooks | Purpose |
| --- | :---: | :---: | :---: | --- |
| `settings` | Yes | Yes | Yes | Saved settings. Action and page contexts include field defaults; discovery receives saved values before defaults are merged. Leadership uses a discovery-time snapshot. |
| `data_dir`, `code_dir` | Yes | Yes | Yes | Durable data directory and replaceable plugin code directory. `data_dir` may not exist during discovery. |
| `logger` | Yes | Yes | Yes | Python logger for plugin messages. Do not log secrets. |
| `dispatcharr` | Yes | Yes | Yes | Watched-directory paths and filesystem helpers, described below. |
| `actions` | Yes | No | Yes | Mapping of action IDs to their definitions. |
| `report_progress` | Yes | No | Yes | `report_progress(percent, message=None)`. Has no effect without an active action task, including in page commands, stop hooks, and leadership hooks. Updates may be throttled. |
| `dispatch_task` | Yes | No | Yes | `dispatch_task(action_id, params=None)` queues a declared plugin action and returns its task ID. |
| `dispatch_internal_task` | Yes | No | Yes | `dispatch_internal_task(task_name, args=None, kwargs=None)` queues an approved first-party task and returns its task ID. |
| `get_settings` | No | No | Yes | `get_settings()` reads current saved settings with defaults from the database. |
| `dispatch_scheduled_task` | No | No | Yes | `dispatch_scheduled_task(action_id, params=None)` queues a declared action with a `schedule` trigger while this process holds leadership. |
| `start_service` | No | No | Yes | `start_service(target, name=None)` starts a managed leader service. Pass `name` as a keyword argument. |

`dispatch_task` and `dispatch_scheduled_task` default `params` to an empty object and require `background_tasks` for manifest version 2 or later. Unknown action IDs raise `ValueError`. Scheduled dispatch checks local leadership, but is not a fencing guarantee. `get_settings()` can fail if the plugin has been deleted. See [Runtime and events](runtime-and-events.md) and [Persistent services](persistent-services.md) for execution and lifecycle requirements.

### Watched-directory helpers

The `context["dispatcharr"]` mapping exposes `directories` with `logos`, `m3u`, and `epg` paths, plus:

| Helper | Behavior |
| --- | --- |
| `ensure_directory(name)` | Create a named watched directory if needed and return its absolute path. An unknown name raises `ValueError`. |
| `remove_directory(path)` | Remove a directory tree below the plugin's data directory or a watched directory. The path must be absolute; roots, outside paths, and symlink traversal are rejected. A missing target raises `FileNotFoundError`. |

Creating a watched directory or removing a tree under one requires `filesystem_write` for manifest version 2 or later. Removing a tree under the plugin's own data directory does not. Do not remove shared content that does not belong to your plugin. Discovery helpers expire when `get_fields` returns, and runtime helpers stop working when the plugin instance is replaced or removed. See [Storage and lifecycle](storage-and-lifecycle.md#watched-directories) for an example.

## Approved internal tasks

`context["dispatch_internal_task"]` is limited to explicitly approved Dispatcharr tasks. Declaring `celery_dispatch` is required for manifest version 2 or later, but does not allow arbitrary Celery tasks. Approved tasks are queued on `plugins`.

For example, to queue an EPG refresh, add `"celery_dispatch"` to the manifest's `capabilities` list. Then call the helper from an action with the ID of the EPG source to refresh:

```python
task_id = context["dispatch_internal_task"](
    "apps.epg.tasks.refresh_epg_data", args=[source_id]
)
return {"status": "started", "task_id": task_id}
```

| Task name | Arguments | Purpose |
| --- | --- | --- |
| `apps.epg.tasks.refresh_epg_data` | `source_id`, optional `force=False` | Refresh an EPG source. |
| `apps.m3u.tasks.refresh_single_m3u_account` | `account_id` | Refresh an M3U account. |

For example, pass `kwargs={"force": True}` when an EPG refresh needs the task's force option. See [Runtime and events](runtime-and-events.md) for plugin-owned actions.

Enable the plugin, approve its capability request, and run the action with a valid source ID. The returned task ID identifies queued work; queuing it does not mean the refresh has completed.

`args` must be a list or tuple, and `kwargs` must be a mapping. An unapproved task name or invalid arguments raise `ValueError`; missing `celery_dispatch` on a version 2 or later manifest raises `PermissionError`. These first-party tasks are not plugin actions and their IDs should not be assumed to appear in plugin task history.

## REST endpoints

These endpoints are useful for UI integrations and tooling. They are not a substitute for in-process plugin helpers.

For example, after copying a plugin directory, call the reload endpoint before listing plugins. To run an action, enable the plugin first and send its action ID and parameters to the run endpoint. Authenticate requests as required by your Dispatcharr installation.

| Method and path | Purpose |
| --- | --- |
| `GET /api/plugins/plugins/` | List plugins. Settings are omitted for non-administrators. |
| `POST /api/plugins/plugins/reload/` | Reload discovery. |
| `POST /api/plugins/plugins/import/` | Import a ZIP in the multipart `file` field. |
| `POST /api/plugins/plugins/<key>/settings/` | Update settings using `{"settings": {...}}`. |
| `POST /api/plugins/plugins/<key>/run/` | Run an action using `{"action": "id", "params": {...}}`. |
| `POST /api/plugins/plugins/<key>/enabled/` | Enable or disable using `{"enabled": true}` or `false`. |
| `DELETE /api/plugins/plugins/<key>/delete/` | Uninstall a plugin. |

The plugin list omits saved `settings` for non-admin users. Running an action for a disabled plugin returns HTTP 403. When uninstalling a plugin with nonempty saved data, a request without a choice returns HTTP 409 and `data_confirmation_required: true`. Retry with a JSON body containing `{"data_action": "keep"}` or `{"data_action": "delete"}`. Empty data directories are removed automatically.
