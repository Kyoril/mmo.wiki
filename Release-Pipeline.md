This page describes how a commit on the `develop` branch becomes a release that players receive. It is for contributors who want to know what happens after a merge, and for people who build a similar setup. The operator's guide is [docs/deployment.md](https://github.com/Kyoril/mmo/blob/develop/docs/deployment.md).

## Overview

```mermaid
flowchart TD
    Develop["develop branch"] --> Gate["Full gate on Linux<br/>build, unit tests, E2E"]
    Gate -->|Failed| Stop["Nothing is published"]
    Gate -->|Passed| Client["Windows and macOS client"]
    Gate -->|Passed| Images["Docker images"]
    Client --> Cook["Cooked shaders"]
    Cook --> Publish["GitHub prerelease<br/>nightly-VERSION"]
    Images --> Publish
    Publish --> Stage["Deployer stages<br/>the release"]
    Stage --> Maintenance["Daily maintenance"]
    Maintenance --> Health{"Healthy?"}
    Health -->|Yes| Live["Live"]
    Health -->|No| Rollback["Rollback to the<br/>previous release"]
```

Two principles shape the pipeline:

- A release contains the client, the servers and the data of the same commit.
- A failed step stops the release. The live version keeps running.

## Workflows

The workflows are in [.github/workflows](https://github.com/Kyoril/mmo/tree/develop/.github/workflows).

| Workflow | Trigger | Result |
|---|---|---|
| `ccpp.yml` | Push to `develop` | Builds the servers on Linux and runs the unit tests |
| `docker.yml` | After a successful `ccpp.yml` run on `develop`, or a push to `master` | Docker images |
| `nightly-release.yml` | Every night, or manually | Tested nightly release |
| `launcher-release.yml` | Tag `launcher-vX.Y.Z` | Launcher and installers |
| `win-release.yml` | Push to `master` | Windows archives with the client, the servers and the tools |

## The nightly release

1. **Check.** The workflow stops if `develop` has not changed since the last release. A manual run can force a release.
2. **Gate.** The full quality gate builds the servers and runs the unit, tool and end-to-end tests. See [Testing](Testing).
3. **Build.** Separate jobs build the Windows client, the macOS client and the Docker images.
4. **Cook.** Material shaders are compiled for each platform, so that players do not compile them.
5. **Publish.** The workflow creates a GitHub prerelease with the tag `nightly-<version>` and the title `Patch <version>`.

| File in the release | Content |
|---|---|
| `client-bin.zip` | Windows client |
| `client-macos.zip` | macOS client for Apple Silicon |
| `client-overlay.zip` | Cooked material shaders |
| `symbols.zip`, `symbols-macos.zip`, `server-symbols.zip` | Debug symbols for crash reports |
| `release.json` | Commit, version, gate result and patch notes |

A manual run on another branch produces a release with the prefix `test-nightly-`. Such a release is never deployed.

## Version numbers

The game version has four parts, for example `0.3.0.5000`.

| Part | Source |
|---|---|
| Major, minor, patch | The newest tag of the form `vX.Y.Z` that is reachable from the commit |
| Revision | Number of commits up to this commit |

A maintainer creates a `vX.Y.Z` tag for a milestone. The revision grows with every commit, so it orders all builds. The build needs the full git history, and a shallow clone produces a wrong number.

The launcher has its own version from the tags `launcher-vX.Y.Z`. Network protocol versions are independent of both, see [Network Protocol](Network-Protocol). [docs/versioning.md](https://github.com/Kyoril/mmo/blob/develop/docs/versioning.md) has the details.

## Patch notes

The nightly workflow generates patch notes for players with [tools/release/patch_notes.py](https://github.com/Kyoril/mmo/blob/develop/tools/release/patch_notes.py). The script collects changed game data and player-facing commit messages, and Claude writes the text. Internal commits, such as `ci`, `test`, `docs` and `refactor`, are left out.

If the generation fails, the release gets one generic line instead. A release never fails because of its notes. The notes appear in the GitHub release and in the launcher.

> [!TIP]
> Write commit messages for player-facing changes so that the effect in the game is clear. They are a source of the patch notes.

## Deployment

The deployer is a container that runs next to the game servers. Its source is in [deploy/deployer](https://github.com/Kyoril/mmo/tree/develop/deploy/deployer).

### Staging

The deployer polls GitHub for the newest nightly release and refuses a release whose gate did not pass. It then combines the client, the data and the cooked shaders into a patch. [Command-Line Tools](Command-Line-Tools) describes `update_compiler`, which packs the files. Staging does not touch the live version.

### Maintenance

```mermaid
sequenceDiagram
    participant D as Deployer
    participant R as Realm server
    participant DB as Databases
    participant S as Server containers
    participant P as Patch server
    D->>R: Check that all services respond
    D->>R: Schedule shutdown with countdown
    R-->>R: Save characters and stop
    D->>DB: Back up
    D->>P: Activate the new patch
    D->>S: Start the images of the new commit
    loop Until healthy or time is over
        D->>S: Check uptime and container state
    end
    alt Healthy
        D->>P: Publish the patch notes
    else Not healthy
        D->>P: Reactivate the previous patch
        D->>S: Start the previous images
    end
```

- Players see a 15-minute countdown before the realm stops.
- If the first check fails, the maintenance ends before anything changes.
- The new release counts as healthy when the login server and all realms answer and the containers run in two consecutive checks.

### Rollback

A rollback restores the previous patch and the previous images. It does not restore the database. The release is marked as bad and is not deployed again automatically.

> [!WARNING]
> After a rollback, the old servers run on the migrated database. Migrations must therefore be additive: add tables and columns, and remove or rename them only in a later release. See [Contributing](Contributing).

## Launcher and updates

Players install the launcher once. The launcher then keeps the game and itself up to date.

1. The launcher compares the installed files with the file list on the patch server.
2. It downloads missing and changed files.
3. It starts the game when the files are complete.

The game data is packed into HPAK archives, one per data folder. The patch content is defined in [deploy/patch/source.txt](https://github.com/Kyoril/mmo/blob/develop/deploy/patch/source.txt).

A tag `launcher-vX.Y.Z` builds a new launcher release:

| File | Purpose |
|---|---|
| `AlestiaOnline-Setup.exe` | Windows installer |
| `AlestiaOnline.dmg` | macOS disk image |
| `Launcher.exe` | Launcher program, delivered through the patch |

The Windows installer contains only the launcher, see [deploy/installer/README.md](https://github.com/Kyoril/mmo/blob/develop/deploy/installer/README.md).

## What this means for contributors

- A merge into `develop` can reach players with the next nightly release.
- A red gate blocks the release for everybody. Run the fast gate before you merge: [Testing](Testing).
- A change to a packet needs a protocol version bump: [Network Protocol](Network-Protocol).
- A new top-level data folder must be added to `deploy/patch/source.txt`, or players do not receive it.

## See also

- [Testing](Testing)
- [Contributing](Contributing)
- [Docker Deployment](Docker-Deployment)
- [Command-Line Tools](Command-Line-Tools)
- [Nightly releases on GitHub](https://github.com/Kyoril/mmo/releases)
