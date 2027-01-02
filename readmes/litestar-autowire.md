<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cofin/litestar-autowire/main/docs/_static/banner-inline-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cofin/litestar-autowire/main/docs/_static/banner-inline-light.svg">
  <img alt="Litestar Autowire" src="https://raw.githubusercontent.com/cofin/litestar-autowire/main/docs/_static/banner-inline-light.svg" width="520">
</picture>

<p><strong>Domain package discovery for Litestar controllers, event listeners, DI providers, and queue tasks.</strong></p>

<p>
  <a href="https://pypi.org/project/litestar-autowire/">PyPI</a>
  &middot;
  <a href="https://github.com/cofin/litestar-autowire/actions/workflows/ci.yml">CI</a>
  &middot;
  <a href="https://cofin.github.io/litestar-autowire/">Documentation</a>
  &middot;
  <a href="https://github.com/cofin/litestar-autowire/blob/main/LICENSE">MIT License</a>
  &middot;
  <a href="https://discord.gg/litestar">Discord</a>
</p>

<p>
  <a href="https://cofin.github.io/litestar-autowire/getting-started.html">Getting Started</a>
  &middot;
  <a href="https://cofin.github.io/litestar-autowire/getting-started.html#feature-filtering">Feature Filtering</a>
  &middot;
  <a href="https://cofin.github.io/litestar-autowire/getting-started.html#dependency-injection">Dependency Injection</a>
  &middot;
  <a href="https://cofin.github.io/litestar-autowire/getting-started.html#optional-integrations">Integrations</a>
  &middot;
  <a href="https://cofin.github.io/litestar-autowire/#api">API Reference</a>
  &middot;
  <a href="https://cofin.github.io/litestar-autowire/changelog.html">Changelog</a>
</p>

</div>

---

`litestar-autowire` wires domain packages into a [Litestar](https://litestar.dev/) application so each feature owns its routes, listeners, DI providers, and background tasks. Register your domain package root once instead of importing every controller and hook by hand. Works with Python 3.10+ on both Litestar 2 (`>=2.25.0`) and Litestar 3.

## Install

```bash
pip install litestar-autowire
```

For optional [Litestar Queues](https://github.com/cofin/litestar-queues) task discovery, install `litestar-autowire[queues]`.

## Quick Start

Organize each domain as a package under a shared root:

```text
my_app/
  domains/
    accounts/
      controllers.py
      events.py
      providers.py
      jobs.py
    billing/
      controllers.py
```

Define regular Litestar controllers inside a domain package (`my_app/domains/accounts/controllers.py`):

```python
from litestar import Controller, get


class AccountController(Controller):
    path = "/accounts"

    @get("/", sync_to_thread=False)
    def list_accounts(self) -> dict[str, str]:
        return {"status": "ok"}
```

Register the domain root once when creating your app:

```python
from litestar import Litestar
from litestar_autowire import AutowireConfig, AutowirePlugin

app = Litestar(
    plugins=[
        AutowirePlugin(AutowireConfig(domain_packages=["my_app.domains"])),
    ],
)
```

Autowire inspects the configured root and each direct child package for these module names:

| Component | Default modules | Notes |
| --- | --- | --- |
| Controllers | `controllers`, `routes`, `controller`, `route` | Registers `Controller` subclasses |
| Event listeners | `events`, `listeners` | Registers Litestar `EventListener` instances |
| DI providers | `providers` | Opt-in on Litestar 3 via `discover_providers=True` |
| Queue tasks | `jobs` | Loads tasks when `"queues"` is enabled or `QueuePlugin` is registered |

## Feature Filtering

Include or exclude child domain packages before import using `include_features`, `exclude_features`, or a callable `feature_filter`:

```python
AutowireConfig(
    domain_packages=["my_app.domains"],
    exclude_features=("legacy",),
)
```

Excluded packages are never imported. The same filter applies across controllers, listeners, providers, queue tasks, and custom loaders. See [Feature Filtering](https://cofin.github.io/litestar-autowire/getting-started.html#feature-filtering) for allowlists and dynamic flags.

## Dependency Injection

On Litestar 3, enable `discover_providers=True` to collect `Provider` instances, `@provide()` functions, and `@service` / `@factory` helpers from domain `providers.py` modules:

```python
from litestar_autowire import factory, service


@factory(scope="app")
def region() -> str:
    return "us-central"


@service(scope="request")
class AccountService:
    def __init__(self, region: str) -> None:
        self.region = region
```

`@service` returns the class unchanged so controllers and tests can import it directly and annotate `TypeDependency[AccountService]`. External DI containers such as Dishka and `svcs` work on both Litestar 2 and 3 through `HandlerWrapper`, `router_class`, and `config.discover()`. See [Dependency Injection](https://cofin.github.io/litestar-autowire/getting-started.html#dependency-injection) for full examples.

## Queues, Workers, and Custom Loaders

- Auto-detects `QueuePlugin` from `litestar-queues` when registered on the app, or enable explicitly with `integrations=["queues"]`.
- Share one `AutowireConfig` with background workers and CLIs via `load_queue_tasks()`, `resolve_feature_packages()`, `discover()`, and `build_di_registry()`.
- Plug in custom registries with `AutowireLoader` or a custom integration class implementing `on_autowire(context)`.

Full guides live in [Optional Integrations](https://cofin.github.io/litestar-autowire/getting-started.html#optional-integrations) and [Workers and Commands](https://cofin.github.io/litestar-autowire/getting-started.html#workers-and-commands).

## Documentation and License

- [Documentation](https://cofin.github.io/litestar-autowire/)
- [Contribution Guide](https://cofin.github.io/litestar-autowire/contribution-guide.html)
- [Changelog](https://cofin.github.io/litestar-autowire/changelog.html)

Distributed under the [MIT License](https://github.com/cofin/litestar-autowire/blob/main/LICENSE).
