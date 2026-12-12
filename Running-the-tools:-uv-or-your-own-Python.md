# Running the tools: uv or your own Python

Every tool of this library brings its own Python code. What it needs to run
that code is a Python with the right packages. There are two ways to provide
it, chosen in each tool under **Python → Run with**:

| | **uv** (default, recommended) | **Python interpreter** |
|---|---|---|
| Setup | automatic on the first run | you install the packages yourself |
| Internet | needed on the first run of a tool | only if the model downloads its weights |
| Package versions | tested combination, same torch for all tools | whatever is installed |
| Disk space | one shared cache for all tools | one environment per setup you make |
| Good for | most users | offline machines, special torch builds, development |

Either way, the grid data are passed through pipes. No temporary files are
written.

## uv

[uv](https://docs.astral.sh/uv/) is a fast Python package manager. With
**Run with: uv**, a tool starts its code like this:

```
uv run --no-project --python 3.12 --with <packages> python -c <code>
```

On the first run, uv downloads Python 3.12 and the packages the tool needs.
SAGA shows this as "preparing Python environment" with a progress bar. This
can take a few minutes. Later runs start within seconds, because everything
comes from uv's cache.

### Installing uv

- Linux: use your distribution's package manager if it ships uv.
- macOS: `brew install uv`
- Windows: `winget install --id=astral-sh.uv -e`

For other ways to install uv, see the
[uv installation guide](https://docs.astral.sh/uv/getting-started/installation/).

### Executable

Leave **Executable** empty to use `uv` from `PATH`. If you have just installed
uv, restart SAGA first, because a running SAGA does not see changes to `PATH`.
If SAGA still does not find uv, enter its full path, e.g.:

- Linux, macOS: `~/.local/bin/uv`
- Windows: `%USERPROFILE%\.local\bin\uv.exe`

### The cache

All tools use the same Python version and the same pinned torch, so uv keeps
**one** copy of every package and links it into every environment.

```sh
uv cache dir      # where the cache is
uv cache clean    # remove everything, the next run downloads again
```

Model weights that the tools download themselves are kept separately in
`~/.cache/saga-deep-learning` (Linux, macOS) or
`%LOCALAPPDATA%\saga-deep-learning` (Windows). You can change this with the
environment variable `SAGA_DEEP_LEARNING_CACHE`. Some model packages, such as
OmniCloudMask, keep their weights in their own place.

## Python interpreter

With **Run with: Python interpreter** the tool runs

```
<Executable> -c <code>
```

and nothing else: no installation, no version pins. The interpreter must
already have every package the tool needs.
<!-- Each tool lists its packages in its description. -->

Use this when

- the machine has no internet access,
- you need a specific torch build, e.g. for a particular CUDA version,
- you are working on a model yourself and want your local versions,
- uv is not allowed on the machine.

### Virtual environments

Point **Executable** at the `python` **inside** the environment:

- Linux, macOS: `<venv>/bin/python`
- Windows: `<venv>\Scripts\python.exe`

You do not need to activate the environment. Its Python knows where its
packages are. Do not leave **Executable** empty: the tool would then search
`python` in `PATH` and usually find the system Python, which does not have the
packages.

Python 3.10 or newer is recommended.

## Example: an environment for OmniCloudMask

OmniCloudMask is published as its own package on PyPI, which makes it a good
example. It needs `omnicloudmask`, which pulls in torch and numpy.

Linux, macOS:

```sh
python3 -m venv ~/venvs/omnicloudmask
~/venvs/omnicloudmask/bin/pip install omnicloudmask
```

Windows:

```bat
py -m venv %USERPROFILE%\venvs\omnicloudmask
%USERPROFILE%\venvs\omnicloudmask\Scripts\pip install omnicloudmask
```

Then set **Run with** to *Python interpreter* and **Executable** to the full
path of the environment's Python, e.g. `/home/me/venvs/omnicloudmask/bin/python`
or `C:\Users\me\venvs\omnicloudmask\Scripts\python.exe`.

<!--
**Optional, CPU-only torch on Linux:** install torch from the PyTorch CPU index
*before* OmniCloudMask:

```sh
~/venvs/omnicloudmask/bin/pip install torch --index-url https://download.pytorch.org/whl/cpu
~/venvs/omnicloudmask/bin/pip install omnicloudmask
```

**Older model versions:** the model versions 1.0 to 3.0 need the extra
`omnicloudmask[legacy]`. With uv this is installed automatically; in your own
environment you install it like this:

```sh
~/venvs/omnicloudmask/bin/pip install "omnicloudmask[legacy]"
```
-->

## Troubleshooting

| Message | Cause | Fix |
|---|---|---|
| `uv` not found | uv was installed while SAGA was running, or it is not in `PATH` | restart SAGA, or enter the full path in **Executable** |
| `ModuleNotFoundError: No module named ...` | Python interpreter: a package is missing | install it into the environment that **Executable** points to |
| The tool uses the wrong Python | **Executable** is empty, so the system Python is used | enter the full path of the environment's Python |
| The first run with uv takes long | packages and Python are downloaded | wait, the following runs start quickly |
| Windows: the first run is very slow | Windows Defender scans the new files | wait, it only happens once |
