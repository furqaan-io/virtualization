1. Download Oracle VirtualBox
   - Option used: Windows hosts package from virtualbox.org/wiki/Downloads (VirtualBox-7.2.24-175303-Win.exe).
   - What and why: Downloads the Windows installer for VirtualBox so you can create and manage virtual machines locally.

2. Create a new virtual machine and attach the Ubuntu ISO
   - Option used: New Virtual Machine wizard -> ISO image selection (ubuntu-26.04.1-desktop-amd64.iso).
   - What and why: Supplies the bootable Ubuntu installation image so VirtualBox can install the operating system.

3. Configure unattended guest OS installation
   - Option used: Set up unattended guest OS installation -> User Name: vboxuser, Password: HELLO@123, Host Name: vboxuser, Domain Name: myguest.virtualbox.org, Install Guest Additions: unchecked (C:\Program Files\Oracle\VirtualBox\VBoxGuestAdditions.iso).
   - What and why: Automates initial account creation and host naming during setup instead of entering them manually inside the installer.

4. Allocate virtual hardware
   - Option used: Specify virtual hardware -> Base Memory: 8131 MB (out of 16384 MB), Number of CPUs: 1, Use EFI: unchecked.
   - What and why: Assigns memory and processor resources to the VM while keeping roughly half of the host RAM free for Windows.

5. Create the virtual hard disk
   - Option used: Specify virtual hard disk -> Create a New Virtual Hard Disk, VDI (VirtualBox Disk Image), path C:\Users\user\VirtualBox VMs\vboxuser\vboxuser.vdi, Disk Size: 44.02 GB, Pre-allocate Full Size: unchecked, Split Disk Into 2 GB Parts: unchecked.
   - What and why: Creates dynamically growing storage for Ubuntu, packages, and files without reserving the full capacity upfront.

6. Check initial network connectivity and IP address inside Ubuntu
   - Command: ip a
   - What and why: Confirms interface enp0s3 is UP and has received a default NAT/DHCP IPv4 address (10.0.2.15/24) before installing software.

7. Install the OpenSSH server
   - Command: sudo apt install openssh-server
   - Option used: y (confirm installation prompt).
   - What and why: Installs sshd and SFTP components so you can connect to the VM remotely and transfer files.

8. Enable and start the SSH service
   - Command: sudo systemctl enable --now ssh
   - What and why: Starts ssh.service immediately and enables it to launch automatically on future reboots.

9. Verify firewall state and SSH service health
   - Commands:
     sudo ufw status
     sudo systemctl status ssh
   - What and why: Confirms UFW is inactive (not blocking traffic) and ssh.service is active (running) and listening on port 22.

10. Reconfigure VM networking to Bridged Adapter
    - Option used: vboxuser - Settings -> Network -> Adapter 1 -> Enable Network Adapter (checked), Attached to: Bridged Adapter, Name: MediaTek MT7921 Wi-Fi 6 802.11ax PCIe Adapter, Adapter Type: Intel PRO/1000 MT Desktop (82540EM), Promiscuous Mode: Deny, Virtual Cable Connected (checked), OK.
    - What and why: Places the VM directly on the local network (192.168.1.x) so the Windows host can reach it over SSH without NAT port forwarding.

11. Connect to the Ubuntu VM from Windows via SSH
    - Command: ssh vboxuser@192.168.1.6
    - Options/prompts used: yes (accept ED25519 host key fingerprint), then entered password for vboxuser; verified session with whoami.
    - What and why: Establishes an authenticated remote terminal session from the Windows host to the Ubuntu VM.

12. Copy screenshots from the Ubuntu VM to Windows using SCP
    - Command: scp vboxuser@192.168.1.6:/home/vboxuser/Pictures/Screenshots/*.png C:\Users\user\Downloads\
    - Notes on retries: Earlier attempts failed due to a stray backtick, missing wildcard/typo (.png instead of *.png), and a relative path without a leading slash (home/...); using the full path /home/vboxuser/Pictures/Screenshots/*.png transferred the PNG files.
    - What and why: Downloads captured screenshots from the guest VM into the Windows Downloads folder.

13. Monitor runtime telemetry in VirtualBox Manager
    - Option used: Resource Use tab for running VM vboxuser.
    - What and why: Checks CPU load, network transfer totals (~515.16 MB downloaded), and disk I/O from the host (RAM Usage remains unavailable until Guest Additions is installed).

Notes:
- 1 CPU is minimal for Ubuntu Desktop; increase to 2-4 CPUs while the VM is powered off if it feels slow.
- Install Guest Additions inside the VM if you want RAM Usage metrics in Resource Use.
 
 HERE IS THE VISUAL DEMONSTRATION AVAILABLE IN SCREENSHOTS 
 ![alt text](<Screenshot 2026-12-25 045527.png>)

 ![alt text](<Screenshot 2026-12-24 014819.png>)

  ![alt text](<Screenshot 2026-12-25 025839.png>)

   ![alt text](<Screenshot 2026-12-25 030104.png>)

   ![alt text](<Screenshot 2026-12-25 035902.png>)

    ![alt text](<Screenshot 2026-12-25 035912.png>)

 ![alt text](<Screenshot From 2026-12-24 23-34-38.png>)

 ![alt text](<Screenshot From 2026-12-24 23-28-11.png>)

 ![alt text](<Screenshot From 2026-12-24 23-31-31.png>)

 ![alt text](<Screenshot From 2026-12-24 23-32-18.png>)

 ![alt text](<WhatsApp Image 2026-12-25 at 05.14.41.jpeg>)

 ![alt text](<Screenshot From 2026-12-24 23-41-38.png>)

![alt text](<Screenshot 2026-12-25 054411.png>)

AS THE FEW SCREENSHOTS USUALLY OF LINUX COMMANDS IN COLORFUL BACKGROUND , THE COMMANDS LIKE ip a , ssh commands , firewal commands update and install of packages commands  WERE TAKEN IN VM, SO THEY WERE STORED IN VMS DRIVE , SO TO DOWNLOAD THOSE SCREENSHOTS FROM VM DRIVE TO THE LOCAL MACHINE DRIVE , IS= USED SSH TUNNEL WAY , AS YOU CAN SEE IN BELOW SCREENSHOT THAT THE SCREENSHOTS WERE DIRECTLY INSTALLED BY RUNNING THE COMMAND 

![alt text](<Screenshot 2026-12-25 051343.png>) 