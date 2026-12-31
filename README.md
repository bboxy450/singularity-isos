# Singularity Live

[Download the x86-64 live ISO](https://github.com/bboxy450/singularity-isos/releases/download/v2026.12.30/Singularity.iso) · [Release assets](https://github.com/bboxy450/singularity-isos/releases/tag/v2026.12.30) · [Build recipe](https://github.com/bboxy450/bboxy450-grimoire/tree/main/grimoire/bootable-applications)

Boot straight into Singularity on Wayland. Debian 13 runs Cage with a single application as an unprivileged local user. Closing the app restarts the session. Changes disappear at shutdown. This development build uses automatic login and unsigned boot components. Use a test PC with Secure Boot off. Apple silicon cannot boot this image.

Download the ISO, checksum and detached signature together. Use a trusted copy of the Boxy public key with fingerprint `9B07E849480C68328CA20684844ECC0587DE7AB0`.

```sh
gpg --verify Singularity.iso.sha256.asc Singularity.iso.sha256
shasum -a 256 -c Singularity.iso.sha256
```

After verification, write the image to an expendable USB drive with a disk imaging tool. **Writing the image erases the selected drive.** Check its model and capacity first. Select the USB drive in the PC boot menu. There is no installer.

Both BIOS and UEFI read-only virtual USB boots displayed the application at 1024 × 768 in QEMU. Physical GPUs, input devices, networking and audio remain unverified.

[Source, build instructions and verification scripts](https://github.com/bboxy450/bboxy450-singularity/tree/41892ed48538ba0b2f0e1f578fd9a6245c97c6e2/lab/live) · [Den graph](Singularity.den) · [Credits](ATTRIBUTION.md) · [License](LICENSE). Debian packages retain their individual licenses and [upstream sources](https://sources.debian.org/).
