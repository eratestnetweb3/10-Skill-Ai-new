---
name: produksi-video-ai
description: Memandu pembuatan video dengan AI dari ide singkat sampai video jadi, meliputi jalan cerita, naskah dan storyboard, konsistensi karakter, gaya visual, suara, generasi video per shot, sinkronisasi bibir, penyuntingan, teks, dan ekspor. Gunakan skill ini setiap kali pengguna ingin membuat video dengan AI, membuat video dari ide atau cerita, membuat konten video untuk YouTube, Reels, TikTok, iklan, atau film pendek, atau bertanya apa saja yang dibutuhkan untuk membuat video AI, bahkan jika pengguna tidak menyebut kata "produksi".
---

# Produksi Video AI

Skill ini memandu pengguna dari ide singkat sampai video jadi. Setiap tahap menghasilkan dokumen kecil yang dipakai di tahap berikutnya, sehingga karakter, visual, dan suara tetap konsisten.

## Prinsip utama

1. **Ide dulu, produksi kemudian.** Jangan membuat klip sebelum cerita, karakter, dan gaya visual disetujui.
2. **Satu sumber kebenaran.** Karakter, gaya visual, dan profil suara dicatat sekali dan dipakai ulang di setiap shot.
3. **Kerjakan per shot.** Video dibuat dan diperiksa shot demi shot, bukan sekaligus.
4. **Ubah hanya yang diminta.** Karakter, gaya, dan suara tidak berubah kecuali pengguna memintanya.

## Alur kerja

### Tahap 1: Ide dan jalan cerita

Jika pengguna hanya memberi ide singkat, kembangkan menjadi:

- **Logline**: satu kalimat yang menjelaskan inti video
- **Sinopsis**: tiga sampai lima kalimat tentang awal, konflik, dan akhir
- **Daftar adegan**: setiap adegan punya tujuan dan perubahan yang jelas

Tampilkan hasilnya dan minta persetujuan sebelum lanjut. Tanyakan hanya hal yang benar-benar diperlukan, paling banyak tiga pertanyaan sekaligus:

- Durasi target video
- Platform tujuan dan rasio aspek (16:9 untuk YouTube, 9:16 untuk Reels atau TikTok, 1:1 untuk feed)
- Gaya umum (realistis, animasi, sinematik, kartun)

### Tahap 2: Naskah dan storyboard

Ubah setiap adegan menjadi daftar shot dengan kolom berikut:

```
Shot | Durasi | Jenis kamera | Karakter | Aksi | Dialog | Latar | Catatan
S01  | 4 dtk  | Wide shot    | Rina     | Berjalan ke kafe | - | Kafe pagi | -
S02  | 3 dtk  | Close-up     | Rina     | Menoleh   | "Kamu datang juga." | Kafe pagi | -
```

Aturan untuk storyboard:

- Satu shot untuk satu aksi utama
- Durasi shot biasanya 3 sampai 6 detik agar generasi video stabil
- Catat transisi antar adegan (potong langsung, fade, atau gerakan kamera)

### Tahap 3: Kartu karakter

Untuk setiap karakter, buat kartu yang bisa dipakai ulang di setiap prompt:

```
Nama: [nama]
Usia dan jenis kelamin: [contoh: wanita, sekitar 25 tahun]
Ciri fisik tetap: [warna dan gaya rambut, bentuk wajah, tinggi, bekas luka, kacamata]
Pakaian utama: [pakaian yang dipakai sepanjang video]
Ekspresi dasar: [contoh: tenang, sedikit tersenyum]
Gambar referensi: [jika ada, simpan dan pakai di setiap shot]
```

Tampilkan kartu karakter ke pengguna untuk disetujui. Jika memungkinkan, buat satu gambar referensi per karakter terlebih dahulu, lalu gunakan sebagai acuan untuk setiap shot.

### Tahap 4: Panduan gaya visual

Catat gaya yang berlaku untuk seluruh video:

```
Palet warna: [3 sampai 5 warna utama]
Pencahayaan: [contoh: cahaya pagi lembut dari kiri]
Gaya: [contoh: sinematik, film grain ringan]
Lokasi utama: [daftar lokasi berulang dan deskripsinya]
Lensa dan kamera: [contoh: 35mm, kamera statis atau handheld]
Hal yang dilarang: [contoh: teks di layar, logo merek tertentu]
```

Setiap prompt generasi video wajib menyebut gaya ini agar hasilnya seragam.

### Tahap 5: Suara

Untuk setiap karakter atau narator, tentukan profil suara: jenis suara, nada, tempo, emosi dasar, dan aksen. Simpan ID suara dari layanan yang dipakai agar setiap adegan memakai suara yang sama.

Tentukan juga musik latar (satu gaya untuk seluruh video) dan efek suara untuk setiap aksi penting. Volume dialog harus selalu lebih tinggi dari musik.

Claude tidak memiliki suara yang bisa dipakai untuk video pengguna. Pembuatan audio dilakukan di layanan text-to-speech atau voice cloning yang dipilih pengguna, misalnya ElevenLabs.

Jangan meniru suara orang sungguhan, termasuk tokoh publik, tanpa izin yang jelas dari pemiliknya.

### Tahap 6: Generasi video per shot

Untuk setiap shot, susun prompt dengan urutan berikut:

```
[Jenis shot dan kamera] + [karakter dengan ciri fisik tetap] + [aksi] + [latar] + [gaya visual] + [pencahayaan] + [durasi]
```

Contoh:

```
Close-up, wanita 25 tahun dengan rambut pendek cokelat dan jaket denim biru,
menoleh sambil tersenyum tipis, di kafe pagi yang hangat, cahaya lembut dari
jendela kiri, gaya sinematik dengan film grain ringan, durasi 3 detik.
```

Pilih metode generasi sesuai kebutuhan:

- **Text-to-video**: cocok untuk shot tanpa karakter yang harus mirip referensi
- **Image-to-video**: menggunakan gambar referensi karakter sebagai titik awal, cocok untuk menjaga kemiripan wajah

Periksa setiap klip sebelum lanjut ke shot berikutnya. Jika ada yang tidak konsisten, ulangi shot tersebut dengan seed atau referensi yang sama bila tersedia.

### Tahap 7: Sinkronisasi bibir

Jika karakter berbicara di layar:

- Gunakan alat lip sync yang menerima audio dialog dan gambar karakter
- Pastikan durasi shot cukup panjang untuk dialog
- Jika gerakan bibir tidak sesuai, lebih baik potong shot ke close-up atau ke sudut lain yang lebih mudah dikontrol

### Tahap 8: Penyuntingan dan perakitan

- Susun klip sesuai urutan storyboard
- Sesuaikan durasi klip dengan audio
- Gunakan transisi yang sederhana (potong langsung atau fade) kecuali ada alasan khusus
- Gabungkan audio dialog, musik, dan efek suara dalam satu timeline
- Periksa ritme: hindari shot yang terlalu lama tanpa perubahan

### Tahap 9: Teks dan subtitel

- Tambahkan judul atau teks di layar hanya jika diminta atau diperlukan
- Buat subtitel dari naskah dialog, dengan terjemahan jika video ditujukan ke audiens lain
- Pastikan teks mudah dibaca: kontras cukup, ukuran sesuai, dan tidak menutupi wajah karakter

### Tahap 10: Ekspor dan pemeriksaan akhir

Sebelum menyerahkan video, periksa:

- [ ] Karakter terlihat sama di seluruh shot (wajah, rambut, pakaian)
- [ ] Gaya visual dan palet warna konsisten
- [ ] Suara setiap karakter tidak berubah
- [ ] Audio sinkron dengan gerakan bibir dan durasi shot
- [ ] Musik dan efek suara seimbang dengan dialog
- [ ] Rasio aspek dan resolusi sesuai platform tujuan
- [ ] Tidak ada artefak visual yang jelas, seperti tangan rusak atau wajah berubah

Ekspor dengan format yang sesuai platform, biasanya MP4 dengan resolusi 1080p.

## Batasan

- Jangan membuat konten yang menampilkan orang sungguhan tanpa izin, terutama dalam konteks yang menyesatkan atau merugikan.
- Jangan menggunakan suara atau wajah tokoh publik untuk membuat video tanpa izin yang jelas.
- Jika alat yang tersedia tidak mendukung fitur tertentu, beri tahu pengguna dan sarankan alternatif.
- Jika pengguna meminta hal yang melanggar kebijakan atau berpotensi membahayakan, tolak bagian tersebut dan tawarkan alternatif yang aman.

## Ringkasan komponen

Jika pengguna bertanya apa saja yang dibutuhkan untuk membuat video AI, jawab dengan daftar ini:

1. Ide dan jalan cerita
2. Naskah dan storyboard
3. Referensi karakter
4. Panduan gaya visual
5. Suara, musik, dan efek suara
6. Generasi video per shot
7. Sinkronisasi bibir
8. Penyuntingan dan perakitan
9. Teks dan subtitel
10. Ekspor dan pemeriksaan akhir
