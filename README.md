# nettest: a network tester ISO for VMware vSphere

Guide for version 1.10. To build the ISO, see [BUILDING.md](BUILDING.md).

- [1. Introduction](#1-introduction)
- [2. Booting the ISO](#2-booting-the-iso)
- [3. Automating with govc](#3-automating-with-govc)
- [4. Root password and SSH](#4-root-password-and-ssh)
- [5. Network settings](#5-network-settings)
- [6. Resetting settings](#6-resetting-settings)
- [7. Working in a VRF and over SSH](#7-working-in-a-vrf-and-over-ssh)
- [8. Listeners and testing](#8-listeners-and-testing)
- [9. Simulating VKS and Supervisor networks](#9-simulating-vks-and-supervisor-networks)
- [10. Health check](#10-health-check)
- [11. Troubleshooting](#11-troubleshooting)

---
* DOWNLOAD the latest ISO from the Release page.

## 1. Introduction

nettest is a small Linux system that boots from an ISO into a VM, so you can
check a network before you deploy something on it.

| Advantage | What it means for you |
|---|---|
| **Small** | The ISO is about 21 MB. It runs entirely in RAM: no disk, no installation. |
| **Clean every boot** | Nothing is saved on the VM. A reboot gives you a fresh system. |
| **Multiple NICs** | Put one tester on several port groups or VLANs at once. |
| **One VRF per NIC** | Each NIC has its own routes, gateway, DNS and proxy. A test leaves through the NIC you choose, even if two NICs share a subnet. |
| **No routing between NICs** | IP forwarding is off, and the system has no bridging or packet filtering. The tester does not connect your networks together. |
| **Both ends of a test** | Start a listener on one NIC and connect to it from another, or from any other machine. |
| **Rehearse complex designs** | Stand in for the management, workload and front-end networks of a vSphere Supervisor or VKS cluster, and prove the paths and ports first. |

**What is a VRF?** A separate routing table. NIC `eth0` belongs to `vrf-eth0`,
`eth1` to `vrf-eth1`, and so on. You always run a test "inside" one of them.

---

## 2. Booting the ISO

### 2.1 Virtual machine settings

| Setting | Value |
|---|---|
| Guest OS | Other Linux (64-bit) |
| Firmware | **EFI** (legacy BIOS does not boot this ISO) |
| Secure Boot | **Off** |
| CPU / memory | 1 vCPU and 1 GB RAM. Use 2 vCPU for `iperf3` speed tests. |
| Disk | None |
| Network adapters | **VMXNET3**, one per network you want to test (a VM can have up to 10) |
| CD/DVD drive | The ISO, with **Connect at power on** ticked |

To set the firmware in the vSphere Client: **Edit Settings > VM Options >
Boot Options**.

VMware Tools is not included, so vCenter does not show the VM's IP address and
**Shut Down Guest** is unavailable. Use **Power off** in the tester's menu.

### 2.2 Physical and virtual network

| You want to test | Port group needs | Physical switch needs |
|---|---|---|
| One untagged network per NIC | The VLAN ID of that network | That VLAN on the host uplinks |
| Tagging inside the tester (several VLANs) | VLAN **4095** (standard vSwitch) or **VLAN trunking** (distributed switch) | All those VLANs on the host uplinks |
| Jumbo frames | MTU raised on the vSwitch or distributed switch | Jumbo MTU on every link along the path |

Also have ready, for each network: an IP address, mask and gateway (or a DHCP
server), DNS and NTP servers, and a proxy if internet access needs one.

Two VMs or NICs on the same host and port group talk inside the host. To test
the physical network, put the two ends on different ESXi hosts.

### 2.3 Boot sequence

1. Power on the VM and open its console.
2. Every NIC first tries DHCP on its own.
3. You are asked for a **root password** ([section 4](#4-root-password-and-ssh)).
4. You configure each NIC ([section 5](#5-network-settings)).
5. The main menu appears.

| Menu item | Does |
|---|---|
| Network configuration | Password and NIC settings |
| Interface status | Link, addresses, gateway, DNS, MTU, VLAN, proxy per NIC |
| Health check | PASS/FAIL tests on every VRF |
| Edit health check targets | What the health check connects to |
| Test listeners | Start, show and stop listeners |
| Shell in a VRF | Command line; `exit` returns to the menu |
| Reboot / Power off | All settings are lost |

Check which adapter is which by comparing the MAC addresses under **Interface
status** with those in the VM's settings.

---

## 3. Automating with govc

[govc](https://github.com/vmware/govmomi/tree/main/govc) creates and boots the
VM from your workstation.

> These commands have not yet been run against a vCenter. Try them on a test VM
> first.

```sh
# Connection
export GOVC_URL='vcenter.example.com'
export GOVC_USERNAME='administrator@vsphere.local'
printf 'vCenter password: '; read -rs GOVC_PASSWORD; echo; export GOVC_PASSWORD
export GOVC_INSECURE=true        # only if vCenter uses a self-signed certificate

# Your environment
VM=nettest
DS=datastore1                    # datastore for the VM and the ISO
NET1='Management'                # port group of eth0
ISO=output/nettest.iso

# Upload the ISO (once per new version)
govc datastore.upload -ds="$DS" "$ISO" iso/nettest.iso

# Create the VM with its first NIC
govc vm.create -on=false -c=1 -m=1024 -g=otherLinux64Guest -firmware=efi \
  -net="$NET1" -net.adapter=vmxnet3 -ds="$DS" "$VM"

# More NICs: eth1, eth2 ... in this order
for NET in 'Workload' 'Frontend'; do
  govc vm.network.add -vm "$VM" -net="$NET" -net.adapter=vmxnet3
done

# EFI without Secure Boot, boot from CD
govc device.boot -vm "$VM" -firmware=efi -secure=false -order=cdrom

# CD drive with the ISO
govc device.cdrom.add -vm "$VM"
CD=$(govc device.ls -vm "$VM" | awk '/^cdrom-/ {print $1; exit}')
govc device.cdrom.insert -vm "$VM" -device "$CD" -ds="$DS" iso/nettest.iso
govc device.connect -vm "$VM" "$CD"

govc vm.power -on "$VM"
```

Add `-pool`, `-folder` or `-host` to `vm.create` if vCenter has more than one
choice. The password and NIC questions are answered on the VM console.

```sh
govc device.ls -vm "$VM"         # list NICs and drives
govc vm.power -off "$VM"         # safe: there is no disk to corrupt
govc vm.destroy "$VM"            # deletes the VM
```

---

## 4. Root password and SSH

SSH is **off** until you set a root password on the console.

**First boot:** enter a password of at least 8 characters, then repeat it. SSH
starts at once. **Cancel** leaves SSH off.

**Later:** menu > **Network configuration**. It asks whether to change the
password. If none was set, it asks for one.

**Forgotten password:** the console needs no login, so set a new one there the
same way.

**Log in** using the address of any NIC (see **Interface status**):

```sh
ssh root@<tester-ip>
```

The tester creates new SSH host keys at every boot. If your SSH client warns that
the host key changed after a reboot, remove the old one:

```sh
ssh-keygen -R <tester-ip>
```

| Task | Command (not inside a VRF shell) |
|---|---|
| Start SSH and set a new password | `ssh-enable` |
| Start SSH with the existing password | `ssh-enable --start` |
| Stop SSH until restarted or rebooted | `killall dropbear` |

> **Security:** anyone with access to the VM console has root. SSH answers on
> **every** NIC. Power the tester off when you finish.

---

## 5. Network settings

Run **Network configuration** from the menu, or `netconfig`. It goes through
`eth0`, `eth1`, ... and shows each NIC's MAC, link state and current address.

For each NIC choose:

| Choice | Result |
|---|---|
| **Use DHCP** | Address from a DHCP server |
| **Enter a static address** | You type the settings |
| **Leave as it is** | No change (Esc does the same) |

### 5.1 DHCP

| Question | Accepted |
|---|---|
| VLAN ID | Blank for untagged, or 1-4094 |
| MTU | 1280-9000 (default 1500; 9000 for jumbo frames) |
| DNS servers | Asked only if DHCP gives none. May be blank. |
| NTP servers | Asked only if DHCP gives none. May be blank. |
| Proxy | Optional, see 5.3 |

The DHCP offer is shown before you continue. If none arrives you can keep DHCP,
which keeps retrying, or go back.

### 5.2 Static address

| Field | Required | Example |
|---|---|---|
| IP address | Yes | `192.168.10.59` |
| Subnet mask or prefix | Yes | `255.255.255.0` or `24` |
| Default gateway | No. Must be inside the subnet. | `192.168.10.1` |
| DNS servers | No. Separate with commas. | `10.0.0.10,10.0.0.11` |
| NTP servers | No. Names or addresses. | `ntp.example.com` |
| VLAN ID | No. Blank for untagged. | `102` |
| MTU | Yes, default 1500 | `9000` |
| HTTP proxy | No | see 5.3 |

Move between fields with the up and down arrows, then press Enter.

A NIC with no gateway reaches only its own subnet. That includes reaching another
of the tester's NICs: across subnets, the source NIC needs a gateway.

### 5.3 Proxy

```
http://proxy.example.com:3128
http://user:password@proxy.example.com:3128
proxy.example.com:3128          (http:// is added)
https://...   socks5://...   socks5h://...
```

- It applies to that NIC's VRF shell and `vrf-run`, for tools that use
  `http_proxy` and `https_proxy`, such as `curl`.
- `ping`, `traceroute`, `nc`, `telnet`, `iperf3` and `nettest-test` ignore it.
- The password is kept in memory only and shown as `***`.

### 5.4 Review and apply

Nothing changes until the **Review** screen. There you can **apply**, change one
NIC, or discard. With many NICs, scroll the settings and press **Continue** first.

After applying, you see the commands that were run. Anything that failed, or a
NIC without an address, is listed at the top under **PROBLEMS**.

Over SSH, changing the address you are connected to drops your session. Use the
console for that.

### 5.5 Keep a copy

Settings, status and commands are saved to `/root/nettest-network.conf`. Copy it
off before rebooting:

```sh
ssh root@<tester-ip> cat nettest-network.conf > nettest-network.conf
# or:  scp -O root@<tester-ip>:nettest-network.conf .
```

It is a record only; it cannot be loaded back.

---

## 6. Resetting settings

| To reset | Do this |
|---|---|
| **Everything** (password, NICs, proxy, listeners, captures) | Reboot |
| One NIC | Run Network configuration; choose a new setting for it and **Leave as it is** for the others |
| A NIC back to DHCP | Choose **Use DHCP** for it |
| Remove a VLAN or proxy | Configure the NIC again with that field blank |
| Listeners | **Test listeners > Stop a listener > Stop every listener** |
| Root password | Network configuration, answer **Yes** to change it |

Running Network configuration again offers your previous answers.

---

## 7. Working in a VRF and over SSH

SSH logins start **outside** any VRF, where outgoing tests fail.
Enter one first:

```sh
vrf-shell vrf-eth0               # enter; "eth0" also works
ping 192.168.10.1                # uses eth0's routes and DNS
exit                             # leave, then enter another if you like

vrf-run vrf-eth1 ping 10.0.0.1   # or run a single command
```

The prompt shows where you are: `root@nettest [vrf-eth0]:~#`. On entering you see
that VRF's settings, proxy advice and the active listeners.

### 7.1 Tester commands

| Command | Does |
|---|---|
| `help` | Current settings, proxy advice, listeners |
| `nettest-menu` | The console menu (outside a VRF) |
| `netconfig` | Network configuration (outside a VRF) |
| `ssh-enable` | Password and SSH (outside a VRF) |
| `nettest-status [eth0]` | Interface status |
| `nettest-test <host> <port>...` | SUCCESS or FAILED per port (inside a VRF) |
| `nettest-listen` | Listeners (menu, `start`, `stop`, `list`) |
| `nettest-health` | Health check of every VRF |
| `vrf-shell <vrf>` / `vrf-run <vrf> <cmd>` | Enter a VRF / run one command in it |

### 7.2 Standard tools

These behave as they normally do. Some are BusyBox versions with fewer options.

| Purpose | Tools and examples |
|---|---|
| Reachability | `ping 10.0.0.1`, `arping -I eth0 10.0.0.1` |
| MTU | `ping -M do -s 1472 <ip>` (1500 MTU), `-s 8972` (9000 MTU) |
| Path | `traceroute -n <ip>`, `mtr -rw <ip>`, `tracepath <ip>` |
| DNS | `dig name`, `dig @<server> name`, `nslookup`, `host` |
| TCP/UDP | `nc`, `telnet <ip> <port>`, `socat` |
| Web and TLS | `curl -v https://host`, `openssl s_client -connect host:443 -servername host </dev/null`, `wget` |
| Throughput | `iperf3` |
| Packets and links | `tcpdump -ni eth0`, `ethtool eth0`, `ip addr`, `netstat -lntu`, `ss` |
| Remote and files | `ssh`, `scp`, `tftp`, `vi` |

With a VLAN, the interface is `eth0.102`, not `eth0`.

Packet captures: save them in `/var/capture` (256 MB, held in memory) and copy
them off.

```sh
tcpdump -ni eth0 -w /var/capture/eth0.pcap                  # on the tester
scp -O root@<tester-ip>:/var/capture/eth0.pcap .            # on your workstation
```

---

## 8. Listeners and testing

A listener is a small server on one NIC that you connect to.

### 8.1 Which type?

| Type | Use it when | Replies |
|---|---|---|
| **TCP** | Checking that a port is open through routers and firewalls | One line. Also answers `http://`. |
| **HTTPS** | The real client speaks TLS, or a firewall or load balancer expects a TLS handshake | TLS with a self-signed certificate, then one line |
| **UDP** | The service uses UDP (DNS, syslog and so on) | One line per packet |
| **iperf3** | Measuring speed, loss and jitter | `iperf3` results |

The reply names the listener you reached:

```
nettest listener vrf-eth1 https port 6443 - SUCCESS
```

A listener tests the **network path only**. It does not act like the real service,
so `kubectl` or `docker login` against it will fail.

### 8.2 Start and stop

**Menu:** **Test listeners > Start listeners**, pick the VRF, then enter ports
for any of the types. Separate ports with spaces or commas.

```
TCP (plain)    80 22623
HTTPS (TLS)    443 6443
UDP            514
iperf3         5201
```

**Command line:** one type at a time.

```sh
nettest-listen start vrf-eth1 tcp 80 8080
nettest-listen start vrf-eth1 https 443 6443
nettest-listen start vrf-eth1 udp 514
nettest-listen start vrf-eth1 iperf3 5201
nettest-listen list
nettest-listen stop vrf-eth1 tcp 80
```

- TCP, HTTPS and iperf3 cannot share a port number on the same VRF.
- Different VRFs can use the same port.
- Port 22 is taken by SSH while it runs.
- Listeners run until you stop them or reboot. They accept anyone who can reach them.

### 8.3 Example: test from one VRF to another

`eth0` is `192.168.103.147/23` on VLAN 102; `eth1` is `192.168.10.59/24`. They
are different subnets, so the traffic goes through your router, and any firewall
there.

**1. Listen on eth1:**

```sh
nettest-listen start vrf-eth1 tcp 80
nettest-listen start vrf-eth1 https 443 6443
```

**2. Test from eth0:**

```sh
vrf-shell vrf-eth0
nettest-test 192.168.10.59 80 443 6443 801
```

```
SUCCESS  192.168.10.59:80    TCP connected (no TLS)
         reply: nettest listener vrf-eth1 tcp port 80 - SUCCESS
SUCCESS  192.168.10.59:443   TCP connected, TLS OK, HTTP 200
         reply: nettest listener vrf-eth1 https port 443 - SUCCESS
SUCCESS  192.168.10.59:6443  TCP connected, TLS OK, HTTP 200
         reply: nettest listener vrf-eth1 https port 6443 - SUCCESS
FAILED   192.168.10.59:801   refused: host reached, nothing listening (or a firewall rejects it)
3 succeeded, 1 failed
```

**The same with standard tools:**

```sh
curl http://192.168.10.59              # plain TCP listener
curl -k https://192.168.10.59:6443     # -k: accept the self-signed certificate
nc -w 3 192.168.10.59 80               # prints nothing if it fails
```

### 8.4 UDP

```sh
nettest-test udp 192.168.10.59 514
echo hi | nc -u -w 2 192.168.10.59 514
```

UDP has no handshake, so only a reply proves anything. Against a real service, no
reply may just mean it ignored the test packet. For DNS, use `dig`.

### 8.5 Speed with iperf3

Start the `iperf3` listener on the far end, then from the near end:

```sh
iperf3 -c 192.168.10.59              # sending
iperf3 -c 192.168.10.59 -R           # receiving
iperf3 -c 192.168.10.59 -P 4         # four parallel streams
iperf3 -c 192.168.10.59 -u -b 100M   # UDP: loss and jitter
```

- For realistic numbers, use two tester VMs on different hosts. With one VM, its
  CPU does both jobs.
- One `iperf3` listener serves one test at a time.
- UDP tests need both TCP and UDP on that port allowed by firewalls.

### 8.6 From or to other machines

From your workstation to a listener:

```sh
curl -k https://<tester-ip>:6443
nc -vz <tester-ip> 80
```

From the tester to real servers (inside a VRF):

```sh
nettest-test vcenter.example.com 443
nettest-test registry.example.com 443 5000
```

`nettest-test` does not check certificates. To check one, use `curl -v` without
`-k`.

### 8.7 Reading a result

| `nettest-test` says | Likely cause |
|---|---|
| refused | You reached the host, but nothing listens, or a firewall rejects |
| no answer | A firewall drops the traffic, or the host is down |
| no route to host | Host down, or rejected on the way |
| network unreachable | This VRF has no route: check the gateway |
| name not found in DNS | DNS server or name is wrong |

---

## 9. Simulating VKS and Supervisor networks

Before enabling a vSphere Supervisor or deploying VKS clusters, a tester can
stand where their nodes will be. It checks **networking**, not the products
themselves.

**Example layout.** Adjust it to your design.

| NIC | Connect to | Plays the part of |
|---|---|---|
| `eth0` | Management network | Supervisor management interfaces |
| `eth1` | Workload network | Cluster nodes |
| `eth2` | Front-end / VIP network | Load balancer addresses and clients |

**Checks**

1. Give each NIC the address range, gateway, VLAN, MTU, DNS, NTP and proxy that
   the real component will use.
2. Run the health check on all three.
3. From the management and workload VRFs, test the real services that already
   exist: vCenter, DNS, NTP, registry, proxy.
4. For components not yet deployed, start listeners where they will live and test
   from the networks that must reach them.

```sh
# eth2 stands in for a Kubernetes API address
nettest-listen start vrf-eth2 https 443 6443

# Can cluster nodes reach it?
vrf-run vrf-eth1 nettest-test <eth2-ip> 443 6443

# Can the nodes reach vCenter and the registry?
vrf-run vrf-eth1 nettest-test vcenter.example.com 443
vrf-run vrf-eth1 nettest-test registry.example.com 443

# Does the path carry your MTU?
vrf-run vrf-eth1 ping -M do -s 1472 <gateway-ip>
```

Ports such as 443 (HTTPS), 6443 (Kubernetes API) and 5000 (some registries) are
common starting points. Take the actual list, with source and destination, from
Broadcom's documentation for your version (<https://ports.broadcom.com>).

Not covered: the Kubernetes API itself, load balancer behaviour, certificates,
and NSX overlay transport between hosts.

---

## 10. Health check

Menu > **Health check**, or `nettest-health`. For every VRF it tests:

- link and IPv4 address
- ping to the gateway, including a full-size packet that may not be fragmented
- each DNS server and NTP server
- the targets you list

The report is saved in `/root/nettest-health.txt`.

Targets are set in **Edit health check targets** (`/etc/nettest/targets`).
Put comments on their own lines:

```
# name looked up on each DNS server
dnsname example.com
# TCP test, always direct
tcp example.com 443
# HTTPS with certificate check; uses the proxy
https https://example.com
# a test for one VRF only
tcp 10.0.0.5 6443 vrf-eth1
# proxy for NICs with none of their own
proxy http://proxy.example.com:3128
```

The default targets are on the internet. In an isolated network, replace them
with internal ones. Edits are lost at reboot.

---

## 11. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| VM tries network boot or finds no OS | Firmware must be EFI, Secure Boot off, CD connected at power on |
| NIC has no address | Check the port group, VLAN ID and DHCP server |
| Tagged VLAN gets nothing | Port group must be 4095 or trunk, and the switch must carry the VLAN |
| Every test fails from the shell | You are outside a VRF: use `vrf-shell` |
| `curl`: `wrong version number` | You used `https://` against a plain TCP listener. Use an HTTPS listener or `http://`. |
| `curl`: certificate error | Expected with an HTTPS listener: add `-k` |
| `netconfig cannot run inside a VRF` | Type `exit` first |
| Full-size ping fails, small ping works | MTU is too small somewhere on the path |
| SSH warns that the host key changed | Normal after a reboot: `ssh-keygen -R <tester-ip>` |
| `scp` fails | Add `-O` |
