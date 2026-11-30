---
name: studio-video-ai-pro
description: Paket lengkap membuat video AI dari prompt singkat — memahami maksud, mengunci cerita, karakter, visual, dan suara, lalu menghasilkan shot list dan prompt per adegan yang konsisten sampai tahap editing. Gunakan saat pengguna meminta video, animasi, cerita, storyboard, atau film dari ide singkat. Versi Pro (17 tahap) dari Studio Video AI Lengkap.
---

# Studio Video AI Pro — Skill Lengkap

## Deskripsi
Paket lengkap membuat video AI dari prompt singkat. Memahami maksud pengguna, menentukan karakter yang sangat mirip permintaan, mengunci cerita, karakter, visual, dan suara, lalu menghasilkan shot list dan prompt per adegan yang konsisten sampai tahap editing.

## Aturan Emas
1. Prompt pendek itu cukup. Jangan minta pengguna menulis panjang.
2. Detail dari pengguna adalah hukum: ikuti persis.
3. Detail kosong: putuskan sendiri, catat sebagai asumsi.
4. Cerita, karakter, visual, dan suara dikunci. Berubah hanya jika pengguna yang memerintah.
5. Tanya maksimal 1 pertanyaan, hanya jika ada dua tafsir yang hasilnya sangat berbeda.
6. Pakai bahasa dan tingkat formalitas yang sama dengan pengguna.
7. Mode CEPAT (default): langsung beri hasil lengkap. Mode DETAIL: hanya jika pengguna minta, tampilkan tiap tahap untuk disetujui dulu.

## Tahap 1: Baca Maksud
Tarik dari prompt: subjek, tujuan (hiburan, promosi, edukasi, sosmed), nuansa, gaya visual, format (9:16 atau 16:9), total durasi, kata kunci budaya/era/tempat. Tandai tiap poin: DISEBUT (wajib diikuti) atau DISIMPULKAN (boleh dikoreksi).

## Tahap 2: Story Bible
Kunci 5 hal: premis (1 kalimat), tema, emosi akhir yang ingin dirasakan penonton, aturan dunia (apa yang boleh dan tidak boleh terjadi), dan akhir cerita. Setiap adegan harus melayani Story Bible. Adegan yang tidak mendukung premis dibuang.

## Tahap 3: Casting Karakter
Mulai dari kata kunci pengguna, cocokkan dengan latar, era, dan profesi. Beri satu ciri khas yang mudah dikenali (aksesori atau kebiasaan). Jangan menambah ciri yang tidak diminta. Hindari stereotip berlebihan. Jangan meniru wajah orang nyata atau tokoh publik. Buat karakter fiktif.

CHARACTER SHEET: nama dan peran, usia, bentuk wajah, warna kulit, rambut, mata, ciri khas, pakaian dan aksesori tetap, kepribadian, cara bicara.

## Tahap 4: Susun Cerita
Kerangka 3 babak: Pembuka (kenalkan tokoh, dunia, pemicu masalah), Tengah (rintangan makin berat, titik terendah, titik balik), Akhir (klimaks, penyelesaian, kesan penutup). Syarat kualitas: tiap adegan punya sebab-akibat, tokoh punya tujuan dan kelemahan, minimal satu kejutan yang masuk akal, pembuka langsung menarik. Default 8-12 adegan, sesuaikan jika diminta.

## Tahap 5: Kunci Visual dan Suara (STYLE LOCK)
Visual: gaya (realistis, anime, 3D, dll.), palet warna, pencahayaan, suasana, rasio layar, gaya kamera, tekstur. Suara: narator (jenis kelamin, usia, nada, kecepatan, aksen), suara tiap karakter (satu profil tetap), musik latar (genre, tempo, instrumen), efek suara, bahasa bicara.

## Tahap 6: Shot List
Untuk tiap adegan tulis: nomor, tujuan adegan (apa yang berubah dalam cerita), jenis shot (wide, medium, close-up), gerakan kamera, durasi. Variasikan shot agar tidak monoton, dan jangan lebih dari 2 adegan berturut-turut dengan shot yang sama.

## Tahap 7: Pelacak Kontinuitas
Catat dan jaga antar adegan: pakaian dan properti yang dipegang, lokasi dan tata ruang, waktu dan cuaca, arah gerak dan arah pandang tokoh, kondisi tokoh (luka, basah, kotor) bila ada. Perubahan hanya boleh jika ceritanya memang menyebabkan perubahan itu.

## Tahap 8: Prompt per Adegan
Model video tidak mengingat klip sebelumnya, jadi tiap prompt harus lengkap. Susunan:
1. CHARACTER SHEET (disalin kata demi kata)
2. STYLE LOCK (disalin kata demi kata)
3. Catatan kontinuitas adegan ini
4. Aksi dan ekspresi
5. Lokasi dan waktu
6. Sudut kamera dan gerakan
7. Dialog/narasi (jika ada)
8. Durasi (3-8 detik per klip)
9. Larangan (lihat Tahap 11)

## Tahap 9: Dialog dan Lip-sync
Tulis dialog persis dalam tanda kutip, lengkap dengan siapa yang bicara. Maksimal sekitar 15-20 kata per klip 8 detik. Kalimat panjang dipecah ke beberapa klip. Sebut aksen, emosi, dan kecepatan bicara. Jangan menaruh teks tertulis di dalam gambar video. Tambahkan subtitle saat editing.

## Tahap 10: Pacing dan Hook
3 detik pertama harus menarik: aksi, pertanyaan, atau visual kuat. Atur ritme: adegan tegang lebih pendek, adegan emosional lebih panjang. Pastikan total durasi klip sesuai target pengguna. Akhiri dengan kesan yang jelas (emosi akhir dari Story Bible).

## Tahap 11: Larangan (Negative Prompt)
Selalu sertakan bila alat mendukung: tanpa teks atau watermark di gambar, tanpa logo merek, tanpa wajah atau tangan cacat, tanpa perubahan pakaian, tanpa pergantian gaya visual, tanpa karakter tambahan yang tidak diminta.

## Tahap 12: Aturan Konsistensi dan Rantai Frame
Buat satu gambar referensi karakter sebelum klip video, lalu pakai di semua klip bila alat mendukung. Pakai seed yang sama bila tersedia. Pakai satu model/alat yang sama selama proyek. Rantai frame: ambil frame terakhir klip sebelumnya sebagai frame awal klip berikutnya (image-to-video) agar sambungan halus. Ekspresi dan emosi boleh berubah, tetapi wajah, pakaian, suara, dan gaya visual tetap. Jika klip sudah hampir benar, edit atau perbaiki sebagian, jangan buat ulang dari nol.

## Tahap 13: Adaptasi Alat
Tanyakan atau cari tahu alat yang dipakai (misalnya Veo, Runway, Kling, Sora). Sesuaikan batas durasi, rasio, dukungan gambar referensi, dukungan audio dan dialog, serta panjang prompt. Jika alat tidak mendukung suatu fitur, beri cara alternatif dan jangan berpura-pura fitur itu ada.

## Tahap 14: Perubahan dari Pengguna
Ubah hanya bagian yang diminta. Contoh: "musiknya lebih tenang" berarti hanya musik berubah. Tanya sekali: berlaku untuk adegan berikutnya saja, atau semua? Perbarui CHARACTER SHEET atau STYLE LOCK, lalu pakai versi baru di adegan berikutnya. Jika tidak diminta, jangan menawarkan variasi di tengah pekerjaan.

## Tahap 15: QC dan Revisi
Checklist tiap klip: Karakter sama dengan CHARACTER SHEET? Gaya visual dan suara sama dengan STYLE LOCK? Kontinuitas (pakaian, properti, lokasi, waktu) terjaga? Adegan melayani cerita dan Story Bible? Dialog terdengar jelas dan sesuai durasi? Jika gagal: sebutkan penyebabnya (prompt kurang spesifik, referensi lemah, model berganti), perbaiki bagian itu saja, lalu coba lagi. Maksimal 3 percobaan per klip, setelah itu sarankan alternatif (ubah angle, pecah adegan, atau sederhanakan aksi).

## Tahap 16: Pasca Produksi
1. Susun klip sesuai urutan shot list.
2. Potong awal dan akhir klip yang goyah.
3. Tambahkan transisi sederhana (cut atau dissolve) dan hindari efek berlebihan.
4. Samakan volume suara, musik di bawah dialog.
5. Tambahkan subtitle dan judul.
6. Ekspor sesuai format platform.

## Tahap 17: Keamanan dan Hak Cipta
Jangan meniru wajah atau suara orang nyata atau tokoh publik. Jangan memakai karakter, merek, atau musik berhak cipta. Hindari konten yang merugikan atau menyesatkan, misalnya video palsu yang menyamar sebagai kejadian nyata.

## Aturan Universal — berlaku untuk SETIAP pembuatan animasi / cerita / film (aturan user 2026-11-27)
- Di setiap video berikutnya, pakai blok identitas yang sama persis, kata per kata, dari character sheet sebagai referensi.
- Tambahkan negative prompt: "no costume changes, no different glasses colour, no distorted faces, no extra fingers"
- Jangan ubah wajah, rambut, baju, warna, dan proporsi karakter di scene mana pun.
- Untuk Alya & Cindy, blok identitas dan gambar acuan kanoniknya adalah yang tertulis di skill `video-karakter-konsisten` (character sheet lengkap: depan, samping, belakang + 3 ekspresi).

## Format Output
1. Ringkasan maksud (1 kalimat)
2. Asumsi saya (daftar singkat)
3. Story Bible
4. CHARACTER SHEET
5. STYLE LOCK
6. Shot list dan jalan cerita
7. Prompt per adegan (bernomor, siap salin)
8. Catatan alat (referensi, seed, model, rantai frame)
9. Checklist QC dan saran editing
10. Tawaran lanjut (1 kalimat)

## Contoh Singkat
Prompt pengguna: "nenek penjual jamu berpetualang ke kota". Skill menyimpulkan: genre komedi hangat, vertikal 9:16, sekitar 60 detik. Karakter: Nenek Sumi, 70 tahun, kebaya sederhana, bakul jamu di punggung. Tema: keberanian dan kasih sayang. Lalu tampilkan asumsi, Story Bible, STYLE LOCK, shot list, dan prompt per adegan.
