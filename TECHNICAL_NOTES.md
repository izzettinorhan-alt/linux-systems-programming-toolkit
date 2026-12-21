# Journal contract

The on-disk format is a sequence of frames: a four-byte big-endian unsigned length (1...256), followed by exactly that number of payload bytes. No checksum, version marker, commit flag, or request identifier is present. A reader rejects a partial header, invalid length, or truncated body. Do not infer integrity of arbitrary same-length payloads from a successful scan.

Startup order: acquire directory descriptor, open final name relative to it, acquire exclusive advisory lock, check file type and size, scan frames, synchronize file, synchronize directory, establish listener and print port. All subsequent appends are performed by the dispatcher. Before the write, compare record size to remaining quota. After a successful write and file synchronization, attempt K. Any journal error terminates the service. A client observing EOF without K has an uncertain outcome.

Fault-injection wrappers are linked exclusively into a separate executable. Their purpose is to test application decisions on genuine partial progress and controlled synthetic failure returns. They are not a physical disk, device-cache, or kernel crash test.

Locking is scoped to cooperating processes opening the same underlying file. The containing directory and ancestors must be trusted; the path is not a general-purpose untrusted-path resolution API.

The dispatcher checks admission deadlines before dispatch and after batches. This is a best-effort expiration policy, not a real-time deadline guarantee. The loopback address is a network exposure bound, not peer authentication.
