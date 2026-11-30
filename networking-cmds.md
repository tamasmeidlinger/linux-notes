# Todo

## Network Commands (cheat sheet)

Go through them

https://phoenixnap.com/kb/linux-network-commands

List of useful commands (no explanation)

https://whatismyipaddress.com/tcp-ip-commands-linux

# netstat

## `netstat` without params

Example output:

```
Active Internet connections (w/o servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State
tcp        0    336 fedora:ssh              192.168.0.10:49901      ESTABLISHED
udp        0      0 fedora:bootpc           _gateway:bootps         ESTABLISHED
Active UNIX domain sockets (w/o servers)
Proto RefCnt Flags       Type       State         I-Node   Path
unix  3      [ ]         STREAM     CONNECTED     19060
unix  3      [ ]         STREAM     CONNECTED     21576
unix  3      [ ]         STREAM     CONNECTED     20608    /run/user/1000/at-spi/bus_0
unix  3      [ ]         STREAM     CONNECTED     17026
unix  3      [ ]         STREAM     CONNECTED     16362    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     17713    /run/user/1000/bus
```

The output displays details of active internet connections across six columns:

- **Proto** - Protocol of the connection (e.g., **TCP**, **UDP**).
- **Recv-Q** - Number of bytes received and waiting in the queue to be processed.
- **Send-Q** - Number of bytes waiting in the queue to be sent.
- **Local address** - Local address and port of the connection. An asterisk (\*) in the host indicates that the server is listening on all available interfaces, and a port may not yet be established.
- **Foreign address** - Remote address and port of the connection. An asterisk (\*) appears if a connection is not yet established.
- **State** - State of the **local socket**. Values include **ESTABLISHED**, **LISTENING**, **CLOSED**, or blank.

The second list shows all active Unix Domain open sockets with the following details:

- **Proto** - Protocol used by the socket (always **unix**).
- **RefCnt** - Reference count of the number of processes attached to this socket.
- **Flags** - Flags associated with the socket, usually **ACC** or blank.
- **Type** - The socket type.
- **State** - State of the socket, most often **CONNECTED**, **LISTENING**, or blank.
- **I-Node** - File system inode (index node) associated with this socket.
- **Path** - File system path to the socket.

## `netstat` Command Options

| OPTION | DESCRIPTION |
| ------ | ----------- |
| **`-a`** | Display all active TCP and UDP connections and listening ports. |
| **`-t`** | Display only TCP connections. |
| **`-u`** | Display only UDP connections. |
| **`-l`** | Show only sockets that are actively listening for incoming connections. |
| **`-p`** | Display the Process ID (**PID**) and program name associated with each socket. |
| **`-n`** | Display addresses and port numbers in numeric format without resolving names. |
| **`-r`** | Display the **kernel** routing table. |
| **`-s`** | Provide summary statistics for each protocol. |
| **`-c`** | Continuously update the output every second. |
| **`-e`** | Display extended information, including timers and user IDs. |
| **`-i`** | Display the maximum transmission unit (**MTU**) size, as well as received and transmitted packets, in the kernel interface table |
| **`-r`** | Display the kernel IP routing table |

## View active TCP/IP connections

```bash
netstat -at
```

## Display Extended Kernel Interface Table

```bash
netstat -ie
```
## Display Masqueraded Connections

```bash
netstat -M
```

> [!NOTE]
> You may get `netstat: no support for 'ip_masquerade' on this system.`

## Display IPv4 and IPv6 Group Membership

Display group membership for IPv6/IPv4 with:

```bash
netstat -g
```

## Find Unconfigured Address Families

**List addresses** without support on the system with:

```bash
netstat --verbose
```

The information is found at the end of the output

## Display Numerical X

### Display Numerical Host Addresses

To show only host addresses as numerical, run:

```bash
netstat --numeric-hosts
```

### Display Numerical Port Numbers

Show only ports as numerical with:

```bash
netstat --numeric-ports
```

### Display Numerical User IDs

To display numerical user IDs, use:

```bash
netstat --numeric-users
```


# SSH Port Forwarding (SSH Tunneling)

https://phoenixnap.com/kb/ssh-port-forwarding
