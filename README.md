# ReZygisk's Treat Wheel

> [!NOTE]
> **jingbohi fork** — maintained for the [Mi 10S Droidspaces kernel](https://github.com/jingbohi/mi10s-droidspaces-kernel) setup.
>
> - Patched build: [`v0.0.11-patched`](https://github.com/jingbohi/Treat-Wheel-Zygisk/releases/tag/v0.0.11-patched) on branch [`fix/0.0.11-zygote-pid-mnt-cache`](https://github.com/jingbohi/Treat-Wheel-Zygisk/tree/fix/0.0.11-zygote-pid-mnt-cache). It fixes a startup crash after zygote restart by refreshing the companion process's cached Bionic TLS `mnt_line` pointer when the zygote PID changes.
> - Companion module in the same Mi 10S setup: [VINTF Kernel Config (SYSVIPC + IPv6 NAT)](https://github.com/jingbohi/vintf-kernel-config), required when the kernel is built with `enable_sysvipc_ipv6nat=1`.
> - Upstream project: [PerformanC/Treat-Wheel-Zygisk](https://github.com/PerformanC/Treat-Wheel-Zygisk). This fork remains licensed under AGPL-3.0.

World's most advanced and simplest general purpose root module.

## Features

- C99
- Traceless
- Low complexity

## Requirements

- Magisk Official, KernelSU Official (or API compliant), or APatch
- ReZygisk 508 or higher
- Android 7.1 or higher

## Support

Any question or issue related to Treat Wheel can be made in our:

- [Telegram chat](https://t.me/performancorg)
- [Signal group](https://signal.performanc.org)

> [!WARNING]
> Absolutely NO support will be given if requirements are NOT met.

## Usage

The only feature of Treat Wheel that requires setup is RVU (ReVanced Umount). Despite the name, it also supports Morphe.

ReVanced/Morphe modules MUST include a `tw_config` file in their module folder with the following content:

```properties
module_type=revanced (or morphe)
allow_umount=true
```

Which will allow Treat Wheel to enumerate the amount of ReVanced/Morphe modules -- hence amount of mounts it should find -- and umount them.

## Forks

While we have nothing against forks -- quite the opposite -- we ask you to, instead, make it to contribute to the main repository. This way, everyone can benefit from your contribution and you won't have to maintain your own fork.

## Contribution

It is mandatory to follow the PerformanC's [contribution guidelines](https://github.com/PerformanC/contributing) to contribute to Treat Wheel. Following its Security Policy, Code of Conduct and syntax standard.

## License

Treat Wheel is licensed under [AGPLv3 License](LICENSE). You can read more about it on [Open Source Initiative](https://opensource.org/licenses/AGPL-3.0).

* This project is considered as: [leading standard](https://github.com/PerformanC/contributing?tab=readme-ov-file#project-information).
