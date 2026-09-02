# PS5-GameUpdate-DNSBlock

A DNS blocklist for preventing **PS5 game update servers** from being reached.

This can be used with DNS-based blocking solutions such as **Pi-hole**, AdGuard Home, or a custom DNS server to prevent selected PlayStation update endpoints from resolving.

## Blocked Domains

The current blocklist contains the following PlayStation endpoints:

```text
sgst.prod.dl.playstation.net
gst.prod.dl.playstation.net
gs2.ww.prod.dl.playstation.net
a0.ww.np.dl.playstation.net
a1.ww.np.dl.playstation.net
a2.ww.np.dl.playstation.net
gs-sec.ww.np.dl.playstation.net
```

## Blocklist Format

The entries use the standard hosts-file format:

```text
0.0.0.0 domain.example
```

For example:

```text
0.0.0.0 sgst.prod.dl.playstation.net
```

When a device attempts to resolve a blocked domain, the DNS server returns `0.0.0.0` instead of the domain's actual address.

## Usage

### Pi-hole

Add the raw blocklist URL to:

**Pi-hole → Adlists → Add a new adlist**

Then update your gravity database:

```bash
pihole -g
```

### AdGuard Home

Add the raw blocklist URL under:

**Filters → DNS blocklists → Add blocklist**

### Hosts File

The entries can also be added directly to a hosts file:

```text
0.0.0.0 sgst.prod.dl.playstation.net
0.0.0.0 gst.prod.dl.playstation.net
0.0.0.0 gs2.ww.prod.dl.playstation.net
0.0.0.0 a0.ww.np.dl.playstation.net
0.0.0.0 a1.ww.np.dl.playstation.net
0.0.0.0 a2.ww.np.dl.playstation.net
0.0.0.0 gs-sec.ww.np.dl.playstation.net
```

## Important

This blocklist is specifically intended to block access to PlayStation game update infrastructure.

Blocking these domains should prevent games from:

* Checking for updates
* Downloading game updates
* Downloading certain game-related content
* Performing other functions that depend on these PlayStation endpoints

## Disclaimer

This is a DNS-level blocklist. It does not modify the PS5, games, or PlayStation software.

The effectiveness of the blocklist depends on which domains a particular game or PlayStation service uses. Sony may also change or add infrastructure over time, so the list may require updates.

Use at your own discretion.

## License

This repository contains domain/blocklist data. Unless otherwise specified, the list is provided as-is without warranty.
