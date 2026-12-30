# Panduan Versi 2 (versi 1 tetap berjalan)

1. Buat proyek Apps Script BARU, tempel isi `Kode-v2.gs`. Jangan jalankan setup.
2. Di Project Settings > Script Properties, salin `SS`, `FOLDER`, dan `GEMINI_KEY` dari proyek versi 1. Data dan akun dipakai bersama.
3. Di editor, jalankan fungsi `izin` di bawah (tambahkan sementara) untuk memberi izin:
   `function izin(){SpreadsheetApp.openById(P.getProperty('SS'));DriveApp.getRootFolder();MailApp.getRemainingDailyQuota();UrlFetchApp.fetch('https://google.com');}`
4. Deploy > New deployment > Web app (Execute as: Me, Access: Anyone). Salin URL /exec.
5. Ekstrak ZIP versi 2, tempel URL ke `js/config.js`, lalu push ke repository BARU dan aktifkan GitHub Pages.
6. Video AI memerlukan billing aktif pada Gemini API. Model bisa diganti lewat properti `GEMINI_VIDEO_MODEL`.

## Reset PIN admin
Di proyek versi 1, tambahkan file `ResetPin.gs`, jalankan `resetPinAdmin`, lalu lihat PIN baru di Execution log. Tidak perlu deploy ulang.
