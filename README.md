# Linux Systems Programming Toolkit v1.0.0

Orhan Engineering Labs (OEL) — companion to BOOK84, Linux Systems Programming.
Copyright © 2026 İzzettin Orhan. Licensed under MIT; see LICENSE and NOTICE. The separately published textbook and cover are not included in this license.

## Download the verified release (free)

- [Official v1.0.0 Release](https://github.com/izzettinorhan-alt/linux-systems-programming-toolkit/releases/tag/v1.0.0)
- [Verified ZIP](https://github.com/izzettinorhan-alt/linux-systems-programming-toolkit/releases/download/v1.0.0/BOOK84_OEL_LINUX_SYSTEMS_PROGRAMMING_TOOLKIT_v1.0.0_RC1.zip)
- [SHA-256 checksum](https://github.com/izzettinorhan-alt/linux-systems-programming-toolkit/releases/download/v1.0.0/BOOK84_OEL_TOOLKIT_v1.0.0_RC1_SHA256.txt)

The exact tested RC1 archive was promoted unchanged to the official v1.0.0 Release at commit 42615a260928a498ab822861871aeba2a128db9c. The historical RC1 filename and internal version labels are intentionally retained so the verified bytes and SHA-256 remain identical. The ZIP is the final released educational software payload; no new archive or software version is necessary. Download both files into the same directory and run:

```sh
sha256sum -c BOOK84_OEL_TOOLKIT_v1.0.0_RC1_SHA256.txt
unzip BOOK84_OEL_LINUX_SYSTEMS_PROGRAMMING_TOOLKIT_v1.0.0_RC1.zip -d toolkit
cd toolkit
```

Expected ZIP SHA-256: `be8dc9bacee824ddff5c5fbf9596cc3e5c646082f0513e80d20db7a90815128f`.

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

The [release qualification run](https://github.com/izzettinorhan-alt/linux-systems-programming-toolkit/actions/runs/50858659259) succeeded in all six jobs: GCC, Clang, UBSan, ASan, ASan with LeakSanitizer enabled, and strace. Six artifacts were produced. Six Node.js action-version deprecation annotations (checkout/upload-artifact v4) are maintenance warnings, not test failures. Local evidence remains preserved under evidence/.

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

Before publication, the local candidate passed 55 GCC and 55 UBSan regression cases. AddressSanitizer passed all 55 cases with leak detection disabled after the initial local LeakSanitizer runtime was blocked by ptrace restrictions; that local result is not a leak-check pass. The subsequent release qualification run succeeded with LeakSanitizer enabled and with strace on the remote runner. The earlier local evidence and 40 TCP observations remain unchanged. The software is released for educational use, not as a production daemon.

