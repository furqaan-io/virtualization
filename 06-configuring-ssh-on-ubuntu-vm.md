# Ubuntu VM (ESXi) OpenSSH Setup & Windows CMD SSH / Tunneling Guide

## Part 1: Install and Enable SSH on the Ubuntu VM (ESXi Console)

### Step 1: Update package lists and install OpenSSH server
Command:
  sudo apt update && sudo apt install openssh-server
What it does:
  Refreshes APT metadata from Ubuntu repositories and installs the `sshd` daemon plus host keys.
Expected result:
  Prompts for your `sudo` password (if not cached), downloads and unpacks `openssh-server` and dependencies, generates SSH host keys, and exits with status `0` without dependency errors.

### Step 2: Enable and start the SSH service immediately
Command:
  sudo systemctl enable --now ssh
What it does:
  Creates the systemd symlink so `ssh` starts automatically on boot (`enable`) and starts it right away (`--now`).
Expected result:
  Usually returns no output (or a `Created symlink...` line on first enable) with exit code `0`.

### Step 3: Check the host firewall (`ufw`) status
Command:
  sudo ufw status
What it does:
  Shows whether Ubuntu’s Uncomplicated Firewall is blocking or allowing incoming traffic (including TCP port `22`).
Expected result:
  - If inactive: `Status: inactive` (no UFW rule is blocking port 22).
  - If active: A rule table; if SSH isn’t listed as `ALLOW`, run `sudo ufw allow OpenSSH` (or `sudo ufw allow 22/tcp`).

### Step 4: Verify the SSH daemon is running
Command:
  sudo systemctl status ssh
What it does:
  Queries systemd for the live state, PID, and recent log lines of the SSH service.
Expected result:
  Shows `Loaded: loaded (...; enabled)` and `Active: active (running)` in green/active state, with `Server listening on 0.0.0.0 port 22` (and `[::] port 22` if IPv6 is enabled). Press `q` to exit the pager.

### Step 5: Find the Ubuntu VM’s IP address
Command:
  ip a
What it does:
  Lists network interfaces and assigned IPv4/IPv6 addresses.
Expected result:
  Look for your active Ethernet interface (commonly `ens33`, `ens160`, or `eth0`) in state `UP`, and note the address on the `inet` line (for example, `inet 192.168.1.50/24` -> IP is `192.168.1.50`). Ignore `127.0.0.1` on `lo`.

ESXi networking sanity check:
  If Windows cannot reach that IP, confirm the VM’s vNIC is on a port group/VLAN reachable from your Windows subnet (and that no upstream firewall or ESXi/NSX rule drops TCP `22`).

## Part 2: Connect & Tunnel from Windows Command Prompt (`cmd.exe`)

### Step 6: Open an interactive SSH session
Command:
  ssh username@192.168.1.50
What it does:
  Initiates an SSH client connection from Windows (`OpenSSH Client`) to `username` at the VM’s IP on port `22`.
Expected result:
  - First connection: Prompts `The authenticity of host '192.168.1.50' can't be established... Are you sure you want to continue connecting (yes/no/[fingerprint])?` Type `yes` to record the host key.
  - Next: Prompts for `username@192.168.1.50's password:`. After authentication, you get the Ubuntu shell prompt (`username@ubuntu:~$`).

### Step 7: Set up SSH tunneling (and keep the session/VM open)
Rule:
  Keep the Ubuntu VM powered on in ESXi, and keep the `cmd.exe` window open for as long as you need the tunnel active.
Commands:
  - Local port forwarding (access a service on the VM, e.g., port `8080`, via `localhost:8080` on Windows):
    ssh -N -L 8080:127.0.0.1:8080 username@192.168.1.50
  - Dynamic SOCKS5 proxy (route browser/app traffic through the VM):
    ssh -N -D 1080 username@192.168.1.50
Expected result:
  After password/key auth, the cursor sits idle with no shell prompt because `-N` tells OpenSSH not to execute a remote command. Closing that `cmd.exe` window, pressing `Ctrl+C`, or suspending/powering off the VM tears down the tunnel. Adding `-o ServerAliveInterval=60` helps prevent idle disconnects.

 ![alt text](<Screenshot 2026-12-23 005904.png>) 
 ![alt text](<Screenshot 2026-12-23 010616.png>) 
 ![alt text](<Screenshot 2026-12-23 010433.png>) 
 ![alt text](<Screenshot 2026-12-23 010555.png>)