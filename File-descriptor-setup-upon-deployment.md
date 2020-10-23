When being deployed into a Keep, a Wasm workload may be provided with a set of file descriptors to communicate with external entities.  In this draft we take into account of the following variants:
* Standard I/O
* Outgoing network connection (TCP, QUIC, ...)
* Incoming network connection (TCP, QUIC, ...)

The simplest form is standard I/O, which wasi-common already provides a way to configure through the `Handle` trait and `stdio` methods on `WasiCtx`. For network connections, there are a couple of options.

## Option 1: Let the Wasm workload do the connection setup by itself

This requires the WASI socket API [proposal](https://github.com/WebAssembly/WASI/issues/315) or similar to be merged in the upstreams (WASI and wasmtime).

## Option 2: Dynamically inject file descriptors to the Wasm workload

This is probably the most flexible, though it might have security implications. The idea is to make the table used for managing file descriptors public to the WASI host as well as other custom WASI instances. This would require modification to the wasi-common crate something like [this](https://github.com/bytecodealliance/wasmtime/pull/2304). 

## Option 3: Use the existing preopen machinery

Similarly to `stdio`, wasi-common allows applications to pass in a virtual `Handle` as a file visible to the Wasm guest, though there is a limitation such as `poll_oneoff` doesn't work on that handle. As for network connections, outgoing connections (i.e., created with `connect`) would be simple, while incoming connections (i.e., created with `listen` and `accept`) would be tricky because those connections can come at any time.

### Option 3.1: Launch a fresh instance of the Wasm workload each time when `enarx-wasmldr` accepts a new connection

This is simple, though sharing the existing connection(s) among multiple Wasm instances can be tricky.

### Option 3.2: Expose listening socket as a directory to the Wasm workload, represent a new connection as a file created under it

This might provide more flexibility, though it require changes in `wasi-common` because pre-populated virtual filesystem cannot be modified by the host after the Wasm workload launches.

### Option 3.3: Expose a listening socket as a regular file, the Wasm workload is responsible for accepting connections

This would eventually invent an HTTP/2 like multiplexing protocol.