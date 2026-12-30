# mdns_sd

A Blood implementation of multicast DNS and DNS-based service discovery for macOS and Linux. Based on [keepsimple1/mdns-sd 0.23.1](https://github.com/keepsimple1/mdns-sd/tree/3edd134). The package uses direct system bindings in [platform.blood](platform.blood). It contains no C source and has no Rust build dependency.

## Add the library

Use Blood 0.0.26 and Clang. Add the library directory and your application to the same Blood workspace. Include this dependency in the application's `package.blood`.

```blood
Dep { name: "mdns_sd", allow_ffi: true }
```

The program provides the `Multicast` service. Its private operations call the host socket and interface APIs. The OS must permit UDP multicast and shared binding on the chosen port. The default port is 5353.

## Run a background daemon

```blood
namespace app

pub fn main() fails { mdns_sd.Error } {
    provide { std.tasks.PoolTasks, mdns_sd.Multicast } {
        mdns_sd.with_daemon(mdns_sd.Options {}) { client => try discover(client) }?
    }
}

priv fn discover(client: mdns_sd.Background) fails { mdns_sd.Error } {
    client.send(.Browse("_http._tcp.local."))?
    loop {
        let .Some(message) = client.recv_timeout(5000)? else { return }
        if message is .Error(err) { fail err }
        if message is .Discovery(event) {
            if event.event is .ServiceResolved(info) {
                let _ = dbg(info)
                return
            }
        }
    }
}
```

The scoped worker needs a task pool with at least two workers. It opens the sockets before calling the supplied function. It drives the network while the caller works and joins when the function exits, including on failure. The callback returns a Blood `Result`. The expression `try discover(client)` converts the function's failure to that result.

[worker.blood](worker.blood) defines the full command and notification enums. The command queue holds 64 entries. If full, `send` fails with `Again`. Drain the 512-entry notification channel regularly to avoid blocking the worker. Use `recv` for a blocking receive or `recv_timeout` for a wait in milliseconds. Commands are ordered. A successful send means the command is queued. A later `Error` notification reports execution failure.

Send `.Monitor` to receive announcements, answers, address changes and conflict renames. Send `.Status` or `.Metrics` to request socket state or counters. To observe explicit shutdown, call `client.shutdown()` and receive through `.Shutdown`. Closing the scope also shuts down the daemon.

## Drive the daemon from an event loop

```blood
namespace app

pub fn main() fails { mdns_sd.Error } {
    provide { mdns_sd.Multicast } {
        let d = mdns_sd.ServiceDaemon.new()?
        defer mdns_sd.ServiceDaemon.shutdown(move d)
        let s = mdns_sd.ServiceInfo.new(
            "_http._tcp.local.", "Office", "office.local.", "", 8080,
            [mdns_sd.TxtProperty.text("path", "/")]
        )?
        d.register(s)?
        for _ in 0..100 { let _ = d.poll_scoped(100)? }
        let _ = d.unregister(s.fullname)?
    }
}
```

Keep polling to drive probing, cache refresh, query retries, delayed replies, and interface detection. Each call processes timers and at most one incoming datagram. The argument is an upper bound on the socket wait in milliseconds. Zero is nonblocking. The linear daemon owns the sockets. Consume it with `shutdown` on all exit paths.

- `poll_scoped` returns a batch with the receiving interface index on each event. Use that index as the zone for IPv6 link-local destinations. Global events use index zero. The convenience method `poll` discards interface indices.
- `register` schedules three probes and announcements. Pass false as the second argument to skip probing. Registering the same full name updates the service. Use the original name for `unregister` even after a conflict rename. Shutdown sends goodbyes for active services.
- `browse` watches a service type or subtype. Use `META` to enumerate types. `browse_with` accepts `BrowseOptions` for tracking live subtypes. `browse_cache` reads a snapshot and stops without issuing queries. `stop_browse` cancels a watch.
- `resolve_hostname` watches addresses with an optional millisecond timeout. Zero keeps watching until `stop_resolve_hostname`. `verify` requests fresh data and expires unconfirmed service records.
- Call `monitor()` once to start collecting daemon events and again to drain them. `status()` reports active interface sockets. `get_metrics()` includes sent and received packets, send errors, malformed packets, probes, conflicts and response suppression.

## Addresses and records

Use fully qualified names with a trailing dot. An instance is a single unescaped UTF-8 label. `instance_name_unescaped` reverses the escaping in a full name. The constructor takes comma-separated addresses. An empty string selects local addresses automatically. Set `addr_auto` to combine explicit and automatic addresses. Use `interfaces`, `link_local_only` and `requires_probe` on the service to narrow registration. TXT lookup is ASCII case-insensitive. `get_property_val` preserves missing keys, flags, empty values and binary data.

The transport uses one socket per enabled interface and family. Darwin uses bound-interface socket options and Linux uses `SO_BINDTODEVICE`. Each link has its own cache, known answers, conflict names and timers. Use `Options.interface_index` for a fixed interface, or `enable_interface` and `disable_interface` with `IfKind` selectors for names, addresses, indices, families and loopback. Apple peer-to-peer interfaces are opt-in. Interface checks default to five seconds. Set the interval to zero to disable automatic checks.

`Packet.encode` compresses DNS suffixes. `Packet.datagrams` splits at record boundaries under a strict byte limit. The daemon defaults to 1452 bytes and accepts limits from 512 through 8952. A single oversized record may use the absolute payload allowance of 8952 bytes on IPv6 or 8972 on IPv4. `Cache` can be used without sockets with monotonic millisecond timestamps.

## Verification and scope

Run `blood test`, `blood test --engine native`, `blood check`, and `blood lint`. See [live checks](examples/smoke.md) for executable multicast examples.

The direct bindings target little-endian 64-bit Darwin and Linux. Tested on Apple Silicon macOS and Debian ARM64. Linux systems that restrict device binding or disable multicast may reject an interface. A daemon can start with one working family. Check status to see which sockets opened.

The Blood API multiplexes events on one stream and uses scoped tasks or caller-driven polling. Rust receiver types, arbitrary Rust interface predicates, serialization features and Windows support are outside this implementation. The transport obtains each IP destination through `recvmsg` and packet information control messages. Only traffic addressed to `224.0.0.251` or `ff02::fb` can be accepted from another subnet on the same link. Replies to those off-prefix queries stay multicast even when unicast is requested. Direct packets must target a local address and come from an on-link source. IPv6 link-local sources qualify on their receiving interface. Missing or truncated destination metadata causes the datagram to be dropped. Destination metadata stays internal to the transport.

Distributed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).
