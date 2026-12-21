# Installation

Build from the source archive on Linux. Verify the archive against its accompanying SHA-256 value before extraction. Install a C17-compatible compiler, GNU Make, and Python 3 using the distribution's supported package manager. Run the commands in README.md from the toolkit directory.

A test may be unavailable in a restricted container. Treat a skipped or blocked test separately from a pass. Do not elevate privileges simply to make a laboratory run. Use temporary directories and synthetic input. No Internet service, public socket, or third-party credential is required.

For the supplementary labs, run `python3 tools/supplemental_labs.py`. The
resource-limit experiment runs only in a disposable child. It does not
change the invoking shell limits.

To reproduce address instrumentation without leak detection in a restricted
container, build with `-fsanitize=address -fno-omit-frame-pointer -fno-pie -no-pie`
and run with `ASAN_OPTIONS=detect_leaks=0:halt_on_error=1`. Keep leak detection
enabled on a compatible environment and report its result separately.
