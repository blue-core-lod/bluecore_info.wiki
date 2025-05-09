## How to use local dependencies with UV

You need to modify the `pyproject.toml` file 


**example**

replace this:
```bash
dependencies = [
 "bluecore-models>=0.4.1",
]
```

<br/>

with this:
> [!IMPORTANT]
> Update the path to your dependency repo
```bash
dependencies = [
  "bluecore-models @ file:///Users/jpd294/Code/blue-core-development/bluecore-models",
]

[tool.hatch.metadata]
allow-direct-references = true

```

<br/>

In the terminal type:
```bash
uv sync
```








<br/>

---

> **[[← Back to Dev Notes|DevNotes]]**  

