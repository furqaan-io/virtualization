VM POWER STATES & WHAT HAPPENED IN MY  SCENARIO
================================================

1. Why you saw that behavior
- Icon turning grey-bluish: Usually reflects a state/action transition (e.g., from active/running green to paused/suspended/unavailable) or that the UI is reflecting a non-running/pending state.
- "Loss of data" warning on Power Off: Unlike a Guest OS Shutdown, Power Off is a hard cut (like pulling a power cable). Any unsaved work in RAM, open files, or pending disk/filesystem writes can be lost or corrupted.
- State changing to Suspended (or appearing stuck/disabled): Suspension dumps RAM + CPU/device state to disk (a suspend/state file). Some hypervisors/UIs disable "Reset" while suspended or during resume/transition because there is no live guest OS to warm-reboot—or if a resume/power-on fails or is interrupted, the VM can end up in Suspended/Off.
- Why Suspended -> Powered Off -> Powered On: Resuming a suspended VM can fail or leave a stale lock/state (corrupted suspend image, host resource/memory pressure, clock/snapshot mismatch, or UI state desync). Discarding the suspend state (Power Off) clears the saved RAM image so the next Power On performs a clean cold boot. Note: if you truly had a valid suspended state, Power Off discards unsaved RAM state—so only do that when stuck or willing to lose unsaved session state.

2. All VM Power States & Reasoning
- Powered On (Running)
  - What happens: Virtual CPU, RAM, storage, and virtual devices are actively executing the guest OS.
  - Best for: Normal work.
  - Risk/Note: Hard Power Off here risks data loss/filesystem corruption; prefer Guest OS Shutdown.

- Paused (Freeze)
  - What happens: vCPU execution is halted, while RAM and VM state remain in host memory (not necessarily flushed to a standalone suspend file the same way, depending on hypervisor).
  - Best for: Brief freezes, debugging, or short holds where instant resume is needed.
  - Risk/Note: Still consumes host RAM; host reboot/power loss drops it unless persisted.

- Suspended (Saved State)
  - What happens: Guest RAM, CPU registers, and device states are written to disk, and the VM releases host RAM/CPU.
  - Best for: Pausing work across sessions without rebooting apps.
  - Risk/Note: Can become stale if underlying disks/snapshots/host hardware change; "Reset" is typically unavailable/meaningless until resumed or powered off.

- Powered Off (Off / Deallocated)
  - What happens: Virtual hardware is stopped; no live RAM state is kept. (On some cloud platforms, "Stopped/Deallocated" also releases compute/billing; on local hypervisors, disk files remain intact.)
  - Best for: Hardware edits (CPU/RAM/NIC/disk changes), maintenance, clean cold boots, clearing bad suspend states.
  - Risk/Note: Hard power-off can lose unsaved data; graceful shutdown is safer.

- Reset / Restart (Warm Reboot)
  - What happens: Signals/triggers a hardware/OS restart without necessarily clearing all hypervisor-level allocations (though RAM contents are wiped on reset).
  - Best for: Hung OS recovery when graceful reboot fails.
  - Risk/Note: Disabled/unavailable when Off or Suspended (or during transitions) because there is no active running session to reset.

3. Quick Mental Model (Transitions)
- Running --(Graceful Shutdown)--> Powered Off (safest)
- Running --(Hard Power Off)------> Powered Off (fast, unsaved RAM data loss risk)
- Running --(Suspend)-------------> Suspended (RAM saved to disk)
- Suspended --(Resume / Power On)-> Running (normal)
- Suspended --(Power Off / Discard)-> Powered Off --(Power On)--> Cold Boot (recovery path)

VMWARE ESXi LAB OBSERVATION: furkaansubuntulab (faizesx7)
==========================================================
Requested Lifecycle Order: Powered On -> Suspended -> Powered Off (plus observed transitions)

STEPS TAKEN & OBSERVED CHANGES BY STATE
---------------------------------------
1. Powered On (Running State)
   - Steps: Viewed furkaansubuntulab in ESXi Virtual Machines list (02:15), then initiated a Power Off action (02:31).
   - CPU: Guest OS actively scheduled on 3 vCPUs; brief spikes appear in performance history during activity/transitions.
   - RAM: 9 GB allocated to the VM; live guest memory and hypervisor overhead remain active on the host.
   - Datastore Browser: Active VM directory on datastore1 with lock/runtime logs; list column briefly showed 8.48 KB before full size reporting updated.

2. Suspended (Saved State)
   - Steps: Checked VM state (02:34), CPU performance (02:44), Datastore browser (02:45, 02:51), and Host/VM summaries (02:47-02:52).
   - CPU: Guest execution stops (0 active compute once suspended); performance charts flatten after brief suspend/task spikes.
   - RAM: Guest RAM/device state is checkpointed to disk rather than kept as a live running workload; host memory pressure eases once suspend completes (though intermediate summary captures show ~702 MB consumed host memory / ~2.07 GB active guest memory during/around task transitions).
   - Datastore Browser: Used space reflects saved state + disk footprint (9.01 GB in list view; ~14.44 GB reported in VM storage summary), with vmware-*.log files recording session events.
   - File-list check (02:45 vs. 02:51): No new filenames or extra rows appeared in [datastore1] furkaansubuntulab/ (same 7 truncated VM/disk/state entries, vmware-1.log through vmware.log, plus vmx-furkaansubunt... exposed at the bottom of the wider 1920x1080 pane). The main UI changes were the selection highlight clearing off vmware-3.log and viewport/resolution framing. Reasoning: ESXi HTML5 Host Client truncates long filenames, omits hidden/internal lock or swap artifacts, and updates checkpoint/footprint data inside existing VM state/disk entries rather than showing obvious new filenames.

3. Powered Off (Hard Stop / Warning Path)
   - Steps: Triggered the Power Off warning dialog (02:31) and observed why forced Power Off is gated behind a confirmation prompt.
   - CPU: 0 vCPU scheduling; no warm Reset is available because no live OS session exists.
   - RAM: Volatile guest RAM contents are discarded (unlike a clean resume from Suspend), which is why ESXi warns of potential data loss.
   - Datastore Browser: Only persistent disk/config/log files remain on datastore1; any unsaved in-memory state or suspended checkpoint discarded by a hard power-off is gone.




1. Powered On
What you see: 7 files starting with furkaansubuntulab... plus vmx-furkaansubunt... at the bottom (all 7 vmware.log files remain untouched).
Why it stays: ESXi keeps two active temporary swap files (.vswp) on the datastore to back the VM's running memory while it is powered on.

2. Powered Off
What you see: Only 5 permanent files starting with furkaansubuntulab... remain, and vmx-furkaansubunt... disappears (all 7 vmware.log files remain untouched).
Why it stays: Shutting down clears active RAM completely, so ESXi deletes the temporary .vswp swap files and only keeps permanent disk, BIOS, and configuration files (.vmdk, -flat.vmdk, .vmx, .vmxf, .nvram).

3. Suspended
What you see: 6 files starting with furkaansubuntulab... remain, while vmx-furkaansubunt... disappears (all 7 vmware.log files remain untouched).
Why it stays: The 6th file is furkaansubuntulab.vmss (VMware Suspended State), which ESXi keeps on the datastore to store your VM's active RAM so your exact session can reload when resumed.

![alt text](<Screenshot 2026-12-23 030959.png>)
 ![alt text](<Screenshot 2026-12-23 031031.png>) 
 ![alt text](<Screenshot 2026-12-23 031121.png>) 
 ![alt text](<Screenshot 2026-12-23 031213.png>)
 ![alt text](<Screenshot 2026-12-23 031229.png>) 
 ![alt text](<Screenshot 2026-12-23 031248.png>) 
 ![alt text](<Screenshot 2026-12-23 031521.png>) 
 ![alt text](<Screenshot 2026-12-23 031555.png>)
 