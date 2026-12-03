# Dashboard Visitor PLM — Site SSCP (GitHub Pages)

Versi **statis** Dashboard Visitor PLM untuk di-host di GitHub Pages.
Data per **3 Desember 2026**: **193 kunjungan** unik, **77 file eviden** (47 perusahaan).

## Cara deploy ke GitHub Pages

1. Buat repository baru di GitHub (mis. `dashboard-visitor-plm`), lalu push isi folder ini
   (`index.html` dan `README.md`) ke branch `main`.
2. Di repository: **Settings → Pages → Build and deployment → Deploy from a branch**,
   pilih branch `main` dan folder `/ (root)`, lalu **Save**.
3. Buka `https://<username>.github.io/dashboard-visitor-plm/`.

Tidak ada proses build dan tidak ada file biner — hero memakai ilustrasi SVG inline,
jadi halaman ini satu file `index.html` saja.

## Isi dashboard

- Hero ilustrasi SVG (excavator menuang batuan ke haul truck saat matahari terbenam),
  4 kartu angka: Total 193, Datang H-2 6, Perlu Diperpanjang 10, Sedang Aktif 11.
- Grafik: donat status, kunjungan per bulan (Sep 62, Okt 42, Nov 73, Des 16),
  perusahaan terbanyak (PT Sany Perkasa 28, PT United Tractors 13,
  PT Multitama Indonesia 13, PT LGMG 13, PT Darma Henwa TBC (KCP) 11).
- Daftar Datang 2 Hari Lagi (mulai 5 Des 2026, tombol "Salin Pengingat H-2"),
  Perlu Diperpanjang, dan Sedang Aktif.
- Tabel semua visitor dengan pencarian, filter status / perusahaan / bulan,
  dan tombol Unduh CSV.
- Eviden per perusahaan: tombol "Lihat file eviden" membuka pop-up berisi
  file PDF/ZIP asli beserta link Google Drive-nya. 4 perusahaan tidak punya
  file eviden: Kole Jaya Makmur, Luan Tire Indonesia, Sembrani Reka Teknik,
  Servistama Pro Indonesia.

## Penting: versi ini TIDAK sinkron antar pengguna

Tombol **Verifikasi Selesai** dan **Extra Hari (+/−)** di versi ini hanya
tersimpan di browser masing-masing pengunjung (`localStorage`). Perubahan
yang kamu buat **tidak terlihat** oleh orang lain yang membuka halaman ini.
Supaya verifikasi dan extra hari ke-update otomatis untuk semua orang yang
buka, dibutuhkan server + database bersama — itulah versi fullstack
Dashboard Visitor PLM di Muse, bukan versi GitHub Pages ini.

## Sumber data

- `Database_Visitor_PLM.xlsx`, sheet **Database Visitor**: 200 baris bernama
  → 6 baris duplikat persis digabung → 1 baris tanpa tanggal dilewati
  → **193 kunjungan unik**. Tanggal acuan status: 3 Des 2026.
- Folder Google Drive eviden (SSCP-HSE-FORM-01-R0 Pengajuan Visitor):
  77 file (76 PDF + 1 ZIP) dari 47 perusahaan; 41 grup
  perusahaan punya kunjungan tercatat, 6 grup tidak ada di
  data kunjungan (chakra jawara, indosat ooredo hutchison, pt ksb, sany rui, sis, srikandi flamboyan).
