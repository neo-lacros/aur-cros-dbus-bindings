# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-dbus-bindings
pkgver=0.0.1
pkgrel=1
pkgdesc='ChromiumOS D-Bus C++ bindings generator from XML introspection specifications'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/chromeos-dbus-bindings'
license=('BSD-3-Clause')
depends=()
makedepends=('go' 'git')
options=('!lto')

_go_cmp_ver='0.5.6'
_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  if [[ -n "${CROS_LOCAL_SRC:-}" ]]; then
    if [[ -d "${CROS_LOCAL_SRC}/tree/src/platform2/chromeos-dbus-bindings/go" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/tree/src/platform2"
    elif [[ -d "${CROS_LOCAL_SRC}/src/platform2/chromeos-dbus-bindings/go" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/src/platform2"
    elif [[ -d "${CROS_LOCAL_SRC}/platform2/chromeos-dbus-bindings/go" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/platform2"
    elif [[ -d "${CROS_LOCAL_SRC}/chromeos-dbus-bindings/go" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}"
    fi
  fi
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=()
  sha256sums=()
else
  source=(
    "platform2::git+https://chromium.googlesource.com/chromiumos/platform2#branch=main"
    "go-cmp-${_go_cmp_ver}.tar.gz::https://github.com/google/go-cmp/archive/refs/tags/v${_go_cmp_ver}.tar.gz"
  )
  sha256sums=(
    'SKIP'
    'cba2118596f694c135b3f3d6fe49b73ca2a7882aa4d7f346e341cb106afce5f1'
  )
fi

prepare() {
  local src_dir="${srcdir}/platform2"
  _resolve_local_src
  if [[ -n "${_local_src_dir}" ]]; then
    src_dir="${_local_src_dir}"
  fi

  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work/chromeos-dbus-bindings"

  install -Dm644 "${src_dir}/LICENSE" "${srcdir}/work/LICENSE"
  install -Dm644 "${src_dir}/chromeos-dbus-bindings/README.md" "${srcdir}/work/chromeos-dbus-bindings/README.md"
  tar -C "${src_dir}/chromeos-dbus-bindings" \
    --exclude='./go/coverage_result' \
    --exclude='*.git*' \
    -cf - go | tar -C "${srcdir}/work/chromeos-dbus-bindings" -xf -

  if [[ -d "${srcdir}/go-cmp-${_go_cmp_ver}" ]]; then
    mkdir -p "${srcdir}/work/chromeos-dbus-bindings/go/src/github.com/google"
    rm -rf "${srcdir}/work/chromeos-dbus-bindings/go/src/github.com/google/go-cmp"
    cp -a "${srcdir}/go-cmp-${_go_cmp_ver}" \
      "${srcdir}/work/chromeos-dbus-bindings/go/src/github.com/google/go-cmp"
  fi
}

build() {
  unset GOFLAGS
  export GO111MODULE=off
  export GOPATH="${srcdir}/work/chromeos-dbus-bindings/go"
  export GOCACHE="${srcdir}/gocache"
  export CGO_ENABLED=0
  export GOPIE=0

  go build -v -trimpath \
    -o "${srcdir}/go-generate-chromeos-dbus-bindings" \
    go.chromium.org/chromiumos/dbusbindings/cmd/generator
}

check() {
  unset GOFLAGS
  export GO111MODULE=off
  export GOPATH="${srcdir}/work/chromeos-dbus-bindings/go"
  export GOCACHE="${srcdir}/gocache"
  export CGO_ENABLED=0
  export GOPIE=0

  go vet \
    -unusedresult.funcs=errors.New,errors.Wrap,errors.Wrapf,fmt.Errorf,fmt.Sprint,fmt.Sprintf,sort.Reverse \
    go.chromium.org/chromiumos/dbusbindings/cmd/generator \
    go.chromium.org/chromiumos/dbusbindings/serviceconfig
  go test -short go.chromium.org/chromiumos/dbusbindings/serviceconfig

  if [[ -d "${GOPATH}/src/github.com/google/go-cmp" ]]; then
    go vet \
      -unusedresult.funcs=errors.New,errors.Wrap,errors.Wrapf,fmt.Errorf,fmt.Sprint,fmt.Sprintf,sort.Reverse \
      go.chromium.org/chromiumos/dbusbindings/...
    go test -short go.chromium.org/chromiumos/dbusbindings/...
  fi

  local help_out
  help_out="$("${srcdir}/go-generate-chromeos-dbus-bindings" --help 2>&1)"
  grep -Fq -- '-adaptor' <<< "${help_out}"
  grep -Fq -- '-proxy' <<< "${help_out}"
  grep -Fq -- '-mock' <<< "${help_out}"
  grep -Fq -- '-method-names' <<< "${help_out}"
  grep -Fq -- '-service-config' <<< "${help_out}"

  local tmp_xml="${srcdir}/smoke.xml"
  local tmp_cfg="${srcdir}/smoke_service_config.json"
  local tmp_adaptor="${srcdir}/smoke_adaptor.h"
  local tmp_proxy="${srcdir}/smoke_proxy.h"
  local tmp_mock="${srcdir}/smoke_mock.h"
  local tmp_methods="${srcdir}/smoke_methods.h"
  cat > "${tmp_cfg}" <<'EOF'
{
  "service_name": "org.chromium.SmokeService"
}
EOF
  cat > "${tmp_xml}" <<'EOF'
<?xml version="1.0" encoding="UTF-8" ?>
<node name="/org/chromium/SmokeTest">
  <interface name="org.chromium.SmokeTest">
    <method name="Ping">
      <arg name="in" type="s" direction="in"/>
      <arg name="out" type="s" direction="out"/>
    </method>
  </interface>
</node>
EOF
  "${srcdir}/go-generate-chromeos-dbus-bindings" \
    -service-config="${tmp_cfg}" \
    -adaptor="${tmp_adaptor}" \
    -proxy="${tmp_proxy}" \
    -mock="${tmp_mock}" \
    -proxy-path-for-mocks="smoke_proxy.h" \
    -method-names="${tmp_methods}" \
    -use-adaptor-method \
    "${tmp_xml}"
  grep -Fq 'class SmokeTestInterface' "${tmp_adaptor}"
  grep -Fq 'class SmokeTestProxyInterface' "${tmp_proxy}"
  grep -Fq 'org.chromium.SmokeService' "${tmp_proxy}"
  grep -Fq 'class SmokeTestProxyMock' "${tmp_mock}"
  grep -Fq '#include "smoke_proxy.h"' "${tmp_mock}"
  grep -Fq 'kPingMethod' "${tmp_methods}"
}

package() {
  install -Dm755 "${srcdir}/go-generate-chromeos-dbus-bindings" \
    "${pkgdir}/usr/bin/go-generate-chromeos-dbus-bindings"
  install -Dm644 "${srcdir}/work/chromeos-dbus-bindings/README.md" \
    "${pkgdir}/usr/share/doc/${pkgname}/README.md"
  install -Dm644 "${srcdir}/work/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
