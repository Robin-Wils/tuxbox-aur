# Maintainer: Robin-Wils <5617025+Robin-Wils@users.noreply.github.com>

pkgname=tuxbox
pkgver=3.9.1
pkgrel=1
pkgdesc="Linux driver and configuration GUI for TourBox controllers"
arch=('any')
url="https://github.com/AndyCappDev/tuxbox"
license=('MIT')
depends=(
    'hicolor-icon-theme'
    'pyside6'
    'python'
    'python-bleak'
    'python-evdev'
    'python-pyserial'
    'python-qasync'
)
makedepends=(
    'gettext'
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
checkdepends=(
    'python-pytest'
)
optdepends=(
    'bluez: Bluetooth LE controller support'
    'kdotool: active window capture and fallback polling on KDE Plasma Wayland'
    'xdotool: app-specific profiles on X11'
    'xorg-xprop: fallback window class detection with older xdotool on X11'
)
install=tuxbox.install
source=(
    "${pkgname}-${pkgver}.tar.gz::${url}/archive/refs/tags/v${pkgver}.tar.gz"
    '99-tuxbox.rules'
    'tuxbox-uinput.conf'
    'tuxbox.service'
)
sha256sums=('127c461801c91f3834c5e2fa91753bba4c00ebfab14681106f85e12b3cd7fc87'
            'a9e89d3752c45df349b6027545290b69c604972308565f06df2f94546d68613a'
            'a771c9695d7283f7771adc00b680bd27391e6ac00e9fd026f4796067ee9a87eb'
            'b48d7e8862123a39f3cbf9ad5383ad307062aa1918920a9f42ff21a1ceededf3')

build() {
    cd "${pkgname}-${pkgver}"

    for po in tuxbox/locale/*/LC_MESSAGES/tuxbox.po; do
        [ -f "$po" ] || continue
        msgfmt -o "${po%.po}.mo" "$po"
    done

    python -m build --wheel --no-isolation
}

check() {
    cd "${pkgname}-${pkgver}"
    if [ -d tests ]; then
        pytest
    fi
}

package() {
    cd "${pkgname}-${pkgver}"

    python -m installer --destdir="$pkgdir" dist/*.whl

    # Desktop entry (use /usr/bin/tuxbox-gui instead of /usr/local/bin/tuxbox-gui)
    install -dm755 "${pkgdir}/usr/share/applications"
    sed 's|^Exec=.*|Exec=/usr/bin/tuxbox-gui|' tuxbox-gui.desktop \
        > "${pkgdir}/usr/share/applications/tuxbox-gui.desktop"
    chmod 644 "${pkgdir}/usr/share/applications/tuxbox-gui.desktop"

    # Application icons
    install -Dm644 tuxbox/gui/assets/tuxbox-icon.png \
        "${pkgdir}/usr/share/icons/hicolor/256x256/apps/tuxbox-icon.png"
    install -Dm644 tuxbox/gui/assets/tuxbox-icon.svg \
        "${pkgdir}/usr/share/icons/hicolor/scalable/apps/tuxbox-icon.svg"

    # udev rules, kernel module auto-load, and user systemd unit
    install -Dm644 "${srcdir}/99-tuxbox.rules" \
        "${pkgdir}/usr/lib/udev/rules.d/99-tuxbox.rules"
    install -Dm644 "${srcdir}/tuxbox-uinput.conf" \
        "${pkgdir}/usr/lib/modules-load.d/tuxbox-uinput.conf"
    install -Dm644 "${srcdir}/tuxbox.service" \
        "${pkgdir}/usr/lib/systemd/user/tuxbox.service"

    # License
    install -Dm644 LICENSE.txt "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
