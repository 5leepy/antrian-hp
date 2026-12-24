# AntriCas — PWA Antrean SPKLU Taksi Listrik

[English](./README.md) · **Bahasa Indonesia**

Aplikasi Progressive Web App (PWA) *mobile-first* untuk manajemen antrean pengisian daya taksi listrik (EV) di SPKLU — dirancang khusus untuk efisiensi operator lapangan di kondisi sinyal lemah dengan antarmuka *Indigo Steel* dan *QR handoff* tanpa server.

- **Studi Kasus:** [nadir.my.id](https://nadir.my.id)
- **Pembuat:** [Nadir Nahdi (@5leepy)](https://github.com/5leepy)

## Konsep Utama

- **Indigo Master Call:** Tombol panggil utama yang mencolok di tengah alur kerja untuk memanggil taksi berikutnya secara instan.
- **Smart Dispatch Dashboard:** Visualisasi 12 Nozzle (6 Dispenser) dengan indikator LED status (`Charging`, `Ready`, `Maintenance`).
- **Sistem Undo 7 Detik:** Perlindungan 7 detik untuk membatalkan aksi yang tidak sengaja (`Selesai`, `Batal`, `Panggil`) saat shift padat.
- **Seamless QR Handoff (Tanpa Server):** Kompresi dan transfer seluruh state antrean aktif (`lz-string` + QR code/scanner) ke HP operator shift berikutnya dalam hitungan detik — tetap andal meski koneksi seluler minim.

## Stack

- Next.js (App Router) + React + TypeScript
- Tailwind CSS + `lucide-react` + `date-fns`
- `lz-string` + `qrcode.react` + `@yudiel/react-qr-scanner`

## Menjalankan Lokal

```bash
npm install
npm run dev
```