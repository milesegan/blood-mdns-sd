# Live multicast checks

Run these commands from the repository root. The workspace includes a separate consumer package that exercises the public API. The checks send actual multicast traffic on nonstandard ports and fail if the expected events do not arrive.

| Command | Coverage |
| --- | --- |
| `blood run integration.main` | IPv4-only and IPv6-only registration, resolution, interface index, address family and removal on port 15358 |
| `blood run integration.bg.main` | Background commands, discovery, withdrawal, stop notifications and shutdown on 15362 |
| `blood run integration.conflicts.main` | Two publishers with the same name, hostname and instance renaming, and removal by original name on 15363 |
| `blood run integration.lifecycle.main` | Interface controls, updates, cache-only browsing, hostname lookup and timeout on 15366 |

The dual-stack check defaults to en0 on macOS and eth0 on Linux. To select another multicast-capable interface with both families, run `blood run integration.main -- en1` with its name. The other checks use IPv4 loopback records. A successful check exits with status zero.

The [background example](live/bg.blood) demonstrates the scoped worker. The [dual-stack example](live/dual.blood) runs two independent daemons using explicit polling.
