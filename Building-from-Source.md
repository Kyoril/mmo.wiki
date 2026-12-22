This page explains how to build the servers, the client, the editor and the tools on Windows, Linux and macOS. It also lists the CMake options, the main targets and the output folders.

## What builds where

| Component | Windows | Linux | macOS |
|---|---|---|---|
| Login, realm and world server | Yes | Yes | Yes |
| Game client | Yes (D3D11) | No | Yes (Metal, Apple Silicon) |
| Editor | Yes | No | Not covered here |
| Unit tests, headless test client | Yes | Yes | Yes |

## Get the source

Full checkout, needed for the client, the editor and for running a realm:

```bash
git clone https://github.com/Kyoril/mmo.git
cd mmo
git submodule update --init
```

Code only, enough to compile and test the servers:

```bash
git clone https://github.com/Kyoril/mmo.git
cd mmo
git submodule update --init deps/asio deps/imgui deps/glfw deps/recastnavigation deps/json
```

> [!NOTE]
> Do not use a shallow clone if you care about the version number. The build derives it from tags and the commit count, see [Release Pipeline](Release-Pipeline#version-numbers).

## Common requirements

| Requirement | Notes |
|---|---|
| CMake | 3.12 or newer for the servers, 3.16 or newer for the client and the editor |
| C++ compiler | Visual Studio 2022 on Windows, GCC 11 or newer on Linux (CI uses GCC 13), Apple Clang on macOS |
| OpenSSL | Development files, found through CMake's `find_package` |
| MySQL client library | From MySQL or MariaDB |
| Internet access | The first configure downloads Protobuf |

Only 64-bit builds are supported.

## Windows

### Prerequisites

- Visual Studio 2022 with the C++ desktop workload.
- OpenSSL for Windows, 64-bit, with headers and libraries.
- MySQL Server or the MySQL C connector. CMake searches `%ProgramFiles%\MySQL`.

FMOD is part of the repository. The Assimp SDK, which the editor needs, is downloaded when you configure with `MMO_BUILD_EDITOR=ON`.

### Configure and build

1. Configure the full stack:

   ```powershell
   cmake -S . -B build `
     -DMMO_BUILD_CLIENT=ON `
     -DMMO_BUILD_EDITOR=ON `
     -DMMO_BUILD_TOOLS=ON `
     -DMMO_WITH_DEV_COMMANDS=ON
   ```

2. Open the generated solution in `build/` with Visual Studio, or build on the command line:

   ```powershell
   cmake --build build --config Release
   cmake --build build --config Release -t world_server
   ```

The second command builds a single target. The programs land in `bin/Release`, together with the DLLs they need.

## Linux (servers)

1. Install the packages. This list matches the server Docker images on Ubuntu:

   ```bash
   sudo apt-get install gcc-13 g++-13 cmake git zlib1g-dev libzstd-dev libssl-dev \
     libmariadb-dev-compat uuid-dev
   ```

2. Configure and build:

   ```bash
   export CC=gcc-13 CXX=g++-13
   cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
   cmake --build build -j"$(nproc)"
   ```

The client is off by default on Linux. Configuring with the editor enabled stops with an error.

## macOS (client)

The Metal client builds on Apple Silicon and is part of the nightly releases. It does not yet support occlusion queries, GPU timers or rendering at Retina resolution. [docs/macos-client.md](https://github.com/Kyoril/mmo/blob/develop/docs/macos-client.md) has the details.

1. Install the Xcode command line tools and the packages:

   ```bash
   xcode-select --install
   brew install cmake glslang spirv-cross openssl@3 mysql-client protobuf
   ```

2. Configure and build:

   ```bash
   cmake -S . -B build_mac -DCMAKE_BUILD_TYPE=RelWithDebInfo \
     -DMMO_BUILD_CLIENT=ON -DMMO_BUILD_TESTS=OFF -DMMO_BUILD_BOTS=OFF \
     -DOPENSSL_ROOT_DIR=/opt/homebrew/opt/openssl@3
   cmake --build build_mac -t mmo_client -j8
   ```

3. Link the game data and start the client:

   ```bash
   ln -sfn ../data/client bin/Data
   open bin/mmo_client.app
   ```

## Check the result

Build and run the unit tests:

```powershell
cmake --build build --config Debug -t all_tests
cd build
ctest -C Debug --output-on-failure
```

[Testing](Testing) covers the suites and the end-to-end tests. To start what you built, continue with [Running a Local Server](Running-a-Local-Server).

## CMake options

Pass an option with `-D<NAME>=<VALUE>`. The options are defined in [cmake/mmo_options.cmake](https://github.com/Kyoril/mmo/blob/develop/cmake/mmo_options.cmake).

### What gets built

| Option | Default | Purpose |
|---|---|---|
| `MMO_BUILD_CLIENT` | `ON` on Windows, otherwise `OFF` | Game client |
| `MMO_BUILD_EDITOR` | `OFF` | Editor, needs Assimp |
| `MMO_BUILD_TOOLS` | `OFF` | Command-line tools, see [Command-Line Tools](Command-Line-Tools) |
| `MMO_BUILD_LAUNCHER` | `OFF` | Launcher, available on Windows and macOS |
| `MMO_BUILD_TESTS` | `ON` | Unit tests |
| `MMO_BUILD_BOTS` | Same as `MMO_BUILD_TESTS` | Headless client for the end-to-end tests |
| `MMO_EXTERNAL_PROJECTS` | Empty | Directories of external projects to build along, separated by `;` |

### Features

| Option | Default | Purpose |
|---|---|---|
| `MMO_WITH_DEV_COMMANDS` | `OFF` | Game master and developer commands. Set it for the client and the servers |
| `MMO_MATERIAL_RUNTIME_COMPILE` | `ON` | Lets the client compile missing or outdated material shaders while loading |
| `MMO_WITH_RELEASE_ASSERTS` | `OFF` | Keeps assertions in release builds |
| `MMO_WITH_DISCORD_RPC` | `OFF` | Discord rich presence |
| `MMO_DISCORD_APP_ID` | Placeholder | Discord application id, exists only with `MMO_WITH_DISCORD_RPC` |

### Build behaviour

| Option | Default | Purpose |
|---|---|---|
| `MMO_UNITY_BUILD` | `OFF` | Combines source files to shorten full builds |
| `MMO_UNITY_FILES_PER_UNIT` | `50` | Source files per combined file |
| `MMO_DISABLE_ITERATOR_DEBUG` | `ON` | Turns off MSVC iterator debugging for faster debug builds |
| `MMO_ENABLE_ASAN` | `OFF` | AddressSanitizer build with its own output folders |
| `MMO_OPENSSL_STATIC` | `ON` | Prefers static OpenSSL libraries |

### Paths and versions

| Option | Default | Purpose |
|---|---|---|
| `MYSQL_INCLUDE_DIR`, `MYSQL_LIBRARY` | Detected | Location of the MySQL client library |
| `MMO_FMOD_MACOS_DIR` | `deps/fmod/macos` | FMOD SDK on macOS |
| `MMO_BUILD_COMMIT`, `MMO_BUILD_VERSION` | From git | Version information for builds without a `.git` folder |
| `MMO_SRP6_N`, `MMO_SRP6_g` | Set in the file | Login protocol constants. Client and servers must use the same values |

## Targets

| Target | Built when |
|---|---|
| `login_server`, `realm_server`, `world_server` | Always |
| `mmo_client`, `graphics_test` | Client enabled |
| `mmo_cook` | Client or tools enabled |
| `ui_test` | Client enabled, Windows |
| `mmo_edit` | Editor enabled and Assimp found |
| `launcher` | Launcher enabled |
| `hpak_tool`, `update_compiler`, `nav_builder`, `terrain_tool`, `nav_query` | Tools enabled |
| `mmo_error` | Tools enabled, Windows |
| `e2e_client` | Bots enabled |
| `all_tests` and one target per suite | Tests enabled |

## Output folders

| Build | Programs | Libraries |
|---|---|---|
| Visual Studio and other multi-configuration generators | `bin/<Config>` | `lib/<Config>` |
| Single-configuration generators | `bin` | `lib` |
| AddressSanitizer | `bin-asan` | `lib-asan` |

These folders are in the source tree, not in the build folder.

> [!WARNING]
> Two build folders of the same checkout write to the same `bin` and `lib`. Use a separate git worktree if you need two configurations side by side.

## Troubleshooting

| Problem | Cause and solution |
|---|---|
| CMake 4 rejects the minimum version of a dependency | Add `-DCMAKE_POLICY_VERSION_MINIMUM=3.5`. CI does the same |
| MySQL is not found | Set `MYSQL_INCLUDE_DIR` and `MYSQL_LIBRARY` to your installation |
| OpenSSL is not found | Set `OPENSSL_ROOT_DIR` |
| "ASSIMP SDK not properly installed" and no `mmo_edit` target | The download of the SDK failed. Check your connection and configure again |
| An AddressSanitizer build exits with `0xC0000135` | The AddressSanitizer runtime DLL is not on `PATH`. Start the program from a Visual Studio developer prompt |
| Linker error LNK2038 that mentions `annotate_string` | Objects with and without AddressSanitizer are mixed. Delete `bin/<Config>` and `lib/<Config>` and build again |

## See also

- [Running a Local Server](Running-a-Local-Server)
- [Development Tips](Development-Tips)
- [Testing](Testing)
- [Command-Line Tools](Command-Line-Tools)
- [Docker Deployment](Docker-Deployment)
