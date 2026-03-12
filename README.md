# Network Security Groups (NSGs) and Inspecting Network Protocols

![Azure Network Protocols Banner](https://i.imgur.com/Ua7udoS.png)

This lab demonstrates how to observe and analyze network traffic between Azure Virtual Machines using **Wireshark**, and how to configure **Network Security Group (NSG)** rules to control inbound and outbound traffic.

---

## Environments and Technologies Used

- Microsoft Azure (Virtual Machines, Network Security Groups)
- Remote Desktop Protocol (RDP)
- Wireshark (Network Protocol Analyzer)
- Command Line / PowerShell

## Operating Systems Used

- Windows 10 (21H2)
- Ubuntu Server 20.04 LTS

## Network Protocols Observed

- ICMP (Internet Control Message Protocol)
- SSH (Secure Shell)
- DHCP (Dynamic Host Configuration Protocol)
- DNS (Domain Name System)
- RDP (Remote Desktop Protocol)

---

## Lab Steps

### Step 1: Create the Virtual Machines

In Azure, create two VMs in the same **Resource Group** and **Virtual Network**:

- **VM1:** Windows 10 (used to run Wireshark and observe traffic)
- **VM2:** Ubuntu Server 20.04 (used as the target machine)

Note VM2's **private IP address** — you'll need it throughout this lab.

---

### Step 2: Install Wireshark on VM1

RDP into VM1 (Windows 10) and download **Wireshark** from [wireshark.org](https://www.wireshark.org).

Install with default settings. Open Wireshark, select the **Ethernet** adapter, and start a packet capture.

---

### Step 3: Observe ICMP Traffic

In Wireshark, filter for: `icmp`

Open **PowerShell** on VM1 and ping VM2's private IP:
```
ping <VM2-private-IP>
```

Observe the ICMP Echo Request and Echo Reply packets in Wireshark. Each ping produces a request/reply pair.

Also ping a public website:
```
ping www.google.com
```

Observe that the ICMP traffic now goes to Google's public IP instead.

---

### Step 4: Block ICMP with a Network Security Group Rule

Start a continuous ping from VM1 to VM2:
```
ping -t <VM2-private-IP>
```

In the **Azure Portal**, navigate to VM2's **Network Security Group → Inbound Security Rules**.

Add a new rule:
- **Protocol:** ICMP
- **Action:** Deny
- **Priority:** 200 (lower number = higher priority)

Observe in Wireshark and PowerShell — the ping requests now show **Request Timed Out**. The ICMP packets appear in Wireshark but no replies come back.

Re-enable ICMP by deleting or changing the rule to **Allow**. Ping replies resume.

---

### Step 5: Observe SSH Traffic

In Wireshark, filter for: `ssh`

From VM1's PowerShell, SSH into VM2:
```
ssh labuser@<VM2-private-IP>
```

Type `yes` to accept the key fingerprint, then enter the password.

Observe that every keystroke generates encrypted SSH packets in Wireshark. Try running a few commands (`id`, `uname -a`, `ls`) and watch the traffic appear.

Exit the SSH session:
```
exit
```

---

### Step 6: Observe DHCP Traffic

In Wireshark, filter for: `dhcp`

From VM1's PowerShell, request a new IP address:
```
ipconfig /renew
```

Observe the DHCP traffic in Wireshark — you will see the **Discover, Offer, Request, and Acknowledge** (DORA) process as the machine negotiates an IP with the DHCP server.

---

### Step 7: Observe DNS Traffic

In Wireshark, filter for: `dns`

From PowerShell, use `nslookup` to query DNS:
```
nslookup google.com
nslookup disney.com
```

Observe the DNS query and response packets in Wireshark showing the domain-to-IP resolution process.

---

### Step 8: Observe RDP Traffic

In Wireshark, filter for: `tcp.port == 3389`

Because you are actively connected to VM1 via RDP, there is a constant stream of RDP traffic visible in Wireshark. Unlike SSH (which only sends data on keystrokes), RDP continuously transmits the live desktop — resulting in a non-stop flow of packets.

---

## Key Takeaways

- **Wireshark** allows real-time inspection of network packets by protocol type
- **ICMP** traffic can be blocked at the NSG level, demonstrating firewall rule effectiveness
- **SSH** traffic is encrypted — the contents aren't readable in Wireshark, only the packet metadata
- **DHCP** uses a 4-step process (DORA) to assign IP addresses
- **DNS** resolves human-readable domain names to IP addresses
- **RDP** generates continuous traffic due to live screen streaming, unlike interactive protocols like SSH

---

*Related: [Configuring On-premises Active Directory within Azure VMs](https://github.com/kentryan0/configure-ad)*
