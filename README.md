# mdns_sd

Experimental multicast DNS and DNS-based service discovery in Blood for macOS and Linux. Based on [keepsimple1/mdns-sd 0.23.1](https://github.com/keepsimple1/mdns-sd/tree/3edd134). Building the package requires [Blood 0.0.26](https://github.com/anomalyco/blood/releases/tag/v0.0.26) and a compatible Clang.

## Add the package

In your application's `package.blood`, add the following entry to `deps`. Replace `OWNER/blood-mdns-sd` with the repository path of your Git host or fork.

```blood
Dep {
    name: "mdns_sd"
    source: .Git { url: "https://github.com/OWNER/blood-mdns-sd.git", branch: "main" }
    caps: [.Scheduler]
    allow_ffi: true
}
```

The background worker needs `.Scheduler`. Applications that only poll the daemon can omit `caps`. Run `blood pkg lock` from your application workspace and commit `package.lock` to pin the resolved commit. For local development, include both packages in the same Blood workspace and use `Dep { name: "mdns_sd", allow_ffi: true }`.

Provide `mdns_sd.Live` at the application root. The host must allow multicast and shared UDP binding. The default mDNS port is 5353.

## Publish and browse

```blood
namespace app

pub fn main() fails { mdns_sd.Error, mdns_sd.NameError, mdns_sd.ConfigError } {
    provide { mdns_sd.Live } {
        let daemon = mdns_sd.ServiceDaemon.new()?
        defer mdns_sd.ServiceDaemon.shutdown(move daemon)
        let service = mdns_sd.Registration.new(
            service_type: "_http._tcp.local.",
            instance: "Office Printer",
            hostname: "printer.local.",
            port: 8080,
            properties: [mdns_sd.TxtProperty.text("path", "/print")]
        )?
        daemon.register(service)?
        daemon.browse("_http._tcp.local.")?
        for _ in 0..20 {
            for event in daemon.poll(250)? {
                if event is .Resolved(index, info) {
                    let _ = dbg(index)
                    let _ = dbg(info.port)
                    return
                }
            }
        }
    }
}
```

Keep polling to drive probes, announcements, queries, retries and cache expiry. The daemon is linear. Shutdown consumes it, sends goodbyes and closes every socket. Use the original `service.fullname()` for unregistration even after a conflict rename. Registering the same full name updates the publication. Use `service.set_port(port)` or construct a new registration to change other fields.

Supply a fully qualified service type and hostname with trailing dots. Pass the instance as one unescaped UTF-8 label. `ServiceType.parse`, `Hostname.parse` and `InstanceName.parse` validate individual fields. The default service name limit is 15 bytes excluding the underscore. Use `set_service_name_len_max` to raise it up to 30.

## Background discovery

```blood
namespace app

pub fn main() fails { mdns_sd.Error } {
    provide { std.tasks.PoolTasks, mdns_sd.Live } {
        mdns_sd.with_daemon(mdns_sd.Options {}) { client => try discover(client) }?
    }
}

priv fn discover(client: mdns_sd.Background) fails { mdns_sd.Error } {
    client.browse("_http._tcp.local.") catch { e => fail .Channel(e) }
    loop {
        let pending = client.recv_timeout(5000) catch { e => fail .Channel(e) }
        let .Some(event) = pending else { return }
        if event is .Error(err) { fail err }
        if event is .Resolved(_, info) {
            let _ = dbg(info.port)
            return
        }
    }
}
```

The scoped worker requires at least two pool workers. It opens sockets before the callback and joins on every exit. `try discover(client)` turns a failing call into the callback's `Result`.

Background methods enqueue commands. A full 64-entry queue raises `ChannelError.Full`. Drain the 512-entry event channel regularly so the worker can make progress. `recv_timeout` returns `.None` on timeout and raises `ChannelError.Closed` after the channel drains. Execution failures arrive as `.Error` events. Call `shutdown()` and receive through `.Shutdown` to observe explicit shutdown. Leaving the scope also closes the worker.

## Platform support and limitations

| Target | Coverage |
| --- | --- |
| macOS arm64 | Live IPv4 and IPv6 checks. Included in CI. |
| Linux arm64 | Live IPv4 and IPv6 checks on Debian. Included in CI. |
| Linux x86-64 | Included in CI. Live multicast still needs verification on this architecture. |
| Windows and WebAssembly | The compiler rejects use of the live socket bindings. |

The [native bindings](network/platform.blood) assume little-endian 64-bit Darwin or Linux layouts. The [packet metadata parser](network/recvmsg.blood) reads OS-specific control messages. Other architectures are unverified.

- Multicast discovery is link-local. Firewalls, virtual networks and Wi-Fi client isolation can prevent peers from discovering one another.
- CI builds the live examples. Run the [multicast checks](examples/smoke.md) separately on a host with a multicast-capable dual-stack interface.
- The API is experimental and may change before 1.0. This port has its own polling and background APIs. Full parity with the Rust crate and interoperability with Bonjour and Avahi have not been verified.

## Validation and failures

Use `RegistrationTtl.check(n)` for dynamic TTLs. It returns an option and accepts 10 through 2147483647 seconds. Wire TTLs remain unrestricted unsigned 32-bit values so a goodbye can carry zero. `PacketLimit.check(n)` accepts 512 through 8952 bytes, `ServiceNameLimit.check(n)` accepts up to 30, and `ScanSeconds.check(n)` requires a positive interval. Direct refinement constructors trap on invalid values.

Name validation raises `NameError`, invalid registration options raise `ConfigError`, and the codec raises `PacketError`. Network errors include the operation and OS error code when available. Daemon and asynchronous failures use the [Error](errors.blood) enum. Check `status()` for active families and `get_metrics()` for malformed packets, suppression, send failures and the last send error.

## Discovery and transport

- `browse` accepts service types, subtypes or `META` for enumeration. `browse_with` can track live subtypes. `browse_cache` takes a snapshot while preserving an existing live watch. Stop with `stop_browse`.
- `resolve_hostname` watches addresses. Stop with `stop_resolve_hostname`. `verify` requests fresh service data and expires unconfirmed records.
- `enable_interface` and `disable_interface` accept family, index, name, loopback and address selectors. Registration options can further restrict interfaces or select link-local addresses. Apple peer-to-peer interfaces are opt-in.
- Each link owns optional linear IPv4 and IPv6 sockets and a separate cache. Darwin uses bound-interface socket options. Linux uses `SO_BINDTODEVICE`. Restricted device binding or disabled multicast can prevent a family from opening.
- The direct bindings target little-endian 64-bit Darwin and Linux. The transport reads packet destinations through `recvmsg`. Only traffic addressed to `224.0.0.251` or `ff02::fb` can be accepted from another subnet on the same link. Replies to off-prefix queries stay multicast. Direct traffic must target a local address and come from an on-link source. Missing or truncated destination metadata causes a drop.
- `Packet.datagrams` enforces a strict limit at record boundaries. The daemon defaults to 1452 bytes. Single oversized records may use up to 8952 bytes on IPv6 or 8972 on IPv4. Classic legacy replies use a single 512-byte datagram.
- The standalone [Cache](cache/store.blood) uses monotonic millisecond timestamps. Its link-independent `ServiceEvent` values are converted to scoped daemon events when the daemon owns the cache.

## Development

All source folders share the `mdns_sd` namespace. Start with [service registration](service.blood), [errors](errors.blood) or [runtime services](runtime.blood) at the package root.

| Folder | Responsibilities |
| --- | --- |
| [dns/](dns/) | Names, TXT properties, records, packet encoding and decoding, datagram sizing |
| [cache/](cache/) | Record storage and expiry, lookup, watches and refresh queries |
| [daemon/](daemon/) | Lifecycle, link management, discovery, publication, conflict handling and background work |
| [network/](network/) | Interface selection, packet routing, socket bindings and receive metadata |
| [tests/](tests/) | Shared fixtures, tests grouped by behavior, simulations and performance budgets |

Run `blood check`, `blood lint`, `blood test`, `blood test --engine native` and `blood bench`. The [live checks](examples/smoke.md) exercise actual multicast and background tasks. The [simulation tests](tests/simulation_tests.blood) replace the runtime services with a manual clock, fixed jitter, synthetic interfaces and an in-memory transport. [Budget tests](tests/budget_tests.blood) and [destination tests](tests/destination_tests.blood) enforce allocation, copy and step limits on specific fixtures.

## Attribution and license

Han Xu created the original [Rust mdns-sd library](https://github.com/keepsimple1/mdns-sd). Miles Egan maintains the Blood port.

Distributed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).
