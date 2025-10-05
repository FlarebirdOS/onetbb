pkgname=onetbb
pkgver=2022.2.0
pkgrel=1
pkgdesc="oneAPI Threading Building Blocks - a high level abstract threading library"
arch=('x86_64')
url="https://uxlfoundation.github.io/oneTBB/"
license=('Apache-2.0')
depends=(
    'gcc-libs'
    'glibc'
    'hwloc'
)
makedepends=(
    'cmake'
    'python'
    'python-setuptools'
    'swig'
)
source=(https://github.com/uxlfoundation/oneTBB/archive/v${pkgver}/oneTBB-${pkgver}.tar.gz
    010-onetbb-fix-linkage-of-test-malloc-pure-c.patch)
sha256sums=(f0f78001c8c8edb4bddc3d4c5ee7428d56ae313254158ad1eec49eced57f6a5b
    b7c64805e0984266643e6c005b273fccdf3838d3dc7611622d5bf07e470cf676)

prepare() {
    cd oneTBB-${pkgver}

    patch -Np1 -i ${srcdir}/010-onetbb-fix-linkage-of-test-malloc-pure-c.patch
}

build() {
    cd oneTBB-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G 'Unix Makefiles'
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D TBB_STRICT=OFF
        -D TBB4PY_BUILD=ON
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd oneTBB-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
