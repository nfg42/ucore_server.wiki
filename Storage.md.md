### Container Storage

* Uses **Btrfs** for `/var/lib/containers`.
* Snapshots and compression enabled by default.
* Designed for lightweight rollback and efficient space usage.

### Virtual Machine Storage
* Undecided

### Bulk Storage

* Use **Btrfs** for bulk data.
* **MergerFS** pools multiple drives into a single mount point.
* **SnapRAID** adds parity protection for large, mostly static media libraries.
* Expansion is simple: add another drive to the pool.

### Critical Data

* **ZFS** is used for important data (photos, documents).
* Snapshots + scrubs protect against silent corruption.

### Performance Layers

* Optional **SSD write cache** for MergerFS.
* Protects slower bulk disks from heavy write loads.

### Scratch Disks

- Use a **dedicated scratch disk** for temporary or high-write workloads.
- Helps protect bulk storage, parity drives, and cache disks from excessive wear.
- Ideal for tasks like DVR recording, live TV buffering, or downloads.