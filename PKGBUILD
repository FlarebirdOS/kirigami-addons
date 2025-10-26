pkgname=kirigami-addons
pkgver=1.10.0
pkgrel=1
pkgdesc="Add-ons for the Kirigami framework"
arch=('x86_64')
url="https://invent.kde.org/libraries/kirigami-addon"
license=(
    '(GPL-2.0-or-later'
    'LGPL-2.1-or-later'
)
depends=(
    'gcc-libs'
    'glibc'
    'kcolorscheme'
    'kconfig'
    'kcoreaddons'
    'kcrash'
    'kglobalaccel'
    'kguiaddons'
    'ki18n'
    'kiconthemes'
    'kirigami'
    'kitemmodels'
    'ksvg'
    'qt6-qtbase'
    'qt6-qtdeclarative'
    'qt6-qtmultimedia'
    'sonnet'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
)
source=(https://download.kde.org/stable/kirigami-addons/${pkgname}-${pkgver}.tar.xz)
sha256sums=(c98f92bf7c452e12f6dc403404215413db3959fe904ad830ead0db6bb09b3d11)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
