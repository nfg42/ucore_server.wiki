# FAQ

---
## Who is this for?
- People who want a **self-hosted home server** with more flexability then Proxmox or TrueNAS.
- Anyone who prefers **standard Linux tooling** over custom vendor stacks

---

## Is this production-ready?
⚠ **No!** This project is **incomplete and under active development**.
It’s experimental and intended for homelab enthusiasts right now.

---

## Why not use something else?

| Option                  | Why Not? |
|--------------------------|----------|
| **FreeNAS / TrueNAS**   | ZFS-first, designed for appliance-style storage servers. Difficult to use mixed drives or expand later. |
| **Proxmox**             | Hyperviser-first, file sharing requires extra setup or separate VMs. Hard to use OCI containers with LXC. |
| **Unraid**              | Some closed-source, proprietary, and limited flexibility. |
| **OpenMediaVault (OMV)** | Appliance-style NAS focus. Uses Kubernetes. Based on Debian. |
| **Synology / QNAP**     | Closed appliance ecosystems with vendor lock-in. Container/VM support is limited and tied to vendor update cycles. |

---

## Why based on [PMS](https://perfectmediaserver.com/#what-is-pms-and-what-is-this-site-for)?

Perfect Media Server (PMS) isn’t a strict recipe. It’s a set of principles and best practices for building a flexible, self-hosted server. PMS provides a framework of ideas and proven tools that you can adapt to your own needs.  

The approach outlined by PMS has been shown to fully replace systems like Unraid, TrueNAS, or Synology while remaining more transparent and DIY-friendly. By following these principles, you don’t just copy a setup—you gain the understanding needed to design and operate your own "perfect media server".
