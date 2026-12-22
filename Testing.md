This page explains the automated tests of the project: how to run them, how to add your own, and which checks run before a release. It is for contributors who change code or content.

## Overview

```mermaid
flowchart TB
    U["Unit tests<br/>one suite per library, seconds"]
    T["Tool tests<br/>Python scripts and game data"]
    V["ui_test<br/>UI without client and server"]
    E["End-to-end tests<br/>real servers, scripted client"]
    M["Manual test<br/>real client"]
    U --> T --> V --> E --> M
```

The tests at the top are fast and cover small units. The tests at the bottom are slower and cover the whole system. Test a change at the highest level in this diagram that can catch the error.

| Kind | Location | Use it for |
| --- | --- | --- |
| Unit tests | [`src/tests`](https://github.com/Kyoril/mmo/tree/develop/src/tests) | Logic in a library: math, inventory rules, spell checks, file formats, packets |
| Tool tests | [`tools/tests`](https://github.com/Kyoril/mmo/tree/develop/tools/tests) | Python tools and consistency of game data |
| UI tests | [`tools/ui_test`](https://github.com/Kyoril/mmo/tree/develop/tools/ui_test) | Appearance and scripts of the UI |
| End-to-end tests | [`e2e`](https://github.com/Kyoril/mmo/tree/develop/e2e) | Gameplay across client, realm and world server |

## Unit tests

The unit tests use Catch2 and run through CTest. Each library has its own suite, which is an executable named `<library>_tests`.

Build and run all suites:

```powershell
cmake --build build --config Debug -t all_tests
cd build
ctest -C Debug --output-on-failure
```

Run one suite, or only the tests with a certain tag:

```powershell
bin/Debug/math_tests
bin/Debug/math_tests "[aabb_tree]"
```

On Linux the executables are in `bin/` unless you use a multi-configuration generator.

Some suites need a part of the project that can be switched off:

| Suites | Requirement |
| --- | --- |
| Suites that need the renderer, for example `scene_graph_tests` | `MMO_BUILD_CLIENT` or `MMO_BUILD_EDITOR` |
| `bot_core_tests` | `MMO_BUILD_BOTS` |
| `client_ui_tests` | The `data/client` submodule |

### Add a test

If the library already has a suite, add a `.cpp` file to its folder and run CMake again. The suite collects all source files recursively.

```cpp
// Copyright (C) 2019 - 2025, Kyoril. All rights reserved.

#include "catch.hpp"

#include "math/math_utils.h"
#include "math/radian.h"
#include "math/vector3.h"

using namespace mmo;

TEST_CASE("FacingToDirectionUsesNegativeZForPositiveYaw", "[facing]")
{
	const Vector3 direction = FacingToDirection(Radian(Pi * 0.5f));
	CHECK(direction.z == Approx(-1.0f));
}
```

### Add a suite

1. Create the folder `src/tests/<library>_tests` with at least one test file.
2. Add a `CMakeLists.txt` that names the suite and the libraries it links:

   ```cmake
   mmo_add_test(math_tests
   	base
   	math
   	binary_io_hdrs)
   ```

3. Add `add_subdirectory(<library>_tests)` to [`src/tests/CMakeLists.txt`](https://github.com/Kyoril/mmo/blob/develop/src/tests/CMakeLists.txt). Suites that need a graphics device go into the block for client and editor builds.

The macro links the Catch2 `main` function and registers the suite with CTest and `all_tests`. A suite that runs longer than two minutes fails.

## UI tests

`ui_test` renders the login UI or the in-game UI with the real UI code, but without a server and without the game client. It reloads the UI when you save a file. It needs Windows and `MMO_BUILD_CLIENT`.

```powershell
cmake --build build --config Release -t ui_test
powershell -File tools/ui_test/ui_test.ps1 shot -Scenario friends -Name friends.png
powershell -File tools/ui_test/ui_test.ps1 start -Scenario friends
```

`shot` writes one screenshot and exits. The exit code is 1 if the UI logged an error. `start` keeps the window open and reloads on every change. The results are in `artifacts/ui_test`: `latest.png` and `status.json` with errors and calls to missing functions.

The functions that the client normally provides are replaced by Lua mocks in `tools/ui_test/mocks`. The window states are scenarios in `tools/ui_test/scenarios`. See the [ui_test README](https://github.com/Kyoril/mmo/blob/develop/tools/ui_test/README.md).

## End-to-end tests

The end-to-end harness starts a separate login, realm and world server, runs Lua scenarios with a client without graphics, and stops the servers again. It uses its own ports and databases, so your local servers can keep running.

### Prerequisites

- A build with `MMO_WITH_DEV_COMMANDS=ON`. The scenarios use game master commands.
- A MySQL or MariaDB server whose user may create databases.
- The `data/editor` and `data/client` submodules.

### Run the scenarios

1. Set the database password for the current shell. `MMO_E2E_MYSQL_USER` selects another user if needed.

   ```powershell
   $env:MMO_E2E_MYSQL_PASSWORD = "<mysql password>"
   ```

2. Build the programs:

   ```powershell
   cmake --build build -t e2e_client login_server realm_server world_server --config Debug
   ```

3. Run all scenarios, or one of them:

   ```powershell
   powershell -File tools/e2e/e2e_run.ps1
   powershell -File tools/e2e/e2e_run.ps1 -Scenario item_grant
   ```

| Option | Effect |
| --- | --- |
| `-BuildConfig` | `Debug` (default), `RelWithDebInfo` or `Release` |
| `-Scenario` | Name of a scenario, or the path of a Lua file |
| `-Part i/n` | Runs one part of the suite, to split it across several runs |
| `-KeepStack` | Leaves the servers running after the run |
| `-NoStack` | Uses servers that are already running |
| `-RealmDelay`, `-NodeDelay` | Delays packets from the realm or the node by the given milliseconds |

Stop servers that you left running with `tools/e2e/e2e_down.ps1`.

### Check the result

The script exits with 0 if all scenarios passed. Details are in `e2e/runtime/logs`:

| File | Content |
| --- | --- |
| `summary.json` | Result and duration of each scenario |
| `<scenario>.jsonl` | One event per line: actions, assertions, waits and errors |
| `<scenario>.out.log` | Console output of the client |

The server logs are in `e2e/runtime/login/logs`, `e2e/runtime/realm/logs` and `e2e/runtime/world/logs`.

| Exit code of a scenario | Meaning |
| --- | --- |
| 0 | Passed |
| 1 | An assertion failed |
| 3 | The scenario ran longer than its time limit |
| 4 | The connection was lost |

The runner repeats a scenario once after a timeout or a connection problem. It never repeats a failed assertion.

### Write a scenario

Add a file to [`e2e/scenarios`](https://github.com/Kyoril/mmo/tree/develop/e2e/scenarios). The runner finds it by itself. This example gives the character an item and checks that the client sees it:

```lua
local BOAR_MEAT = 1
local before = GetItemCount(BOAR_MEAT)

GM.AddItem(BOAR_MEAT, 3)

Assert(WaitUntil(function() return GetItemCount(BOAR_MEAT) >= before + 3 end, 10000, "items arrive in inventory"),
	"item count should increase by 3")
```

Follow these rules:

- Wait for a condition with `WaitUntil`. Do not use fixed delays.
- Do not assume a clean character. Scenarios of the same class share one. Compare with the value at the start.
- If a scenario travels, changes its level or completes quests, give it its own character with the line `-- e2e-own-character: <letters>` at the top of the file.
- Raise the time limit of a long scenario with `-- e2e-timeout: <seconds>`.
- Reset global state such as the time of day at the end.

The [e2e README](https://github.com/Kyoril/mmo/blob/develop/e2e/README.md) lists all functions and header lines.

### Bots

The scripted client is built on the library [`bot_core`](https://github.com/Kyoril/mmo/tree/develop/src/shared/bot_core), which contains the client side of the protocol without graphics. You can use the same library for your own bots or load tests. Programs outside this repository can be added to the build with the CMake option `MMO_EXTERNAL_PROJECTS`.

## Quality gate

The quality gate combines the checks into one script. It has two tiers:

```mermaid
flowchart LR
    P["Protocol<br/>check"] --> B["Build"]
    B --> U["Unit<br/>tests"]
    U --> T["Tool<br/>tests"]
    T --> L["Linux build and<br/>tests (WSL)"]
    L --> E["End-to-end<br/>tests"]
    subgraph Fast["Fast tier"]
        P
        B
        U
        T
        L
    end
    subgraph Full["Full tier only"]
        E
    end
```

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tools/gate/verify.ps1 -Tier fast
powershell -NoProfile -ExecutionPolicy Bypass -File tools/gate/verify.ps1 -Tier full
```

The fast tier runs only the steps that your changes can affect. A change that touches only documentation skips the builds, for example. Add `-All` to run every step. The Linux step needs WSL with the tools listed in [`linux_gate.sh`](https://github.com/Kyoril/mmo/blob/develop/tools/gate/linux_gate.sh) and runs only on Windows.

The full tier adds the end-to-end tests, so the database password must be set. The result is written to `tools/gate/last_report.json`, and the logs to `tools/gate/logs`.

> [!TIP]
> If you cannot run the whole gate, run the unit tests of the libraries you changed and `python tools/protocol_version_check.py`. Say in the pull request what you tested.

## Continuous integration

| Workflow | Trigger | Checks |
| --- | --- | --- |
| [Linux Servers](https://github.com/Kyoril/mmo/blob/develop/.github/workflows/ccpp.yml) | Push to `develop` | Protocol check, server build with GCC, unit tests |
| [Nightly Release](https://github.com/Kyoril/mmo/blob/develop/.github/workflows/nightly-release.yml) | Every night, or manually | Full gate on Linux, then the release builds |

The workflows do not run for pull requests, so local tests matter. [Release Pipeline](Release-Pipeline) describes what happens after the nightly checks.

## See also

- [Contributing](Contributing)
- [Building from Source](Building-from-Source)
- [Command-Line Tools](Command-Line-Tools)
- [Network Protocol](Network-Protocol)
- [Release Pipeline](Release-Pipeline)
