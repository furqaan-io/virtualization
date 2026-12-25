
VM SHUTDOWN COMPARISON REPORT: DIRECT POWER OFF vs. COMMAND SHUTDOWN
Target VM      : craftinlabs (Ubuntu 24.04.3 LTS, Linux 6.8.0-163-generic x86_64)
Host / Hypervisor: taizesx7 - VMware ESXi (https://192.168.1.115/ui/)
Guest User     : raftinlabs99
Date           : 2026-12-25

1. DIRECT POWER OFF (ESXi UI -> Power > Power off)
   - Trigger Method : Hypervisor-level hard cut via ESXi web UI context menu,
                    followed by a confirmation warning dialog.
   - OS Warning     : Explicitly warns that powering off a running VM "may cause
                    data loss in the guest."
   - Guest Behavior : No graceful systemd/service teardown is shown in the
                    console; the OS stops abruptly without flushing open
                    state through normal shutdown targets.
   - Datastore/Files: VM directory on datastore1 (craftinlabs.nvram,
                    craftinlabs.vmdk, craftinlabs.vmsd, craftinlabs.vmx,
                    craftinlabs.vmxf, vmware*.log) remains intact; ESXi Recent
                    Tasks record Power Off VM as completed.
   - Risk Profile   : Higher risk of filesystem inconsistency, unsaved buffer
                    loss, database/service corruption, or unclean guest state.

2. SHUTDOWN BY COMMAND (Guest CLI -> sudo shutdown now)
   - Trigger Method : OS-level command inside the Ubuntu console.
     * Note: An invalid command ("windows shutdown now") was entered first,
       returning "windows: command not found", before "sudo shutdown now"
       prompted for the sudo password.
   - Guest Behavior : Executes a clean, ordered shutdown sequence:
     * Closes sockets (snapd.socket, ssh.socket, syslog.socket, etc.)
     * Stops targets (sysinit.target, cryptsetup.target, swap.target)
     * Deactivates swap (/swap.img)
     * Stops system services (systemd-resolved, systemd-timesyncd,
       systemd-update-utmp, lvm2-monitor, multipathd)
     * Unmounts filesystems (/boot -> unmount.target)
     * Reaches shutdown.target, final.target, finishes
       systemd-poweroff.service, and reaches poweroff.target.
   - Observed State : Prior to the shutdown command, the console showed
     updated runtime metrics compared to the earlier session (e.g., 246
     processes vs. 200 earlier; system info timestamp 01:56:28 AM UTC).
   - Risk Profile   : Low risk; flushes buffers, stops daemons cleanly, and
                    unmounts storage before poweroff.

3. DATASTORE LOG FILES AFTER SHUTDOWN (craftinlabs / datastore1)
   - Observed Files : Before/during cycle: vmware.log, vmware-1.log, vmware-2.log
                    After shutdown: vmware.log, vmware-1.log, vmware-2.log,
                    vmware-3.log (new rotated log file appears).
   - Why Created    : ESXi rotates VMX execution logs (vmware.log -> vmware-N.log)
                    across power cycles/sessions to cap file size and preserve
                    history. A clean command shutdown also lets ESXi record
                    the full guest teardown and final power-off state before
                    closing the VMX session.
   - Core VM Files  : .vmx / .vmxf (config & metadata), .vmdk (virtual disk),
                    .nvram (BIOS/UEFI state), and .vmsd (snapshot metadata)
                    remain intact.

4. KEY CHANGES / DIFFERENCES SUMMARY
   - Control Plane  : Direct Power Off acts at the ESXi hypervisor layer;
                    command shutdown acts inside the Linux kernel/init system.
   - Teardown Logs  : Direct Power Off shows no OS shutdown target progression;
                    command shutdown logs explicit [OK] service stops and
                    unmounts.
   - Data Safety    : Command shutdown is preferred for production/stateful
                    VMs; reserve Direct Power Off for hung VMs that do not
                    respond to guest OS commands.

                    ![alt text](<Screenshot 2026-12-25 072328-1.png>)
                    ![alt text](<Screenshot 2026-12-25 072820-1.png>) 
                    ![alt text](<Screenshot 2026-12-25 072349-1.png>) 
                    ![alt text](<Screenshot 2026-12-25 072416-1.png>) 
                    ![alt text](<Screenshot 2026-12-25 072447-1.png>) 
                    ![alt text](<Screenshot 2026-12-25 072735-1.png>) 
                    ![alt text](<Screenshot 2026-12-25 072745-1.png>)
                     