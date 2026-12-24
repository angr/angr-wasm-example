# angr-wasm-example

This is an example page that runs [angr](https://angr.io) in a browser on [Pyodide](https://pyodide.org).
Everything runs locally in your browser.

This example page is intended for demonstration purposes and does not implement a full user experience for angr.
If you want to run angr UI in a browser, take a look at [GrrUI](https://web.angr.io).
If you want to run angr UI natively on a Windows/Linux/MacOS machine, please use [angr
management](https://github.com/angr/angr-management).

For more information regarding the WebAssembly angr, please see [WebAssembly and browsers](https://docs.angr.io/en/latest/advanced-topics/webassembly.html) in the angr
documentation.

## Setup

Until we release pyemscripten wheels on PyPI for angr and all its dependencies (soon!), you must build these wheels by yourself with `wasm/build_wheels.sh` in [angr/ci-settings](https://github.com/angr/ci-settings).
This page installs angr and its dependencies from the wheels in `dist`.
Additionally, you need `uv`, `rustup`, and `git`.

In the following script, `/path/to/angr_workspace` is a directory that has the `angr` repo cloned.

```console
$ git clone https://github.com/angr/ci-settings
$ ci-settings/wasm/build_wheels.sh /path/to/angr_workspace dist
$ python make_manifest.py
$ python -m http.server
```

Then open your browser and navigate to `http://localhost:8000/`.

`make_manifest.py` writes `manifest.json`, which lists the wheels in `dist` and the Pyodide version.
Pass another Pyodide version as the first argument if you built the wheels for another Pyodide version.

## Worker protocol

`worker.mjs` runs angr in a module worker.
Do not run angr on the UI thread, because an analysis may run for minutes.

Send each request to the worker with `postMessage`. The worker replies with one response for each request.
A request may have an `id` (any value), and the response will have the same `id`.

The worker accepts the following requests:

| Request | Description |
| --- | --- |
| `{ type: "init", manifestUrl? }` | Load Pyodide and install the wheels. `manifestUrl` is `./manifest.json` by default. The result is `{ version }`. |
| `{ type: "analyze", data, cfg? }` | Load a binary from the `ArrayBuffer` in `data` and recover its CFG. The result has the angr version, the architecture, the entry block, and the numbers of CFG nodes and functions. Set `cfg` to `false` to skip CFG recovery. |
| `{ type: "run", code }` | Run Python code. The result is the value of the last expression. |

The first request loads Pyodide and installs the wheels, even if it is not an `init` request.

The response is one of the following:

- `{ id, ok: true, result }` for a successful request.
- `{ id, ok: false, error }` for a failed request. `error` is the stack trace.

Here is an example that prints the version of angr:

```js
const worker = new Worker("./worker.mjs", { type: "module" });
worker.addEventListener("message", ({ data }) => console.log(data.ok ? data.result : data.error));
worker.postMessage({ id: 1, type: "run", code: "import angr\nangr.__version__" });
```
