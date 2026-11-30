# Discussion Notes: DNS Architecture in Mobile Hotspots

## 1. Overview

When a PC connects to a smartphone's mobile hotspot, the smartphone acts as a network gateway. Interestingly, it also commonly acts as the DNS server from the PC's perspective.

This raises an important question:

**Does the smartphone actually resolve domain names into IP addresses, or does it simply forward DNS queries to another DNS server?**

## 2. Network Configuration of a Hotspot

When a PC connects to a smartphone hotspot, it typically receives network configuration through DHCP.

Example configuration:

| Parameter | Example value |
|---|---|
| PC IP address | 192.168.43.100 |
| Default gateway | 192.168.43.1 |
| DNS server | 192.168.43.1 |
| Subnet mask | 255.255.255.0 |

The smartphone typically provides several networking functions:

- **DHCP server:** Assigns IP addresses and network configuration to connected devices.
- **Default gateway:** Routes traffic between the local network and the mobile network.
- **NAT:** Translates private IP addresses into addresses usable by the upstream network.
- **DNS forwarding/proxy:** Handles DNS queries from connected devices.

## 3. DNS Forwarding vs. Recursive DNS Resolution

There are two important DNS architectures to understand.

### A. DNS Forwarding (Typical Hotspot Architecture)

The smartphone acts as a DNS forwarder or proxy.

When the PC requests the IP address of `google.com`:

1. The PC sends a DNS query to the smartphone.
2. The smartphone receives the query, typically on port 53.
3. The smartphone forwards the query to an upstream DNS server.
4. The upstream DNS server resolves the domain.
5. The smartphone relays the response to the PC.

Possible upstream DNS providers include:

- ISP/mobile carrier DNS
- Google Public DNS (8.8.8.8)
- Cloudflare DNS (1.1.1.1)

The smartphone may also cache DNS responses.

### B. Recursive DNS Resolution

Instead of forwarding queries to another recursive resolver, the smartphone could run its own recursive DNS resolver.

In this architecture:

1. The PC sends a DNS query to the smartphone.
2. The smartphone's recursive resolver receives it.
3. The resolver queries the DNS root servers.
4. It follows referrals to the relevant TLD servers.
5. It queries the authoritative DNS servers.
6. It obtains the final IP address.
7. It returns the answer to the PC.

This means the smartphone performs the recursive resolution process itself.

## 4. Why Don't Smartphones Run Recursive DNS Resolvers by Default?

Smartphones have sufficient processing power and memory to run recursive DNS software.

The reasons are primarily architectural and operational:

- **Simplicity:** DNS forwarding is easier to implement and maintain.
- **Existing infrastructure:** Mobile carriers already provide DNS resolver infrastructure.
- **Reliability:** Centralized DNS infrastructure is easier for network operators to manage.
- **Security:** Operating a recursive resolver requires appropriate security configuration.
- **Battery and network efficiency:** Forwarding can reduce additional network activity, although DNS resolution itself is generally lightweight.

Therefore, hardware limitations are not the primary reason.

## 5. DNS Software That Could Run on a Smartphone

Several DNS implementations could potentially be used on an Android device.

| Software | Primary purpose |
|---|---|
| Unbound | Full recursive DNS resolver with DNSSEC validation support |
| BIND9 | Full-featured DNS server and recursive resolver |
| dnsmasq | Lightweight DNS forwarder and caching DNS service |

These tools are commonly associated with Linux environments and can potentially be deployed on Android through an appropriate Linux environment.

## 6. Potential Smartphone DNS Infrastructure

A smartphone could theoretically function as a miniature network server for all devices connected to its hotspot.

Its responsibilities could include:

- DHCP address allocation.
- DNS resolution using Unbound.
- DNS caching.
- DNS filtering and ad blocking.
- NAT and packet routing.
- Local hostname resolution.

This would effectively turn the smartphone into a compact home-network gateway.

One important implementation challenge is configuring Android's hotspot networking to direct client DNS requests to the custom resolver.

## 7. Practical Verification

On a Windows PC connected to a mobile hotspot, run:

```cmd
ipconfig /all
```

Check the following fields:

```text
Default Gateway
DNS Servers
```

Then execute:

```cmd
nslookup google.com
```

This shows which DNS server the PC is configured to query.

For example:

```text
Server:  192.168.43.1
Address: 192.168.43.1
```

This indicates that the PC is using the smartphone's hotspot IP as its DNS server.

**Important:** This alone does not establish whether the smartphone is forwarding queries or performing recursive resolution. Further investigation of the phone's DNS configuration and network traffic would be needed.

## 8. Key Takeaways

1. A smartphone hotspot typically acts as a DHCP server, NAT router, default gateway, and DNS forwarder.
2. The DNS server address shown on the PC can simply be the smartphone's local hotspot IP.
3. DNS forwarding and recursive DNS resolution are different architectures.
4. Smartphones have sufficient resources to run full recursive DNS resolvers.
5. Smartphones generally use forwarding because it is simpler and integrates with existing carrier DNS infrastructure.
6. With suitable software and network configuration, an Android phone could function as a small DNS server for its connected devices.

## 9. Further Topics to Explore

- How DHCP distributes DNS server addresses.
- How DNS resolution works from root servers to authoritative servers.
- How Android implements hotspot networking.
- How NAT and DNS forwarding work together.
- DNS caching and TTL (Time To Live).
- DNS over HTTPS (DoH) and DNS over TLS (DoT).
- Deploying Unbound on Android.
- Capturing DNS traffic using Wireshark or tcpdump.
- Configuring a custom DNS server for Android hotspot clients.

---

**Central Question:** Can a smartphone function as a complete network gateway with its own recursive DNS resolver, rather than depending on the mobile carrier's DNS infrastructure?

**Conclusion:** Yes. It is technically feasible, and the main challenge is Android networking integration rather than hardware capability.