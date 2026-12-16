# SigapTrauma

Panduan saku trauma untuk dokter jaga IGD dan dokter umum. Aplikasi web (PWA) yang bisa dipasang di layar utama HP dan dipakai **tanpa internet** setelah dibuka sekali.

Isi:
- **Kasus**: 53 kartu ringkas (Kenali, Tatalaksana, Obat & dosis, Penunjang, Disposisi, Jebakan, dan bagian **Pedoman Indonesia**) dengan pencarian, filter sistem, dan favorit. Kartu dari pedoman Indonesia: Profilaksis tetanus, Rabies (GHPR), Gigitan ular berbisa, Ubur-ubur/tawon/ikan berbisa, Luka terbuka (vulnus), Trauma kimia mata, Tenggelam, Sengatan listrik, Heat stroke & pajanan dingin (tiga terakhir dari algoritme pra-RS 119, bukan tata laksana RS), Obat trauma di Fornas 2023, serta enam kartu mata dan THT dari PPK FKTP (benda asing konjungtiva, laserasi kelopak mata, hifema, benda asing telinga, benda asing hidung, epistaksis).
- **Alat**: GCS, kelas perdarahan & bolus, cairan luka bakar (Parkland + rule of nines), obat per berat badan, angka cepat anak, angka cepat umum, tautan rekap bab.
- **Bab**: ringkasan lengkap 13 bab sebagai rujukan, **Kartu**: kartu hafalan.

> **Catatan penting.** Alat bantu pengingat, bukan pengganti penilaian klinis, protokol rumah sakit, dan konsultasi DPJP. Isi diringkas dari ATLS® edisi ke-10 dan pedoman Kemenkes (lihat Sumber), belum direview spesialis; angka antar pedoman bisa berbeda (mis. Parkland 2 vs 3–4 mL, EDH 25 vs 30 cc), jadi ikuti protokol RS; cek ulang setiap dosis dan ambang angka. Aplikasi ini **bukan produk resmi** dan tidak berafiliasi dengan American College of Surgeons; ATLS adalah merek terdaftar pemiliknya. Tidak ada gambar, foto, atau algoritma asli ATLS di dalamnya.

## Cara menayangkan lewat GitHub Pages

1. Buat repositori baru di GitHub (mis. `sigaptrauma`). Pilih **Public** (GitHub Pages versi gratis butuh repositori publik).
2. Unggah **seluruh isi folder ini** (bukan folder pembungkusnya): `index.html`, `sw.js`, `manifest.webmanifest`, semua `bXX.json`, ikon `*.png`, `404.html`, dan berkas `.nojekyll`.
   - Di GitHub: **Add file → Upload files**, seret semua berkas, lalu **Commit changes**.
   - Pastikan `.nojekyll` ikut terunggah (berkas tersembunyi, isinya kosong).
3. Buka **Settings → Pages**. Di *Build and deployment* pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1–2 menit. Alamatnya: `https://NAMA-GITHUB.github.io/sigaptrauma/`.
5. Buka alamat itu di HP **sekali dengan internet** (tunggu sampai tampil penuh), lalu buka sekali lagi agar semua bab tersimpan untuk offline.
6. Pasang di layar utama: iPhone (Safari) → Bagikan → *Tambahkan ke Layar Utama*; Android (Chrome) → menu ⋮ → *Instal aplikasi*.

Memperbarui isi: unggah ulang berkas yang berubah. Bila `sw.js` berubah nomor versinya (`sigaptrauma-vN`; versi ini `v8`), HP akan mengambil versi baru otomatis.

## Mengganti nama / logo

- Nama muncul di: `index.html` (`<title>`, header, tab Info), `manifest.webmanifest` (`name`, `short_name`), `sw.js` (nama cache). Cari kata `SigapTrauma` dan ganti.
- Logo: `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` (logo kecil di header tertanam di `index.html`).
- Alternatif nama yang dipertimbangkan: SakuTrauma, JagaTrauma, TraumaSaku, SiagaBedah.

## Sumber Indonesia pada versi ini

Panduan Praktik Klinis bagi Dokter di FKTP (KMK HK.01.07/MENKES/1186/2022) · Pedoman Algoritme Kegawatdaruratan Medik NCC dan PSC 119 (KMK HK.01.07/MENKES/796/2019) · PNPK Tata Laksana Anestesiologi dan Terapi Intensif (KMK HK.01.07/MENKES/1541/2022) · Formularium Nasional (KMK HK.01.07/MENKES/2197/2023) · PNPK Tata Laksana Trauma (IKABI) · PNPK Tata Laksana Cedera Otak Traumatik (KMK 1600/2022) · PNPK Tata Laksana Luka Bakar (KMK 555/2019) · PNPK Penatalaksanaan Fraktur (KMK 270/2019) · Buku Saku Petunjuk Teknis Penatalaksanaan Kasus GHPR · Surat Edaran HK.02.02/C/508/2025 · Buku Pedoman Penanganan Gigitan, Sengatan Hewan Berbisa dan Keracunan Tumbuhan dan Jamur (2023).
Ringkasan memuat nomor halaman. PPK FKTP 2022 dibaca langsung dari PDF yang diunggah pemilik; dokumen lain dibaca lewat alat baca web. Bagian PNPK Fraktur masih berupa parafrase hasil baca otomatis: cek angkanya di dokumen asli. Antar-pedoman ada perbedaan (jadwal vaksin rabies, aturan TIG, rumus cairan luka bakar), keduanya ditampilkan di kartu. Dokumen 119, PNPK Anestesi, dan Fornas dibaca lewat alat baca web (ringkasan otomatis, bukan kutipan persis): cek halamannya. Kartu heat stroke, tenggelam, sengatan listrik, dan sambaran petir: bagian pra-RS dari algoritme 119, sedangkan tata laksana RS dari sumber non-Kemenkes yang diunggah pemilik: pedoman SCCM heat stroke (Crit Care Med 2025;53:e490-e497), ulasan Khosasih (Tarumanagara Med J 2025;7:410-420), dan artikel StatPearls (Drowning NBK430833, Electrical Injuries NBK448087, Lightning Injuries NBK441920). Pada v8 tiga artikel StatPearls (tenggelam NBK430833, sengatan listrik NBK448087, sambaran petir NBK441920) dicocokkan langsung dengan halaman NCBI Bookshelf lewat Chrome; target urin sengatan listrik di artikel asli adalah 1-2 mL/kgBB/jam (salah satu salinan yang dibaca sebelumnya menulis 0,5-1). Artikel itu bukan pedoman nasional dan belum ditinjau spesialis. PPK FKTP 2022 tidak memuat heat stroke, tenggelam, maupun gigitan ular. PNPK Penanganan Trauma 2011 belum dibaca (berkas tidak dapat dibuka). Kolom fasilitas Fornas tidak terbaca. Pada versi v7 seluruh kartu dikroscek ulang: kartu ATLS terhadap teks PDF ATLS, kartu PPK FKTP baris demi baris terhadap halaman PDF, kartu heat stroke terhadap PDF SCCM dan ulasan Khosasih, serta dokumen lain (PNPK, 119, Fornas, buku saku rabies, buku hewan berbisa) terhadap bacaan web ulang; kesesuaian dokumen web tetap bersifat bacaan otomatis.

## Dukungan

Tautan Saweria ada di tab Info. Aplikasi ini gratis dan tanpa iklan.

## Catatan teknis

Berkas statis murni (HTML + JSON), tanpa server. Pencarian dan favorit berjalan di perangkat; favorit disimpan di penyimpanan lokal browser (awalan `sg_`).
