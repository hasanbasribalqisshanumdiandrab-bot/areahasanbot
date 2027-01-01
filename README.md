# Dashboard Pencapaian 20 Toko Jember · Januari 2027

Spreadsheet sumber: https://docs.google.com/spreadsheets/d/15I-OHpo8oERVCdRIjLgFlLLUaP3X-Geiy-17G31X7Jo/edit?usp=sharing

## Upload ke GitHub Pages
1. Upload `index.html` dan `README.md` ke root repository.
2. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
3. Tunggu ±1 menit, buka link publik. Kalau masih tampilan lama, tekan Ctrl+F5.

Spreadsheet harus **Share → Siapa saja yang memiliki link → Viewer**.

## Aturan hitung
- PSM: akumulasi minggu berjalan (1–7, 8–15, 16–23, 24–31), target dari tab TARGET PSM WEEKLY.
- PWP & SERTIS: akumulasi periode 1–15 atau 16–31, target dari tab UPDATE TARGET PERIODE.
- New Member, Seger, Member: harian, target dari tab TARGET ACUAN.
- Ranking: rata-rata % capaian 6 indikator (tiap indikator maksimal dihitung 150%).
- Filter "s/d jam" berlaku untuk PSM, PWP, SERTIS, Seger di tanggal yang dipilih.
- Isi PSM/PWP/SERTIS/Seger per jam sebagai tambahan di jam itu, bukan angka kumulatif.
- Member % diisi per shift, contoh 55% atau 55.

## Poster & WhatsApp
- Poster (1620×2880) disiapkan otomatis setelah data tersinkron.
- **Kirim ke WA**: di HP membuka menu bagikan, pilih WhatsApp lalu grupnya. Jika tidak didukung, poster diunduh dan WhatsApp Web dibuka.
- Filter jam otomatis memakai jam terakhir yang sudah diisi.
- Di WhatsApp pilih kualitas **HD** agar tulisan tetap tajam.

## Ganti bulan
Ubah `ID`, `BULAN`, dan `YM` di blok `CFG` pada `index.html`.
