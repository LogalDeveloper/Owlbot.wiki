# Modules - Routes

Modules can register HTTP routes on the built-in aiohttp web server, which is shared with the webhook receiver. This is useful for web UIs, API endpoints, health checks, or anything else served over HTTP.

## @on_route Decorator

The `@on_route` decorator registers a function as a route handler. Basic usage:

```python
from owlbot.api import RouteContext, on_route

@on_route("/stats")
async def stats(ctx: RouteContext) -> dict:
    return {"viewers": 42, "uptime": "3h 12m"}
```

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `path` | `str` | *(required)* | URL path relative to the module's namespace. |
| `methods` | `list[str] \| None` | `["GET"]` | HTTP methods to accept. |

A route that accepts multiple methods:

```python
@on_route("/config", methods=["GET", "POST"])
async def config_page(ctx: RouteContext) -> dict:
    if ctx.request.method == "POST":
        data = await ctx.request.json()
        # ... update something
        return {"status": "updated"}
    return {"current_config": ctx.config.as_dict()}
```

## Namespacing

Routes are automatically prefixed under `/owlbot/<module_name>/`. So if the module `stats` registers `@on_route("/dashboard")`, the actual URL is:

```
/owlbot/stats/dashboard
```

This avoids conflicts between modules and with the webhook endpoint. Only the relative path is needed in the decorator.

## Response Types

Route handlers support three return types:

| Return Type | Behavior |
|-------------|----------|
| `dict` | Automatically serialized to JSON with `application/json` content type. |
| `web.Response` | Returned as-is. Full control over status, headers, body. |
| `None` | Returns a `204 No Content` response. |

```python
from aiohttp import web
from owlbot.api import RouteContext, on_route

# JSON response:
@on_route("/api/data")
async def api_data(ctx: RouteContext) -> dict:
    return {"items": [1, 2, 3]}

# Full control:
@on_route("/page")
async def html_page(ctx: RouteContext) -> web.Response:
    return web.Response(text="<h1>Hello</h1>", content_type="text/html")

# No content:
@on_route("/webhook", methods=["POST"])
async def incoming_webhook(ctx: RouteContext) -> None:
    data = await ctx.request.json()
    ctx.logger.info(f"Received: {data}")
    # Returns 204 automatically
```

## Error Handling

If a route handler raises an exception, the error is logged, any storage changes are rolled back, and the client receives an empty `500` response. The same applies if the handler exceeds the configured `handler_timeout` (default 30 seconds); it is cancelled and the client receives a `500`.

## URL Building

To get the full public URL for a route, use `ctx.routes.url_for()`:

```python
url = ctx.routes.url_for("/list")
# -> "https://owlbot.example.com/owlbot/my_module/list"
```

This uses the `public_base_url` from config. If not set, it falls back to `owncast.url`. Set `public_base_url` if Owlbot is hosted on a different domain than your Owncast instance.

## Templates with Jinja2

For HTML pages, [Jinja2](https://jinja.palletsprojects.com/) templates can be used. Jinja2 is already a dependency of Owlbot, so no extra install is needed. Modules that use templates should be structured as a package so the template files can be bundled alongside the code:

```
modules/my_module/
    __init__.py
    templates/
        list.html
```

```python
# modules/my_module/__init__.py
from pathlib import Path

import jinja2
from aiohttp import web
from owlbot.api import RouteContext, on_route

_template_dir = Path(__file__).resolve().parent / "templates"
_jinja_env = jinja2.Environment(
    loader=jinja2.FileSystemLoader(_template_dir),
    autoescape=True,
)

@on_route("/list")
async def list_page(ctx: RouteContext) -> web.Response:
    items = ["apples", "oranges", "bananas"]
    template = _jinja_env.get_template("list.html")
    html = template.render(items=items)
    return web.Response(text=html, content_type="text/html")
```

## Request Access

`ctx.request` is a standard `aiohttp.web.Request`. Some common patterns:

```python
# Query parameters:
format = ctx.request.query.get("format", "json")

# JSON body:
data = await ctx.request.json()

# Form body:
data = await ctx.request.post()

# Path info:
path = ctx.request.path

# Headers:
auth = ctx.request.headers.get("Authorization")

# Raw body:
body = await ctx.request.read()
```

## Dynamic Registration

Routes can be registered and unregistered at runtime through `ctx.routes`:

```python
from owlbot.api import ModuleContext, RouteContext, on_setup

async def dynamic_handler(ctx: RouteContext) -> dict:
    return {"dynamic": True}

@on_setup
async def setup(ctx: ModuleContext) -> None:
    ctx.routes.register(
        path="/dynamic",
        handler=dynamic_handler,
    )
```

### Available Methods

| Method | Description |
|--------|-------------|
| `ctx.routes.register(path, handler, methods=...)` | Register a route. Accepts the same parameters as `@on_route`. Returns `RouteInfo`. |
| `ctx.routes.unregister(path)` | Remove a route by path. Returns `True` if found. |
| `ctx.routes.get(path)` | Look up a `RouteInfo` by path. Returns `None` if not found. |
| `ctx.routes.exists(path)` | Check if a route exists at the path. |
| `ctx.routes.url_for(path)` | Build a full public URL for a route. |
| `ctx.routes.module_routes` | Property: list of all `RouteInfo` for the module. |

`RouteInfo` has these fields:

| Field | Type | Description |
|-------|------|-------------|
| `path` | `str` | Relative path (e.g., `"/list"`). |
| `full_path` | `str` | Full namespaced path (e.g., `"/owlbot/my_module/list"`). |
| `methods` | `frozenset[str]` | HTTP methods. |
| `handler` | `RouteHandler` | The handler function. |
| `module_name` | `str` | Module that owns this route. |
