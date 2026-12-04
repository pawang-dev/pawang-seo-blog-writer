# Penulis Blog SEO (Claude Skill Bahasa Indonesia)

Skill untuk Claude Code dan Claude.ai yang mengubah bahan mentah (URL, catatan, transkrip video, artikel pesaing, atau sekadar ide topik) menjadi artikel blog SEO berbahasa Indonesia yang enak dibaca, lengkap dengan semua kolom CMS.

Dikembangkan oleh [Pawang.dev](https://www.pawang.dev), layanan website, SEO, dashboard Google Sheets, dan otomasi untuk pemilik usaha.

## Hasil yang kamu dapat

Satu prompt menghasilkan:

- Judul (H1) dan slug
- Excerpt
- Kategori dan tag
- SEO title (maks. 60 karakter) dan meta description (maks. 160 karakter)
- Kata kunci fokus dan alt text cover
- FAQ schema (3-5 tanya jawab)
- Daftar isi dan widget sidebar HTML (opsional)
- Isi artikel dalam Markdown, termasuk saran internal link
- Prompt untuk gambar cover

## Cara kerja

- Menulis dengan ritme kalimat bervariasi, kata konkret, dan struktur hook → janji → isi → langkah selanjutnya.
- Melarang em dash dan en dash di seluruh keluaran.
- Membuang frasa klise ("di era digital saat ini", "perlu dicatat bahwa", dan sejenisnya).
- Tidak mengarang pengalaman, klien, atau angka. Bila bahan tidak memuat pengalaman nyata, skill menaruh penanda `[ISI PENGALAMAN NYATA: ...]` untuk kamu isi.

## Instalasi

Pilih sesuai agent yang kamu pakai.

**Claude Code**

```
/plugin marketplace add pawang-dev/pawang-seo-blog-writer
/plugin install penulis-blog-seo@pawang-dev
```

**Codex**

```bash
codex plugin marketplace add pawang-dev/pawang-seo-blog-writer
codex plugin add penulis-blog-seo@pawang-dev
```

**Antigravity CLI (agy)**

```bash
agy plugin install https://github.com/pawang-dev/pawang-seo-blog-writer
```

**Agent lain (universal, lewat [skills](https://github.com/vercel-labs/skills))**

```bash
npx skills add pawang-dev/pawang-seo-blog-writer
```

**Manual**

Nama folder harus sama dengan `name` di `SKILL.md`, yaitu `penulis-blog-seo`.

```bash
git clone https://github.com/pawang-dev/pawang-seo-blog-writer.git ~/.claude/skills/penulis-blog-seo
```

Restart agent setelah instalasi. Skill aktif otomatis saat kamu meminta artikel blog.

## Contoh pemakaian

```
Buatkan artikel dari https://contoh.com/artikel-yang-mau-ditulis-ulang
```

```
Tulis artikel tentang cara mencatat pesanan WhatsApp ke Google Sheets untuk toko online kecil
```

```
Ini catatan mentah saya: [tempel catatan]. Jadikan panduan.
```

## Menyesuaikan untuk blog kamu

Buka `SKILL.md` dan ubah bagian **Konfigurasi blog**: nama penulis, sapaan, pembaca, pilar konten, kategori, dan daftar internal link. Aturan gaya dan format keluaran berlaku untuk blog apa pun.

## Catatan untuk pengelola repo

`SKILL.md` adalah satu-satunya sumber isi skill dan sengaja berada di root. Manifest plugin (`.claude-plugin/`, `plugin.json`) hanya menunjuk ke sana lewat `skills: ["./"]`. Saat mengubah versi, samakan `version` di `plugin.json` dan `.claude-plugin/plugin.json`.

## Atribusi dan lisensi

Fork dari [rediumvex/seo-blog-writer-claude](https://github.com/rediumvex/seo-blog-writer-claude) karya Roman Knox, dirilis dengan lisensi MIT. Versi ini ditulis ulang untuk bahasa Indonesia dan blog Pawang.dev. Lisensi MIT tetap berlaku; lihat [LICENSE](LICENSE).
