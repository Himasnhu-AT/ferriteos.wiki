# Getting Started

You need [Rust](https://rustup.rs) and `qemu-system-aarch64`.

```sh
git clone https://github.com/Himasnhu-AT/ferriteos.git
cd ferriteos
cargo krun
```

This builds Ferrite and opens it in a window (the runner is set up for macOS).

## Sign in

Development builds come with these accounts:

| User | Password |
|---|---|
| `root` | `ferrite` |
| `alice` | `wonderland` |
| `bob` | `builder` |

## Run the tests

```sh
cargo hosttest        # library tests, no QEMU needed
sh scripts/ktest.sh   # boots the kernel in QEMU and checks it
```

The full list of test commands is in [CONTRIBUTING.md](https://github.com/Himasnhu-AT/ferriteos/blob/main/CONTRIBUTING.md).
