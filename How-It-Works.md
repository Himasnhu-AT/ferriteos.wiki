# How It Works

```
 apps      Terminal  Files  Editor  Calculator  Settings  Monitor
              │
 services   deskd (session)   vfsd (files)   authd (login)
              │   IPC + capabilities
 kernel     memory   scheduler   IPC   syscalls   drivers
              │
 hardware   QEMU virt: virtio disk, network, GPU, input, rng
```

- **kernel/** manages memory, processes on multiple CPUs, IPC and capabilities. Drivers are in the kernel today.
- **libs/** holds most of the logic as `no_std` crates, so it can be tested on your machine without booting anything.
- **userland/** holds the programs: the shell, utilities and services such as `vfsd` and `authd`.
- The **desktop apps are compiled into the kernel today**. Moving them out into `.app` folders is [#83](https://github.com/Himasnhu-AT/ferriteos/issues/83).
- **Linux programs do not run yet.** The plan is to translate their syscalls to ours, without a VM: [#89](https://github.com/Himasnhu-AT/ferriteos/issues/89).

Deeper reading: [architecture](https://github.com/Himasnhu-AT/ferriteos/blob/main/docs/ARCHITECTURE.md), [sandboxing](https://github.com/Himasnhu-AT/ferriteos/blob/main/docs/SANDBOXING.md), [SMP](https://github.com/Himasnhu-AT/ferriteos/blob/main/docs/SMP.md).
