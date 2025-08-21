## Storage Design Principles

### Container Storage

* Use **Btrfs** for container storage.
* Benefits:

  * Snapshots for quick rollback
  * Good balance of performance and flexibility

---

### Virtual Machine Storage

* Undecided - Btrfs?

---

### Bulk Storage via JBOD

* Use **Btrfs** for bulk data.
* **MergerFS** combines multiple drives into a single mount point.
* **SnapRAID** adds parity protection for large, mostly static media libraries.
* Expansion is simple: add another drive to the pool.
* Best suited for large, mostly static files (media, archives).

**Why not ZFS here?**

* ZFS works best with matched disks and pools.
* SnapRAID + Btrfs + MergerFS is more flexible for mixed drive sizes and JBOD-style growth.

---

### Optional SSD Write Cache

* Place an SSD in front of the MergerFS pool.
* Configure it as a write cache:

  * New data lands quickly on SSD
  * Migrates to bulk HDDs later
* Reduces wear and random writes on spinning disks.

---

### Important Data

* Use **ZFS** for critical data (photos, documents, etc).
* Benefits:

  * End-to-end checksumming
  * Snapshots with instant rollback
  * Scrubbing for silent corruption detection
  * Send/receive for backup/replication

---

### Disposable Scratch Disks

* Use a **dedicated scratch disk** for temporary high-write workloads.
* Helps protect bulk storage, parity drives, and cache disks from excessive wear.
* Keeps high-churn workloads off your main pool.

  * Downloads
  * Security DVR
  * Live TV DVR
  * Transcoding/Ripping

* Data can be migrated into bulk storage later, if needed.

---

### Maintenance

* **Btrfs**: run regular scrubs, check device stats.
* **SnapRAID**: schedule syncs and scrubs (systemd timers).
* **ZFS**: scrub regularly, snapshot frequently.
* **MergerFS**: monitor free space per-disk, replace failed drives as needed.
