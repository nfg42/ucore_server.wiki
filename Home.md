# Introduction

**uCore_server** is a lightweight, container-first operating system for home servers.  
It’s built on [uBlue’s uCore](https://universal-blue.org/ucore/), an immutable Fedora CoreOS with batteries included.

⚠ This project is still in **early development**.

Instead of locking you into an appliance-style NAS (like TrueNAS, Unraid, or Synology), **uCore_server** focuses on being **simple, transparent, and maintainable**.  
Disks, containers, and services are all managed directly on the host, without hiding them behind heavy VMs or custom middleware.  

---

## What makes it different?

- **Immutable OS** – Atomic updates with `bootc`, easy rollback, no update drift.  
- **Container-first design** – Apps run as OCI containers via Podman + systemd quadlets.  
- **Storage handled by the host** – Use Btrfs, MergerFS, SnapRAID, and ZFS directly, instead of passing disks into a VM.  
- **Automated configuration** – Ansible manages everything, versioned in Git, self-documenting.  
- **Lightweight management** – Cockpit provides a simple web UI for monitoring, logs, and one-off tasks.  

---

## Philosophy

The project builds on the principles of [Perfect Media Server](https://perfectmediaserver.com/):  
- Use **proven, upstream tools** instead of custom solutions.  
- Keep the design **modular and understandable**.  
- Make it **easy to replace** or rebuild any piece if needed.  

In practice, this means you can install **uCore_server**, connect it to your Git repo, and within minutes have a home server that is:  

✅ Easy to update  
✅ Self-documenting  
✅ Storage-aware  
✅ Container-first  
✅ Maintained with standard Linux tools  

---

