# Panduan Distribusi Tema GDPlayer

> Langkah membuat kode distribusi closed source untuk tema GDPlayer (`themes/gdplayer`)

| Variabel  | Nilai                                                                           |
| --------- | ------------------------------------------------------------------------------- |
| `$ORIGIN` | `D:/laragon/www/gdplayer-beta/themes/gdplayer`                                  |
| `$DIST`   | `D:/laragon/www/gdplayer-beta-dist/themes/gdplayer`                             |
| `$TOOL`   | `D:/laragon/www/yakpro-po`                                                      |
| `$BACKUP` | `E:/Data Pribadi/Backup Website/_GDPlayer/_backup/obfuscate/gdplayer/{version}` |

## Status tool

Repo ini **belum** punya `obfuscate.bat`/`yakpro-po.cnf`. Sebelum rilis closed source,
tambahkan keduanya dengan menyalin dari `themes/dlhd` lalu sesuaikan `$ORIGIN`, `$DIST`,
`$BACKUP`, dan daftar file kirim (`src/`, `backend/`, `frontend/`). Pola lengkap:
`themes/dlhd/docs/build-test/distribution.md`.

## Langkah

1. Sinkronkan versi: `composer.json` -> `version`, `theme.json` -> `version`,
   `yakpro-po.cnf` -> `Version:` pada `user_comment`.
2. Jalankan `$ORIGIN/obfuscate.bat` (foreground). Staging `$DIST/../.obfuscate-stage`
   dihapus setiap run; setiap run = obfuscate penuh.
3. Di `$DIST`: `composer update --no-dev`, lalu hapus `require-dev` dan script dev dari
   `$DIST/composer.json`.
4. Hapus dev tooling di `$DIST/`: `sonar-project.properties`, `.scannerwork/`,
   `phpstan.neon.dist`, `phpcs.xml.dist`, `phpunit.xml.dist`, `.php-cs-fixer.dist.php`,
   `tests/`, `docs/`, `logs/`.
5. Jangan pernah mirror-copy (`robocopy /MIR`, `rsync --delete`).

## Verifikasi

- Tidak ada file sumber plain di `$DIST/src/`; hasil obfuscate satu baris dan `php -l` bersih.
- `theme.json`, `backend/`, `frontend/`, `vendor/` produksi ada di `$DIST`.
- Tidak ada secret, test, atau artefak build di `$DIST`.
- Tanpa obfuscate, source plain tidak boleh dirilis sebagai closed source.
