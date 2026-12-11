# Litestar Autowire

Domain package discovery for Litestar applications.

`litestar-autowire` lets a Litestar app treat each feature or bounded context as
a small Python package. Group the domain's controllers, listeners, and jobs
together, then wire the domain root into the app once.

Use it when your app has a `domains/` package and each domain owns its Litestar
surface:

```text
my_app/
  domains/
    accounts/
      controllers.py
      events.py
      jobs.py
    billing/
      controllers.py
```

## Installation

```bash
pip install litestar-autowire
```

Optional integrations:

```bash
pip install "litestar-autowire[dishka]"
pip install "litestar-autowire[queues]"
```

## Quick Start

Define normal Litestar controllers inside a domain package:

```python
# my_app/domains/accounts/controllers.py
from litestar import Controller, get


class AccountController(Controller):
    path = "/accounts"

    @get("/", sync_to_thread=False)
    def list_accounts(self) -> dict[str, str]:
        return {"status": "ok"}
```

Register the domain root once:

```python
from litestar import Litestar
from litestar_autowire import AutowireConfig, AutowirePlugin

app = Litestar(
    plugins=[
        AutowirePlugin(
            AutowireConfig(domain_packages=["my_app.domains"]),
        )
    ],
)
```

Autowire checks the configured domain package root and its direct child domain
packages for these module names:

- controllers: `controllers`, `routes`, `controller`, `route`
- listeners: `events`, `listeners`
- queue tasks: `jobs`

By default, Autowire defers discovery logs to the Litestar startup lifespan.
The summary includes the number of loaded controllers, domains, listeners, and
tasks. Debug logs include the controller inventory grouped by domain. Set
`log_discovered=False` to disable these logs.

## Feature Filtering

Filter discovered child feature packages before import using `include_features`,
`exclude_features`, or a callable `feature_filter`:

```python
AutowireConfig(
    domain_packages=["my_app.domains"],
    include_features=("accounts", "billing"),
)
```

Or mount every feature package except specific ones (`exclude_features` takes
precedence when combined with `include_features`):

```python
AutowireConfig(
    domain_packages=["my_app.domains"],
    exclude_features=("legacy",),
)
```

Excluded packages are never imported. The same filter applies to controllers,
event listeners, `"queues"` task discovery, and custom `AutowireLoader`
integrations. An `include_features` name that matches no feature package logs a
warning listing the available names.

## Integrations

Built-in integrations use string aliases:

```python
AutowireConfig(
    domain_packages=["my_app.domains"],
    integrations=["dishka", "queues"],
)
```

- `dishka`: wrap discovered controllers in Dishka's Litestar router. Configure
  Dishka separately with `setup_dishka(...)`.
- `queues`: import task modules through `litestar_queues.discover_tasks`.
  Configure `QueuePlugin` separately in the Litestar app.

Unknown string aliases raise `ValueError` so typos do not silently disable an
integration.

Listing them is optional. Autowire enables a built-in integration when the
application already uses it:

- `dishka` when a discovered controller handler declares a `FromDishka[...]`
  parameter and no `router_class` is set. Handlers already wrapped with
  Dishka's `inject` decorator are left alone.
- `queues` when `QueuePlugin` from `litestar_queues` is registered on the
  application.

Detected integrations are named in the startup log. Listed integrations and an
explicit `router_class` always take precedence, and
`detect_integrations=False` turns detection off.

### Plugin order

`AutowirePlugin` works in any position in `plugins=[...]`. Plugins that read
route handlers while the application is being configured only see discovered
controllers when `AutowirePlugin` is listed before them, so listing it first is
a good default.

### Workers and commands

Processes that do not build the Litestar application can reuse the same
configuration object:

```python
from litestar_autowire import AutowireConfig

autowire = AutowireConfig(
    domain_packages=["my_app.domains"],
    exclude_features=("legacy",),
)

task_names = autowire.load_queue_tasks()
feature_packages = autowire.resolve_feature_packages()
```

`load_queue_tasks()` imports the same task modules as the `queues` integration,
and `resolve_feature_packages()` returns the selected feature packages for
custom loaders. Calling `litestar_queues.discover_tasks` directly walks the
whole package and does not apply feature filters.

Use `AutowireLoader` when another registry needs each discovered domain module
loaded:

```python
from litestar_autowire import AutowireConfig, AutowireLoader

config = AutowireConfig(
    domain_packages=["my_app.domains"],
    integrations=[
        AutowireLoader(
            name="inventory_jobs",
            modules="jobs",
            loader="my_app.jobs:discover_jobs",
        )
    ],
)
```

The loader receives existing module paths such as
`my_app.domains.accounts.jobs`. Use the `pkg.module:func` form to make the
module import and callable lookup explicit. If the loader returns an integer,
Autowire adds it to the startup task count.

For custom behavior, pass an integration object:

```python
from litestar_autowire import AutowireConfig, AutowireContext


class InventoryIntegration:
    name = "inventory"

    def on_autowire(self, context: AutowireContext) -> None:
        context.app_config.state["autowire_domain_packages"] = context.config.domain_packages


config = AutowireConfig(
    domain_packages=["my_app.domains"],
    integrations=[InventoryIntegration()],
)
```

Custom integration names cannot reuse built-in names.

## Development

```bash
uv sync --all-extras --dev
make lint
make test
make docs
```
