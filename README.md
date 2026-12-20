# Phithak Guard: update files

This repository only holds released versions of Phithak Guard: each GitHub Release has the installer
(`PhithakGuard-Setup-<version>.exe`), `manifest.json` and its signature `manifest.json.sig`.

Installed copies of Phithak Guard read `releases/latest/download/manifest.json`, check its ECDSA P-256 signature against
the public key built into the program, check the installer's SHA-256 and size, and only then install it. A file that
fails any check is refused. Releases are published by the release workflow of the (private) source repository.

ที่นี่เก็บเฉพาะไฟล์อัปเดตของ Phithak Guard โปรแกรมจะติดตั้งไฟล์จากที่นี่ก็ต่อเมื่อลายเซ็นดิจิทัลและค่า SHA-256 ตรงเท่านั้น
