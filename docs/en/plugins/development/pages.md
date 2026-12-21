# Plugin pages

--8<-- "includes/plugin-development-version.md"

Plugins can add administrator-only pages alongside their existing settings and actions. Pages run React components in an isolated frame and communicate with their Python plugin through a host-provided bridge.

## Declare a page

Add a `frontend` object to a manifest with version 1 or 2. For example, alongside the plugin's name, version, fields, and actions:

```json
{
  "manifest_version": 2,
  "name": "Status example",
  "version": "1.0.0",
  "capabilities": [],
  "frontend": {
    "entry": "ui/dashboard.jsx",
    "pages": [
      {"id": "overview", "label": "Overview", "icon": "dashboard"},
      {"id": "history", "label": "History", "icon": "clock", "category": "Activity"}
    ]
  }
}
```

Dispatcharr automatically requests the `plugin_frontend` capability. An administrator must approve it and enable the plugin before its pages are available. Categories group sidebar entries; pages without one appear under **Plugin Pages**. Category labels are limited to 60 characters.

Declare one to 20 pages with unique IDs of up to 64 lowercase letters or digits, optionally separated by hyphens. Each needs a nonempty label of at most 100 characters. The optional icon can be `dashboard`, `chart`, `clock`, `database`, `file`, `folder`, `globe`, `list`, `play`, `search`, `settings`, or `sliders`. Unknown valid icon names use the dashboard icon.

The entry must be a relative `.jsx` path within the plugin directory, without parent-directory components or symlinks. Include the files in the plugin ZIP. Version 0 ignores frontend declarations; versions 1 and 2 use frontend contract 1. Builds without page support ignore the declaration and retain existing backend features. Unknown manifest versions are not loaded. Do not assign a minimum Dispatcharr release for pages until you have verified which release contains them.

## Write the component and handler

Create `ui/dashboard.jsx`. The default component receives the selected page ID and the bridge as `{ page, ui }`:

```jsx
export default function Dashboard({ page, ui }) {
  const [message, setMessage] = React.useState('Loading');

  React.useEffect(() => {
    let active = true;
    ui.request('status', {}).then((response) => {
      if (active) setMessage(response.success ? response.result.message : response.error);
    }).catch((error) => {
      if (active) setMessage(error.message);
    });
    return () => { active = false; };
  }, [ui]);

  return <Mantine.Text>{page}: {message}</Mantine.Text>;
}
```

Implement the corresponding handler on the Python `Plugin` class:

```python
def handle_ui_request(self, command, params, context):
    if command == "status" and params == {}:
        return {"message": "Ready"}
    raise ValueError("Unknown command or invalid parameters")
```

Reload the plugin after changing its files, approve the requested capability, enable it, and open the page from the sidebar. Test the final ZIP as well as the local directory.

## Source and shared components

`React`, `Mantine` (`@mantine/core`), `MantineHooks` (`@mantine/hooks`), and `MantineCharts` (`@mantine/charts`) are provided as globals. `Icons` provides `ChartBar`, `Clock`, `Database`, `FileText`, `Folder`, `Globe`, `Info`, `LayoutDashboard`, `List`, `Play`, `Search`, `Settings`, and `SlidersHorizontal`.

Static relative imports and re-exports of `.jsx` and `.js` files are supported within the entry's directory and its subdirectories. Include extensions. Imports cannot leave that directory or traverse symlinks. Dynamic imports and npm imports are not supported. Source files must be UTF-8 and no larger than 512 KiB each; a page may load at most 100 modules and 2 MiB total. JSX is transformed in the browser, so a build step is not required.

Mantine overlays and floating controls are confined to the frame. Test menus and tooltips near its edges for clipping. Browsers need sandboxed iframe, WebAssembly, MessageChannel, and blob module support. A restrictive host Content Security Policy can block the bootstrap or compiler.

## Bridge reference

| Method | Behavior |
| --- | --- |
| `ui.version` | Frontend contract version, currently `1`. |
| `ui.request(command, params)` | Send a synchronous command to `handle_ui_request`. Parameters must be a JSON object. Returns `{success, result}` or `{success: false, error}`. Commands need no action declaration. |
| `ui.runAction(action, params)` | Run a declared plugin action. The response contains a result, an async task ID, or an error. |
| `ui.getTask(taskId)` | Look up an existing task in this plugin's history. Returns the record or `null`; history can expire, be evicted, or be unavailable. It does not cancel or subscribe to a task. |
| `ui.loadImage(source)` | Load a configured Dispatcharr logo or public remote image and return a raster data URL for an `<img>` element. See [Images](#images). |
| `ui.downloadFile(filename, content, options)` | Request a browser download through the host. `content` is a string; `options.encoding` is `utf8` by default or `base64` for binary data. `options.mimeType` defaults to `application/octet-stream`. Returns a promise. |
| `ui.notify({message, title, color})` | Show a host notification. `message` is required; supported values are strings. Returns a promise. |

All bridge methods return promises. `ui.request` and `ui.runAction` normally resolve to a response object even when the backend reports an error, so check `response.success`. Invalid bridge requests and transport failures can also reject, so use `try`/`catch`. Both methods default omitted `params` to `{}`. A command must be a nonempty string of at most 128 characters; its parameters must be an object.

`ui.runAction` accepts an action ID declared by the plugin. An awaited action returns its value in `response.result`. An async action or a self-dispatched action can instead return `response.status === "started"` and `response.task_id`. `ui.getTask(taskId)` returns a history record with fields such as `status`, `percent`, `message`, `result`, and `error`, or `null` if no record is available. A missing record can also mean history is unavailable; it is not proof that the work stopped.

For example, start an action once and inspect the returned task without dispatching it again:

```jsx
async function startSync(ui) {
  try {
    const response = await ui.runAction('sync', { full: true });
    if (!response.success) throw new Error(response.error || 'Sync failed');

    if (response.status === 'started' && response.task_id) {
      const task = await ui.getTask(response.task_id);
      return task || { status: 'unknown', task_id: response.task_id };
    }
    return response.result;
  } catch (error) {
    await ui.notify({ title: 'Sync failed', message: error.message, color: 'red' });
    return null;
  }
}
```

The `sync` action must be declared by the plugin. A newly queued task may not yet appear in history. If displaying ongoing progress, repeat only `getTask` at a reasonable interval and stop polling when the component unmounts or the task finishes.

Commands require an enabled plugin, administrator authentication, and acknowledged `plugin_frontend`. They run on the plugins worker with the normal capability context, but do not create action history or task events. Validate every command and its parameters. A handler's `ValueError` message is returned to the page, limited to 1,000 characters, so do not include secrets in it. Command requests and responses are limited to 64 MiB each. A timeout does not cancel work already running.

For downloads, filenames must start with an ASCII letter or digit and contain at most 200 ASCII letters, digits, spaces, underscores, hyphens, or periods. Path separators are not allowed. Downloads and their bridge messages are limited to 64 MiB; encoding and message overhead reduce the content that fits, particularly for base64. This method does not grant access to host files. To read a file selected by the user, use a browser file input.

```jsx
await ui.downloadFile('status.json', JSON.stringify({ ready: true }), {
  mimeType: 'application/json',
});
```

Use a short, read-only command for snapshots. For periodic refresh, schedule the next browser timer after the prior request completes, stop it on unmount, and choose a reasonable interval. Even sequential retries can overlap on the worker after a timeout. For long-running work, start a declared async action once with `ui.runAction()` and look up its task ID with `ui.getTask()`. Do not poll by repeatedly starting the action. Alternatively, a command handler can use `context["dispatch_task"]` for a declared action and return the task ID; manifest version 2 requires `background_tasks` for that helper.

## Images

Use `ui.loadImage` to load artwork without giving the frame direct network access. Pass `{type: 'logo', id: 123}` for a configured Dispatcharr logo, or `{type: 'url', url: 'https://example.com/image.png'}` for public remote artwork. The returned promise resolves to a data URL suitable for an image's `src`.

```jsx
try {
  const src = await ui.loadImage({ type: 'logo', id: 123 });
  // Store src in component state and render it as <img src={src} alt="..." />.
} catch (error) {
  // Render a fallback when the image is unavailable.
}
```

Only PNG, JPEG, GIF, and WebP images up to 1 MiB are accepted. SVG and other formats are rejected. URL sources must use HTTP or HTTPS, cannot contain credentials, and cannot resolve to private or other non-global addresses. Each redirect is checked again. Logo IDs use Dispatcharr's existing logo proxy and can resolve configured local artwork. Catch failures and render a fallback; do not insert image data as HTML.

## Security

The opaque-origin sandboxed frame cannot directly read host cookies, tokens, storage, or DOM. Its content security policy blocks direct network requests, but is not a guarantee against every data-exfiltration channel. The bridge can invoke commands and declared actions and initiate downloads, so validate inputs and expose only specific operations. The Python plugin remains trusted server code and is not isolated by the frame.

For external APIs, request only the needed data from the backend and return no credentials to the page. Declare `outbound_network` where required. Do not expose a generic URL-fetch command or allow page-supplied URLs or redirects to bypass destination validation. See [Plugin manifest and capabilities](capabilities-and-security.md).
