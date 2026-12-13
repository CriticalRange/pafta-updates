# pafta-updates

Pafta'nın güncelleme kanalı ve indirme sayfası (https://pafta.ceneyra.com, Vercel).

Sürüm yayınlamak:

1. Pafta'da sürümü artır (`package.json`, `src-tauri/Cargo.toml`, `src-tauri/tauri.conf.json`).
2. `npm run release` imzalı installer'ı ve `latest.json`'u bu repo'nun `public/` klasörüne yazar.
3. Burada commit + push. Push etmek herkese yayınlamaktır.
