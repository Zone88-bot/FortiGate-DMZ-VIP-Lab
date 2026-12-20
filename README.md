# FortiGate DMZ Web Server + VIP (Port Forwarding) Lab

Hands-on lab publishing an internal web server to the outside world **safely** with a FortiGate firewall.
The web server lives in an isolated **DMZ**, is reachable from the "internet" through a **Virtual IP (DNAT + port forwarding)**, and can **not** reach the internal LAN or the internet if it is ever compromised.

Built in **EVE-NG** with **FortiGate VM (FortiOS 7.4.13)** as part of my **Fortinet NSE 4** preparation.
This is **Lab 2** of my NSE 4 lab series. Lab 1 (Small Office Internet Gateway): [FortiGate-Small-Office-Lab](https://github.com/<your-username>/FortiGate-Small-Office-Lab)

---

## 1. Scenario

A small company hosts its website on a Linux (Apache) server. Customers must reach the website from the internet, but:

- The server must **not** sit in the same network as staff PCs.
- If the server is hacked, the attacker must **not** be able to reach the LAN or download tools from the internet.
- The server must still see the **real client IP** for logging and security.
- IT staff on the LAN must be able to manage the server (HTTP, SSH, ping).

## 2. Network Diagram

![Network diagram](screenshots/00-network-diagram.png)

![EVE-NG topology](screenshots/01-eve-ng-topology.png)

| Device | Interface | IP address | Role |
|---|---|---|---|
| FortiGate | port1 (WAN) | 192.168.74.129/24 (DHCP) | Internet side |
| FortiGate | port2 (LAN) | 10.0.1.254/24 | Staff network |
| FortiGate | port3 (DMZ) | 10.0.2.254/24 | **New** — server zone |
| Debian 7 (LAMP) | eth0 | 10.0.2.10/24, GW 10.0.2.254 | Web server in DMZ |
| Windows 7 | e0 | 10.0.1.102 (DHCP) | LAN user / admin PC |
| Host laptop | VMnet8 | 192.168.74.1 | Acts as the **internet user** |

## 3. How the VIP works (DNAT)

![VIP DNAT flow](screenshots/00b-vip-dnat-flow.png)

The laptop only knows the FortiGate WAN address. The VIP translates
`192.168.74.129:8080` → `10.0.2.10:80`. Only the **destination** changes; the source IP (the client) is kept.

**Two rules I applied (common exam and interview points):**

1. **The policy service is HTTP (80), not 8080.** FortiGate performs DNAT *before* the policy lookup (packet flow: DNAT → routing → policy), so the policy sees the mapped port.
2. **NAT is disabled on the inbound VIP policy**, so the server logs the real client IP. The server uses the FortiGate as its default gateway, so replies return through the firewall.

Port **8080** is used externally because the WAN interface already uses 80/443 for administrative access.

## 4. Configuration

### 4.1 DMZ interface (port3)

![Interfaces](screenshots/02-interfaces-dmz.png)

Role **DMZ**, static IP **10.0.2.254/24**, administrative access **PING only** — no HTTPS/SSH management from the DMZ.

### 4.2 Address object and VIP

![Address objects](screenshots/03-address-objects.png)

![Virtual IP](screenshots/04-vip.png)

### 4.3 Firewall policies

![Firewall policies](screenshots/05-firewall-policies.png)

| ID | Name | From → To | Source → Destination | Service | NAT |
|---|---|---|---|---|---|
| 1 | LAN-to-Internet | port2 → port1 | LAN_Subnet → all | HTTP, HTTPS, DNS, ICMP | ON (Lab 1) |
| 2 | WAN-to-DMZ-Web | port1 → port3 | all → **VIP_Web_8080** | **HTTP** | **OFF** |
| 3 | LAN-to-DMZ | port2 → port3 | LAN_Subnet → DMZ_WebServer | HTTP, SSH, PING | OFF |
| — | Implicit deny | everything else | **DMZ → LAN, DMZ → WAN** | — | — |

There is intentionally **no policy from the DMZ**, so the implicit deny isolates the server.

### 4.4 CLI

```
config system interface
    edit "port3"
        set alias "DMZ"
        set role dmz
        set mode static
        set ip 10.0.2.254 255.255.255.0
        set allowaccess ping
    next
end
config firewall address
    edit "DMZ_WebServer"
        set subnet 10.0.2.10 255.255.255.255
    next
end
config firewall vip
    edit "VIP_Web_8080"
        set extip 192.168.74.129
        set extintf "port1"
        set portforward enable
        set mappedip "10.0.2.10"
        set extport 8080
        set mappedport 80
    next
end
config firewall policy
    edit 2
        set name "WAN-to-DMZ-Web"
        set srcintf "port1"
        set dstintf "port3"
        set srcaddr "all"
        set dstaddr "VIP_Web_8080"
        set action accept
        set schedule "always"
        set service "HTTP"
        set logtraffic all
    next
    edit 3
        set name "LAN-to-DMZ"
        set srcintf "port2"
        set dstintf "port3"
        set srcaddr "LAN_Subnet"
        set dstaddr "DMZ_WebServer"
        set action accept
        set schedule "always"
        set service "HTTP" "SSH" "PING"
        set logtraffic all
    next
end
```

## 5. Testing

| # | From | Test | Result |
|---|---|---|---|
| 1 | Laptop (internet) | Browser `http://192.168.74.129:8080` | ✅ Web page loads |
| 2 | Laptop (internet) | `curl -I http://192.168.74.129:8080` | ✅ `HTTP/1.1 200 OK`, Apache/2.2.22 (Debian) |
| 3 | Win7 (LAN) | `ping 10.0.2.10` | ✅ Replies |
| 4 | Debian (DMZ) | `ping 10.0.2.254` | ✅ Gateway reachable |
| 5 | Debian (DMZ) | `ping 8.8.8.8` | ❌ Blocked — DMZ cannot reach the internet |
| 6 | Debian (DMZ) | `ping 10.0.1.102` | ❌ Blocked — DMZ cannot reach the LAN |

![Laptop browser through VIP](screenshots/06-laptop-browser-vip.png)

![curl HTTP 200](screenshots/07-curl-http-200.png)

![Win7 ping to DMZ](screenshots/08-win7-ping-dmz.png)

![DMZ isolation](screenshots/09-dmz-isolation.png)

## 6. Verification (proving the DNAT)

### Packet sniffer — both sides of the translation
`diagnose sniffer packet any 'tcp port 8080 or tcp port 80' 4 10 l`

The same connection enters **port1** to `192.168.74.129:8080` and leaves **port3** to `10.0.2.10:80`. The source `192.168.74.1` is unchanged (no SNAT), and the server answers with SYN-ACK.

![Sniffer DNAT](screenshots/10-sniffer-dnat.png)

### Debug flow — DNAT and policy decision
Shows `DNAT 192.168.74.129:8080->10.0.2.10:80` and `Allowed by Policy-2`.

![Debug flow](screenshots/11-debug-flow-dnat.png)

### Session table
`act=dnat 192.168.74.1:53635->192.168.74.129:8080(10.0.2.10:80)` on the original direction, the automatic reverse translation on the reply direction, and `policy_id=2`.

![Session DNAT](screenshots/12-session-dnat.png)

### Forward traffic log
Inbound HTTP sessions from `192.168.74.1` accepted by **WAN-to-DMZ-Web (2)**.

![Forward traffic log](screenshots/13-forward-traffic-log.png)

## 7. Problems I Solved

### Problem 1 — LAN could not reach the DMZ server ("policy 0")

**Symptom:** `ping 10.0.2.10` from Win7 timed out.
**Finding:** `diagnose debug flow` showed the route via port3 was found, but `Denied by forward policy check (policy 0)` — no policy matched, so traffic hit the implicit deny.
**Root cause:** The address object had been created as `DMZ_Webserver` (different spelling, wrong IP 10.0.2.12). When creating Policy 3 in the CLI, `set dstaddr "DMZ_WebServer"` failed with `entry not found in datasource`, so the policy was never completed.
**Fix:** Created the correct `DMZ_WebServer` object (10.0.2.10/32) and re-created Policy 3. Debug flow then showed `Allowed by Policy-3`.

*(Reproduced for the screenshots by temporarily disabling Policy 3.)*

![Debug flow policy 0](screenshots/14-ts1-debug-policy0.png)

![Win7 timeout](screenshots/15-ts1-win7-timeout.png)

![Policy re-enabled](screenshots/16-ts1-policy-enabled.png)

### Problem 2 — Website unreachable through the VIP (wrong mapped IP)

**Symptom:** The laptop browser timed out on `http://192.168.74.129:8080`.
**Finding:** The sniffer showed SYNs arriving on port1, but on port3 the FortiGate only sent `arp who-has 10.0.2.12` with no answer — the VIP was forwarding to a host that does not exist.
**Root cause:** Typo in the VIP: `mappedip "10.0.2.12"` instead of `10.0.2.10`.
**Fix:** `set mappedip "10.0.2.10"`. The page loaded immediately.

**Lesson:** the VIP mapped IP, the address object and the server's real IP must all match.

![VIP wrong IP](screenshots/17-ts2-vip-wrong-ip.png)

![Browser timeout](screenshots/18-ts2-browser-timeout.png)

![Sniffer ARP for wrong IP](screenshots/19-ts2-sniffer-arp.png)

![VIP fixed](screenshots/20-ts2-vip-fixed.png)

## 8. Troubleshooting Method

1. Does the packet arrive? → sniffer on the WAN interface
2. Is DNAT applied, and which policy decides? → `diagnose debug flow`
3. Does the packet leave towards the server? → sniffer on the DMZ interface
4. Does the server answer? → SYN-ACK in the sniffer; server gateway and service status
5. Confirm with the session table and the forward traffic log

## 9. Security Notes

- The DMZ interface allows **ping only** — no management access from the server zone.
- **No DMZ → LAN** and **no DMZ → internet** policies (implicit deny).
- The inbound policy allows **HTTP only**, not "ALL".
- Inbound NAT disabled so logs keep the real client IP.
- In production I would also: use a dedicated public IP for the VIP, publish **HTTPS** with a valid certificate, add an **IPS** profile on the inbound policy, and remove HTTP administrative access from the WAN interface.
- Configuration backups (`.conf`) are not published because they contain password hashes and the device serial number.

## 10. Skills Demonstrated

FortiGate DMZ design · Virtual IP / DNAT · Port forwarding · Firewall policy design · Least privilege / network segmentation · Implicit deny · Packet sniffer · Debug flow · Session table analysis · Linux static IP & Apache · EVE-NG

## 11. Environment

- EVE-NG Community on VMware Workstation
- FortiGate VM64-KVM, FortiOS v7.4.13 (permanent trial license)
- Debian 7 with Apache 2.2.22 (LAMP)
- Windows 7 client, VPCS
- Windows 11 host laptop as the external client
