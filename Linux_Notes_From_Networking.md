# Linux Networking Notes --- Revision Master Notes

> **Purpose:** Detailed revision notes for the networking concepts
> covered so far, with enough explanation to recover faded concepts and
> connect them to Linux/OpenStack.
>
> **Current position:** We have completed the networking foundation and
> stopped immediately before **NAT**.

------------------------------------------------------------------------

# 1. Why Networking Exists

A computer by itself can process data, but real infrastructure requires
machines to communicate.

Examples:

``` text
Laptop → Router
VM → OpenStack network
Application server → Database
Compute node → Storage
Client → Web server
```

Networking provides the rules and mechanisms that allow these systems to
communicate.

------------------------------------------------------------------------

# 2. What Is an IP Address?

An IP address identifies a network interface/address so that traffic can
be delivered to the intended destination.

For our current IPv4 foundation, think of an address such as:

``` text
192.168.1.10
```

An IP address is not the same thing as:

-   a hostname
-   a MAC address
-   a port
-   a network interface

These concepts work together but are different.

------------------------------------------------------------------------

# 3. IPv4

An IPv4 address contains four decimal octets:

``` text
192.168.1.10
 │   │  │  │
 └───┴──┴──┴── 4 octets
```

Each octet ranges from:

``` text
0 → 255
```

Binary/subnet calculations will be covered when we reach subnetting and
CIDR.

------------------------------------------------------------------------

# 4. IP Classes --- Brief Foundation

Traditional IPv4 classful networking divided addresses into Classes A,
B, C, D and E.

For modern cloud/infrastructure work, do not rely on classful networking
as your primary mental model.

Modern networking commonly uses:

``` text
CIDR
Subnet masks
Prefixes
```

We will study CIDR properly later.

------------------------------------------------------------------------

# 5. Private IP Addresses

Private addresses are used inside private/local networks.

Common private IPv4 ranges are:

``` text
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```

Example:

``` text
Laptop → 192.168.1.10
Phone  → 192.168.1.20
Router → 192.168.1.1
```

These addresses are commonly used inside homes, offices, cloud tenant
networks, and internal infrastructure.

They are not normally directly reachable from the public Internet.

------------------------------------------------------------------------

# 6. Public IP Addresses

A public IP is an Internet-routable address used for communication
across public networks.

Examples include:

-   public-facing web servers
-   public router interfaces
-   Internet-facing cloud resources

Do not define public IP as "an IP used for shopping/streaming."

Better mental model:

> **Public IP = address used on a public/routable network such as the
> Internet.**

------------------------------------------------------------------------

# 7. LAN vs WAN

This distinction is extremely important.

## LAN

LAN = Local Area Network.

It describes a local network such as:

``` text
Home
Office
Data-center segment
```

Example:

``` text
Laptop
192.168.1.10
    │
Phone
192.168.1.20
    │
Router LAN
192.168.1.1
```

LAN is a **network type**, not an IP address type.

------------------------------------------------------------------------

## WAN

WAN = Wide Area Network.

It describes a network spanning a larger area or connecting separate
networks.

For a home Internet example:

``` text
Home LAN
   ↓
Router WAN
   ↓
ISP
   ↓
Internet
```

WAN is also a **network type**, not an IP address type.

------------------------------------------------------------------------

# 8. LAN ≠ Private and WAN ≠ Public

This is a common beginner shortcut:

``` text
LAN = private
WAN = public
```

It is often true in a home Internet setup, but it is not the definition.

Correct:

``` text
LAN/WAN → describe network scope/type

Private/Public → describe address reachability/addressing
```

A network can have different addressing arrangements depending on its
design.

------------------------------------------------------------------------

# 9. Router

A router connects different networks.

In a typical home setup:

``` text
                 Internet
                    │
                    │
              WAN interface
            Public IP address
                    │
                 Router
                    │
              LAN interface
            Private IP address
                    │
          ┌─────────┼─────────┐
          ↓         ↓         ↓
       Laptop     Phone       TV
```

------------------------------------------------------------------------

# 10. Router Has Two Sides

A typical Internet-connected router has:

## LAN side

Example:

``` text
192.168.1.1
```

This is used by local devices.

## WAN side

Example:

``` text
49.36.120.50
```

This is used toward the ISP/public network.

So a router can have:

``` text
LAN IP  = 192.168.1.1
WAN IP  = 49.36.120.50
```

These are addresses on different interfaces/networks.

------------------------------------------------------------------------

# 11. Basic Packet Journey

Suppose:

``` text
Laptop
192.168.1.10

Router LAN
192.168.1.1

Router WAN
49.36.120.50

Google
public address
```

The simplified path is:

``` text
Laptop
   ↓
Router LAN
   ↓
Router WAN
   ↓
Internet
   ↓
Google
```

The response returns through the appropriate network path back toward
the laptop.

------------------------------------------------------------------------

# 12. Why Doesn't Google Normally See 192.168.1.10?

`192.168.1.10` is a private address.

The home router provides connectivity between the private network and
the public network.

The router's public-side address may be visible to the external service.

Conceptually:

``` text
Laptop
192.168.1.10
       ↓
     Router
       ↓
49.36.120.50
       ↓
    Internet
       ↓
    Google
```

The mechanism that translates/maintains this relationship is **NAT**.

> **NAT is the NEXT topic.**

------------------------------------------------------------------------

# 13. The Key Problem Before NAT

Imagine:

``` text
Laptop → 192.168.1.10
Phone  → 192.168.1.20
Tablet → 192.168.1.30
```

All use:

``` text
Router public IP
49.36.120.50
```

Now all three access the Internet.

The outside service sees traffic associated with the public-side
address.

### Question

How does the router know:

``` text
This response → Laptop
This response → Phone
This response → Tablet
```

This question leads directly to NAT and connection tracking.

------------------------------------------------------------------------

# 14. NAT --- Parking Lot / Next Topic

