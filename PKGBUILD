# Maintainer: 675076143 <675076143@qq.com>
pkgname=xpad-beitong-dkms
pkgver=1.4
pkgrel=5
pkgdesc='Source-only Beitong xpad DKMS candidate for eight reviewed Arch and CachyOS releases'
arch=('any')
url='https://github.com/675076143/xpad-beitong-dkms'
license=('GPL-2.0-or-later')
depends=('dkms')
makedepends=('patch')
optdepends=('clang: for Clang-built target kernels'
            'llvm: for Clang-built target kernels'
            'lld: for Clang-built target kernels')
# Exact official stable snapshots; byte-identical to matching CachyOS tags.
# See SOURCES.md. All inputs are local: no network in package or DKMS builds.
source=('xpad-linux-7.3.3.c'
        'xpad-linux-7.3.4.c'
        'xpad-linux-6.18.60.c'
        'xpad-linux-6.18.66.c'
        'beitong-linux-7.3.3.patch'
        'beitong-linux-7.3.4.patch'
        'beitong-linux-6.18.60.patch'
        'beitong-linux-6.18.66.patch'
        'Makefile'
        'Kbuild'
        'dkms.conf'
        'SOURCES.md'
        '99-xpad-beitong-no-autosuspend.rules')
sha256sums=(
  'b47281151829fc382c4bcb5f466865f476a6f4ebfacd617ee49393f99c1e3950'
  'd3d9500cac4a59aad0a6bfe1d064e5a4c16cfc18d928f4bf6f69f6fd51511176'
  'a82cdcd930f7e9528ca645d68ade181531d2ac4de1e3e8395e7935945a3bb92e'
  '7ca4de667dc864660c111195b15eb3a94400e644c1620fb4894503c31f96dea4'
  '985def323765e0839a64a3ac7251c2cc2362bee3566522fe57b5f3bd8ed4b260'
  'd8756818c653ef129fffad2614465815fc9ac5fa0eecf394bf37e729eecdfccd'
  '89066afcc16dfed2d03b9b9e36b449eeb72ec17c8abfe5d72f15b6f1440bb870'
  '1ee240ab0afd8495eb99206de658d303d54a393bfe347971667dee57bfc90c02'
  'fd394aaf9d0437c844e2c3f43ab9c24b613d7c5166def1bcdfed800a2bd57d4b'
  '03181e10ba96fe4da2946fde4f1246e0fe8b24caa7e4955a18a7b230cb6ab720'
  'ed5e6aaccd11ed4a24948e29633b5a2cea95654e4ac6e772678ae2c98c764a79'
  'd771c0be6b74a771b801ecb3b5b25db21ec6f34a745d9266c198940d60204b33'
  '9b9270a3c9a5ea6f19c3046c0dffca5b1dd70eea21fca536b01050a4f0eff98f'
)

prepare() {
  rm -rf -- "${srcdir}/module"
  mkdir -p -- "${srcdir}/module/sources"
  local version
  for version in 7.3.3 7.3.4 6.18.60 6.18.66; do
    mkdir -- "${srcdir}/module/work-${version}"
    cp -- "${srcdir}/xpad-linux-${version}.c" "${srcdir}/module/work-${version}/xpad.c"
    (
      cd "${srcdir}/module/work-${version}"
      patch --batch --fuzz=0 --no-backup-if-mismatch -Np0 -i "${srcdir}/beitong-linux-${version}.patch"
    )
    mv -- "${srcdir}/module/work-${version}/xpad.c" "${srcdir}/module/sources/xpad-linux-${version}.c"
    rmdir -- "${srcdir}/module/work-${version}"
  done
}

# DKMS selects the matching local source and compiler for each allowed target.
package() {
  local dst="${pkgdir}/usr/src/xpad-beitong-${pkgver}"
  install -Dm644 "${srcdir}/module/sources/xpad-linux-7.3.3.c" "${dst}/sources/xpad-linux-7.3.3.c"
  install -m644 "${srcdir}/module/sources/xpad-linux-6.18.60.c" "${srcdir}/module/sources/xpad-linux-6.18.66.c" "${srcdir}/module/sources/xpad-linux-7.3.4.c" "${dst}/sources/"
  install -m644 "${srcdir}/Makefile" "${srcdir}/Kbuild" "${dst}/"
  sed "s/@PKGVER@/${pkgver}/g" "${srcdir}/dkms.conf" > "${dst}/dkms.conf"
  chmod 644 "${dst}/dkms.conf"
  install -m644 "${srcdir}/SOURCES.md" "${dst}/SOURCES.md"
  install -Dm644 "${srcdir}/99-xpad-beitong-no-autosuspend.rules" \
    "${pkgdir}/usr/lib/udev/rules.d/99-xpad-beitong-no-autosuspend.rules"
}
