### Phase 1 (Current)

* Base OS with **uCore**
* Ansible pull bootstrap
* Podman + systemd quadlets
* Cockpit addon integration
* Initial storage plan (Btrfs, ZFS, SnapRAID)

### Phase 2 (In Progress)

* Automated **storage orchestration**
  * Btrfs scrub timers
  * SnapRAID sync & scrub
  * ZFS Snapshots and Scrubs
* Full **secrets management** with SOPS.
* Host services setup

### Phase 3 (Planned)

* Tiered storage support (SSD cache + bulk HDD)
* Full VLAN/macvlan container networking
* Services for media, phone backups, personal cloud.
* Optional VM support (when containers aren’t enough)
* Backup strategies for ZFS + Btrfs

### Future Ideas

* Optional clustering of multiple hosts.
* Prebuilt images for easy USB/ISO installation.
* Enhanced web-based management.

---

⚠️ This project is **experimental** and subject to change.