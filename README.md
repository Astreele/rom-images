# rom-images (branch: `infinity-x`)

Base ROM partition images for the `galaxy-a52s-kernel` GitHub Actions workflow (`rom_images_repo` = `https://github.com/Astreele/rom-images`, `rom_images_branch` = `infinity-x`).

## Source ROM
- **Archive:** `Project_Infinity-X-4.2-a52sxq-27.11.2026-VANILLA-OFFICIAL.zip`
- **Device:** `a52sxq` (Samsung Galaxy A52s 5G, SM-A528B)
- **SDK:** `37` (Android 17)
- **Security patch:** `2026-11-01`
- **Build fingerprint:** `samsung/a52sxqxx/a52sxq:11/RP1A.200720.012/A528BXXSBGYI4:user/release-keys`

## Files
- `boot.img` (`100,663,296` bytes / 96 MiB)
- `vendor_boot.img` (`100,663,296` bytes / 96 MiB)
- `dtbo.img` (`25,165,824` bytes / 24 MiB)
- `metadata` (from `META-INF/com/android/metadata`)
- `SHA256SUMS`

All files are under GitHub's 100 MiB per-file limit (`git push` works without LFS; GitHub prints a soft warning for files > 50 MiB).
