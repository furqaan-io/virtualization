# Deep-Dive Incident & Architecture Report: ESXi Lab Over Cloudflare WARP / Zero Trust (Home -> Office)

Date: December 25, 2026
Host / Client: Windows laptop at home (PowerShell, Wi-Fi, Cloudflare One Client)
Office Bare-Metal ESXi Host: VMware ESXi 7.0 U2 (`https://192.168.1.115/ui/`)
Target VM: `craftinlabs` (Ubuntu 24.04.3 LTS, user `raftinlabs99`, `ens160`, VMXNET3, MAC `00:0c:29:1a:5f:1f`, IPv4 `192.168.1.67/24`)

---

## 1. What MY Architecture Actually Is (Why Your Mental Model Matters)

In MY  setup, **Cloudflare WARP / Cloudflare One is the transport/overlay path** connecting your home Windows machine to the office network—it is **not** a Layer-2 Ethernet switch or "bridge adapter" for the VM.

- **At the office (bare metal):** ESXi's `VM Network` port group sits on a vSwitch connected to the office LAN (`192.168.1.0/24`), so `craftinlabs` gets `192.168.1.67/24` directly from the office network.
- **At home (MY  laptop):** I  AM accessing `192.168.1.115` (ESXi UI) over the office lab tunnel/network, while MY home Wi-Fi/router *also* uses a private `192.168.1.x` subnet (`192.168.1.3` showing up as a local unreachable responder).
- **Classic RFC1918 overlap:** Both MY home LAN and the office lab use `192.168.1.0/24`. Routing and ICMP error sources flip depending on which interface/tunnel handles the packet at that exact second.

---

## 2. Exact IP Address Observations (WARP Connected vs. Disconnected)

| State / Context | Observed IP / Responder | What It Means |
| :--- | :--- | :--- |
| **Office VM (`craftinlabs`)** | `192.168.1.67/24` (`ens160`), IPv6 `2401:4900:...` / `fe80::...` | Assigned on the office `192.168.1.0/24` segment via ESXi `VM Network` (VMXNET3). |
| **Office ESXi UI** | `192.168.1.115` | Reachable in Chrome (`https://192.168.1.115/ui/`), confirming your browser path to the office host works. |
| **Prior SSH/Login Source** | `192.168.1.12` | Shown in the VM console login banner (`Last login ... from 192.168.1.12`). |
| **WARP Connected (before disconnect)** | DNS queries & included routes protected | Cloudflare One Client is actively intercepting/routing traffic per profile/split-tunnel rules. |
| **WARP Disconnected (after toggle)** | "Your Internet is not protected." | Tunnel/overlay teardown; OS falls back to direct local routing/DNS. |
| **ICMP Error Source A** | `192.168.1.3` (`Destination host unreachable`) | A local/adjacent `192.168.1.x` gateway/router device has no forwarding/ARP path to `192.168.1.67` on that leg. |
| **ICMP Error Source B** | `162.158.141.233` (`Destination host unreachable`) | A **Cloudflare edge IP** (AS13335) returning an ICMP error—proof that packets hit Cloudflare's WARP/Zero Trust path (during transition, split-tunnel mismatch, or non-excluded route), not a raw LAN bridge. |

---

## 3. Step-by-Step Process Documentation (Bridge-Style VM Network Verification)

1. **Confirm datastore & VM integrity (ESXi Storage Browser):** Verify `craftinlabs.vmx`, `.vmdk`, `.nvram`, and recent power tasks on `datastore1`.
2. **Confirm vNIC attachment (ESXi Edit Settings):** Ensure `Network Adapter 1` is set to `VM Network`, `Connect at power on`, and `VMXNET3`.
3. **Confirm guest addressing (Inside Ubuntu):** Run `ip a` to verify `ens160` is `UP` with `192.168.1.67/24` and MAC `00:0c:29:1a:5f:1f`.
4. **Separate self-tests from path tests:** `ping 192.168.1.67` from inside the VM only proves the guest's own IP stack; cross-site reachability requires testing across the actual tunnel/routing table.
5. **Audit WARP / Zero Trust routing:** Check Cloudflare One Client profile, split-tunnel include/exclude routes, and local subnet exclusions for `192.168.1.0/24`.
6. **Check firewalls in the right OS:** Run `sudo ufw status` inside Ubuntu (Linux), never in Windows PowerShell.

---

## 4. Chronological Breakdown: What You Did, What Happened, Why

1. **07:28 — Datastore & power-task check (`datastore1` / `craftinlabs`)**
   - **What I did:** Opened Datastore browser on `craftinlabs`; checked Recent tasks (`Power-Off VM` / `Power-On VM`).
   - **What happened:** Files were intact and tasks succeeded.
   - **Why it happened:** Confirms storage/VM health before networking checks.

2. **16:13–16:14 — VM NIC edit & `ip a` in Ubuntu**
   - **What I did:** Inspected `Network Adapter 1` (`VM Network`, `VMXNET3`) and ran `ip a`.
   - **What happened:** `ens160` stayed `UP` with `192.168.1.67/24`.
   - **Why it happened:** ESXi's vSwitch connects the VM to the office `192.168.1.0/24` domain.

3. **16:16 — Self-ping inside the VM (`ping 192.168.1.67`)**
   - **What I did:** Ran `ping 192.168.1.67` (~0.03 ms, 0% loss).
   - **What happened:** Instant replies.
   - **Why it happened:** Local loopback/interface handling; doesn't prove reachability from your home Windows box.

4. **16:19 — Cloudflare One Client toggled Connected -> Disconnected**
   - **What I did:** Disconnected WARP.
   - **What happened:** Status changed to Disconnected.
   - **Why it happened:** Testing whether Cloudflare routing/DNS was affecting lab traffic.

5. **16:23 — Re-checked `ip a` and `sudo ufw status` in Ubuntu**
   - **What I did:** Verified IP and UFW (`inactive`).
   - **What happened:** Guest firewall was not blocking ICMP.
   - **Why it happened:** Eliminates Ubuntu host firewall as a drop point.

6. **16:24 — PowerShell `ping 192.168.1.67`, `sudo ufw status`, then another ping**
   - **What I did:** Pinged `192.168.1.67` from Windows, tried Linux `sudo ufw status`, pinged again.
   - **What happened:** First got `Reply from 192.168.1.3`; `sudo` failed (`CommandNotFoundException`); second got `Reply from 162.158.141.233`.
   - **Why it happened:** `sudo` doesn't exist in PowerShell; the ICMP error source shifted between a local `192.168.1.3` responder and Cloudflare's `162.158.141.233` due to subnet overlap (`192.168.1.0/24` at home vs. office) and WARP state/route transitions.

7. **16:25 — Final PowerShell ping**
   - **What I did:** Re-ran `ping 192.168.1.67`.
   - **What happened:** Returned to `Reply from 192.168.1.3: Destination host unreachable.`
   - **Why it happened:** Routing settled back onto a non-bridged/overlapping path that cannot reach the office VM over ICMP.

---

## 5. Actionable Fixes for Home -> Office Lab Access

- **Check Windows routes & adapters:** Run `ipconfig /all`, `route print 192.168.*`, and `tracert -d 192.168.1.67` to see whether `192.168.1.0/24` is captured by WARP/tunnel or local Wi-Fi.
- **Avoid `192.168.1.x` overlap if possible:** If your MY router and office lab both use `192.168.1.0/24`, split-tunneling or L3 routing can blackhole traffic; use a dedicated management jump host/bastion or Zero Trust private network/WARP Connector routing rules.
- **Use the ESXi console / SSH via jump host** when ICMP is blocked or asymmetric across the tunnel.





![alt text](<Screenshot 2026-12-25 161931.png>) 
![alt text](<Screenshot 2026-12-25 161937.png>) 
![alt text](<Screenshot 2026-12-25 162314.png>) 
![alt text](<Screenshot 2026-12-25 162438.png>) 
![alt text](<Screenshot 2026-12-25 162523.png>) 
![alt text](<Screenshot 2026-12-25 072820-2.png>) 
![alt text](<Screenshot 2026-12-25 161314.png>) 
![alt text](<Screenshot 2026-12-25 161441.png>) 
![alt text](<Screenshot 2026-12-25 161702.png>)