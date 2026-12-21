# SSH Server — Setup, Security & Networking

## SSH basics

SSH (Secure Shell) lets you remotely access another computer through an encrypted connection.

In this setup:

| Machine   | Role                               |
| --------- | ---------------------------------- |
| Fedora PC | SSH server (receives connections)  |
| MacBook   | SSH client (initiates connections) |

The SSH server runs on Fedora and listens on port `22` by default.

Basic connection syntax:

```bash
ssh username@hostname_or_ip
```

Example:

```bash
ssh tamasm@192.168.0.226
```

## Install and start the SSH server

On Fedora:

```bash
# Probably already installed
sudo dnf install openssh-server
```

Installs the OpenSSH server package.

### OpenSSH

OpenSSH (Open Secure Shell) is a collection of programs that implement the SSH protocol.

It provides tools for both connecting to other computers and accepting connections from them.

Some of its programs include:

| Program      | Purpose                                        |
| ------------ | ---------------------------------------------- |
| `ssh`        | SSH client – connects to remote computers.     |
| `sshd`       | SSH daemon – accepts incoming SSH connections. |
| `scp`        | Copies files between computers over SSH.       |
| `sftp`       | Transfers files over SSH.                      |
| `ssh-keygen` | Generates SSH keys.                            |
| `ssh-agent`  | Manages SSH authentication keys.               |

Enable and start the service:

```bash
sudo systemctl enable --now sshd
```

- `systemctl`: manages systemd services.
- `enable`: starts the service automatically at boot.
- `--now`: starts it immediately as well.
- `sshd`: the SSH server daemon.

Check its status:

```bash
systemctl status sshd
```

Check whether it starts automatically:

```bash
systemctl is-enabled sshd
```

Expected:

```text
enabled
```

Check whether it's currently running:

```bash
systemctl is-active sshd
```

Expected:

```text
active
```

## Generate an SSH key pair

SSH supports public-key authentication.

Instead of sending your account password to authenticate, your client proves that it possesses the private key corresponding to a public key installed on the server.

Generate a key on your MacBook:

```bash
ssh-keygen -t ed25519 -C "macbook" -f ~/.ssh/id_fedora
```

### Understanding the flags

| Flag               | Meaning       | Explanation                                     |
| ------------------ | ------------- | ----------------------------------------------- |
| `-t`               | Type          | Specifies the cryptographic algorithm.          |
| `ed25519`          | Algorithm     | Modern public-key cryptography algorithm.       |
| `-C`               | Comment       | Adds a descriptive comment to identify the key. |
| `"macbook"`        | Comment value | Describes the key's origin.                     |
| `-f`               | Filename      | Specifies where to save the generated key.      |
| `~/.ssh/id_fedora` | Path          | The private key's filename.                     |

The command generates two files:

```text
~/.ssh/
├── id_fedora       # Private key
└── id_fedora.pub   # Public key
```

**Important:**

- Private key: never share it.
- Public key: safe to copy to your Fedora server.
- Passphrase: protects your private key if somebody obtains the file.

Other useful `ssh-keygen` flags:

| Flag | Purpose                                         |
| ---- | ----------------------------------------------- |
| `-b` | Specifies key size (not applicable to Ed25519). |
| `-N` | Sets the private key passphrase.                |
| `-p` | Changes an existing key's passphrase.           |
| `-l` | Displays a key's fingerprint.                   |
| `-y` | Derives a public key from a private key.        |

For example, display your key's fingerprint:

```bash
ssh-keygen -lf ~/.ssh/id_fedora.pub
```

## Copy the public key to Fedora

From your MacBook:

```bash
ssh-copy-id -i ~/.ssh/id_fedora.pub tamasm@192.168.0.226
```

### What is `ssh-copy-id`?

It installs your public key on the remote SSH server.

It adds the public key to:

```text
/home/tamasm/.ssh/authorized_keys
```

On Fedora, `authorized_keys` contains the public keys permitted to authenticate as that account.

The flags and arguments:

| Argument               | Meaning                                         |
| ---------------------- | ----------------------------------------------- |
| `-i`                   | Specifies which identity/public key to install. |
| `~/.ssh/id_fedora.pub` | Your public key.                                |
| `tamasm`               | Remote Fedora username.                         |
| `192.168.0.226`        | Remote Fedora IP address.                       |

You initially authenticate using your Fedora account password.

After installation, your MacBook can authenticate using the corresponding private key.

## Connect using your private key

From your MacBook:

```bash
ssh -i ~/.ssh/id_fedora tamasm@192.168.0.226
```

Notice that we use `id_fedora`, NOT `id_fedora.pub`.

The `-i` flag specifies the private identity file.

You can also configure an SSH client alias.

On macOS:

```bash
nano ~/.ssh/config
```

Add:

```sshconfig
Host fedora
    HostName 192.168.0.226
    User tamasm
    IdentityFile ~/.ssh/id_fedora
    IdentitiesOnly yes
```

Now you can simply connect using:

```bash
ssh fedora
```

The SSH client automatically uses the specified username, IP address, and private key.

---

# Securing SSH

## Configure SSH authentication

We want the Fedora server to:

- Accept public-key authentication only.
- Reject password authentication.
- Reject root login.
- Allow only your Fedora account.

Create a configuration file:

```bash
sudo nano /etc/ssh/sshd_config.d/00-local-security.conf
```

Add:

```sshconfig
# Authentication
PubkeyAuthentication yes
AuthenticationMethods publickey
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no

# Root access
PermitRootLogin no

# Restrict allowed users
AllowUsers tamasm

# Additional security
MaxAuthTries 3
X11Forwarding no
```

### Explanation

| Setting                           | Meaning                                        |
| --------------------------------- | ---------------------------------------------- |
| `PubkeyAuthentication yes`        | Enables public-key authentication.             |
| `AuthenticationMethods publickey` | Requires public-key authentication.            |
| `PasswordAuthentication no`       | Disables password authentication.              |
| `KbdInteractiveAuthentication no` | Disables keyboard-interactive authentication.  |
| `PermitEmptyPasswords no`         | Rejects empty passwords.                       |
| `PermitRootLogin no`              | Prevents root from logging in through SSH.     |
| `AllowUsers tamasm`               | Only allows the `tamasm` account.              |
| `MaxAuthTries 3`                  | Limits authentication attempts per connection. |
| `X11Forwarding no`                | Disables X11 graphical application forwarding. |

### Why use a separate configuration file?

OpenSSH supports configuration drop-ins inside:

```text
/etc/ssh/sshd_config.d/
```

This allows us to keep our custom configuration separate from the main SSH configuration file.

The `00-` prefix places our file early in the normal alphabetical include order, helping our settings take precedence over later drop-ins.

## Validate and restart SSH

Before restarting the service, validate the configuration:

```bash
sudo sshd -t
```

This checks the SSH configuration syntax.

If successful, it produces no output.

Restart SSH:

```bash
sudo systemctl restart sshd
```

**Important:** Keep your existing SSH session open while testing a new connection. Otherwise, a configuration mistake could lock you out.

## Inspect the effective SSH configuration

Run:

```bash
sudo sshd -T
```

This prints the effective SSH server configuration after processing the configuration files.

Filter for the important authentication settings:

```bash
sudo sshd -T | grep -E 'pubkeyauthentication|passwordauthentication|authenticationmethods|kbdinteractiveauthentication|permitrootlogin|allowusers'
```

Expected output:

```text
pubkeyauthentication yes
passwordauthentication no
authenticationmethods publickey
kbdinteractiveauthentication no
permitrootlogin no
allowusers tamasm
```

### Difference between `sshd -t` and `sshd -T`

| Command   | Purpose                                |
| --------- | -------------------------------------- |
| `sshd -t` | Tests configuration syntax.            |
| `sshd -T` | Prints effective configuration values. |

---

# Network and IP Addresses

## Find the Fedora IP address

On Fedora:

```bash
ip -4 addr
```

Shows IPv4 addresses assigned to network interfaces.

Alternatively:

```bash
hostname -I
```

Prints assigned IP addresses.

Your Fedora network information:

| Property     | Value            |
| ------------ | ---------------- |
| IPv4 address | `192.168.0.226`  |
| Gateway      | `192.168.0.1`    |
| Interface    | `wlp5s0`         |
| Subnet       | `192.168.0.0/24` |

### Understanding network interfaces

Your wireless interface is:

```text
wlp5s0
```

Find its MAC address:

```bash
ip link show wlp5s0
```

Example output:

```text
link/ether 48:51:c5:9a:4f:7f
```

The MAC address identifies the network interface on your local network.

### Find your routing table

```bash
ip -4 route
```

Your output was:

```text
default via 192.168.0.1 dev wlp5s0 proto dhcp src 192.168.0.226 metric 600

192.168.0.0/24 dev wlp5s0 proto kernel scope link src 192.168.0.226 metric 600
```

Interpretation:

| Component           | Meaning                                                  |
| ------------------- | -------------------------------------------------------- |
| `default`           | Default route for traffic without a more specific route. |
| `via 192.168.0.1`   | Gateway/router.                                          |
| `dev wlp5s0`        | Network interface used.                                  |
| `proto dhcp`        | Route obtained through DHCP.                             |
| `src 192.168.0.226` | Preferred source IP.                                     |
| `192.168.0.0/24`    | Directly connected IPv4 subnet.                          |
| `metric 600`        | Route preference value; lower is generally preferred.    |

### What does `/24` mean?

`192.168.0.226/24` describes an address and its network prefix.

`/24` means the first 24 bits identify the network.

The subnet is:

```text
192.168.0.0/24
```

The usable host address range is normally:

```text
192.168.0.1 - 192.168.0.254
```

You use `/24` in network and firewall configuration, NOT in an SSH connection command.

Correct:

```bash
ssh tamasm@192.168.0.226
```

Incorrect:

```bash
ssh tamasm@192.168.0.226/24
```

---

# Fedora Firewall

## Understanding firewalld and UFW

Fedora uses `firewalld` by default.

You might see tutorials using:

```bash
ufw
```

But on your system:

```text
zsh: command not found: ufw
```

That's not a problem. We use `firewalld` instead.

Check firewall status:

```bash
sudo firewall-cmd --state
```

Check active firewall zones:

```bash
sudo firewall-cmd --get-active-zones
```

Your output:

```text
public (default)
  interfaces: wlp5s0
```

This means the wireless interface belongs to the `public` firewall zone.

### What is a firewalld zone?

A zone represents a trust level for a network connection.

Common zones include:

| Zone      | General purpose             |
| --------- | --------------------------- |
| `public`  | Untrusted public networks.  |
| `home`    | Trusted home networks.      |
| `work`    | Work networks.              |
| `trusted` | Trusts all network traffic. |

Your wireless interface uses the `public` zone.

## Remove general SSH access

First, remove the general SSH service allowance:

```bash
sudo firewall-cmd --permanent \
  --zone=public \
  --remove-service=ssh
```

Why?

By default, the SSH service definition allows incoming SSH connections on port 22.

We don't want to allow SSH from every source just because the port is open.

## Allow SSH only from your IPv4 subnet

Add a rich rule:

```bash
sudo firewall-cmd --permanent \
  --zone=public \
  --add-rich-rule='rule family="ipv4" source address="192.168.0.0/24" service name="ssh" accept'
```

### Understanding the command

| Argument             | Meaning                                              |
| -------------------- | ---------------------------------------------------- |
| `--permanent`        | Saves the rule across firewall reloads and restarts. |
| `--zone=public`      | Applies it to the public zone.                       |
| `--add-rich-rule`    | Adds a detailed firewall rule.                       |
| `family="ipv4"`      | Applies to IPv4 traffic.                             |
| `source address`     | Specifies the permitted source network.              |
| `service name="ssh"` | Matches the SSH service (port 22).                   |
| `accept`             | Allows matching traffic.                             |

This allows SSH from your local subnet.

## Understand IPv6

Check your IPv6 addresses:

```bash
ip -6 addr show wlp5s0
```

Check your IPv6 routes:

```bash
ip -6 route
```

Your global IPv6 subnet was:

```text
2a12:cd40:296:2f00::/64
```

You added this rule:

```bash
sudo firewall-cmd --permanent \
  --zone=public \
  --add-rich-rule='rule family="ipv6" source address="2a12:cd40:296:2f00::/64" service name="ssh" accept'
```

This allows SSH connections originating from that IPv6 prefix.

**Important:** IPv6 addresses are globally routable, unlike private IPv4 addresses such as `192.168.0.226`.

Allowing the `/64` prefix trusts all source addresses within that prefix. It is not necessarily equivalent to identifying individual devices on your Wi-Fi.

For tighter access control, consider restricting SSH to known device addresses or using a VPN such as Tailscale.

## Apply firewall changes

After adding or removing permanent rules:

```bash
sudo firewall-cmd --reload
```

This reloads the firewall configuration and applies the permanent rules.

## Verify firewall configuration

```bash
sudo firewall-cmd --zone=public --list-all
```

Your resulting configuration:

```text
public (default, active)
  target: default
  interfaces: wlp5s0
  services: dhcpv6-client mdns
  ports:
  rich rules:
    rule family="ipv4" source address="192.168.0.0/24" service name="ssh" accept
    rule family="ipv6" source address="2a12:cd40:296:2f00::/64" service name="ssh" accept
```

Notice:

```text
services: dhcpv6-client mdns
```

SSH is not listed as a generally permitted service.

Instead, SSH is permitted through the two source-restricted rich rules.

---

# Testing SSH

## Test a normal connection

On your MacBook, connected to home Wi-Fi:

```bash
ssh -i ~/.ssh/id_fedora tamasm@192.168.0.226
```

Expected: successful login.

## Test password authentication

Force the SSH client to try password authentication instead of public-key authentication:

```bash
ssh -o PubkeyAuthentication=no \
    -o PreferredAuthentications=password \
    tamasm@192.168.0.226
```

Expected:

```text
Permission denied (publickey).
```

This confirms that password authentication is unavailable.

## Test a different username

```bash
ssh -i ~/.ssh/id_fedora anotheruser@192.168.0.226
```

Expected: login denied.

Your `AllowUsers tamasm` setting restricts SSH logins to your account.

## Test IPv6

Find Fedora's global IPv6 address:

```bash
ip -6 addr show wlp5s0
```

Connect from your MacBook:

```bash
ssh -6 -i ~/.ssh/id_fedora tamasm@YOUR_IPV6_ADDRESS
```

The `-6` flag forces IPv6.

## Debug SSH connections

Use verbose output:

```bash
ssh -vvv -o ConnectTimeout=10 \
    -i ~/.ssh/id_fedora \
    tamasm@192.168.0.226
```

### Useful flags

| Flag                | Meaning                                |
| ------------------- | -------------------------------------- |
| `-v`                | Verbose output.                        |
| `-vv`               | More detailed output.                  |
| `-vvv`              | Maximum debugging verbosity.           |
| `-o`                | Specifies an SSH configuration option. |
| `ConnectTimeout=10` | Connection timeout in seconds.         |
| `-i`                | Specifies the private key.             |

Useful stages in the output:

```text
Connecting to 192.168.0.226 port 22
```

The client is trying to establish a network connection.

```text
Connection established
```

The TCP connection succeeded.

```text
Remote protocol version
```

The SSH server responded and the SSH handshake has started.

```text
Authentications that can continue: publickey
```

The server is advertising public-key authentication.

```text
Authenticated to ...
```

Authentication succeeded.

### Important lesson from the mobile hotspot test

You tried connecting from your mobile hotspot to:

```text
192.168.0.226
```

This is a private IPv4 address and normally cannot be routed from a different network.

Your SSH debug output stopped at:

```text
Connecting to 192.168.0.226 [192.168.0.226] port 22.
```

This was before SSH authentication began.

It indicated a network connectivity problem, not an incorrect SSH key.

Testing a private IP from a mobile hotspot does not independently prove that your firewall blocks external connections.

For a proper external test, use an appropriate public address and account for IPv4/IPv6 routing and your router's firewall.

You also used:

```bash
nc -vz -w 5 192.168.0.226 22
```

This uses Netcat to test whether a TCP connection can be established to port 22.

- `-v`: verbose output.
- `-z`: scan without sending application data.
- `-w 5`: wait up to five seconds.

---

# DHCP and Static IP Reservations

## Why reserve the Fedora IP?

Your Fedora PC currently has:

```text
192.168.0.226
```

Your router assigns IP addresses using DHCP.

Without a reservation, the router may assign a different IP address in the future.

That could break your SSH command or your SSH client configuration.

A DHCP reservation tells your router:

"Whenever this particular network device requests an IP address, assign it the same address."

## Find your MAC address

On Fedora:

```bash
ip link show wlp5s0
```

Look for:

```text
link/ether XX:XX:XX:XX:XX:XX
```

This is the MAC address of your Wi-Fi interface.

## Find the router

Your Fedora routing table showed:

```text
default via 192.168.0.1
```

Therefore, your router's local administration address is:

```text
http://192.168.0.1
```

In your case, HTTP worked when HTTPS did not.

Router administration requires the router's administrator credentials, not your Wi-Fi or Fedora credentials.

Check the router label or ISP documentation for those credentials.

## Configure the DHCP reservation

Look for menus with names such as:

- Connection → LAN → DHCP
- Advanced → Network → LAN
- DHCP Server
- Address Reservation
- Static DHCP
- IP-MAC Binding

Create a reservation:

| Field       | Value              |
| ----------- | ------------------ |
| Device name | Fedora             |
| MAC address | Fedora's Wi-Fi MAC |
| Reserved IP | `192.168.0.226`    |

Save the configuration.

**Your router's DHCP reservation has not yet been completed.** You found the DHCP section but couldn't locate a reservation or binding option.

If the router doesn't expose this functionality, we can investigate alternatives.

---

# Useful Commands Reference

## SSH commands

| Command                            | Purpose                                |
| ---------------------------------- | -------------------------------------- |
| `ssh user@host`                    | Connect to a remote machine.           |
| `ssh -i key user@host`             | Connect using a specified private key. |
| `ssh-copy-id -i key.pub user@host` | Install a public key on a server.      |
| `ssh-keygen -t ed25519`            | Generate an Ed25519 key pair.          |
| `ssh-keygen -lf key.pub`           | Display a key fingerprint.             |
| `ssh -vvv user@host`               | Debug SSH connectivity.                |

## Systemd commands

| Command                            | Purpose                      |
| ---------------------------------- | ---------------------------- |
| `sudo systemctl start sshd`        | Start SSH server.            |
| `sudo systemctl stop sshd`         | Stop SSH server.             |
| `sudo systemctl restart sshd`      | Restart SSH server.          |
| `sudo systemctl enable sshd`       | Enable automatic startup.    |
| `sudo systemctl enable --now sshd` | Enable and start SSH server. |
| `systemctl status sshd`            | Show service status.         |

## Firewall commands

| Command                                      | Purpose                           |
| -------------------------------------------- | --------------------------------- |
| `sudo firewall-cmd --state`                  | Check firewall status.            |
| `sudo firewall-cmd --get-active-zones`       | Show active zones.                |
| `sudo firewall-cmd --get-default-zone`       | Show default zone.                |
| `sudo firewall-cmd --list-all`               | Show default zone configuration.  |
| `sudo firewall-cmd --zone=public --list-all` | Show public zone configuration.   |
| `sudo firewall-cmd --reload`                 | Apply permanent firewall changes. |

## Network commands

| Command                 | Purpose                                    |
| ----------------------- | ------------------------------------------ |
| `ip addr`               | Show network interfaces and addresses.     |
| `ip -4 addr`            | Show IPv4 addresses.                       |
| `ip -6 addr`            | Show IPv6 addresses.                       |
| `ip route`              | Show IPv4 routing table.                   |
| `ip -4 route`           | Show IPv4 routes.                          |
| `ip -6 route`           | Show IPv6 routes.                          |
| `ip link`               | Show network interfaces and MAC addresses. |
| `hostname -I`           | Print assigned IP addresses.               |
| `ping -c 4 192.168.0.1` | Send four ICMP echo requests.              |
| `nc -vz -w 5 host 22`   | Test TCP connectivity to port 22.          |

---

# Final Configuration

## Your Fedora network information

| Property          | Value                     |
| ----------------- | ------------------------- |
| Username          | `tamasm`                  |
| IPv4 address      | `192.168.0.226`           |
| Gateway           | `192.168.0.1`             |
| Network interface | `wlp5s0`                  |
| IPv4 subnet       | `192.168.0.0/24`          |
| IPv6 prefix       | `2a12:cd40:296:2f00::/64` |
| Firewall zone     | `public`                  |
| SSH port          | `22`                      |

## SSH authentication

| Setting                             | Value    |
| ----------------------------------- | -------- |
| Public-key authentication           | Enabled  |
| Password authentication             | Disabled |
| Keyboard-interactive authentication | Disabled |
| Root login                          | Disabled |
| Allowed users                       | `tamasm` |
| Maximum authentication attempts     | 3        |

## Firewall

| Network | Permitted source          |
| ------- | ------------------------- |
| IPv4    | `192.168.0.0/24`          |
| IPv6    | `2a12:cd40:296:2f00::/64` |


## Important security reminders

1. Never share your private key (`id_fedora`).
2. Protect your private key with a passphrase.
3. Do not configure router port forwarding for SSH unless you intentionally want external access.
4. Keep Fedora and OpenSSH updated.
5. Keep an existing SSH session open while changing server authentication settings.
6. Remember that a globally routable IPv6 prefix needs careful firewall protection.
7. A DHCP reservation keeps your local IP stable; it does not itself improve SSH authentication security.

Your current setup is a good starting point for securely accessing your Fedora PC from your home network.
