This page explains which threads exist in the client and in each server, and which code may run on them. Read it before you add a thread, a parallel loop or a database query.

## Summary

| Program | Threads that run game or session code | Additional threads |
| --- | --- | --- |
| Client | One main thread | Worker pool for parallel loops, one streaming worker |
| Login server | Two network threads | Database pool |
| Realm server | One | Database pool |
| World server | One | Navigation page reader |

The table lists the threads you deal with when you write features. Utilities such as the upload of crash and bug reports use threads of their own.

```mermaid
flowchart TB
    subgraph Client
        Main["Main thread<br/>input, network, Lua, rendering"]
        Pool["Worker pool<br/>parallel loops"]
        Load["Streaming worker<br/>file loading"]
        Main -- "fork" --> Pool
        Pool -- "join" --> Main
        Main -- "request" --> Load
        Load -- "completion posted to main" --> Main
    end
    subgraph Server["Login or realm server"]
        Io["Network thread or threads"]
        Db["Database pool"]
        Io -- "query with key" --> Db
        Db -- "result dispatched back" --> Io
    end
```

## Client

The client runs a frame on one thread. At a few expensive places the main thread splits work across a worker pool and waits until all of it is done. Between these places the frame is single-threaded.

### Task system

The pool is [`TaskSystem`](https://github.com/Kyoril/mmo/blob/develop/src/shared/base/task_system.h). It uses two threads fewer than the CPU reports, with at least two and at most eight workers.

| Function | Use |
| --- | --- |
| `ParallelFor` | Runs a loop body in batches on the workers. The calling thread helps and returns when the loop is finished |
| `Dispatch` | Queues a single task. Combine it with a `TaskLatch` to wait for the result |

Only the client initializes the pool. Everywhere else, `ParallelFor` runs the loop on the calling thread, so shared code can use it without knowing where it runs.

Animation updates, particle systems, shadow caster collection and parts of the render queue use the pool. See [`object_mgr.cpp`](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_client/object_mgr.cpp) and [`scene.cpp`](https://github.com/Kyoril/mmo/blob/develop/src/shared/scene_graph/scene.cpp) for real examples.

### Rules for worker code

Code that runs on a worker must not use:

- `signal<>` or anything that fires one
- `GraphicsDevice` or any other rendering call
- Lua or the UI (`FrameManager`)
- Resource managers for meshes, textures, materials and so on

Logging is allowed. Messages from workers are buffered, and the main thread writes them once per frame.

Give each loop iteration its own output, for example one array element per index. Collect the results on the main thread after the loop. Do not add locks inside a parallel loop.

If a function must stay on the main thread, state it with `ASSERT_MAIN_THREAD`. It reports a violation in debug builds.

### Background loading

A streaming worker loads world files. When a job is done, it posts a completion that runs on the main thread. Only the completion may touch the scene, the graphics device or the resource managers.

The full rules and the reasons behind them are in [`docs/threading.md`](https://github.com/Kyoril/mmo/blob/develop/docs/threading.md).

> [!NOTE]
> The server section of that document describes an older state. For the servers, use the sections below.

## Login server

The login server runs its network loop on two threads. Handlers of one connection never run at the same time, but handlers of different connections do. Two rules follow:

- Session lookups return `std::shared_ptr`. Keep the pointer while you use the session. The lock of the session manager protects the list, not the lifetime of a session.
- To act on another session, run the code on that session with `AbstractConnection::Post`.

## Realm and world server

Both servers handle network events, timers and game logic on one thread. The code depends on this. Many places hold plain pointers to other players for the length of a call.

- Do not raise the number of network threads of these servers.
- Do not block the thread. A slow file read or a synchronous query stops the server for all players.
- Two packet handlers never overlap, so you do not need locks for game state.

To use more CPU cores, start more world nodes. See [Server Architecture](Server-Architecture).

### Navigation data

The world server loads navigation data while it runs. One reader thread reads page files from disk. The main thread installs finished pages in small time slices per tick. All instances of a map share the loaded data and one query object, so navigation queries must stay on the world thread. The reader thread must not write log messages.

## Database pool

Login and realm server use [`DatabasePool`](https://github.com/Kyoril/mmo/blob/develop/src/shared/base/database_pool.h). It owns several database connections with one thread each. The `poolSize` setting in the database section of the server configuration sets the number.

```mermaid
flowchart LR
    A["Query<br/>key: character 17"] --> S{"key modulo<br/>pool size"}
    B["Query<br/>key: character 42"] --> S
    S --> Q0["Queue 0<br/>connection 0"]
    S --> Q1["Queue 1<br/>connection 1"]
    S --> Q2["Queue 2<br/>connection 2"]
    Q0 --> R["Result handler<br/>on the network thread"]
    Q1 --> R
    Q2 --> R
```

| Property | Consequence |
| --- | --- |
| Same key, same queue | Queries for one character or account run in the order you send them |
| Different keys, possibly different connections | There is no order between them, and they can wait for each other's row locks |
| Requests without a key use the first queue | They run in order with each other, but not with keyed requests on other queues |
| Results return to the network thread | Your result handler may use session state again |

Choose the key by the owner of the data, usually the character id or the account id. Saves that delete all rows of an owner and insert new ones must use the owner as key.

The caller may be gone when the result arrives. Capture a `std::weak_ptr` or look the session up again. Do not capture a raw pointer.

The world server has no database connection. It sends character data to the realm server, which stores it.

## Shutdown

A server exits when its event loop has no work left. Every object that owns a timer, an acceptor or a work guard needs a `Stop()` function, and the shutdown handler of the server must call it. Without it the process does not end.

On Windows you can check this with a script. It needs built servers and one previous run of the [end-to-end tests](Testing#end-to-end-tests), because it uses their configuration files:

```powershell
python tools/shutdown_check.py
```

## Checklist for new threaded code

1. Measure first. The [Console Variables](Console-Variables) page lists the profiling options of the client.
2. On the client, prefer `ParallelFor` over a thread of your own.
3. On the servers, move blocking work to a thread that touches no game state, and dispatch the result back to the network thread.
4. Write a unit test for the parallel part and compare it with the serial result.
5. Add `Stop()` handling if you own a timer or a work guard.

## See also

- [Client Architecture](Client-Architecture)
- [Server Architecture](Server-Architecture)
- [Codebase Overview](Codebase-Overview)
- [Testing](Testing)
