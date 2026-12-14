# tuxbox-aur

Unofficial Arch Linux AUR packaging, prebuilt pacman repository, and automated updater for [AndyCappDev/tuxbox](https://github.com/AndyCappDev/tuxbox) (Linux driver and configuration GUI for TourBox controllers).

## Install via Pacman Repository (GitHub Releases)

Add the following to `/etc/pacman.conf`:

```ini
[tuxbox]
SigLevel = Optional TrustAll
Server = https://github.com/Robin-Wils/tuxbox-aur/releases/download/pacman-repo
```

Then install and receive automatic updates via `pacman`:

```bash
sudo pacman -Syu tuxbox
```

## Automated Updates (GitHub Actions)

`.github/workflows/update-aur.yml` runs daily at 06:00 UTC (and can be triggered manually via **Actions → Update AUR Package → Run workflow**). When a new GitHub release is published upstream, it:

1. Updates `pkgver` and resets `pkgrel=1`.
2. Spins up an `archlinux:base-devel` container to run `updpkgsums`, regenerate `.SRCINFO`, test-build + test (`makepkg`) the package, and generate the `tuxbox` pacman repository database (`repo-add`).
3. Publishes the built `.pkg.tar.zst` and repository database to the `pacman-repo` GitHub Release.
4. Commits the updated `PKGBUILD` and `.SRCINFO` back to this repository.
5. Pushes only the AUR packaging files to `ssh://aur@aur.archlinux.org/tuxbox.git` (when `AUR_SSH_PRIVATE_KEY` is configured).

### Required GitHub Configuration

- **Secret** (`Settings → Secrets and variables → Actions → Secrets`):
  - `AUR_SSH_PRIVATE_KEY`: Passwordless SSH private key whose public key is added to your AUR account at `aur.archlinux.org`.
- **Variables** (`Settings → Secrets and variables → Actions → Variables`, optional):
  - `AUR_USERNAME`: Git commit author name (defaults to your GitHub username).
  - `AUR_EMAIL`: Git commit author email (use your GitHub noreply email `<id>+<username>@users.noreply.github.com` to keep your real email private).

## Local Build Test

```bash
updpkgsums
makepkg --printsrcinfo > .SRCINFO
makepkg -s
```
