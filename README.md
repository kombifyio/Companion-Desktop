# Companion update feed

This repository holds only the update feed of the Companion, the add-on that comes with the kombify Windows apps
(Workbench, Paperwork and Homelab). It is not a download: install one of those apps, and switch the Companion on
in its Settings.

Each release `companion-desktop-v<version>` carries:

- `kombify-companion-<version>-x64.msi`, the per-user installer (signed with our publisher certificate since 0.84.16);
- `SHA256SUMS.txt`, its SHA-256;
- `SHA256SUMS.txt.sig`, a minisign Ed25519 signature over `SHA256SUMS.txt`, bound to the release version.

An installed Companion installs a newer release only when the signature verifies with a key compiled into it and
the installer matches the signed digest. The source is maintained privately; releases are published by its
release pipeline and never edited by hand.
