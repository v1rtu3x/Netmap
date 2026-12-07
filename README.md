# Netmap

Netmap is a small C demonstration of an IPv4 TCP `connect()` scanner. It is for **controlled, educational use only**: run it only against loopback or networks you own and have explicit permission to test.

## What it does

- Opens a TCP socket for the requested port.
- In single-address mode, reads one IPv4 address from standard input.
- Prints the connected address and up to 255 bytes only when the peer sends data immediately.
- Provides a legacy start/end range path in the implementation; that path is not a CIDR parser and should not be treated as an inclusive, production scanner.

The program has no application-level timeout. A failed `connect()` is silent and returns to the scan loop; an accepted connection can block in `read()` until the peer sends data or closes it. It does not send an application request or guarantee banner discovery.

## Platform and build

The current source uses POSIX sockets and the `cc` compiler. The checked-in `netmap/Makefile` is the build entry point; run it from the repository root:

```bash
make -C netmap
```

The binary is written to `netmap/nm-naive`. Remove generated outputs with:

```bash
make -C netmap clean
```

## Bounded loopback example

Use a listener that you control and that sends a short response as soon as it accepts a connection. In terminal 1:

```bash
python3 - <<'PY'
import socket

with socket.socket() as server:
    server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server.bind(("127.0.0.1", 8765))
    server.listen(1)
    connection, _ = server.accept()
    with connection:
        connection.sendall(b"netmap-loopback\n")
PY
```

In terminal 2, from the repository root:

```bash
make -C netmap
printf '127.0.0.1\n' | ./netmap/nm-naive 8765
```

The output uses the source's hexadecimal `in_addr_t` representation rather than dotted-quad formatting, for example `0x100007f: netmap-loopback`. A closed loopback port is also bounded to test: replace `8765` with a known closed, high-numbered port and expect no success line. The source does not print connection errors.

## Single-address and range interfaces

Single-address mode reads one line from standard input:

```bash
printf '127.0.0.1\n' | ./netmap/nm-naive 8765
```

The implementation also accepts three positional arguments:

```text
./netmap/nm-naive <port> <start-ip> <end-ip>
```

That path performs raw integer arithmetic on `in_addr_t` values and stops before the ending value. Because those details are not a normal inclusive IPv4 range contract, use the single-address loopback example for reproducible local checks. No external-network scan is part of this project's validation.

## Source layout

```text
netmap/
├── nm-naive.c   # scanner and command-line entry point
├── nm-naive.h   # declarations
├── netmap.h     # POSIX includes and small typedefs
└── Makefile     # build and clean targets
```

## Safety boundary

Netmap is not a hardened scanner: it has no concurrency, service protocol handling, retry policy, DNS support, or timeout configuration. Treat it as a small socket-programming exercise, not as authorization to probe third-party systems.
