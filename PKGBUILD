pkgname=bluedevil
pkgver=6.5.0
pkgrel=1
pkgdesc="Integrate the Bluetooth technology within KDE workspace and applications"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'bluez-qt'
    'gcc-libs'
    'glibc'
    'kcmutils'
    'kconfig'
    'kcoreaddons'
    'kdbusaddons'
    'kdeclarative'
    'ki18n'
    'kio'
    'kirigami'
    'kjobwidgets'
    'knotifications'
    'kservice'
    'ksvg'
    'kwidgetsaddons'
    'kwindowsystem'
    'libplasma'
    'qt6-qtbase'
    'qt6-qtdeclarative'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'kdoctools'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(3765bd12f10f54284547be743fc99c1022cbbf38e0ee56d863163b8969bb8d98)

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
