This page records the various options and configuration pieces to be loaded into a Enarx-wasmldr instance.   Those entries in **bold** are targeted for initial implementation.  Those marked with a question mark ("?") are still under consideration.

1. Application - information about the application and its requirement
    1. Hints - information which may be of interest to the deploying party, but may be ignored or overridden
        1. Memory - amount of memory requested
        1. TEE Technology? - type of TEE requested (e.g. for performance)
    1. Requirements
        1. **Wasm file** - name of the workload
        1. **Pre-Opened File Descriptors** - any file descriptors required
        1. **Key/Values Config Values** - key/value tuples
        1. **Bundled Data** - list of data required for operation of the workload, expected to be bundled with the workload 
    1. Bundled Data
        1. **/app** - the workload to be run
        1. **/data** - bundled data
1. Deployment - requirements for the deployment environment
    1. Set-up File Descriptors - file descriptors required for operation of the workload
        1. Connect - file descriptors to be opened in "connect" mode
            1. **TCP**
            1. UDP
            1. TLS
                1.  with or without client certificate
            1. QUIC
        1. Listen - file descriptors to be opened in "listen" mode
            1. **TCP**
            1. UDP
            1. TLS
                 1. Host Certificate
                 1. Client CA(s) + max number of intermediaries
                 1. Identity?
            1. QUIC
        1. Stdio - stdio
        1. Passthrough - TBD
    1. **Key/Value Config**
    1. Filesystems:
        1. Workload-managed
            1. /cfg - configuration bundled data
            1. /mnt - host filesystem - external to the TEE
        1. wasm-loader-managed:
            1. /tmp - temporary file storage - assumed to be ephemeral
