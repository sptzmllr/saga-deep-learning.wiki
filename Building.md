The tool library is a single shared library (`libdeep_learning.so` on Linux and
FreeBSD, `deep_learning.dll` on Windows) that SAGA loads like any other tool
library. Building it needs:

- CMake 3.21 or newer and a C++17 compiler
- the SAGA API: its headers and the `saga_api` library
- **no Python**: the Python code and the model descriptions are embedded into
  the library at build time

The library has to be built against the **same SAGA version** you run it with.

## Prebuilt libraries

Each [release](https://github.com/sptzmllr/saga-deep-learning/releases) has
archives for Windows, Debian, Fedora and FreeBSD. The file name tells you what
an archive was built against:

```
deep_learning-v1-saga9.14.3-debian-sid-x86_64.tar.gz
               │       │      │
               │       │      └ distribution / platform
               │       └ SAGA version
               └ version of this library
```

Every commit on `main` also produces such archives (as `dev-<commit>`), see the
artifacts of the workflow runs under
[Actions](https://github.com/sptzmllr/saga-deep-learning/actions).

## Linux and FreeBSD

### 1. SAGA development files

| System | Package |
|---|---|
| Debian, Ubuntu | `libsaga-dev` |
| Fedora | `saga-devel` from the COPR repository `megger/saga` (`dnf copr enable megger/saga`) |
| FreeBSD | `saga` (headers included); the `latest` package branch has the current SAGA |
| Arch | `saga-gis` from the AUR |

If you built SAGA yourself, its headers and `libsaga_api.so` are all you need.

### 2. Build

```sh
git clone https://github.com/sptzmllr/saga-deep-learning.git
cd saga-deep-learning
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

The library ends up as `build/libdeep_learning.so`.

If CMake does not find SAGA, tell it where the headers and the library are:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
    -DSAGA_API_INCLUDE=/path/to/include/saga \
    -DSAGA_API_LIBRARY=/path/to/libsaga_api.so
```

`SAGA_API_INCLUDE` is the directory that contains `saga_api/saga_api.h`.

### 3. Install

```sh
sudo cmake --install build
```

installs the library into SAGA's tool directory below the install prefix
(`/usr/local/lib/saga` by default, change it with `-DCMAKE_INSTALL_PREFIX=...`).
SAGA must look there: if SAGA came from your distribution, use
`-DCMAKE_INSTALL_PREFIX=/usr`.

Without installing, point SAGA at the build directory with the environment
variable `SAGA_TLB`:

```sh
export SAGA_TLB=/path/to/saga-deep-learning/build
saga_gui
```

## Windows

### 1. SAGA API

Download the SAGA binaries for your version from
[SourceForge](https://sourceforge.net/projects/saga-gis/files/), e.g.
`saga-9.14.3_msw.zip`, and unpack it. Only two things in it are needed:

- the folder `include`
- the file `saga_api.lib`

wxWidgets and a SAGA source tree are **not** needed.

### 2. Build

With Visual Studio 2022 (the C++ workload) and CMake:

```bat
git clone https://github.com/sptzmllr/saga-deep-learning.git
cd saga-deep-learning
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 ^
    -DSAGA_API_INCLUDE=C:\path\to\saga-9.14.3_msw\include ^
    -DSAGA_API_LIBRARY=C:\path\to\saga-9.14.3_msw\saga_api.lib
cmake --build build --config Release
```

The library ends up as `build\Release\deep_learning.dll`. CMake GUI works just
as well: set the same two variables there.

### 3. Install

Copy `deep_learning.dll` into the `tools` folder of your SAGA installation.

Keep the file name: SAGA names the library after its file, so a renamed DLL
shows up, and is called from `saga_cmd`, under that name.

## Options

| CMake option | Default | |
|---|---|---|
| `SAGA_API_INCLUDE` | searched | directory with `saga_api/saga_api.h` |
| `SAGA_API_LIBRARY` | searched | `libsaga_api.so` or `saga_api.lib` |
| `OpenMP_SUPPORT` | `ON` | compile with OpenMP |
| `CMAKE_BUILD_TYPE` | `Release` | single-configuration generators (Makefiles, Ninja) |

On Linux and FreeBSD, CMake also searches the directory given in the
environment variable `SAGA`.

## Development

- **Embedded files:** the Python scripts (`core/dl_protocol.py`,
  `models/<name>/<name>.py`) and model descriptions (`models/<name>/*.json`)
  are compiled into the library. After changing one, rebuild; CMake notices the
  change by itself. JSON files are checked at build time.
- **clangd (LSP):** for code completion and error checking in editors that
  speak the Language Server Protocol (VS Code, Neovim, Vim, Emacs, Qt Creator,
  ...). The build writes `build/compile_commands.json`. clangd looks for it in
  the project root and in `build/`; if your build directory has another name or it does not work,
  link the file into the project root:

  ```sh
  ln -s build/compile_commands.json .
  ```

  The generated headers (e.g. `dynamic_world_py.h`) exist only after the first
  build, so clangd reports them as missing until then.
- **CI:** every push builds on Windows, Debian sid, Fedora and FreeBSD, and
  checks the Python scripts and JSON files. See the badges on the README.