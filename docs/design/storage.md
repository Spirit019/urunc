---
layout: default
title: "Storage"
description: "Storage handling in urunc"
---

# Storage Handling in `urunc`

## Overview

When a container includes a volume backed by a filesystem image file (such as an `ext2` image) that is mounted on the host, `urunc` inspects the container's mounts to discover supported block-backed filesystems and attach them to the unikernel sandbox.

## Loop Device `autoclear` Handling

On Linux, mounting a regular file (for example, via `mount -o loop` or a container runtime) associates it with a loop device such as `/dev/loop0`, which typically has the `LO_FLAGS_AUTOCLEAR` flag enabled. When `autoclear` is enabled, the kernel automatically detaches and removes the loop device as soon as it is unmounted and its last file descriptor is closed.

Before attaching a block volume to the sandbox, `urunc` must unmount it from the host mountpoint:

1. **Clear `autoclear` before unmounting:** `urunc` checks whether the mount source is a loop device (via `/sys/class/block/<dev>/loop`). If it is, `urunc` clears `LO_FLAGS_AUTOCLEAR` using `IoctlLoopSetStatus64` and records that the flag was changed (`LoopAutoclear`).
2. **Unmount on the host:** `urunc` unmounts the volume from its host mountpoint. Because `autoclear` is now disabled, the loop device persists on the host and can be attached to the sandbox.
3. **Restore on `delete` (or setup failure):** During container deletion (`Delete`), or if device node creation fails during setup, `urunc` remounts the block volume back at its original host mountpoint and restores `LO_FLAGS_AUTOCLEAR` if it was previously cleared.

## Caveat: Orphaned Loop Devices

Although `urunc` restores the `autoclear` flag and remounts the volume in the `delete` path, **if `delete` is never called** (for example, due to a crash or manual cleanup that bypasses `urunc delete`), the volume will not be remounted and `autoclear` will never be restored. In that case, the loop device remains attached on the host until cleaned up manually.

## Manual Recovery

If a container exited without running `delete` and left an orphaned loop device behind:

1. Inspect existing loop devices and their backing files:

```bash
losetup -a
```

2. Verify the sandbox/VMM process is no longer running and using the device, then detach the orphaned loop device:

```bash
sudo losetup -d /dev/loopX
```
