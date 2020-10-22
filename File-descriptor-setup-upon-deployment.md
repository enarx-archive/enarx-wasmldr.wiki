When being deployed into a Keep, a Wasm workload may expect pre-opened file descriptors set up to communicate with external entities.  In this draft we assume the following variants:
* Standard I/O
* Outgoing network connection (TCP, QUIC, ...)
* Incoming network connection (TCP, QUIC, ...)

The simplest form is standard I/O, which wasi-common already provides a way to configure through the `Handle` trait and `stdio` methods on `WasiCtx`. For networking connection, there are a couple of options.

## Option 1: Let the Wasm workload itself do the connection setup

This requires socket API [proposal](https://github.com/WebAssembly/WASI/issues/315) to be merged in WASI proper.

## Option 2: `enarx-wasmldr` sets up the connection and pass it to the Wasm workload as a pre-opened file

Similarly to `stdio`, wasi-common allows the application (`enarx-wasmldr`) to pass in a virtual `Handle` as a file visible to the Wasm workload, while there is a limitation such as `poll_oneoff` doesn't work on that file. Outgoing connection (i.e., socket associated with `connect`) is simple, while incoming connection requires some trick, because the connection can come at any time after `enarx-wasmldr` is lauched.

### Option 2.1: `enarx-wasmldr` launches the Wasm workload each time when it `accept`s a new connection

This is simpler, but when the Wasm workload also has an outgoing network connection, sharing the connection among multiple instance can be unreliable.

### Option 2.2: `enarx-wasmldr` exposes a `listen`ing socket as a special file (e.g., directory), represent a new connection as a file dynamically created under it

This might provide more flexibility, though it require changes in `wasi-common` because pre-populated virtual filesystem cannot be modified by the host after the Wasm workload launches.

### Option 2.3: `enarx-wasmldr` exposes a `listen`ing socket as a regular file, the Wasm workload is responsible for multiplexing, through a custom WASI module

TBD (looks too complicated).

## Option 3: Add a new mechanism to inject file descriptors to wasmtime

This is probably most flexible, but I haven't thought of any security implications. The idea is to expose the table used for managing file descriptors in `wasi-common` to the WASI host as well as other modules. This require modification something like [this](https://github.com/bytecodealliance/wasmtime/pull/2304) to the `wasi-common` crate. 