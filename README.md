# Trayek Tol Sumbar dan Jalur Putus Bencana 2025

Dashboard 3D interaktif tentang trayek Tol Padang-Pekanbaru dan jalan yang rusak saat bencana hidrometeorologi akhir November 2025, dengan fokus Sumatera Barat. Disusun untuk tugas kelompok SP5103 Etika Pembangunan, Magister Studi Pembangunan SAPPK ITB.

**Demo:** https://poirotto.github.io/Trayek-Tol-Sumbar-dan-Jalur-Putus-Bencana-2025/

## Fitur

- Tiga tampilan: Sumatera, Sumatera Barat, dan Trayek Tol.
- Status enam seksi Tol Padang-Pekanbaru, linimasa 2018 sampai 2026, dan titik kasus pengadaan tanah atau tanah ulayat.
- Ruas dan titik jalan yang putus, rusak, atau tergenang saat bencana, termasuk 18 titik longsor survei GNSS di Lembah Anai.
- Peta tampak atas dengan citra satelit serta foto Lembah Anai dan Malalak.
- Tautan langsung ke sorotan tertentu lewat hash, misalnya `#tol`, `#tol-linimasa`, `#tol-seksi2`, `#lembah-anai`, atau `#terkepung`.

## Sumber data

Rilis BNPB, Kementerian PU (Ditjen Bina Marga, BPJT, BPJN Sumatera Barat), Setkab, Dinas BMCKTR Sumbar, Polda Sumbar, jurnal ilmiah, dan media arus utama. Daftar lengkap ada di tombol info (i) pada dashboard. Lokasi titik dan garis rencana tol bersifat perkiraan.

Peta dasar: batas provinsi dari [Indonesia GeoJSON 38 provinsi](https://github.com/denyherianto/indonesia-geojson-topojson-maps-with-38-provinces) (CC BY 4.0), jaringan jalan dari Natural Earth (domain publik), foto dari Wikimedia Commons (lisensi bebas). Lisensi MIT repo ini hanya berlaku untuk kode.

## Teknologi

Satu file HTML statis tanpa proses build. Three.js dan Leaflet dimuat dari CDN jsDelivr, sehingga halaman membutuhkan koneksi internet.

## Publikasi lewat GitHub Pages

Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save.
