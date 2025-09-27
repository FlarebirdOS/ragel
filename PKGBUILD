pkgname=ragel
pkgver=6.10
pkgrel=1
pkgdesc="Compiles finite state machines from regular languages into executable C, C++, Objective-C, or D code."
arch=('x86_64')
url="https://www.colm.net/open-source/ragel/"
license=('GPL-2.0-only')
depends=('gcc-libs')
source=(https://www.colm.net/files/ragel/${pkgname}-${pkgver}.tar.gz)
sha256sums=(5f156edb65d20b856d638dd9ee2dfb43285914d9aa2b6ec779dac0270cd56c3f)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        CXXFLAGS="${CXXFLAGS} -std=gnu++98"
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    install -m0644 -D ragel.vim ${pkgdir}/usr/share/vim/vimfiles/syntax/ragel.vim
}
