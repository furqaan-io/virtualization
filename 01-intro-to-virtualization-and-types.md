VIRTUALISATION
Engineering Mastery Guide
From beginner fundamentals to practical infrastructure engineering
Learning objective
Understand how virtualised infrastructure works, build and inspect virtual machines, troubleshoot
resource and networking problems, and reason about how virtualisation supports real business
systems.
A practical, Windows-first learning guide for an aspiring Forward Deployed AI Engineer
This guide is designed to be used at a computer. Read a concept, perform the lab, record what happened, and
explain the result in your own words.
Contents
• 1. What virtualisation is
• 2. Physical machines versus virtual machines
• 3. Why virtualisation evolved
• 4. Benefits, limitations and engineering trade-offs
• 5. Hypervisors: Type 1 and Type 2
• 6. Virtualisation platforms and management tools
• 7. CPU, memory, storage and performance
• 8. Practical lab: create an Ubuntu virtual machine on Windows
• 9. Networking, storage, snapshots and backups
• 10. Production use cases and FDE thinking
• 11. Automation and ecosystem connections
• 12. Troubleshooting, security and operations
• 13. Portfolio projects and certifications
• 14. Fourteen-day learning plan
• 15. Engineering assignments and assessment
1. What virtualisation is
Virtualisation is a way to create a software-based version of a computing resource. Instead of dedicating one
physical computer to one operating system or workload, software allows a physical machine to host multiple isolated
virtual machines.
A virtual machine (VM) behaves like a computer: it has virtual CPU cores, memory, storage and network interfaces.
It runs an operating system and applications, but its resources are provided by a physical host.
A host is the physical computer. A guest is the operating system running inside a VM. The hypervisor is the
software layer that creates and manages VMs and allocates access to the host's hardware.
Relatable example: imagine a large office building divided into separate rented offices. The building is the physical
server; each office is a VM; the building's infrastructure and allocation rules are managed by the hypervisor. Each
tenant has a separate workspace, but all share the building.
Important: a VM is not simply a folder or an application window. It runs its own operating system and has virtual
hardware presented to it.
2. Physical machines versus virtual machines
Dimension
Physical machine
Hardware
Operating system
Uses physical components directly or through its OS
Installed on the machine
Virtual machine
Uses virtual hardware provided by a hypervisor
Installed inside the VM
Isolation
Provisioning
Separate physical system boundary
May require purchasing and preparing hardware
Logical isolation; depends on hypervisor and configuration
Can often be created from a template or image

Dimension Physical machine Virtual machine
Failure impact Hardware failure can stop the machine Host failure can affect multiple VMs
Resource ceiling Bound by installed hardware Bound by host capacity and configured allocation
Virtualisation improves flexibility and utilisation, but it does not create extra physical CPU, RAM or storage. Multiple
VMs still compete for the host's finite resources.
3. Why virtualisation evolved
Historically, organisations often ran one major workload on one physical server. Many servers were underused, yet
still consumed space, electricity, cooling and maintenance effort. Virtualisation made it possible to consolidate
workloads while keeping them logically separated.
• Server consolidation: move several lightly used workloads onto fewer physical servers.
• Faster provisioning: create a VM from a template rather than waiting for new hardware.
• Isolation: separate applications and environments to reduce unwanted interference.
• Portability: move or restore VM workloads more easily when compatible infrastructure is available.
• Testing: create disposable environments for experiments, software testing and training.
Virtualisation did not eliminate physical infrastructure. It changed how efficiently that infrastructure can be allocated
and managed.
4. Benefits, limitations and engineering trade-offs
Benefits Limitations / risks
Higher hardware utilisation Too many VMs can exhaust host resources
Rapid environment creation VM images and templates need patching and governance
Workload isolation A hypervisor vulnerability or poor configuration can weaken isolation
Simpler backup and recovery workflows Snapshots are not a substitute for independent backups
Flexible testing and migration Compatibility and licensing can constrain migration
Centralised management Management platforms become important security and availability dependencies
Engineering principle: every abstraction introduces a management layer. That layer provides flexibility, but also
creates configuration, performance, security and operational responsibilities.
5. Hypervisors: Type 1 and Type 2
A hypervisor is the component that runs and manages virtual machines. The two common categories describe
where the hypervisor sits in relation to the host operating system.
Type How it works
Type 1 (bare-metal) Runs directly on the physical server hardware, without a general-purpose host OS sitting underneath in the usual desktop sense.
Type 2 (hosted) Runs as an application on an existing host operating system.
Type 1 is common in data centres because it is designed for server virtualisation and central management. Type 2 is
convenient for desktop learning, development and testing.
Do not memorise only the labels. Be able to explain the architectural difference, the operational consequences,
and why an organisation might choose one approach over another.
6. Virtualisation platforms and management tools
Platform / tool
What it is useful for
Oracle VirtualBox
VMware ESXi
Desktop Type 2 virtualisation; suitable for beginner labs on Windows, macOS and Linux.
Server hypervisor used to host VMs on physical servers.
VMware vCenter
Microsoft Hyper-V
Centralised management for supported VMware vSphere environments.
Microsoft's hypervisor technology for Windows and Windows Server environments.
Windows Admin Center
System Center Virtual Machine Manager
Browser-based management interface for supported Windows infrastructure.
Enterprise management of virtualised infrastructure in supported Microsoft environments.
Proxmox VE
KVM
Open-source platform for managing KVM virtual machines and Linux containers.
Linux kernel virtualisation technology.
QEMU
OpenShift Virtualization
Machine emulator and virtualiser often used with KVM.
Runs and manages VMs within the OpenShift/Kubernetes ecosystem.
A platform, a hypervisor and a management interface are not necessarily the same thing. For example, a
management console can coordinate hosts and VMs without itself being the hypervisor.
7. CPU, memory, storage and performance
CPU allocation
A virtual CPU (vCPU) is a virtual processor presented to a VM. The hypervisor schedules VM work onto the host's
physical CPU resources. Assigning more vCPUs than the host can comfortably serve can create contention and
latency.
Memory allocation
A VM's configured RAM is not new physical RAM. If the total demand from VMs and the host exceeds available
memory, the system may use techniques such as memory reclamation or swapping. Severe memory pressure can
make workloads slow or unstable.
Storage
A VM usually stores its virtual disk as one or more files or storage volumes. The guest OS sees a disk, while the host
or storage platform manages the underlying data.
Performance questions an engineer should ask
• What is the host's actual CPU, memory and storage capacity?
• How much is allocated to each VM, and how much is actually being used?
• Are workloads CPU-bound, memory-bound, storage-latency-bound or network-bound?

• Are there noisy neighbours—other workloads competing for the same resources?
• What happens during a traffic spike, backup window or host failure?
AI workloads can be especially demanding. Model inference may need substantial RAM or GPU memory, while
model training can require high-throughput accelerators and storage. Virtualisation can help isolate and manage
workloads, but it cannot overcome a genuine hardware capacity shortage by itself.
8. Practical lab: create an Ubuntu VM on Windows
Goal: create a Linux VM, boot it, inspect its virtual hardware and run basic diagnostic commands. Use a machine you
own or have permission to administer.
Before you begin
• Check that your computer has enough free disk space and RAM.
• Check whether hardware virtualisation is enabled in BIOS/UEFI and supported by your system.
• Download VirtualBox from its official website and an Ubuntu Desktop ISO from Ubuntu's official website.
• Do not download installers or operating-system images from unofficial mirror sites.
Build the VM
• Install VirtualBox on Windows.
• Open VirtualBox and choose New to create a virtual machine.
• Give it a clear name such as Ubuntu-Lab.
• Select the Linux / Ubuntu 64-bit operating-system type if prompted.
• Allocate a conservative amount of RAM and CPU based on your host's capacity. Do not allocate nearly all of your
host resources.
• Create a virtual disk. A dynamically allocated disk grows as data is written, up to its configured maximum.
• Attach the downloaded Ubuntu ISO as the virtual optical disk.
• Start the VM and follow the Ubuntu installer. Choose the normal installation options appropriate for your lab.
• After installation, detach the ISO if needed and reboot into the installed VM.
Inspect the guest operating system
whoami
hostname
uname -a
free -h
df -h
lscpu
What these commands tell you:
Command Purpose
whoami
hostname
Shows the current user.
Shows the machine's host name.
uname -a
Displays kernel and system information.
free -h
Shows memory usage in human-readable units.
Page 5
Virtualisation Engineering Mastery Guide
Command Purpose
df -h
Shows mounted filesystems and disk space.
lscpu
Shows CPU architecture and processor information.
Record your observations
• What operating system is running on the physical host?
• What operating system is running inside the VM?
• How much RAM does the guest report?
• How many CPUs does the guest report?
• What is the virtual disk capacity?
• Which resources are shared with the host, and which appear separate to the guest?
Do not stop after the VM boots. The engineering learning comes from comparing the guest's view with the host's
actual hardware and understanding how the hypervisor mediates access.
9. Networking, storage, snapshots and backups
Virtual networking modes
Mode
Basic behaviour
NAT
The VM can usually access external networks through address translation performed by the virtualisation software.
Typical learning use
Simple internet access from a lab VM.
Bridged
The VM appears as another device on the physical network, subject to network policy and configuration.
Testing communication with other LAN devices.
Host-only
Creates a network between the host and selected VMs without normal direct access to the external network.
Isolated host-to-VM labs.
Network mode names and exact behaviour can vary by product. Verify the configuration in the platform you are using.
Virtual disk formats
Format
Common association
VDI
VMDK
VirtualBox
VMware and other compatible tools
VHD / VHDX Microsoft virtual disk ecosystems
QCOW2
QEMU/KVM ecosystems
Snapshot versus backup
A snapshot captures a VM's state at a point in time and can help you roll back a lab change. A backup is a separate
recoverable copy designed to protect data if the original system or storage is lost.
A snapshot may depend on the original virtual disk and storage chain. If the host storage fails, the snapshot may
be lost too. Production systems need tested, independent backups and a documented recovery process.
10. Production use cases and FDE thinking

Use case A: a software startup
A startup needs separate development, testing and staging environments. VMs can provide isolated operating
systems and configurations without buying a separate physical server for every environment. The engineer must still
manage resource limits, access, patching, secrets and backups.
Use case B: SaaS server consolidation
A business runs several low-to-medium utilisation services on separate physical servers. A virtualisation assessment
may show that some workloads can be consolidated. Before recommending consolidation, measure peak demand,
availability requirements, licensing, failure domains and recovery needs.
Use case C: AI inference infrastructure
A company wants to serve an internal AI assistant to employees. The solution may involve an application VM, API
services, databases, monitoring and an inference workload. The FDE must determine whether CPU inference is
sufficient, whether GPU capacity is required, what latency is acceptable, how data is protected and how the service
scales.
Questions an FDE should ask
• What business process is the system supporting?
• How many users and requests are expected, including peak demand?
• What data is processed, and what security or privacy obligations apply?
• What is the acceptable downtime and recovery time?
• What are the measurable success criteria: response time, cost, reliability or user adoption?
• What is the smallest safe pilot that can validate the assumptions?
Do not begin with “Which virtualisation software should we install?” Begin with the business requirement, constraints,
workload characteristics and operational obligations.
11. Automation and ecosystem connections
Virtualisation becomes much more valuable when it is managed consistently and repeatably. The following
technologies connect to different parts of the engineering lifecycle.
Technology Connection to virtualisation
PowerShell
Linux shell
Automate Windows and Hyper-V administration tasks.
Inspect and administer Linux guests and KVM-based hosts.
Python
Git / GitHub
Build scripts, integrate APIs, validate configuration and automate workflows.
Version-control infrastructure scripts, documentation and configuration.
Terraform
Define and provision supported infrastructure declaratively.
Ansible
Configure operating systems and applications across hosts and VMs.
Docker
Kubernetes
Run application containers; containers are not the same as full VMs.
Orchestrate containerised applications; some platforms also integrate VM workloads.
CI/CD
Test and deliver application or infrastructure changes through repeatable pipelines.

Technology Connection to virtualisation
Monitoring
Track resource usage, availability, latency, errors and capacity trends.
A sensible progression is: manually create and inspect one VM; understand its configuration; automate repeatable
tasks; store scripts in Git; then explore infrastructure-as-code and configuration management.
12. Troubleshooting, security and operations
Common symptoms and first checks
Symptom
Possible causes / first checks
VM will not start
VM is slow
Check virtualisation settings, available host resources, disk files, permissions and hypervisor logs.
Check CPU contention, memory pressure, disk latency, host load and guest processes.
No network access
Disk is full
Check virtual network mode, guest IP configuration, DNS, firewall rules and host connectivity.
Check guest filesystem usage, virtual disk maximum size and host free space.
Guest cannot see expected CPU/RAM Check VM hardware configuration and guest OS limits.
Useful Linux diagnostics
top
ps aux
ip addr
ip route
ping <destination>
ss -tulpn
journalctl -p err -b
dmesg | tail
Use these commands deliberately: identify what each one measures, what a normal result looks like, and what
evidence would support a diagnosis. A command output is evidence—not automatically the root cause.
Security and operations checklist
• Patch the host, hypervisor, management plane and guest operating systems.
• Restrict administrative access; use unique accounts and least privilege.
• Protect management interfaces and avoid exposing them directly to the public internet.
• Use network segmentation and firewall rules appropriate to workload sensitivity.
• Protect VM images, snapshots, backups and credentials.
• Monitor host capacity, VM health, logs, storage and network performance.
• Test restore procedures, not just backup-job completion.
• Document ownership, dependencies, maintenance windows and incident escalation.
13. Portfolio projects and certifications
Project 1 — Foundation: documented VM lab

Create an Ubuntu VM on your Windows computer. Document the host specifications, VM settings, installation
process, command outputs, network mode and lessons learned. Include screenshots and a clear README in
GitHub. Do not publish secrets or personal data.
Project 2 — Professional: repeatable VM provisioning
Write a documented, repeatable process or script to create a standard lab VM. Include input validation, sensible
resource defaults, error handling and a teardown procedure. Explain what is automated and what remains manual.
Project 3 — Production-style: small business service
Design a small multi-VM environment for a fictional business: an application server, a database server and a
monitoring component. Define network boundaries, access rules, backup policy, capacity assumptions, recovery
objectives and a deployment runbook. Implement a safe lab version.
Certification direction
• Microsoft Azure Administrator Associate (AZ-104): useful for broader Azure administration, identity, networking,
storage and compute concepts.
• VMware vSphere certification paths: relevant if your target employers use VMware; check current official
certification names and requirements before committing.
• Linux and cloud fundamentals: build strong operating-system, networking and cloud foundations alongside
virtualisation.
Certifications validate structured knowledge; they do not prove that you can design, deploy and operate a business
system. Pair any certification with a demonstrable project and a clear technical write-up.
Open-source contribution paths
Explore Proxmox VE, QEMU, libvirt, OpenStack and related infrastructure projects. Start by reproducing a
documented issue, improving beginner documentation, writing a small test, or fixing a clearly scoped bug. Read each
project's contribution guidelines before opening a pull request.

