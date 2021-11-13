# TODO: translate

# Overview

[Kali Linux](https://en.wikipedia.org/wiki/Kali_Linux) is a [Debian](https://en.wikipedia.org/wiki/Debian)-derived Linux distribution designed for digital forensics and penetration testing. It was chosen as a base system for Drive Badger, since it provides:

- very convenient, Debian-style boot infrastructure
- existing Debian `systemd`/`udevd` infrastructure (including udevd ruleset) – to properly detect all possible types of storage, and to handle the network configuration
- upstream updates and security fixes
- [persistent encrypted partitions](LUKS-performance) functionality, deeply integrated with boot infrastructure – so the exfiltrated data are inaccessible to any 3rd party in case you lose the drive, or eg. it is forcibly taken from you after search


# Supported hardware architectures

Kali Linux currently supports several architectures, and [provides ready to use Live ISO images](https://www.kali.org/downloads/) for 3 main architectures:

- 32-bit and 64-bit - standard Intel architectures
- ARM64 - for [Mac M1](https://support.apple.com/en-us/HT211814) computers (2020+ models)
