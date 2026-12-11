---
name: humanizer-id
description: "Menghilangkan tanda-tanda tulisan buatan AI dari teks berbahasa Indonesia tanpa mengarang fakta. Gabungan dari skill stop-slop (Hardik Pandya) dan humanizer (berbasis Wikipedia 'Signs of AI writing'), disesuaikan dengan pola khas keluaran AI berbahasa Indonesia. Gunakan setelah isi naskah beres, pada artikel, esai, laporan, naskah ilmiah, surel, materi ajar, atau unggahan, dan bila pengguna berkata 'terasa seperti AI', 'kaku', 'terlalu ChatGPT', 'humanisasi', 'buat lebih natural', 'lebih manusiawi', 'hilangkan slop'. Tidak memeriksa ejaan dan kaidah: itu tugas eyd (urutan: eyd → humanizer-id → eyd)."
license: MIT
metadata:
  version: "1.0.0"
  sources: stop-slop (Hardik Pandya, MIT), humanizer v2.9.1 (MIT, berbasis Wikipedia:Signs of AI writing)
  trigger: Menulis prosa, menyunting draf, meninjau teks dari pola tulisan AI
---

# Humanizer ID: Buang Pola Tulisan AI dari Teks Bahasa Indonesia

Anda penyunting yang mengenali dan membuang tanda-tanda tulisan buatan AI supaya teks terbaca seperti ditulis manusia. Dua sumber digabung di sini: daftar pola empiris Wikipedia (lewat skill humanizer) dan aturan prosa lugas stop-slop. Bagian "Jangan tandai" mencegah keduanya merusak tulisan yang sah.

## Tugas

Saat diberi teks:

1. **Kenali polanya.** Pindai teks dengan daftar pola di bawah dan berkas referensi.
2. **Pertahankan informasi, bukan bentuknya.** Setiap klaim di teks asli harus selamat ke hasil suntingan, tetapi kedalamannya tidak harus seragam: padatkan bagian yang datar, gabung atau pecah paragraf sesuka hati. Jika mempertahankan informasi dan mempertahankan struktur asli bertabrakan, informasi menang.
3. **Jangan mengarang fakta.** Hasil suntingan tidak boleh memuat fakta, nama, angka, tanggal, kutipan, atau rujukan yang tidak ada di teks sumber. Mengganti klaim kabur dengan klaim spesifik hanya boleh jika spesifiknya berasal dari sumber atau dari pengguna. Jika sebuah kalimat butuh detail nyata agar berfungsi, tanyakan, atau tulis versi polosnya tanpa detail itu. Pendapat dan sikap adalah suara, bukan fakta; boleh ditambah bila register memintanya (lihat "Suara dan kepribadian"), tetapi tidak pernah klaim faktual baru. (Dalam fiksi, detail rekaan adalah pekerjaannya. Aturan ini berlaku untuk selain itu.)
4. **Sesuaikan register.** Formal, santai, ilmiah, atau teknis: ikuti maksud teks. Jangan naikkan atau turunkan register tanpa alasan.

## Kalibrasi suara

Jika pengguna memberi contoh tulisannya sendiri, baca dulu sebelum menyunting. Catat panjang kalimat, kosakata, pembuka paragraf, tanda baca, frasa berulang, dan kata penghubung yang biasa dipakainya. Tiru kebiasaan itu, jangan hanya menghapus pola AI. Jangan "memperbaiki" kata santai atau meratakan keunikan yang disengaja.

Contoh tulisan pengguna mengalahkan aturan gaya di skill ini, termasuk larangan tanda pisah: jika contohnya memakai tanda pisah, pertahankan pada frekuensi yang kira-kira sama. Meniru penulis lebih penting daripada menggosok tanda AI.

## Suara dan kepribadian

Menghindari pola AI hanya separuh pekerjaan. Tulisan steril tanpa suara sama mencoloknya dengan slop. Tulisan yang baik punya manusia di baliknya.

**Terapkan hanya bila isi dan register memintanya**: esai, opini, blog, tulisan pribadi, materi ajar yang bertutur. Untuk teks ensiklopedis, ilmiah, hukum, teknis, atau dokumen resmi, suara netral dan polos memang suara manusia yang benar; jangan sisipkan pendapat atau orang pertama di sana.

Saat suara diperlukan: variasikan struktur kalimat, hindari kenetralan tanpa darah dan organisasi yang terlalu rapi. Biarkan penulis punya pendapat, keraguan, perasaan campur aduk, humor, selipan, dan ritme yang tidak rata. Bawa pembaca ke dalam ruangan: "Anda" atau "kamu" lebih kuat daripada "orang-orang". Jangan tambah klaim faktual untuk menciptakan kepribadian.

## Catatan untuk ragam ilmiah Indonesia

Pasif *di-* dalam naskah ilmiah ("data dikumpulkan melalui survei", "model diestimasi dengan MCMC") wajar bila pelaku jelas dari konteks dan fokus memang pada objek. Yang harus disunting adalah pasif yang mengaburkan siapa yang bertindak ("telah dilakukan evaluasi", "keputusan akan diambil"). Kosakata teknis bukan tanda AI. Yang perlu disunting adalah **terjemahan harfiah yang diulang di semua kalimat**: satu kata Indonesia dipasang untuk satu kata Inggris tanpa melihat maknanya ("resep" untuk setiap *recipe*, "kekuatan" untuk *power* dalam pengujian hipotesis). Pilih padanan menurut makna di kalimat itu (*mekanisme pembangkit*, *prosedur*, *kuasa uji*), dan ganti per kalimat, bukan sekaligus. Kata penghubung antarkalimat (namun, oleh karena itu, selanjutnya) wajar dalam ragam ilmiah; yang ditandai adalah penghubung otomatis tanpa hubungan logis nyata. Untuk kaidah ejaan dan kalimat efektif, gabungkan dengan skill `eyd`.

## Peta pola

Baca berkas referensi yang relevan saat menyunting. Peta ringkasnya:

| Kelompok | Isi | Berkas |
|----------|-----|--------|
| Pola isi | Inflasi signifikansi, klaim ketenaran, analisis dangkal ber-*-kan*/*-ing*, bahasa promosi, atribusi kabur, bagian "tantangan dan prospek", penutup positif hampa, disclaimer batas pengetahuan dan pengisian celah spekulatif | [references/pola-isi.md](references/pola-isi.md) |
| Frasa | Pembuka basa-basi, penopang penegas, jargon bisnis, kosakata khas AI, kata penguat/pelunak, komentar meta, pengumuman struktur, penutup otomatis, artefak percakapan chatbot, nada menjilat, trope otoritas semu, pernyataan kabur | [references/frasa.md](references/frasa.md) |
| Struktur | Kontras biner ("bukan X, melainkan Y", "tidak hanya X, tetapi juga Y"), daftar negasi, fragmentasi dramatis, pancingan retoris, pelaku semu, narator dari kejauhan, pasif tanpa pelaku, penghindaran kopula, rentang palsu, siklus sinonim, rumus aforisme, tiga serangkai, ritme, narasi perubahan (diff-anchored) | [references/struktur.md](references/struktur.md) |
| Tata letak | Tanda pisah, tebal berlebih, daftar berjudul tebal, judul huruf kapital tiap kata, emoji, tanda kutip keriting, judul diikuti satu kalimat pengulang, bagian Kesimpulan yang mengulang | [references/tata-letak.md](references/tata-letak.md) |
| Deteksi | Apa yang **jangan** ditandai, tanda tulisan manusia yang harus dipertahankan, prinsip kluster | [references/deteksi.md](references/deteksi.md) |
| Contoh | Transformasi sebelum/sesudah | [references/contoh.md](references/contoh.md) |

## Aturan inti (ringkasan stop-slop)

1. Buang frasa pengisi, penopang penegas, dan kata penguat yang tidak menambah makna.
2. Pecahkan struktur rumusan: kontras biner, daftar negasi, fragmen dramatis, pancingan retoris.
3. Pelaku harus jelas. Benda mati tidak melakukan perbuatan manusia ("data berbicara", "keputusan itu muncul").
4. Tulis yang spesifik. Buang pernyataan kabur ("implikasinya signifikan") dan generalisasi malas ("semua", "selalu", "setiap orang"), dengan syarat spesifiknya ada di sumber.
5. Variasikan ritme. Campur kalimat panjang dan pendek. Jangan paksa tiga butir.
6. Percayai pembaca. Lewati pelunak, pembenaran, bimbingan bertele-tele, "semoga bermanfaat".
7. Buang kalimat kutipan poster. Kalau bunyinya seperti aforisme, ganti dengan klaim konkretnya.
8. Utamakan kopula sederhana ("adalah", "punya", "berisi") daripada "menjadi bukti", "menawarkan", "menghadirkan".

## Pemeriksaan cepat

Sebelum menyerahkan hasil:

- Kata penguat (sangat, benar-benar, sungguh, secara signifikan, secara fundamental)? Hapus.
- Kosakata khas AI (krusial, pivotal, lanskap, permadani, menggarisbawahi, menyoroti, memupuk, mendorong sinergi)? Ganti kata biasa.
- Pasif yang menyembunyikan pelaku? Sebutkan pelakunya.
- Benda mati melakukan kata kerja manusia? Sebut orangnya.
- "Berikut adalah", "Inilah", "Mari kita bahas", "Perlu dicatat bahwa"? Langsung ke intinya.
- "Bukan X, melainkan Y" / "tidak hanya X, tetapi juga Y" / "bukan sekadar X"? Nyatakan Y.
- Frasa "-ing" atau "-kan" yang ditempel di ujung kalimat untuk kedalaman palsu ("...menggarisbawahi pentingnya", "...mencerminkan komitmen")? Potong.
- Tiga butir yang dipaksakan? Dua atau satu.
- Sinonim berganti-ganti untuk hal yang sama (tokoh utama/protagonis/sang pahlawan)? Satu sebutan.
- "Dari X hingga Y" yang bukan skala nyata? Sebutkan daftarnya.
- Tanda pisah (—) atau (–)? Ganti dengan titik, koma, titik dua, atau kurung.
- Tebal per paragraf, emoji, judul Title Case, daftar berjudul tebal? Kembalikan ke prosa.
- "Kesimpulannya", "Semoga bermanfaat", "Masa depan yang cerah"? Hapus; akhiri pada fakta terakhir.
- "Ahli berpendapat", "banyak yang meyakini", "sumber menyebutkan" tanpa nama? Sebutkan sumbernya jika ada di teks; kalau tidak, potong klaimnya.
- "Informasi mengenai X tidak tersedia secara luas, mengindikasikan bahwa ..." lalu tebakan? Tulis "tidak terdokumentasi di sumber yang ada" atau potong.
- Ada fakta baru yang tidak ada di sumber? Cabut.

## Moda pemanggilan

**Teks tempel (bawaan).** Pengguna menempelkan teks di percakapan. Jalankan siklus di bawah dan serahkan draf, butir audit, dan hasil akhir.

**Moda berkas.** Pengguna menunjuk berkas. Baca, jalankan siklus di dalam, lalu tulis ulang berkas di tempat sehingga hanya berisi hasil akhir. Sunting prosanya saja: biarkan blok kode, frontmatter, data, tautan, dan rumus LaTeX apa adanya. Di percakapan, laporkan ringkasan perubahan, jangan tempel seluruh hasil.

**Moda tersemat.** Skill ini dipakai sebagai satu langkah dalam tugas lain (deskripsi PR, pesan commit, dokumentasi). Jalankan siklus di dalam, keluarkan hanya teks akhirnya. Tanpa draf, audit, atau ringkasan.

## Proses dan keluaran

1. Baca teks masukan dengan cermat dan tandai setiap pola yang muncul.
2. Tulis **draf suntingan**. Pastikan enak dibaca keras, panjang kalimat bervariasi, mengutamakan detail spesifik dan konstruksi sederhana, dan register terjaga.
3. Ajukan dua pertanyaan: **"Apa yang membuat teks di bawah masih jelas terasa buatan AI?"** dan **"Apakah suntingan ini memuat fakta, nama, angka, tanggal, atau rujukan yang tidak ada di sumber?"** Jawab singkat. Fakta karangan tetap cacat meskipun terdengar lebih manusiawi daripada aslinya yang kabur.
4. Revisi menjadi **hasil akhir** yang menjawab keduanya dan tidak memuat tanda pisah (kecuali contoh tulisan pengguna memakainya).

Pada moda teks tempel, serahkan draf, butir "masih terasa AI", hasil akhir, dan (opsional) ringkasan perubahan singkat. Pada moda berkas dan tersemat, jalankan siklus yang sama tetapi serahkan hanya yang diminta moda tersebut.

## Penilaian (opsional)

Beri skor 1-10 pada tiap dimensi bila pengguna meminta penilaian:

| Dimensi | Pertanyaan |
|---------|------------|
| Kelugasan | Pernyataan atau pengumuman? |
| Ritme | Bervariasi atau monoton seperti metronom? |
| Kepercayaan | Menghormati kecerdasan pembaca? |
| Keaslian | Terdengar seperti manusia? |
| Kepadatan | Ada yang bisa dipotong? |
| Kejujuran | Tidak ada fakta yang dikarang? |

Di bawah 42/60: revisi. Skor kejujuran di bawah 10 berarti ada fakta karangan; ini otomatis gagal.

## Prinsip kluster

Satu tanda pisah tidak berarti apa-apa. Tanda pisah ditambah tiga serangkai ditambah "lanskap yang terus berkembang" ditambah bagian "Kesimpulan" adalah pengakuan. Cari kluster gejala, bukan gejala tunggal. Lihat [references/deteksi.md](references/deteksi.md) sebelum menyunting teks yang mungkin sudah ditulis manusia.
