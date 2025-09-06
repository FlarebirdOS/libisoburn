pkgname=libisoburn
pkgver=1.5.6
pkgrel=1
pkgdesc="Library to enable creation and expansion of ISO-9660 filesystems"
arch=('x86_64')
url="https://dev.lovelyhq.com/libburnia"
license=('GPL-2.0-or-later')
depends=(
    'libburn'
    'libisofs'
    'readline'
)
provides=('xorriso')
source=(https://files.libburnia-project.org/releases/${pkgname}-${pkgver}.tar.gz)
sha256sums=(2b80a6f73dd633a5d243facbe97a15e5c9a07644a5e1a242c219b9375a45f71b)

prepare() {
    cd ${pkgname}-${pkgver/.pl01/}

    autoreconf -fvi
}

build() {
    cd ${pkgname}-${pkgver/.pl01/}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver/.pl01/}

    make DESTDIR=${pkgdir} install
}
