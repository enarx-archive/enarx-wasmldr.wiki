When being deployed into a Keep, a Wasm workload may expect pre-opened file descriptors set up to communicate with external entities.  In this draft we assume the following variants:
* Standard I/O
* Outgoing network connection (TCP, QUIC, ...)
* Incoming network connection (TCP, QUIC, ...)

The simplest form is standard I/O, which wasi-common already provides a way to configure through the `Handle` trait and `stdio` methods on `WasiCtx`. For networking connection, there are a couple of options.

## Option 1: Let the Wasm workload itself do the connection setup

This requires the WASI socket API [proposal](https://github.com/WebAssembly/WASI/issues/315) or similar to be merged in the upstreams (WASI and wasmtime).

## Option 2: Dynamically inject file descriptors to the Wasm workload

This is probably the most flexible, while it may have security implications. The idea is to expose the table used for managing file descriptors in wasi-common to the WASI host as well as other WASI instances. This require modification to the wasi-common crate something like [this](https://github.com/bytecodealliance/wasmtime/pull/2304). 

## Option 3: Use the existing machinery

Similarly to `stdio`, wasi-common allows the application (`enarx-wasmldr`) to pass in a virtual `Handle` as a file visible to the Wasm workload, while there is a limitation such as `poll_oneoff` doesn't work on that file. Outgoing connection (i.e., created with `connect`) would be simple, while incoming connection (i.e., created with `listen` and `accept`) would require some trick because the connection can come at any time after `enarx-wasmldr` is lauched.

### Option 3.1: Launch a fresh instance of the Wasm workload each time when `enarx-wasmldr` accepts a new connection

This is simpler, though sharing the existing connection(s) among multiple instances can be tricky.

### Option 3.2: Expose listening socket as a directory to the Wasm workload, represent a new connection as a file created under it

This might provide more flexibility, though it require changes in `wasi-common` because pre-populated virtual filesystem cannot be modified by the host after the Wasm workload launches.

### Option 3.3: Expose a listening socket as a regular file, the Wasm workload is responsible for accepting connections

That would eventually invent an HTTP/2 like multiplexing protocol.