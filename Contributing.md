This page explains how to contribute to the project: what you can work on, how to submit a change, and which rules the code follows. It is for everyone who wants to open an issue or a pull request.

## Ways to help

| Contribution | How |
| --- | --- |
| Report a bug | Open an [issue](https://github.com/Kyoril/mmo/issues). Describe the steps, the expected and the actual result, and attach the log |
| Suggest a feature | Open an issue or start a [discussion](https://github.com/Kyoril/mmo/discussions) before you write code |
| Fix a bug or add a feature | Open a pull request against `develop` |
| Create content | See [Game Editor](Game-Editor) and the content pages of this wiki. Game data and assets live in the repositories [mmo-data](https://github.com/Kyoril/mmo-data) and [mmo-editor-data](https://github.com/Kyoril/mmo-editor-data) |
| Improve the documentation | Change files in `docs/`, or report errors in this wiki as an issue |

For larger changes, talk to the maintainer first. You can reach them on [Discord](https://discord.gg/WQEbswvMZG). This avoids work that does not fit the [design goals](Design-Goals).

## Workflow

```mermaid
flowchart LR
    A["Fork and<br/>clone"] --> B["Branch from<br/>develop"]
    B --> C["Change code<br/>and tests"]
    C --> D["Run tests<br/>locally"]
    D --> E["Pull request<br/>to develop"]
    E --> F["Review"]
    F -- "Changes requested" --> C
    F -- "Approved" --> G["Merge"]
    G --> H["Nightly checks<br/>and release"]
```

1. Fork the repository and set up a build, see [Building from Source](Building-from-Source).
2. Create a branch from `develop`. Name it after its topic, for example `feature/guild-bank` or `fix/chat-scroll`.
3. Make your change. Keep one topic per branch.
4. Add or update tests, see [Testing](Testing).
5. Run the tests on your machine. CI does not run for pull requests.
6. Open a pull request against `develop`. Explain what changes, why, and how you tested it. Add screenshots for visible changes.

`develop` is the active branch. What is merged there goes through the nightly checks and can reach players with the next release, see [Release Pipeline](Release-Pipeline). Therefore only merge-ready work belongs in `develop`.

### Changes in the data repositories

`data/client` and `data/editor` are git submodules. A change there needs a pull request in the data repository. The main repository then points to the new commit. Merge the data change first, because the main repository must never reference a commit that is not public.

### Commit messages

Start the subject with a type, such as `feat:`, `fix:` or `docs:`, followed by a short description. An area in parentheses is optional:

```text
fix(world): creatures no longer lose their target at page borders
```

Subjects can appear in the patch notes. Describe the effect for the player where there is one.

## Code style

The project compiles as C++20. The most important rules:

| Topic | Rule |
| --- | --- |
| Braces | Allman style: each brace on its own line |
| `if`, `for`, `while` | Always with braces, also for a single statement |
| Indentation | Tabs |
| Types and methods | `PascalCase`, for public and private methods |
| Member variables | `m_camelCase` |
| Local variables, free functions in anonymous namespaces | `camelCase` |
| Files | `snake_case.h` and `snake_case.cpp` |
| Namespace | `mmo` |
| Enums | `namespace unit_state { enum Type { ... }; }` |
| Headers | `#pragma once`, Doxygen comments on all public members |
| Ownership | `std::unique_ptr` and `std::shared_ptr`. Classes that manage a resource derive from `NonCopyable` |

Example header:

```cpp
// Copyright (C) 2019 - 2025, Kyoril. All rights reserved.

#pragma once

#include "base/non_copyable.h"
#include "base/typedefs.h"

namespace mmo
{
	/// @brief Counts down to an event.
	class Countdown final : public NonCopyable
	{
	public:
		/// @brief Creates a countdown.
		/// @param durationMs Duration in milliseconds.
		explicit Countdown(GameTime durationMs);

		/// @brief Determines whether the time is up.
		/// @param now The current time in milliseconds.
		/// @returns true if the countdown has ended.
		[[nodiscard]] bool HasEnded(GameTime now) const;

	private:
		GameTime m_end { 0 };
	};
}
```

Example implementation:

```cpp
bool Countdown::HasEnded(const GameTime now) const
{
	if (m_end == 0)
	{
		return false;
	}

	return now >= m_end;
}
```

Follow the style of the file you edit. Do not reformat code that you do not change.

## Error handling

The project does not use exceptions for its own error handling. Return a result and log the problem. The macros are in [`macros.h`](https://github.com/Kyoril/mmo/blob/develop/src/shared/base/macros.h).

| Macro | Use |
| --- | --- |
| `ASSERT(x)` | A condition that must hold unless the code is wrong |
| `VERIFY(x)` | Like `ASSERT`, but `x` is also evaluated in release builds |
| `UNREACHABLE()` | A code path that must never run |
| `DLOG(...)`, `ILOG(...)`, `WLOG(...)`, `ELOG(...)` | Log a debug, info, warning or error message |

Never use an assertion for data from outside, such as packets, files or user input. Check such data, log the problem and reject it. The server must not trust any value that a client sends.

## Rules for specific changes

### Network protocol

If you change anything that is sent between client and servers, increase the protocol version and update the recorded fingerprint:

```powershell
python tools/protocol_version_check.py --update
```

This includes new opcodes, changed payloads and new object fields. Follow the steps in [Network Protocol](Network-Protocol#add-an-opcode).

### Database

Login and realm server apply migrations when they start. A migration is an SQL file in `data/login/updates` or `data/realm/updates`:

```text
YYYYMMDD_<order number>_<short_description>.sql
```

1. Write the migration in MySQL syntax.
2. Apply the same change to the full schema, `login_db_schema_full.sql` or `realm_db_schema_full.sql`.
3. Add the file name without `.sql` to the `history` table in that schema file. Without this row, a new installation runs the migration a second time.

> [!WARNING]
> Migrations must be additive. The previous server version has to work with the new schema, because a failed release is rolled back without changing the database. Add tables and columns. Remove or rename them only in a later release.

### Localization

UI files must not contain visible text. Use a key instead:

- In XML, a text property that contains a key is translated automatically.
- In Lua, call `Localize("KEY")`.

Add the key to `Localization.txt` of every language in `data/client/Locales`:

```text
(key = "OKAY", string = "Okay")
```

If you do not speak a language, add the English text as a placeholder. A missing key is shown as it is.

### Materials and shaders

If you change the shader code that the material compiler generates, increase `material_compiler_version::Generator` in [`shader_build_info.h`](https://github.com/Kyoril/mmo/blob/develop/src/shared/graphics/shader_build_info.h). For a change in one platform backend, increase the version that `GetBackendVersion` returns for it. Otherwise editors and development clients keep using outdated shaders from their cache.

### Threads

Read [Threading Model](Threading-Model) before you add a thread or a parallel loop. The realm and the world server rely on a single game thread.

### Server code

The servers run on Linux. MSVC accepts some code that GCC rejects, for example missing includes. Build the server targets with GCC if you can, for example in WSL.

## Pull request checklist

- [ ] The branch starts from the current `develop` and contains one topic.
- [ ] Client and servers build, as far as your change affects them.
- [ ] `ctest` passes. New logic has unit tests.
- [ ] Gameplay changes have an [end-to-end scenario](Testing#write-a-scenario), or the description explains how you tested them.
- [ ] Protocol version, material compiler version and migrations are updated where needed.
- [ ] New texts exist in all languages.
- [ ] Public members have Doxygen comments.
- [ ] The commit contains no credentials, local configuration files or generated output.
- [ ] You are allowed to publish everything you added, including assets.

## Licence

The code is licensed under the [GNU Affero General Public License, version 3](https://github.com/Kyoril/mmo/blob/develop/LICENSE). Contributions are published under the same licence. If you run a modified server for others, the licence requires you to offer them the source code of your version.

Third-party code in `deps/` and content in the data repositories can have other licences.

## See also

- [Building from Source](Building-from-Source)
- [Codebase Overview](Codebase-Overview)
- [Testing](Testing)
- [Release Pipeline](Release-Pipeline)
- [Design Goals](Design-Goals)
