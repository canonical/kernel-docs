---
myst:
  html_meta:
    description: "Understand Ubuntu kernel variants including development, optimized, OEM, and HWE kernels. Learn about git branching strategies and lifecycles."
---

```{owners} team:ckt-oem
```

(ref-ubuntu-kernel-variants-branches)=

# Ubuntu kernel variants and branches

Ubuntu maintains several kernel variants to balance the needs of stability, hardware enablement, and rapid development.
This document outlines the primary kernel trees, their roles in the development lifecycle, and the git branching strategies used by the Canonical Kernel Team.

```{seealso}
- See the list of {doc}`reference topics </reference/index>` for more technical details.
- See the [Ubuntu kernels from Canonical] for general information about Ubuntu Linux kernels.
```

## Ubuntu development kernels

Ubuntu releases every 6 months; therefore, the Canonical Kernel Team constantly works on the active Ubuntu development series to integrate the latest Linux kernel features for the release.
The development kernels serve as the testing ground for new features, upstream updates, and partner integration before they reach the stable releases.

The following table summarizes the main Ubuntu development kernels:

```{list-table}
   :header-rows: 1

* - Kernel tree
  - Purpose
  - Stability
  - Upstream tracking
  - Notes
* - **{ref}`linux-unstable <ref-ubuntu-kernel-variants-branches-unstable>`**
  - Early integration and testing
  - Highly volatile
  - Tracks upstream RCs (frequent rebases)
  - Lacks full Ubuntu integration (AppArmor, NVIDIA, ZFS, etc.)
* - **{ref}`Ubuntu Kernel Next (UKN) <ref-ubuntu-kernel-variants-branches-ukn>`**
  - Stable snapshot for integration work
  - Moderately stable
  - Snapshot of `linux-unstable`
  - Read-only; used for partner / integration testing
* - **{ref}`linux <ref-ubuntu-kernel-variants-branches-linux>`**
  - Ubuntu kernel
  - Relatively stable
  - Tracks upstrean stable releases
  - Becomes the GA kernel for the Ubuntu release
```

(ref-ubuntu-kernel-variants-branches-unstable)=

### The `linux-unstable` tree

The [linux-unstable tree] represents the bleeding edge of Ubuntu kernel development.
It is a fast-moving target designed to track the latest upstream Linux developments.

* **Upstream alignment:** It is usually rebased weekly against the latest upstream Release Candidate (`-rcX`) during the most active development period.
  New patches are also constantly applied to the upstream branch.
* **Volatility:** Patchsets can be removed if problems are found.
* **Purpose:** It serves as the initial landing ground for upstream code and feature integration.
  It may still lack support for core components (e.g., AppArmor, NVIDIA drivers, ZFS, etc.) and is not guaranteed to have all features necessary to fully support an Ubuntu system.
* **Availability:** As it usually does not have all core components necessary to run a full Ubuntu user-space, it is available only via development PPAs and not in the Ubuntu archive.

(ref-ubuntu-kernel-variants-branches-ukn)=

### Ubuntu Kernel Next (UKN)

Because the `linux-unstable` kernel moves too fast for larger integration work, the Canonical Kernel Team maintains the [Ubuntu Kernel Next] tree.
UKN integration tree designed to bridge the gap between the volatility of `linux-unstable` and the stability required for partner development.

* **Workflow:** It is a periodic, read-only snapshot of `linux-unstable`.
* **Integration:** It provides a stable code base for integration work into the next development kernel.
  Integration issues (e.g., conflicts) can be spotted and fixed earlier.

(ref-ubuntu-kernel-variants-branches-linux)=

### The `linux` tree

Once a `linux-unstable` kernel version includes support for all core components and is deemed relatively stable, it is moved to the `linux` tree.

* **Upstream alignment:** Similar to the `linux-unstable` tree, it usually follows the latest upstream release.
  However, rebases are less frequent as some level of stability needs to be maintained.
  During a development cycle, it is expected to be updated to all `major.minor` upstream releases until the last version available before the Ubuntu release GA.
* **Purpose:** The `linux` kernel is the Ubuntu generic kernel which will be available as the default choice for most installations, and will be the base for all derivatives and custom kernels based on the same upstream `major.minor` version.

## Kernel flavours

A **kernel flavour** is a distinct binary produced from a single kernel source package, sharing the same source code and patches as all other flavours from that package.
The only differences between flavours are the configuration options applied at build time.

For example, the Ubuntu `linux` source package produces both `linux-generic` and `linux-lowlatency` binaries from the same tree, each with a different `.config` file tailored to its target workload.

```{note}
This config-only distinction applies within a single source package.
Kernels with separate source packages (such as `linux-aws` or `linux-raspi`) are {ref}`optimized kernels <ref-ubuntu-kernels-optimized>` and may carry additional patches beyond config changes.
```

For the generic kernel, the current Ubuntu flavours and their target workloads are:

```{list-table}
:header-rows: 1

* - Flavour
  - Architectures
  - Target workload
* - `generic`
  - amd64, arm64, armhf, ppc64el, riscv64, s390x
  - Default for desktop and server systems
* - `generic-64k`
  - arm64
  - Desktop and server systems requiring 64K memory pages
* - `lowlatency`
  - amd64, arm64
  - Latency-sensitive workloads (audio production, real-time data)
* - `lowlatency-64k`
  - arm64
  - Combines lowlatency tuning with 64K memory pages
* - `realtime`
  - amd64, arm64
  - Deterministic latency via the PREEMPT_RT patchset
```

Derivative kernels might support only a subset of these flavours, and might also add a portion of the derivative name to the flavour identifier.
For example, the raspi kernel has flavours `arm64-raspi` and `arm64-raspi-realtime`.

(ref-ubuntu-kernels-flavour-migration)=

### Migration of kernel flavours

At times the functionality of one kernel flavour may end up being entirely superseded by the functionality of another, making the original kernel flavour no longer necessary. In this scenario, users of the original kernel flavour can be automatically migrated to the superseding one.

The following table provides a summary of these now-obsolete kernel flavours, and their replacements:

```{list-table}
:header-rows: 1

* - Obsoleted in release
  - Obsolete flavour
  - Replacement flavour
  - Notes
* - 23.10
  - `kvm`
  - `virtual`
  - The `virtual` kernel flavour received support for `virtio_scsi` and was configured to boot without an initramfs, allowing it to replace `linux-kvm`.
* - 24.04
  - `generic-lpae`
  - `generic`
  - The `generic` flavour enabled the armhf Large Physical Address Extension by default. [(LP: #2025265)](https://bugs.launchpad.net/bugs/2025265)
* - 24.04
  - `laptop-23.10`
  - `generic`
  - The `laptop-23.10` flavour was intended to support select ARM-based laptops, and in 24.04 the `generic` flavour received support for these systems as well.
* - 24.04
  - `intel-iotg`
  - `generic-hwe-24.04`
  - All unique functionality of the `intel-iotg` flavour is included in the Noble `generic` kernel flavour. [(LP: #2128721)](https://bugs.launchpad.net/bugs/2128721)
```

(ref-ubuntu-kernels-optimized)=

## Optimized kernels

In addition to the generic kernel, Canonical also provides optimized kernels which are derived from the generic kernel. 

```{seealso}
- [Ubuntu kernel variants from Canonical]
```

* **Purpose:** Kernels that have their configuration, hardware support, or additional features optimized for a variety of hardware platforms and workloads. Examples include kernels optimized for the Raspberry Pi ARM board (`linux-raspi`), for running as guests on the major public cloud providers, for IoT devices, etc.
* **Release and update cadence:** Optimized kernels are released and receive security updates with the same cadence as the Ubuntu generic kernel upon which they are based.

### OEM kernels

OEM kernels are optimized derivatives designed specifically for Original Equipment Manufacturer (OEM) projects to support hardware pre-installed with Ubuntu.

```{seealso}
- {doc}`oem-kernels`
```

* **Purpose:** They address unique timelines and hardware needs that may not align with the generic kernel release cadence and scope.
* **Staging strategy:** OEM kernels often serve as a staging area. Modifications made here are intended to be merged into the generic Ubuntu kernel in subsequent releases.

## Production and enablement kernels

Once an Ubuntu version is released to General Availability (GA), all kernels available in that release become production-ready and stable.
They are maintained for the duration of the Ubuntu release support period and receive security updates and bug fixes via {doc}`Stable Release Updates (SRU) </explanation/stable-release-updates>`.

### HWE (Hardware Enablement) kernels

Hardware Enablement (HWE) kernels are available for Ubuntu Long Term Support (LTS) releases.
They provide a way for LTS users to consume newer kernel versions and receive support for newer hardware (such as the graphics stack).

```{seealso}
- {doc}`hwe-kernels`
```

* **Rolling release:** HWE kernels are "rolling" in nature; they are typically backported from subsequent interim or LTS Ubuntu releases to the previous LTS.
* **Lifecycle:** HWE kernels are supported until the next HWE stack is released, at which point users are encouraged to upgrade to the newer version.

## Git branching strategy

When working with Ubuntu kernel repositories, you will primarily interact with two key branches.

### `master-next`/`main-next` branches

The `master-next` or `main-next` branches serve as the staging area for the **next** Stable Release Update (SRU).

* **Purpose:** Commits intended for the next update are applied here first after being reviewed and acknowledged by the Canonical Kernel Team.
  This branch will also contain commits for the kernel builds that are published for testing in the `-proposed` pocket of the Ubuntu archive.
* **Flow:** Patches land in `master-next` for integration and testing before being promoted to `master` after the kernel SRU update is published to `-updates`.

### `master`/`main` branches

The `master` or `main` branches represent the current state of the kernel source as it exists in the `-updates` pocket of the Ubuntu archive.
It contains the linear history of all the stable releases published for that kernel.


% LINKS

[Ubuntu kernels from Canonical]: https://ubuntu.com/kernel
[linux-unstable tree]: https://code.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/unstable
[Ubuntu Kernel Next]: https://canonical-kteam-docs.readthedocs-hosted.com/public/reference/kernels/uknext/uknext.html
[Ubuntu kernel variants from Canonical]: https://ubuntu.com/kernel/variants
