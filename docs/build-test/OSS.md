# Panduan Build OSS — Tema GDPlayer

> Aturan varian OSS (Apache-2.0) untuk `themes/gdplayer`. Aturan induk:
> `D:/laragon/www/gdplayer-beta/docs/build-test/OSS.md`.

## Aturan wajib

- Kirim source plain: jangan obfuscate untuk varian OSS.
- Jangan menambah nilai keamanan hardcoded; nilai yang masih diperlukan memakai nilai versi
  lama (apiSalt `GDPlayer`, hmacDerivationKey `F1zr9fUpzPBQLhmms8ZSVUrbnBCPq2o`).
- Tidak boleh ada validasi lisensi, akses `https://auth.gdplayer.to`, `gdplayer_license`,
  public key, atau `$epeMelemek`.
- Template tidak boleh menampilkan form aktivasi lisensi.

## Perubahan di repo ini

Tema ini tidak memanggil `isLicenseValid()`/`isPluginValid()`. Varian OSS = isi `src/`,
`backend/`, `frontend/`, `theme.json` apa adanya. `is_license_valid` dari core selalu `true`.

## Verifikasi

```powershell
rg -n "isLicenseValid|isPluginValid|gdplayer_license|auth\.gdplayer\.to|epeMelemek|kunciGaram|save-license" -g '!vendor' -g '!tests' -g '!stubs'
composer test
```
