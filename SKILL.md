---
name: ngatmay-style
description: "Bikin video motion graphic vertikal 9:16 gaya Ngatmay AI dari voice-over: toy figure, brick world, kinetic typography, illustrated story — lengkap subtitle dan efek suara. Gunakan saat user minta video bergaya Ngatmay AI, video dari suara, atau visual motion graphic untuk TikTok/Reels/Shorts."
---

# Ngatmay Style — Video Motion Graphic dari Suara

Skill ini membuat video bergaya Ngatmay AI: suara masuk, adegan tersusun otomatis, keluar video vertikal lengkap subtitle dan efek suara.

## Gaya visual Ngatmay (pilih satu tema per video)

1. **Toy figures** — figur mainan 3D di dunia miniatur. Karakter kecil, warna cerah, latar sederhana. Paling cocok untuk cerita dan penjelasan yang butuh tokoh.
2. **Brick world** — dunia dari balok susun (gaya Lego). Bentuk kotak-kotak, warna solid, gerakan patah-patah yang lucu.
3. **Kinetic typography** — teks besar yang bergerak mengikuti suara. Satu kata kunci per layar, muncul tepat saat diucapkan.
4. **Illustrated story** — gambar ilustrasi flat 2D, adegan berganti tiap kalimat. Paling cocok untuk cerita dan dongeng.
5. **Lyric video** — lirik lagu tampil besar di layar, sinkron dengan musik.

Satu video = satu tema. Jangan campur tema dalam satu video.

## Aturan (berlaku untuk semua video)

- Karakter semuanya COWO, tanpa tokoh cewek.
- Jangan pakai nama orang di naskah — pakai "kamu".
- Video 9:16, 1080x1920, 30fps.
- Caption/subtitle TIDAK boleh delay dari kata yang diucapkan — sinkron ketat, pakai Whisper word timestamps, jangan estimasi.
- Font bagus (Fredoka Bold/SemiBold), warna cerah dan vivid, jangan pudar.
- Gaya harus bagus banget — jangan canggung, jangan kaku.
- Satu adegan = satu ide. Satu kalimat naskah = satu adegan.
- Musik latar pelan (ducking saat VO bicara), audio akhir -16 LUFS.
- End screen maksimal 3 detik.

## Alur produksi

1. **Naskah** — tulis naskah dulu, gaya percakapan, buka dengan "Kalo kamu...". Pecah jadi adegan, satu adegan satu kalimat.
2. **Voice-over** — rekam atau generate VO dari naskah. Pad 0,5 detik silence di awal supaya suku kata pertama tidak terpotong.
3. **Word timestamps** — jalankan Whisper di VO, simpan `words.json` (kata + waktu mulai + waktu selesai). Ini yang dipakai untuk sinkron subtitle dan gerakan teks.
4. **Pilih tema** — tanya user kalau belum jelas, atau pilih yang paling cocok dengan isi naskah.
5. **Render adegan** — tema 3D (toy figures, brick world) dirender dengan Three.js; tema teks (kinetic typography, lyric) dirender dengan teks bergerak; tema ilustrasi dengan gambar flat 2D.
6. **Subtitle + SFX** — bakar subtitle per kata dari `words.json` (kata aktif warna kuning), tambah efek suara yang cocok tiap adegan.
7. **QC** — cek 3-4 frame akhir: tempat, material, dan manusia harus jelas; subtitle tidak telat; tidak ada teks yang terpotong. Perbaiki yang gagal, render ulang adegan itu saja.
8. **Kirim** — kirim versi chat (CRF 26, sekitar 12 MB) + thumbnail dari frame asli video.

## Dua jalur pemakaian

- **Jalur kode (Claude Code / Vibe):** render langsung dengan Three.js + ffmpeg, seperti skill stikman dan video-kinetik. Gratis, tapi butuh komputer.
- **Jalur Ngatmay AI (ngatmayai.com/playground):** upload VO ke Playground, pilih tema, AI yang susun adegannya. Jalan di browser HP. Berbayar voucher: 30 menit Rp49.000, 60 menit Rp79.000, 90 menit Rp99.000; video 90 detik makan sekitar 1,5 menit voucher (sekitar Rp1.650-Rp2.450). Voucher berlaku 3-7 hari, tidak ada paket gratis.

## Yang TIDAK boleh dilakukan

- Jangan mengubah naskah user tanpa izin.
- Jangan menambah tokoh, properti, atau adegan yang tidak ada di naskah.
- Jangan render video di Claude.ai web — web tidak bisa render video, pakai Claude Code atau Vibe.
- Jangan menjanjikan harga atau nilai dari video yang belum dirender.
