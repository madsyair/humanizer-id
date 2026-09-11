# Humanizer ID

Skill untuk membuang tanda-tanda tulisan buatan AI dari teks berbahasa Indonesia tanpa mengarang fakta.

Gabungan dua skill:

- **[stop-slop](https://github.com/hardikpandya/stop-slop)** karya Hardik Pandya: aturan prosa lugas (pembuka basa-basi, kontras biner, pelaku semu, narator dari kejauhan, ritme).
- **humanizer** (v2.9.1) berbasis [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing): 33 pola empiris, bagian "jangan tandai", kalibrasi suara, dan aturan tidak mengarang fakta.

Keduanya disesuaikan dengan pola khas keluaran AI berbahasa Indonesia ("tidak hanya... tetapi juga", "di era digital ini", "semoga bermanfaat", "memainkan peran krusial", pasif tanpa pelaku) dan dengan konvensi ragam ilmiah Indonesia (pasif *di-* yang sah, kata penghubung antarkalimat, istilah teknis).

## Struktur

```
humanizer-id/
├── SKILL.md                  # Tugas, prinsip, moda pemanggilan, proses, daftar cek
├── references/
│   ├── pola-isi.md           # Inflasi signifikansi, promosi, atribusi kabur, pengisian celah
│   ├── frasa.md              # Frasa terlarang, kosakata AI, jargon, penutup otomatis
│   ├── struktur.md           # Kontras biner, pelaku semu, pasif, kopula, sinonim, aforisme
│   ├── tata-letak.md         # Tanda pisah, tebal, emoji, judul, daftar
│   ├── deteksi.md            # Apa yang jangan ditandai; tanda tulisan manusia
│   └── contoh.md             # 13 transformasi sebelum/sesudah
├── README.md
├── CHANGELOG.md
└── LICENSE
```

## Prinsip yang membedakan dari sekadar "hapus kata AI"

1. **Tidak mengarang fakta.** Mengganti "sejumlah kendala" dengan "dua kendala: X dan Y" hanya boleh jika X dan Y ada di sumber.
2. **Cari kluster, bukan gejala tunggal.** Satu tanda pisah bukan bukti. Lihat `references/deteksi.md`.
3. **Register menentukan suara.** Esai boleh berpendapat; laporan penelitian tetap netral. Pasif *di-* ilmiah dibiarkan.
4. **Contoh tulisan pengguna mengalahkan aturan skill.** Kalau penulisnya memakai tanda pisah, tiru.

## Mulai cepat

**Claude Code:** Tambahkan folder ini sebagai skill.

**Claude Projects:** Unggah `SKILL.md` dan folder `references/` ke pengetahuan proyek.

**Panggilan API:** Sertakan `SKILL.md` dalam system prompt; berkas referensi dimuat sesuai kebutuhan.

Pasangan yang disarankan: jalankan `humanizer-id` dulu, lalu `eyd` untuk ejaan dan kalimat efektif.

## Penulis

- Versi asli stop-slop: [Hardik Pandya](https://hvpandya.com)
- Versi asli humanizer: berbasis Wikipedia:Signs of AI writing (WikiProject AI Cleanup)
- Penggabungan dan adaptasi bahasa Indonesia: Achmad Syahrul Choir

## Lisensi

MIT. Isi yang diturunkan dari halaman Wikipedia tunduk pada CC BY-SA 4.0.
