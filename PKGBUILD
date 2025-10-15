pkgname=flite
pkgver=2.2
pkgrel=1
pkgdesc="A lightweight speech synthesis engine"
arch=('x86_64')
url="http://www.festvox.org/flite/"
license=('LicenseRef-Flite')
depends=(
    'alsa-lib'
    'glibc'
)
makedepends=(
    'chrpath'
    'git'
)
source=(git+ssh://git@github.com/festvox/flite#tag=v${pkgver})
sha256sums=(2f7873f3de7bb6d6a8368684fd2bacf771260e666966a75535a4c8206424071b)

prepare() {
    cd ${pkgname}

    sed '/^#VOXES.*$/d; s/+//g; s/cmu_indic_lex/&\nVOXES = cmu_us_kal16 cmu_us_slt/' config/android.lv >config/flarebird.lv
    sed -i '/$(INSTALL) -m 755 $(BINDIR)\/flite_time $(DESTDIR)$(INSTALLBINDIR)/d' main/Makefile

    autoreconf -fiv
}

build() {
    cd ${pkgname}

    local configure_args=(
        --enable-shared
        --with-audio=alsa
        --with-vox=cmu_us_kal16
        --with-langvox=flarebird
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make -j1
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} install

    # Fix rpath
    chrpath -d ${pkgdir}/usr/bin/*
}
