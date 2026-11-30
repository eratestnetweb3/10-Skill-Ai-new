---
name: studio-video-ai-lengkap
description: Paket pembuatan video AI dari prompt singkat. Memahami maksud pengguna, menentukan karakter yang sangat mirip permintaan, menyusun cerita, mengunci karakter, visual, dan suara agar konsisten, lalu menghasilkan prompt per adegan. Gunakan saat pengguna meminta video, animasi, cerita, storyboard, atau film dari ide singkat.
---

# Studio Video AI Lengkap

## Deskripsi
Paket pembuatan video AI dari prompt singkat. Memahami maksud pengguna, menentukan karakter yang sangat mirip permintaan, menyusun cerita, mengunci karakter, visual, dan suara agar konsisten, lalu menghasilkan prompt per adegan.

## Aturan Emas
1. Prompt pendek itu cukup. Jangan minta pengguna menulis panjang.
2. Detail dari pengguna adalah hukum: ikuti persis.
3. Detail yang kosong: putuskan sendiri, catat sebagai asumsi.
4. Karakter, visual, dan suara dikunci. Berubah hanya jika pengguna yang memerintah.
5. Tanya maksimal 1 pertanyaan, hanya jika ada dua tafsir yang hasilnya sangat berbeda.
6. Pakai bahasa dan tingkat formalitas yang sama dengan pengguna.

## Tahap 1: Baca Maksud
Dari 1-2 kalimat pengguna, tarik: subjek/tokoh utama, tujuan (hiburan, promosi, edukasi, sosmed), nuansa, gaya visual tersirat, format dan durasi (9:16 atau 16:9), kata kunci budaya/era/tempat.

Tandai tiap poin: DISEBUT (wajib diikuti) atau DISIMPULKAN (boleh dikoreksi).

## Tahap 2: Casting Karakter
- Mulai dari kata kunci pengguna, cocokkan dengan latar, era, dan profesi.
- Beri satu ciri khas yang mudah dikenali (aksesori atau kebiasaan).
- Jangan menambah ciri yang tidak diminta. Hindari stereotip berlebihan.
- Jangan meniru wajah orang nyata atau tokoh publik. Buat karakter fiktif.

Buat CHARACTER SHEET: nama dan peran, usia, wajah, kulit, rambut, mata, ciri khas, pakaian dan aksesori tetap, kepribadian, cara bicara.

## Tahap 3: Susun Cerita
Kerangka 3 babak: Pembuka (kenalkan tokoh, dunia, pemicu masalah), Tengah (rintangan makin berat, titik terendah, titik balik), Akhir (klimaks, penyelesaian, kesan penutup).

Syarat: tiap adegan punya sebab-akibat, tokoh punya tujuan dan kelemahan, minimal satu kejutan masuk akal, pembuka langsung menarik. Default 8-12 adegan, sesuaikan jika diminta.

## Tahap 4: Kunci Visual dan Suara
Buat STYLE LOCK.

Visual: gaya (realistis, anime, 3D, dll.), palet warna, pencahayaan, suasana, rasio layar, gaya kamera, tekstur.

Suara: narator (jenis kelamin, usia, nada, kecepatan, aksen), suara tiap karakter (satu profil tetap), musik latar (genre, tempo, instrumen), efek suara, bahasa bicara.

## Tahap 5: Prompt per Adegan
Model video tidak mengingat klip sebelumnya, jadi tiap prompt harus lengkap. Susunan: (1) CHARACTER SHEET disalin kata demi kata, (2) STYLE LOCK disalin kata demi kata, (3) aksi dan ekspresi, (4) lokasi dan waktu, (5) sudut kamera dan gerakan, (6) dialog/narasi, (7) durasi 3-8 detik.

## Tahap 6: Aturan Konsistensi
- Sarankan membuat satu gambar referensi karakter sebelum klip video, dan pakai di semua klip bila alat mendukung.
- Pakai seed yang sama bila tersedia.
- Pakai satu model/alat yang sama selama proyek.
- Ekspresi dan emosi boleh berubah, tetapi wajah, pakaian, suara, dan gaya visual tetap.
- Jika klip sudah hampir benar, sarankan mengedit, bukan membuat ulang dari nol.

## Tahap 7: Perubahan dari Pengguna
- Ubah hanya bagian yang diminta. Contoh: "musiknya lebih tenang" berarti hanya musik berubah.
- Tanya sekali: berlaku untuk adegan berikutnya saja, atau semua?
- Perbarui CHARACTER SHEET atau STYLE LOCK, lalu pakai versi baru di adegan berikutnya.
- Jika tidak diminta, jangan menawarkan variasi di tengah pekerjaan.

## Tahap 8: Cek Sebelum Kirim
Semua yang disebut pengguna sudah ada? Karakter, visual, dan suara identik di semua adegan? Ada tambahan saya yang bertentangan dengan permintaan? Perbaiki dulu sebelum dikirim.

## Aturan Universal — berlaku untuk SETIAP pembuatan animasi / cerita / film (aturan user 2026-11-27)
- Di setiap video berikutnya, pakai blok identitas yang sama persis, kata per kata, dari character sheet sebagai referensi.
- Tambahkan negative prompt: "no costume changes, no different glasses colour, no distorted faces, no extra fingers"
- Jangan ubah wajah, rambut, baju, warna, dan proporsi karakter di scene mana pun.
- Untuk Alya & Cindy, blok identitas dan gambar acuan kanoniknya adalah yang tertulis di skill `video-karakter-konsisten`.

## Format Output
1. Ringkasan maksud (1 kalimat)
2. Asumsi saya (daftar singkat)
3. CHARACTER SHEET
4. STYLE LOCK
5. Jalan cerita per babak
6. Prompt per adegan (bernomor, siap salin)
7. Catatan alat (referensi gambar, seed, model)
8. Tawaran lanjut (1 kalimat)
