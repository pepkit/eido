# <img src="docs/img/eido.svg" alt="eido logo" height="70">

> [!WARNING]
> **`eido` has moved into [`peppy`](https://github.com/pepkit/peppy). Version 0.3.0 is the last release of this package.**
>
> Install peppy 0.50 or newer (`pip install "peppy>=0.50.0"`), uninstall `eido`, and change:
>
> | Before | Now |
> |---|---|
> | `import eido` | `import peppy.eido` |
> | `from eido import validate_project` | `from peppy.eido import validate_project` |
> | `eido validate`, `eido convert`, `eido inspect` | `peppy eido validate`, `peppy eido convert`, `peppy eido inspect` |
>
> If another tool you use still does `import eido`, keep it until that tool is updated.
> Please report issues in the [peppy repository](https://github.com/pepkit/peppy/issues).

![Run pytests](https://github.com/pepkit/eido/workflows/Run%20pytests/badge.svg)
[![codecov](https://codecov.io/gh/pepkit/eido/branch/master/graph/badge.svg)](https://codecov.io/gh/pepkit/eido)
[![PEP compatible](http://pepkit.github.io/img/PEP-compatible-green.svg)](http://pepkit.github.io)
[![Code style: ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)

[PEP](https://pep.databio.org) validation tool based on [jsonschema](https://github.com/Julian/jsonschema). See [documentation](http://pep.databio.org/eido) for usage.
