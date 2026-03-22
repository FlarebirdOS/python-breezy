pkgname=python-breezy
pkgver=3.3.21
pkgrel=1
pkgdesc="A decentralized revision control system with support for Bazaar and Git file formats"
arch=('x86_64')
url="https://www.breezy-vcs.org"
license=('GPL-2.0-or-later')
depends=(
    'glibc'
    'libgcc'
    'python'
    'python-configobj'
    'python-dulwich'
    'python-fastbencode'
    'python-merge3'
    'python-patiencediff'
    'python-pyyaml'
)
makedepends=(
    'python-build'
    'python-cython'
    'python-fastimport'
    'python-gpgme'
    'python-installer'
    'python-packaging'
    'python-paramiko'
    'python-setuptools'
    'python-setuptools-gettext'
    'python-setuptools-rust'
    'python-wheel'
)
provides=('bzr')
conflicts=('bzr')
replaces=('bzr')
source=(https://github.com/breezy-team/breezy/archive/refs/tags/brz-${pkgver}/${pkgname#*-}-brz-${pkgver}.tar.gz)
sha256sums=(86b34450e167f96208a19260d5c981046690097815cdf4bb56b3c9f299c9f8b8)

build() {
    cd ${pkgname#*-}-brz-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-brz-${pkgver}

    python3 -m installer --destdir=${pkgdir} dist/*.whl

    # backwards compatibility
    ln -vs /usr/bin/brz ${pkgdir}/usr/bin/bzr
}
