# Carried by BuildWarden

This branch, `bw/v0.13.2`, is Hermit's kernel at tag `v0.13.2` plus the
commits BuildWarden carries for its relay
([buildwarden-relay](https://github.com/buildwarden/buildwarden-relay)).
`main` mirrors upstream and carries nothing.

Each carried commit is one of two classes:

- **Upstream-bound:** meant for `hermit-os/kernel`, and dropped once it
  lands there. A fix taken from its `main` is one of these: it is dropped at
  the first release that has it.
- **Deviation:** carried by design, whether or not upstream takes it.

On each upstream release, a new `bw/<tag>` is cut from the release tag and
these commits are replayed. Commits that landed upstream are dropped, and
any that conflicted are re-reviewed. Nothing is submitted upstream without
Jeff's approval of that submission, and AI assistance is disclosed when it
is. A rejected or stalled PR turns its commit into a deviation; it never
blocks the relay.

| Commit | Class | Upstream status | What |
|---|---|---|---|
| `58eaa91` aarch64, virtio: boot on Apple's Virtualization framework | Upstream-bound | Not submitted | Nine fixes found booting on VZ: no PMU, a root node without `compatible`, the GIC by `compatible`, no UART, early log buffering, the 8 KiB console write, waiting for the virtio reset, a short net device config, and VZ's net feature set |
| `0b0d1e3` entropy: seed from virtio-rng and fail closed without a source | Deviation | Not submitted | A virtio-rng driver, plus `sys_read_entropy` failing instead of falling back to a timer-seeded PRNG. The driver could be offered upstream; failing closed is what BuildWarden needs regardless |
| `f248077` vsock: fix guest-initiated connections and peer shutdown | Upstream-bound | Not submitted | Four bugs in vsock connection handling |
| `d4c0f8c` virtio-net: survive VZ's file handle attachment | Upstream-bound | Not submitted | 1530-byte receive buffers, and no `todo!()` on configuration interrupts |
| `2f5029d` net: packet sockets for a device kept from the network stack | Deviation | Not submitted | `HERMIT_RAW_MAC` and `AF_PACKET` sockets: the relay's build link |
| `62346b3` tcp: implement shutdown(), and let half-closed sockets read and write | Upstream-bound | Not submitted | TCP half-close |
| `9176126` fix(eventfd): wake all registered pollers on write, not just one | Upstream-bound | On `main`, `de2cf51` | A write woke only the oldest waiter, often one whose wait was over, so a thread in `poll` slept on |
| `a8b3fe9` fix(eventfd): do not lose wakeups when the state lock is contended | Upstream-bound | On `main`, `4820ad9` | A wait or write that met a held lock was never polled again |
| `250e559` fix(executor): use an absolute deadline for block_on timeouts | Upstream-bound | On `main`, `cee0d2f` | An idle `poll` with a timeout never returned |
| `f0e7a8d` fix(scheduler): ignore wakeups of tasks that are not blocked | Upstream-bound | On `main`, `7484e5e` | A timed wait woken as it expired panicked the kernel |
| `2650885` fix(scheduler): keep the timer at the earliest task's wake-up time | Upstream-bound | Fixed on `main` by a rework of the timers, `1fccb87` | A task blocking with a later deadline than the others delayed their wake-ups |
| `fc4be4c` fix(udp): refuse to bind a port that another socket has | Upstream-bound | Not submitted | Two sockets could bind one port, and the older took every datagram: a DNS answer was lost |
| `a44e064` fix(scheduler): hold interrupts off while a new task is queued | Upstream-bound | Not submitted | A task woken by an interrupt while `spawn` queued another was lost, and never ran again |
| `5a1dee9` fix(scheduler): arm the timer for the earliest task also before an untimed one | Upstream-bound | Not submitted; `main` reworked the timers in `1fccb87` | `2650885` missed a task inserted before one that waits without a deadline: a 100 ms sleep took 3 s |
| `ab4891e` fix(x86_64): switch the FPU state with the task, not at its first use | Deviation | Not submitted | QEMU's emulated SHA instructions do not raise the fault the lazy switch waits for, so digests came out wrong. Costs a save and a restore at each switch between tasks |
| `95121e6` fix(x86_64): leave CR0.TS clear, so that the FPU switch does not trap | Deviation | Not submitted | Completes `ab4891e`: under KVM its first switch panicked |
| `d831a24` fix(tcp): do not wait in connect() on a non-blocking socket | Upstream-bound | Not submitted | An address that never answers held the caller and 128 KiB of buffers for good |
| `d355430` fix(pci): configure legacy interrupts level triggered and active low | Upstream-bound | On `main`, `5cf80eb` | Two devices on one interrupt line, as QEMU's q35 wires slots 2 and 3, could stop being served |
| `5a03ca6` fix(aarch64/pci): apply the devicetree's interrupt-map-mask | Upstream-bound | Not submitted | On QEMU's virt machine a device past slot 3 got no interrupt |
| `82cd612` fix(executor): let other tasks run while the network is polled | Upstream-bound | Not submitted | A task in `poll` held the CPU for up to 10 ms while an ACK was due: the relay answered 67 small requests a second, and 381 with this |
| `db7fd7c` perf(scheduler): leave a timer alone that fires early enough | Upstream-bound | Not submitted | Each system call set the timer, a trap to the hypervisor: the relay's bulk throughput went from 7 to 26 MiB/s |
| `6513e95` fix(net): keep interrupts off until the network stack has its device | Upstream-bound | Not submitted | A frame that arrived early in the boot panicked the kernel, once in about 1300 boots |

Not carried: the boot-tracing patch used to find the VZ fixes
(`spike/patches/kernel-vz-tracing-wip.patch` in buildwarden-relay). It is a
debugging tool, not a change to ship.
