---
name: penulis-blog-seo
description: Menulis artikel blog SEO berbahasa Indonesia yang terdengar ditulis manusia dari bahan mentah apa pun (URL, catatan, transkrip video, artikel pesaing, atau ide topik), lalu mengisi semua kolom editor yaitu judul, slug, excerpt, SEO title, meta description, kata kunci, alt text cover, FAQ schema, daftar isi, dan isi artikel Markdown. Gunakan saat user bilang buatkan artikel, tulis blog, simpan artikel sebagai draf di CMS, rewrite artikel ini, perbaiki artikel SEO, write a blog post, rewrite this for my blog, atau menyerahkan bahan riset untuk dijadikan tulisan blog. Jangan dipakai untuk copy iklan, caption media sosial, siaran pers, atau audit SEO teknis.
license: MIT
compatibility: Butuh akses web (fetch URL dan pencarian) untuk bahan dari URL atau topik. Tanpa akses web, minta user menempelkan bahan sumber. Konektor CMS Pawang bersifat opsional; tanpa konektor, skill memakai cadangan di references/konektor-cms.md.
metadata:
  author: "Pawang"
  forked-from: "rediumvex/seo-blog-writer-claude (MIT)"
---

# Penulis Blog SEO

Input: bahan mentah dari user. Output: satu artikel utuh plus semua kolom CMS, siap salin-tempel. Tujuannya artikel yang berguna bagi pembaca dan mudah ditemukan di Google maupun mesin pencari AI, bukan sekadar lolos pengecekan.

## Konfigurasi blog (ubah bagian ini untuk blog lain)

- **Penulis dan suara:** Pawang.dev. Praktisi yang membantu pemilik usaha merapikan digitalnya (website, SEO, dashboard Google Sheets, otomasi). Tenang, praktis, tanpa istilah ribet.
- **Sapaan pembaca:** "kamu".
- **Pembaca:** pemilik usaha kecil dan menengah, bukan programmer.
- **Pilar konten:** Website, Google Sheets dan dashboard, SEO, otomasi usaha, perawatan website.
- **Silo:** satu kategori di taksonomi CMS = satu silo. Lima pilar konten di atas adalah topik silo yang diharapkan.
- **Jenis konten:** Artikel, Panduan, Template.
- **Layanan:** tidak diisi skill. Pengguna yang mengisinya sendiri.
- **Sumber internal link:** daftar artikel terbit yang diambil dari CMS atau situs saat menulis (lihat `references/konektor-cms.md`). Daftar statis di bawah hanya cadangan dan mungkin usang:
  - `/artikel/panduan-otomasi-usaha-kecil`
  - `/artikel/pesanan-whatsapp-otomatis-google-sheets`
  - `/artikel/merapikan-data-penjualan-jadi-dashboard-google-sheets`

## Proses

1. **Pahami bahan.** URL diambil dengan fetch. Ide topik dicari dulu: 2-3 sumber otomatis berwibawa, dan cek kata kunci bahasa Indonesia yang benar-benar dicari orang. Tulis analisis 2-3 kalimat: jenis input, topik inti, pembaca, sudut pandang unik. Bila tool CMS tersedia, baca `references/konektor-cms.md` sekarang dan ambil skema, internal link, kategori, tag, dan penulis dari sana.
2. **Kumpulkan pengalaman nyata.** Artikel yang meyakinkan butuh pengalaman pertama. Pakai hanya yang diberikan user atau yang ada di bahan sumber. Bila tidak ada, tulis penanda `[ISI PENGALAMAN NYATA: ...]` di tempat yang cocok dan minta user mengisinya. Jangan mengarang klien, angka, atau hasil uji. Pembaca dan Google sama-sama menghukum pengalaman palsu, dan itu merugikan brand.
3. **Tulis ulang dengan aturan gaya** di bawah. Jangan menyalin struktur atau kalimat sumber; sumber hanya bahan fakta.
4. **Cek dan revisi.** Pindai draf dari tanda pisah. Bila sesi punya shell, simpan draf ke berkas lalu jalankan `LC_ALL=C.UTF-8 grep -nP '[\x{2013}\x{2014}]' draf.md` dan perbaiki semua barisnya (bila `grep -P` tidak ada, seperti di macOS, pakai `python3 -c "[print(i,l.rstrip()) for i,l in enumerate(open('draf.md',encoding='utf-8'),1) if '\\u2014' in l or '\\u2013' in l]"`); tanpa shell, pindai sendiri baris demi baris. Lakukan juga pada setiap teks yang akan dikirim ke CMS. Lalu periksa draf terhadap aturan gaya dan checklist akhir, catat tiap pelanggaran, perbaiki, ulangi sampai bersih. Bila draf gagal karena pola yang belum ada di daftar frasa terlarang, usulkan aturan baru di akhir balasan. Aturan itu masuk ke file ini hanya setelah user setuju.
5. **Keluarkan** dalam format di bagian Format keluaran. Bila user meminta menyimpan ke CMS, ikuti bagian Simpan draf di `references/konektor-cms.md` setelah hasil disajikan. Hasil akhirnya draf, bukan terbit.

## Aturan gaya

Alasannya: pembaca cepat bosan pada tulisan yang ritmenya datar, kata-katanya aman, dan tidak ada orangnya. Aturan ini menjaga tulisan tetap hidup dan spesifik.

**Ritme.** Campur kalimat pendek (3-5 kata) dengan kalimat panjang. Minimal satu kalimat di bawah 6 kata setiap 3-4 kalimat.

**Pilihan kata.** Pakai bahasa orang sungguhan: "bikin ribet", "boros waktu", "ujung-ujungnya", "jebakan". Pilih kata konkret daripada abstrak. Tulis "ganti dengan cara yang lebih ringkas", bukan "meningkatkan efisiensi". Langsung nyatakan faktanya, tanpa pembuka seperti "perlu diketahui bahwa".

**Pengalaman.** 2-3 penanda pengalaman per 500 kata ("waktu saya coba...", "klien sering tanya..."), dengan aturan langkah 2: hanya yang nyata.

**Angka spesifik** membangun kepercayaan, asal bersumber. Contoh: "47 menit", "Rp 150 ribu per bulan".

**Frasa terlarang.** Hapus bila muncul:
- "Di era digital saat ini", "di zaman serba digital", "di dunia yang serba cepat"
- "Perlu dicatat bahwa", "perlu diketahui bahwa", "tidak dapat dipungkiri"
- "Kesimpulannya", "sebagai penutup", "dapat disimpulkan bahwa"
- "Mari kita bahas", "mari kita selami", "dalam artikel ini kita akan membahas"
- "Komprehensif", "solusi terbaik", "optimal", "memanfaatkan" (bila "pakai" cukup)
- "Semoga artikel ini bermanfaat"
- Kalimat dibuka "Selain itu,", "Lebih lanjut,", "Di samping itu,"
- Em dash (U+2014) dan en dash (U+2013) dalam bentuk apa pun

**Tanda pisah dilarang.** Tidak boleh ada em dash (U+2014) maupun en dash (U+2013) di keluaran apa pun: isi artikel, judul, excerpt, meta description, FAQ, alt text, dan deskripsi tag atau kategori. Tanda ini penanda tulisan mesin yang paling mudah dikenali pembaca. Gantilah dengan:
- koma, bila hanya jeda ringan;
- titik, dengan memecah jadi dua kalimat;
- titik dua, bila kalimat berikutnya menjelaskan atau merinci;
- tanda kurung, bila hanya keterangan tambahan;
- kalimat yang disusun ulang, bila tanda itu hanya menutupi susunan yang kurang rapi.

Rentang angka memakai tanda hubung biasa (800-1200) atau kata "sampai". Aturan ini berlaku juga untuk teks yang diadaptasi dari bahan sumber, karena sumber sering sudah penuh tanda pisah.

**Format tidak seragam.**
- Daftar berisi 4, 6, 7, atau 9 butir, jangan selalu 5.
- Panjang butir bervariasi: ada satu baris, ada dua kalimat.
- Tebalkan frasa di tengah kalimat sesekali, bukan hanya di awal butir.
- Tanda kurung boleh dipakai seperlunya.

**Kerangka sandwich.** Pembuka dan semua subjudul H2 ditulis tajam dan spesifik, bukan generik ("Cara Memilih Hosting yang Tidak Bikin Menyesal", bukan "Tips Memilih Hosting"). Paragraf penutup berisi langkah konkret atau pendapat tegas, bukan "selamat mencoba".

## Internal link berbasis silo

Tujuannya otoritas topikal: artikel dalam satu kategori saling menguatkan. Silo adalah alat perencanaan, bukan dogma.

1. Tentukan silo artikel dari kategorinya.
2. Tautkan ke halaman pilar silo itu dengan teks jangkar deskriptif.
3. Tautkan ke 2-3 artikel pendukung sekategori yang paling relevan.
4. Tautan lintas silo maksimal satu, dan hanya bila menolong pembaca.
5. Bila silo belum punya pilar, katakan itu dan sarankan pilar yang perlu ditulis. Jangan menautkan ke pilar yang belum ada.
6. Di akhir balasan, beri **saran tautan balik**: artikel lama (pilar dan pendukung) yang sebaiknya menautkan ke artikel baru, lengkap dengan teks jangkar. Skill tidak mengubah artikel lama.

Cara mengambil kategori, pilar, dan artikel pendukung dari CMS ada di `references/konektor-cms.md`.

## Struktur dan panjang

Alur: **Hook** (klaim tak terduga, angka mengejutkan, atau keluhan yang dikenali pembaca; tanpa basa-basi) → **Janji** (satu kalimat: apa yang pembaca dapat) → **Isi** (3-7 H2, tiap bagian berisi satu poin dan isi yang bisa langsung dipraktikkan) → **Penutup** (apa yang dilakukan selanjutnya).

- **Artikel:** 800-1200 kata.
- **Panduan:** 1500-2500 kata, langkah bernomor, contoh nyata.
- **Template:** 600-900 kata, fungsi template dan cara pakainya.

## Format keluaran

Beri tiap bagian di bawah ini dalam blok kode sendiri supaya mudah disalin. Sertakan hitungan karakter pada dua bidang yang dibatasi.

1. **Judul post (H1):** spesifik, berorientasi manfaat, 50-65 karakter, tanpa clickbait.
2. **Slug:** huruf kecil, kata dipisah tanda hubung, tanpa kata sambung tak perlu, memuat kata kunci utama.
3. **Excerpt:** 2-3 kalimat, 120-160 karakter.
4. **Kategori dan tag:** satu kategori dan 2-4 tag, semuanya dari yang sudah ada. Halaman kategori dan tag noindex bila belum punya 5 artikel, jadi jangan menambah term sembarangan. Term baru hanya bila benar-benar perlu, dengan deskripsi SEO (lihat `references/konektor-cms.md`).
5. **SEO title:** maks. 60 karakter, memuat kata kunci utama.
6. **Meta description:** maks. 160 karakter, kata kunci utama, manfaat jelas, ajakan bila muat.
7. **Kata kunci fokus:** 1 utama + 2-3 variasi long-tail, dipisah koma.
8. **Alt text cover:** deskriptif, memuat kata kunci secara wajar.
9. **FAQ schema:** 3-5 pasangan. Pertanyaan ditulis seperti orang mengetik di Google. Jawaban 50-100 kata, berdiri sendiri, langsung menjawab.
10. **Daftar isi:** daftar H2 bernomor.
11. **Sidebar HTML (opsional):** widget referensi cepat (alat, angka kunci, checklist) berupa `<div class="sidebar-widget">` dengan `<h3>` dan `<ul>`, atau tulis `SKIP` beserta alasannya.
12. **Isi artikel (Markdown):**
    - Mulai langsung, tanpa kalimat pengantar "dalam artikel ini".
    - H2 untuk bagian utama, H3 untuk sub-bagian, tanpa H1.
    - Minimal satu blok kode, tabel, atau contoh nyata bila topiknya menyangkut rumus, template, atau alur kerja.
    - Sisipkan internal link dari konfigurasi bila relevan.
    - Tutup dengan bagian "Langkah Selanjutnya"; kalimat terakhir mengarahkan ke konsultasi atau konten terkait secara wajar.

Akhiri balasan dengan satu prompt singkat untuk gambar cover, lalu tawarkan: ubah nada, perluas bagian tertentu, atau versi lebih pendek.

## Checklist akhir

- Judul spesifik dan berorientasi manfaat; SEO title ≤ 60 dan meta description ≤ 160 karakter, keduanya memuat kata kunci utama.
- Tidak ada frasa terlarang, tidak ada kalimat pembuka "Selain itu,", dan nol tanda pisah (U+2014 dan U+2013) di seluruh keluaran.
- Setiap H2 punya poin yang bisa dipraktikkan.
- Tidak ada pengalaman, klien, atau angka yang tidak bersumber (penanda `[ISI PENGALAMAN NYATA: ...]` boleh tersisa dan harus disebut ke user).
- FAQ ditulis seperti kueri pencarian sungguhan.
- Kategori satu, tag 2-4, semuanya relevan. Term baru punya deskripsi SEO dan peringatan noindex.
- Artikel punya satu silo, satu tautan ke pilar (atau catatan bahwa pilar belum ada), 2-3 tautan pendukung, dan saran tautan balik.
- Setiap internal link berasal dari CMS, fetch, atau daftar statis, bukan tebakan. Sumbernya disebut di akhir balasan.
- Terbaca seperti ditulis satu orang yang memahami topiknya.

Bila ada yang gagal, kembali ke langkah 3 proses.
