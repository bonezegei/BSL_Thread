# BSL Thread

**BSL Thread** is a native multithreading library for the **Bonezegei Scripting Language (BSL)**. It provides thread creation, execution, joining, force termination, thread listing, and primitive argument passing on Windows and Linux.

## Table of Contents

- [Installation](#installation)
- [Getting Started](#getting-started)
- [Examples](#examples)
- [API Reference](#api-reference)
- [Thread Safety and Limitations](#thread-safety-and-limitations)
- [License and Author](#license-and-author)

## Installation

Load the native library into a BSL script:

```javascript
include("lib/thread.bzg");
var threadMgr = thread();
```

On Linux:

```javascript
include("lib/thread.bzg");
var threadMgr = thread();
```

The export name and factory name can both be `threadMgr` as well:

```javascript
include("lib/thread.bzg");
var threadMgr = thread();
```

Windows and Linux native binaries are built with:

```bash
# Windows
gcc -shared -O2 -o thread.dll bsl_thread.c

# Linux
gcc -shared -fPIC -O2 -o thread.so bsl_thread.c -lpthread
```

## Getting Started

Create a thread from a BSL function, start it with `run()`, and wait for it with `join()` before the script exits.

```javascript
include("lib/thread.bzg");
var threadMgr = thread();

function worker() {
    for (var i = 1; i <= 5; i++) {
        print("Worker: " + i);
        delay(500);
    }
}

var task = threadMgr.create(worker);
task.run();

print("Main script is running.");
task.join();
print("Worker finished.");
```

Always call `join()` or `kill()` for every thread that was started. This prevents the OS or interpreter from terminating active native threads during script shutdown.

## Examples

### Run Threads in Parallel

```javascript
include("lib/thread.bzg");
var threadMgr = thread();

function download(filename, waitTime) {
    print("Starting: " + filename);
    delay(waitTime);
    print("Finished: " + filename);
}

var imageTask = threadMgr.create(download, "image.png", 2000);
var dataTask = threadMgr.create(download, "data.json", 1000);

imageTask.run();
dataTask.run();

imageTask.join();
dataTask.join();
```

### Run a Thread Through the Manager

The thread manager can also resolve threads by an instance or numeric thread ID.

```javascript
var task = threadMgr.create(worker);

threadMgr.run(task);
threadMgr.join(task);

// Numeric IDs also work.
threadMgr.kill(task);
```

### List Active Threads

```javascript
var activeThreads = threadMgr.list();

print("Active thread count: " + sizeof(activeThreads));

for (var i = 0; i < sizeof(activeThreads); i++) {
    print("Thread ID: " + activeThreads[i]._id);
}
```

Finished threads are removed from the active registry when `list()` is called, `join()` is called, or the thread object is cleaned up.

### Stop a Thread

Prefer cooperative termination by having the thread inspect a shared flag.

```javascript
var keepRunning = true;

function worker() {
    while (keepRunning) {
        print("Working...");
        delay(500);
    }
}

var task = threadMgr.create(worker);
task.run();

delay(1600);
keepRunning = false;
task.join();
```

`kill()` is available for force termination, but it is platform-dependent and may be unsafe if the thread is using interpreter resources or console output.

## API Reference

### Thread Manager

| Function | Return Value | Description |
| :--- | :--- | :--- |
| `thread()` | `object` | Creates a thread manager object. |
| `threadMgr.create(function, ...args)` | `thread object` or `null` | Creates a thread from a BSL function and optional numeric/string arguments. |
| `threadMgr.run(thread)` | `1` on success, `0` on failure | Starts a thread object or numeric thread ID. |
| `threadMgr.join(thread)` | `1` on success, `0` on failure | Waits for a thread to finish and releases its resources. |
| `threadMgr.kill(thread)` | `1` on success, `0` on failure | Force stops a thread and releases its resources. |
| `threadMgr.list()` | `array` | Returns active thread objects. |
| `createThread(function, ...args)` | `thread object` or `null` | Direct exported alias for `thread_create()`. |

### Thread Object

| Method | Return Value | Description |
| :--- | :--- | :--- |
| `thread.run()` | `1` on success, `0` on failure | Starts the thread. Calling it again while running returns `1`. |
| `thread.join()` | `1` on success, `0` on failure | Blocks until the thread finishes. |
| `thread.kill()` | `1` on success, `0` on failure | Force terminates the thread. |
| `thread._id` | `number` | Internal numeric ID for the thread. |

Threads may be passed to manager methods either as thread objects or as numeric IDs:

```javascript
var task = threadMgr.create(worker);
task.run();

threadMgr.join(task);
threadMgr.join(task._id);
```

## Thread Safety and Limitations

- The native library supports up to **128 registered threads**.
- A thread function may accept arguments, but arguments must be **numbers or strings**.
- Passing objects or arrays to `create()` is rejected.
- String arguments are copied for the thread context.
- `run()` starts a thread only once. Subsequent `run()` calls return success without starting another copy.
- `join()` is the preferred shutdown method for finite threads.
- `kill()` uses `TerminateThread()` on Windows and `pthread_cancel()` on POSIX.
- Force-killing a thread that calls interpreter functions such as `print()`, performs memory operations, or uses console resources may be unsafe.
- Do not call `gc()` while worker threads are accessing interpreter state or global memory.
- For cooperative garbage collection, set a shared pause flag, wait briefly for workers to enter a safe state, call `gc()`, and then clear the flag.
- `delay()` can be used inside worker functions to wait or implement cooperative pause behavior.
- The thread library uses native OS threading:
  - Windows: `CreateThread()`
  - Linux/POSIX: `pthread_create()`

## License and Author

- **Author:** Jofel Batutay ([Bonezegei](https://github.com/bonezegei))
- **Website:** [bonezegei.com](https://bonezegei.com)
