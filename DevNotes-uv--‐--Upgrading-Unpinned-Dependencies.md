## 📦 Upgrading Dependencies with uv

### Why `uv sync` doesn't pull the newest unpinned version

`uv.lock` is the source of truth for exact versions. **`uv sync` only makes your environment match the lockfile,  it never re-resolves to newer releases.**

Unpinning a dependency in `pyproject.toml` (e.g. `"bluecore-models"` instead of `"bluecore-models>=0.15.1"`) only changes *what versions are allowed*. It does **not** tell uv to fetch the newest one. If the version already in `uv.lock` still satisfies the (now looser) constraint, `uv sync` treats the lock as valid and leaves it untouched.

> Example: `pyproject.toml` allows any `bluecore-models`, but `uv.lock` is pinned to `0.15.1`. Even though `0.16.0` exists on PyPI, `uv sync` keeps `0.15.1` because it still satisfies "any version."

To move to a newer version you have to **re-resolve the lock**, not just sync.

### Upgrade a single package

```shell
uv lock --upgrade-package bluecore-models   # re-resolve just this package in uv.lock
uv sync                                     # install the new version into the venv
```

Or in one step:

```shell
uv sync --upgrade-package bluecore-models
```

### Upgrade everything

```shell
uv lock --upgrade   # bump every dependency to the newest allowed by pyproject.toml
uv sync
```

### After upgrading
- Commit the updated **`uv.lock`** so everyone resolves to the same versions.

> 💡 The installed version is always whatever is in `uv.lock`, not `pyproject.toml`. A pinned/bounded constraint (`bluecore-models>=0.15.1`) documents the minimum your code requires; an unpinned one accepts anything, but the lockfile still decides what actually gets installed.

### Weekly Dependency Updates

The Blue Core weekly dependency updates should upgrade all dependencies (including our own). 

<br/>

---

> **[[← Back to Dev Notes|DevNotes]]**  

