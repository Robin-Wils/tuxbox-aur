# tuxbox-aur

Unofficial Arch Linux AUR packaging and automated updater for [AndyCappDev/tuxbox](https://github.com/AndyCappDev/tuxbox) (Linux driver and configuration GUI for TourBox controllers).

## Automated Updates (GitHub Actions)

`.github/workflows/update-aur.yml` runs daily at 06:00 UTC (and can be triggered manually via **Actions → Update AUR Package → Run workflow**). When a new GitHub release is published upstream, it:

1. Updates `pkgver` and resets `pkgrel=1`.
2. Spins up an `archlinux:base-devel` container to run `updpkgsums`, regenerate `.SRCINFO`, and test-build + test (`makepkg`) the package.
3. Commits the updated `PKGBUILD` and `.SRCINFO` back to this repository.
4. Pushes only the AUR packaging files to `ssh://aur@aur.archlinux.org/tuxbox.git`.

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
