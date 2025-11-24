pkgname=libwpd
pkgver=0.10.3
pkgrel=1
pkgdesc="Library for importing WordPerfect (tm) documents"
arch=('x86_64')
url="https://libwpd.sourceforge.net/"
license=('LGPL-2.1-or-later OR MPL-2.0')
depends=(
    'gcc-libs'
    'glibc'
    'librevenge'
)
makedepends=(
    'boost'
    'doxygen'
    'libgsf>=1.14.26'
)
options=('!emptydirs')
source=(https://downloads.sourceforge.net/sourceforge/libwpd/${pkgname}-${pkgver}.tar.xz
    libwpd-gcc11.patch)
sha256sums=(2465b0b662fdc5d4e3bebcdc9a79027713fb629ca2bff04a3c9251fdec42dd09
    7612c36e5e16df2b786fc4c905f096a6e7d600aade292e91950607bfbfba6c32)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -Np1 -i ${srcdir}/libwpd-gcc11.patch

    autoreconf -vfi
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
