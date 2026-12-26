# bimofakot/.github

Repositori pusat ekosistem **Massbim Dev (`bimofakot`)** yang menyediakan:

1. **Reusable Workflows (`workflow_call`)** untuk CI dan rilis aplikasi Android lintas repositori.
2. **Community Health Files** default (`SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, template Pull Request, dan template Issue) yang otomatis berlaku ke repositori publik `bimofakot` yang belum memiliki versi lokalnya sendiri.

## Daftar Reusable Workflows

| Workflow | Fungsi |
| :--- | :--- |
| `.github/workflows/reusable-app-ci.yml` | CI seragam aplikasi Android (Setup JDK Temurin, `gradle/actions/setup-gradle@v6`, opsi `ktlintCheck` / `detekt` / `lintDebug`, `:app:testDebugUnitTest`, `:app:assembleDebug`, dan ringkasan warning kompiler `w:`). |
| `.github/workflows/reusable-app-release-github.yml` | Rilis APK GitHub dari masing-masing repo aplikasi pemanggil (baca `version.properties`, unit test pra-rilis, dekode keystore sementara `chmod 600`, `SHA256SUMS.txt`, opsi `version.json` 8 field kanonik, `softprops/action-gh-release@v3`, dan ringkasan 3 status). |

## Aturan Pemanggilan (ADR-07)

Seluruh repositori aplikasi pemanggil wajib mengikuti standar keamanan berikut:

- **Wajib pin versi immutable:** gunakan **commit SHA penuh (40 karakter)** atau tag immutable (contoh: `@<commit-sha> # v0.1.0`), **jangan** memanggil `@main`.
- **Tanpa `secrets: inherit`:** oper *named secrets* (`SIGNING_KEYSTORE_BASE64`, `SIGNING_STORE_PASSWORD`, `SIGNING_KEY_ALIAS`, `SIGNING_KEY_PASSWORD`) secara eksplisit pada workflow rilis.
- **Izin minimal (*least privilege*):** gunakan `permissions: contents: read` di tingkat workflow; izin `contents: write` hanya diberikan di job rilis.
- **Anti *script injection*:** semua `inputs.*` dan `${{ ... }}` dioper lewat `env:`, tidak pernah diinterpolasi langsung ke script shell.
- **Rilis tetap di repo pemanggil:** APK, `SHA256SUMS.txt`, `version.json`, tag `vX.Y.Z`, dan secret signing tidak disimpan di repositori ini.

## Contoh Pemanggilan CI

```yaml
jobs:
  ci:
    uses: bimofakot/.github/.github/workflows/reusable-app-ci.yml@<commit-sha-40-karakter> # v0.1.0
    with:
      run-ktlint: false
      run-detekt: false
      run-lint: true
      run-unit-test: true
      build-debug: true
```

## Contoh Pemanggilan Rilis GitHub

```yaml
jobs:
  release:
    uses: bimofakot/.github/.github/workflows/reusable-app-release-github.yml@<commit-sha-40-karakter> # v0.1.0
    permissions:
      contents: write
    with:
      apk-name-prefix: "MassVoid"
      generate-version-json: true # set false untuk aplikasi offline-only (mis. AdHunter)
    secrets:
      SIGNING_KEYSTORE_BASE64: ${{ secrets.SIGNING_KEYSTORE_BASE64 }}
      SIGNING_STORE_PASSWORD: ${{ secrets.SIGNING_STORE_PASSWORD }}
      SIGNING_KEY_ALIAS: ${{ secrets.SIGNING_KEY_ALIAS }}
      SIGNING_KEY_PASSWORD: ${{ secrets.SIGNING_KEY_PASSWORD }}
```

## Lisensi

Dilisensikan di bawah lisensi **MIT**.
