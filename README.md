# Linux Systems Programming Toolkit v1.0.0 release candidate

Orhan Engineering Labs (OEL) — companion to BOOK84, Linux Systems Programming.
Copyright © 2026 İzzettin Orhan. Licensed under MIT; see LICENSE and NOTICE. The separately published textbook and cover are not included in this license.

## Installation and test

Use a disposable Linux environment with GNU Make, GCC-compatible C17 compiler, GNU-compatible linker, Python 3, and a local filesystem that supports file and directory synchronization. No administrator privileges are required. From the toolkit directory:

```sh
make clean
make test
python3 tools/benchmark.py 40
```

The ordinary tests cover descriptors, pipes, partial transfers, processes, timing, memory maps, threads and queue lifecycle, framing, socket descriptor passing, shared semaphores, notifications, TCP, and the journal contract. An optional undefined-behavior-instrumented build:

```sh
make clean
make test CFLAGS='-std=c17 -O1 -g -Wall -Wextra -Wpedantic -Werror -fsanitize=undefined -fno-sanitize-recover=all'
make clean
make
```

The GitHub Actions workflow defines GCC, Clang, UBSan, ASan and a separate strace job. Remote results must be inspected before promoting this candidate to v1.0.0. Local evidence is preserved under evidence/.

## Capstone

Run `build/event_service JOURNAL MAX_ACCEPTED` with an unused journal name in a private existing directory and an admission count from 1 to 1000. The program prints `port=N` on readiness. TCP clients on IPv4 loopback send one four-byte big-endian length (1–256) and the specified number of payload bytes, then await the single byte K. A complete journal frame is synchronized before K is sent. Run `build/frame_scan < JOURNAL` after the service exits to inspect framing.

The service permits eight active slots and limits the journal to 1 MiB. It checks deadlines in its dispatcher; synchronous storage can stall that dispatcher. The private-directory assumption is essential. The final filename is opened without following a final symlink, and the file is locked cooperatively before scanning. A file and directory synchronization must succeed before startup readiness. These operations do not establish physical power-loss behavior. Advisory locks do not exclude noncooperating writers. The service does not authenticate local peers, implement retry deduplication, repair malformed files, serve persistent sessions, or provide a production shutdown protocol.

`build/event_service_injected` is a separate test-only executable. Its wrappers simulate a partial write followed by ENOSPC, a file synchronization error, and a directory synchronization error. The ordinary executable has no test fault environment switch. Never apply the fault experiment to an authoritative journal.

The benchmark records 40 local sequential request latencies and checks exact final journal bytes. It is neither an open-loop capacity benchmark nor a production latency guarantee.

See versioned READMEs for earlier implementation states, and the book for laboratory context and extensions.

Additional operating system experiments (sparse file and disposable child descriptor limits):

```sh
python3 tools/supplemental_labs.py
```

The local candidate passed 55 GCC and 55 UBSan regression cases. AddressSanitizer passed all 55 cases with leak detection disabled after the initial LeakSanitizer runtime was blocked by ptrace restrictions; this is not a leak-check pass. Clang, leak detection and remote CI remain pending until actually executed. The strace job is separate because tracing support is environment-dependent.
