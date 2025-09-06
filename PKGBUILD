pkgname=zram-generator
pkgver=1.2.1
pkgrel=1
pkgdesc="Systemd unit generator for zram devices"
arch=("x86_64")
url="https://github.com/systemd/zram-generator"
license=('MIT')
depends=('systemd')
makedepends=(
    'rust'
    'ruby-ronn-ng'
)
source=(https://github.com/systemd/zram-generator/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz
    zram-generator.conf)
sha256sums=(9c82cd3db386e82fba2adfe01c3d09436c9e9cfe3ca8bb341d7eb882768c58af
    5fea6cbe4f03bd13ee03c7f87fffee0b25248bc210afb54c64f1513e97dcf45b)

build() {
    cd ${pkgname}-${pkgver}

    make CARGOFLAGS="--target-dir=target" build man
}

package() {
    cd ${pkgname}-${pkgver}

    make CARGOFLAGS="--target-dir=target" DESTDIR=${pkgdir} install

    install -vDm644 ${srcdir}/zram-generator.conf ${pkgdir}/etc/systemd/zram-generator.conf
}
