# Vendor 1-Click Security & Image Quality Guidelines

Practical standards for building, patching, and submitting third-party DigitalOcean Marketplace Droplet 1-Click images, based on recurring QA review and vulnerability scan findings.

## Table of Contents

- [Overview](#overview)
- [1. Base OS & EOL discipline](#1-base-os--eol-discipline)
- [2. Supported runtimes & minimal footprint](#2-supported-runtimes--minimal-footprint)
- [3. Container image pinning & `:latest` drift](#3-container-image-pinning--latest-drift)
- [4. Embedded & bundled binaries](#4-embedded--bundled-binaries)
- [5. Safe-by-default configuration](#5-safe-by-default-configuration)
- [6. No baked secrets or static credentials](#6-no-baked-secrets-or-static-credentials)
- [7. Bake patches into the image](#7-bake-patches-into-the-image)
- [8. Accurate version metadata & listing labels](#8-accurate-version-metadata--listing-labels)
- [9. Critical CVE response & listing continuity](#9-critical-cve-response--listing-continuity)
- [Pre-submission checklist](#pre-submission-checklist)

---

## Overview

Third-party Droplet 1-Click images are launched directly by customers into production environments. Small build shortcuts—such as an unpatched base OS, an unused runtime left behind from a template, or an unpinned container tag—frequently turn into Critical CVE exposure or failed QA reviews.

> **How QA tests submissions:** Every submitted image is booted on a fresh droplet and verified for clean first-boot behavior, accurate version metadata, and absence of unpatched Critical vulnerabilities on the running host and inside any bundled containers.

## 1. Base OS & EOL discipline

Base your 1-Click on an actively supported LTS operating system and bring all OS packages up to date right before capturing the snapshot.

- Stay on active LTS releases. Do not submit new or updated images built on EOL distributions (such as Ubuntu 18.04 or 20.04) or unmaintained base series.
- Run full OS security updates immediately before imaging—including the Linux kernel, `cloud-init`, and core shared libraries such as OpenSSL and Brotli.
- Reboot the build droplet after kernel upgrades so the running kernel (`uname -r`) matches the patched kernel package before you take the final snapshot.

## 2. Supported runtimes & minimal footprint

Every runtime installed in an image is part of its security surface, even if your application does not invoke it at startup.

- Keep primary runtimes (Node.js, PHP, Python/Django, Ruby, Java, etc.) on active, upstream-supported branches with current security patches.
- Remove unused or leftover runtimes before imaging. For example, do not ship unused PHP or alternate web-server runtime packages inside a Node.js or Rails image.
- Purge old package caches, temporary build toolchains, and superseded runtime directories so outdated binaries do not trigger vulnerability findings.

## 3. Container image pinning & `:latest` drift

Images that pull containers at boot can silently drift after QA approval if they track floating tags.

- Avoid unpinned `:latest` tags unless your upstream release pipeline rebuilds and publishes `:latest` immediately when Critical CVEs land.
- Remember that a boot-time pull of an unpinned tag can quietly introduce a vulnerable runtime onto a previously clean 1-Click image, or pull breaking changes without QA verification.
- Pin tested, patched version tags or immutable digests (`@sha256:...`), and submit a refreshed 1-Click image whenever an upstream base or application container ships a Critical security fix.

## 4. Embedded & bundled binaries

OS package managers only patch what they own. Software installed outside `apt` or `dnf` requires explicit tracking in your build process.

- Track and patch bundled software outside OS packages—especially headless Chromium/Chrome and Playwright or Puppeteer browser binaries, bundled web servers, and app-local runtimes under `/opt`, `/usr/local`, or container layers.
- Delete leftover browser or runtime caches from earlier builds so old vulnerable binaries do not remain on disk alongside the patched version.
- Record exact bundled component versions in your build output so you can confirm exposure and rebuild quickly when upstream advisories are published.

## 5. Safe-by-default configuration

Many Critical CVEs only apply to legacy or optional configurations. Hardening defaults reduces exposure and keeps your listing out of emergency remediation scope.

- Prefer modern, lower-risk runtime setups—for example, run PHP via `php-fpm` rather than Apache `mod_php`, and leave OPcache JIT disabled unless your application specifically requires it.
- Default to UTF-8 system and database locales rather than legacy multibyte encodings (such as GBK, GB18030, Big5, or Shift_JIS) unless required.
- Bind databases, internal APIs, and admin or control-plane interfaces to `127.0.0.1` unless they are intentionally designed to be public-facing.

## 6. No baked secrets or static credentials

Any secret baked into a Marketplace snapshot is shared across every customer droplet launched from that image. Credentials and cryptographic material must be generated fresh per droplet on first boot.

- Never bake passwords, API keys, JWT or application signing secrets, database credentials, TLS private keys, SSH host keys, or default admin tokens into the snapshot.
- Generate unique, cryptographically random secrets on first boot (via `cloud-init` or a first-boot script) and update application configs, database accounts, and `.env` files during initialization.
- Scrub all build-time credentials, SSH host keys (`/etc/ssh/ssh_host_*`), `authorized_keys` files, shell history, and temporary key material before capturing the final snapshot.

## 7. Bake patches into the image

First-boot helpers are useful for customer setup, but they are not a substitute for a clean, patched snapshot.

- Bake all OS and runtime security patches directly into the submitted snapshot. Do not rely solely on a first-boot wizard or `apt-get upgrade` script to deliver fixes.
- Verify every candidate image on a fresh droplet from cold boot through first-boot setup, confirming that services start cleanly and return healthy HTTP responses.
- Watch for missing runtime directories or permissions stripped during image cleanup (for example, missing log directories that cause 503 errors on first boot) and undocumented external dependencies.

## 8. Accurate version metadata & listing labels

Accurate metadata speeds up QA review and ensures your listing is triaged correctly during catalog-wide security scans.

- Keep your Marketplace listing title, image version labels, and `softwareIncluded` metadata aligned with the exact versions running on a fresh droplet boot.
- Update metadata on every submission—stale version numbers can cause false-positive vulnerability flags or delay review while QA reconciles what actually runs.

## 9. Critical CVE response & listing continuity

DigitalOcean Marketplace QA continuously monitors Critical CVEs affecting live 1-Click images. Here is what to expect when a Critical vulnerability affects your stack:

1. **Live catalog scan and verification:** QA checks live 1-Click images to verify the exact running version and configuration, separating confirmed Critical exposure from unaffected branches.
2. **Vendor notification with evidence:** Affected vendors receive the CVE or advisory reference, the exact version found in the live image, and the minimum fixed version required.
3. **Temporary suspension for active Critical exposure:** To protect new customers, listings with confirmed unpatched Critical exposure may be temporarily suspended until a patched image is submitted.
4. **Fast-path QA verification and reinstatement:** Submit a refreshed image in Vendor Portal with updated metadata. Once QA verifies the patched version and clean boot on a fresh droplet, the listing returns live.

## Pre-submission checklist

Run through each item before submitting an image in Vendor Portal.

| Area | Check | How to verify |
| --- | --- | --- |
| OS & Packages | Built on an active, vendor-supported LTS release (no EOL Ubuntu 18.04 / 20.04 or unmaintained distro series). | `cat /etc/os-release` |
| OS & Packages | Full OS security updates applied immediately before snapshot, including kernel, `cloud-init`, OpenSSL, and Brotli. | `apt-get update && apt-get -s upgrade` (0 security upgrades pending) |
| OS & Packages | Droplet rebooted into the newly installed kernel before capturing the final snapshot. | `uname -r` matches the latest installed `linux-image` package |
| Runtimes & Containers | Primary runtimes (Node.js, PHP, Python/Django, Ruby, Java, etc.) are on active, patched release lines with no open Critical CVEs. | Check runtime versions (`node -v`, `php -v`, `python3 --version`, `ruby -v`, `java -version`) against upstream advisories |
| Runtimes & Containers | Unused or leftover runtimes (such as unused PHP/lsphp packages in a Node.js or Rails image) and old package caches are removed. | `dpkg -l \| grep -E 'php\|lsphp\|node\|ruby\|python\|openjdk'` and audit `/opt`, `/usr/local` |
| Runtimes & Containers | Container images are pinned to tested, patched tags or digests (no unmonitored `:latest` drift at boot). | Inspect `docker-compose.yml`, systemd units, and running images with `docker images --digests` |
| Runtimes & Containers | Embedded and bundled binaries (headless Chromium/Playwright, bundled web servers, `/opt` runtimes) are patched and old caches are deleted. | Find all browser and runtime binaries on disk and in container layers; verify each version |
| Config & Boot | Safe defaults enabled: `php-fpm` over Apache `mod_php`, OPcache JIT off unless required, UTF-8 locales, internal/admin ports bound to `127.0.0.1`. | `ss -tulpn`, `locale`, and `php -i \| grep -E 'Server API\|opcache.jit'` |
| Config & Boot | No baked passwords, API keys, JWT/app secrets, DB credentials, TLS private keys, or default admin tokens; unique secrets are generated and written to configs/`.env` on first boot. | Boot two fresh droplets from the candidate snapshot and confirm generated DB/app secrets, tokens, and TLS keys differ between them |
| Config & Boot | Build-time credentials, SSH host keys (`/etc/ssh/ssh_host_*`), `authorized_keys`, and shell history are scrubbed before capturing the final snapshot. | `ls -la /etc/ssh/ssh_host_* /root/.ssh /root/.bash_history` and grep app configs/`.env` for static secrets |
| Config & Boot | Patches are baked into the snapshot; fresh boot passes end-to-end health checks with no missing directories (e.g., log dirs causing 503s). | Deploy a fresh droplet from the candidate snapshot, run first-boot setup, and verify HTTP/service health |
| Metadata | Marketplace listing title, image labels, and `softwareIncluded` metadata match the exact versions running after a fresh boot. | Compare Vendor Portal fields against live versions reported on a clean test droplet |

### Quick pre-snapshot inspection script

Run these commands on a fresh test droplet before capturing your final image:

```bash
# 1. OS release, running kernel, and pending security updates
cat /etc/os-release
uname -r
apt-get update -qq && apt-get -s upgrade | grep -i security

# 2. Listening sockets (confirm internal/admin services bind to 127.0.0.1)
ss -tulpn

# 3. Runtime & bundled binary inventory (host)
for bin in node php python3 ruby java chromium chromium-browser google-chrome; do
  command -v "$bin" >/dev/null && printf "%-18s %s\n" "$bin" "$("$bin" --version 2>&1 | head -n1)"
done

# 4. Container images and digests (if Docker is installed)
command -v docker >/dev/null && docker images --digests --format "table {{.Repository}}:{{.Tag}}\t{{.Digest}}"

# 5. Pre-snapshot check for leftover SSH host keys, authorized_keys, and shell history
ls -la /etc/ssh/ssh_host_* /root/.ssh/authorized_keys /root/.bash_history 2>/dev/null || echo "Clean: no leftover SSH keys or root history"
```