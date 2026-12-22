Creating and Setting Up an Ubuntu Server VM in VMware ESXi

1. Overview
The screenshots show the final review step of the "New virtual machine" wizard in the VMware ESXi Host Client (https://192.168.1.115/ui/#/host/vms, host: faizesx7) followed by the Ubuntu Server profile configuration screen during OS installation.

2. Virtual Machine Configuration (ESXi Wizard Summary)
- Virtual Machine Name: furkaansubuntulab
- Host Datastore: datastore1
- Guest OS: Ubuntu Linux (64-bit)
- Hardware Compatibility: ESXi 7.0 U2 virtual machine (supports modern virtual hardware features for ESXi 7.0 Update 2)
- Compute (vCPUs & Memory): 3 vCPUs and 9 GB RAM (sufficient for lab workloads, containers, or services; note that 3 vCPUs is an odd count, which is fine for general testing, though multiples of 2 are often used for NUMA alignment in production)
- Networking: 1 network adapter connected to "VM Network" using the VMXNET 3 paravirtualized driver (recommended for VMware guests for higher throughput and lower CPU overhead than E1000)
- Storage Controllers: IDE controller 0 (IDE 0), IDE controller 1 (IDE 1), SCSI controller 0 (LSI Logic Parallel), and SATA controller 0 (New SATA controller)
- Hard Disk 1:
  - Capacity: 99 GB
  - Location: [datastore1] furkaansubuntulab/
  - Mode: Dependent (changes are written immediately to the disk and included in snapshots)
  - Provisioning: Thin provisioned (allocates storage dynamically as data is written, saving space on datastore1)
  - Controller: SCSI controller 0 : 0
- Installation Media (CD/DVD drive 1):
  - Backing ISO: [datastore1] ISO/ubuntu-24.04.3-live-server-amd64.iso
  - Connected: Yes (boots/mounts the Ubuntu 24.04.3 LTS Server installer)
- USB Controller 1: USB 2.0

3. Step-by-Step Creation & Setup Flow
- Review & Finish VM Creation: Verify the settings on Step 5 ("Ready to complete") and click Finish to register furkaansubuntulab on datastore1.
- Power On & Boot ISO: Start the VM. Because CD/DVD drive 1 is connected to ubuntu-24.04.3-live-server-amd64.iso, it boots into the Ubuntu Server installer.
- Installer Base Steps: Select language/keyboard, network/storage layout (using the 99 GB thin-provisioned virtual disk), and proceed to account setup.
- Profile Configuration (Screenshot 3):
  - Your name: furkaansubuntulab (display/full name)
  - Your server's name: furkaanslab (hostname used on the network)
  - Pick a username: furkaansubuntu (login account)
  - Choose / Confirm password: Set a strong password (required for interactive login and sudo)
- Complete Installation & Post-Setup: Finish the installation, reboot, and disconnect/unmount the ISO if desired. Afterward, verify network connectivity (IP/DNS), enable/check SSH if needed, install open-vm-tools (if not already included), and run system updates.

![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)