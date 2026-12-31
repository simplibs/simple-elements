# simple-elements

> ⚠️ **This project has been discontinued and is no longer maintained.**
>
> Its functionality has been superseded by
> [**simplibs-sentinels**](https://pypi.org/project/simplibs-sentinels/)
> ([GitHub](https://github.com/simplibs/simplibs-sentinels)).
> Please use it for all new code.

![Python](https://img.shields.io/badge/python-3.11%2B-blue)
![Licence](https://img.shields.io/badge/licence-MIT-green)
![Status](https://img.shields.io/badge/status-discontinued-red)

---

## History

`simple-elements` was one of the first libraries of the original Simple
ecosystem. It provided a single sentinel, `UNSET`, which tells apart a value
that was not provided from an explicitly passed `None`.

The idea lives on in `simplibs-sentinels`, which offers four clearly defined
sentinels:

| Sentinel  | Meaning                                             |
|-----------|-----------------------------------------------------|
| `UNSET`   | The value was not provided                          |
| `MISSING` | An expected value is absent                         |
| `DEFAULT` | The default behaviour was explicitly requested      |
| `EMPTY`   | The canonical empty value from Python's `inspect`   |

`simple-elements` is not part of the current ecosystem. It stays available so
that existing projects keep working and the original implementation can still
be looked up.

---

## Migration

```bash
pip uninstall simple-elements
pip install simplibs-sentinels
```

Change the import:

```python
# before
from simple_elements import UNSET, UnsetType

# after
from simplibs.sentinels import UNSET, UnsetType
```

> **Migrate all usages at once.** The two packages define *different* objects:
> `simple_elements.UNSET is not simplibs.sentinels.UNSET`. If one part of your
> program passes the old sentinel and another checks for the new one, the
> `is UNSET` check silently fails. This also applies to third-party code that
> still depends on `simple-elements`.

---

## Original documentation

The following describes the last functional version of this library.

### Installation

```bash
pip install simple-elements
```

### UNSET and UnsetType

A sentinel for distinguishing an unset value from an intentionally passed
`None`. It evaluates as `False` in a boolean context:

```python
from simple_elements import UNSET, UnsetType

def connect(host: str, timeout: int | None | UnsetType = UNSET):
    if timeout is UNSET:
        timeout = get_default_timeout()  # not provided → use default
    elif timeout is None:
        timeout = 0                      # None passed intentionally → no timeout
```

Always compare with `is`, never with `==`.

---

## Licence

MIT
