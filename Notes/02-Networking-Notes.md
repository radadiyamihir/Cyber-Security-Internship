# 02 — Networking Notes

## What is a network?

A computer network is a group of devices that exchange data. Data is divided
into units called **packets** and sent using agreed rules called **protocols**.
Networks can be small, such as a home Wi-Fi network, or span the world, such as
the internet.

Common network equipment includes:

- **Switch:** Connects devices within a local network and forwards traffic to
  the appropriate local connection.
- **Router:** Connects different networks and forwards traffic between them.
- **Access point:** Lets wireless devices join a network.
- **Modem:** Connects a home or organization network to an internet provider's
  service.

## IP addresses and MAC addresses

### IP address

An **Internet Protocol (IP) address** identifies a device's network interface
so that traffic can be routed to it. A device can have different addresses on
different networks.

- **IPv4** uses four decimal numbers, such as `192.0.2.10`.
- **IPv6** uses hexadecimal groups separated by colons, such as
  `2001:db8::10`.
- A **private address** is used inside a local network and is not directly
  routed across the public internet. Common IPv4 private ranges are
  `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`.
- A **public address** is used for communication across the internet.
- Addresses may be assigned manually (static) or automatically, commonly by
  DHCP.

An IP address can change when a device changes networks or its lease renews.
The address alone does not reliably identify a person.

### MAC address

A **Media Access Control (MAC) address** identifies a network interface on a
local network link. It is commonly shown as six pairs of hexadecimal digits,
such as `02:00:5e:10:00:01`. Local network hardware uses MAC addresses to
deliver frames within that link.

| IP address | MAC address |
| --- | --- |
| Used for routing between networks | Used for delivery on a local network link |
| Can change between networks | Usually associated with a network interface |
| IPv4 or IPv6 format | Commonly six hexadecimal byte pairs |

Devices and operating systems can use randomized MAC addresses for privacy,
so a MAC address should not be treated as a permanent identity.

## Important networking concepts

- **Subnet:** A logical section of an IP network. A subnet mask or prefix (for
  example, `/24`) indicates which part of an address identifies the network.
- **Default gateway:** The router a device uses to send traffic outside its
  local network.
- **DNS (Domain Name System):** Looks up names such as `example.com` to find
  their associated IP addresses.
- **DHCP (Dynamic Host Configuration Protocol):** Automatically provides
  network settings such as an IP address and gateway.
- **Port:** A numbered endpoint used by software on a device. Ports help
  direct traffic to the right service; a port number alone does not prove that
  a service is safe.

### TCP and UDP

- **TCP** establishes a connection and checks that data arrives in order. It
  is commonly used for web pages and email.
- **UDP** sends datagrams without the same delivery guarantees. It is useful
  when low delay matters, such as in voice or video applications.

### Common protocols and ports

| Protocol | Common port | Purpose |
| --- | ---: | --- |
| DNS | 53 | Name lookups |
| DHCP | 67/68 | Automatic IPv4 network configuration |
| HTTP | 80 | Web traffic; not encrypted by itself |
| HTTPS | 443 | Web traffic protected with TLS |
| SSH | 22 | Encrypted remote administration |
| SMTP submission | 587 | Sending email through a mail server |

These are common defaults, not guarantees. A service can use a different port.

## Network security basics

- Use WPA2 or WPA3 security for Wi-Fi and change default router credentials.
- Keep router and access-point software updated.
- Use HTTPS for websites and do not bypass certificate warnings.
- Turn off network services you do not need, and restrict administrative access.
- Use a firewall and allow only necessary connections, following the device
  vendor's guidance.
- Do not connect unknown devices to networks containing sensitive systems.
- Get explicit permission before checking or changing any network.

## Practical exercises

Use a computer you own or are authorized to use. These commands inspect local
settings or make an ordinary name lookup; no scanning of other devices is
needed.

1. Run `ip addr` (Linux) or `ipconfig` (Windows) and identify the local IP
   address. Do not post your address publicly.
2. On Linux, run `ip route` to view the default route. On other systems, use
   the network settings page to find the router or gateway.
3. Run `getent hosts example.com` on Linux or `nslookup example.com` on a
   system with that utility. Observe that a name can map to one or more IP
   addresses.
4. Draw a simple diagram of your own home or lab network, showing devices,
   wireless access point, and router. Keep private details private.
5. Explain in your own words how a device uses an IP address and a MAC address
   when communicating locally and with a remote network.
