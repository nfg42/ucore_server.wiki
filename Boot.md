# Booting with bootc

[bootc](https://bootc-dev.github.io/bootc/) makes it possible to boot Fedora CoreOS (and similar systems) directly from a **container image**. The container image provides the kernel and root filesystem, while system state is kept separately.

---

## How It Works

- **Image as OS**  
  A container image (e.g. `ghcr.io/myorg/myos:latest`) is pulled and used as the root filesystem.  

- **Deployment Setup**  
  On first boot or install, `bootc` extracts the kernel, initramfs, and rootfs from the image, creating a deployment (similar to [rpm-ostree](https://coreos.github.io/rpm-ostree/)).  

- **Boot Process**  
  The bootloader loads the kernel/initramfs, then mounts the container’s rootfs as `/`.  
  - `/etc` and `/var` remain outside the image for persistence.  

- **Updates**  
  Updates work by pulling a new container image (`bootc upgrade`). Rollbacks are possible by booting into a previous deployment.  

---

## Benefits

- Immutable base system  
- Atomic, transactional updates  
- Container-native workflow  
- GitOps-friendly: publish new OS images as containers  

---

## References

- [`bootc` on GitHub](https://github.com/containers/bootc)  
- [Fedora CoreOS Docs](https://docs.fedoraproject.org/en-US/fedora-coreos/)  
- [rpm-ostree Overview](https://coreos.github.io/rpm-ostree/)  
- [Open Container Initiative](https://opencontainers.org/)