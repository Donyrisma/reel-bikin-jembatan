# Catatan Produksi — "Cara Manusia Bikin Jembatan"

## Spesifikasi final
- 1080x1920 (9:16), 24 fps, 56.0 s, 1344 frame
- Codec H.264 High, CRF 26, maxrate 950 kbps, yuv420p, faststart
- Audio AAC 128 kbps 48 kHz — loudnorm dinamis I=-13 → hasil **-13.7 LUFS, TP -0.7 dBTP, LRA 2.1**
- Ukuran final ±4.5 MB (master CRF 23: ±5 MB)

## Pipeline
1. `mf.py baru` → proyek motion-format (Chromium headless + GSAP + canvas 2D)
2. VO: edge-tts `id-ID-ArdiNeural` rate +15%, 10 klip, trim silence (-38 dB) → total bicara 50.6 s
3. `mf.py kata` → kata.js (timing per kata untuk subtitle karaoke, gaya polos, aksen #FFD400)
4. Musik: bed numpy 104 BPM, progresi **G–D–Em–C** (beda dari reel rumah: C–G–Am–F 100 BPM), vol .17, duck VO
5. SFX: 27 penempatan (whoosh antar-seksi, pop untuk label, dentum pilar, toggle FOLLOW, impact matahari, notif komentar)
6. Render 24 fps CRF 23 → remux CRF 26 + loudnorm

## Kamera & dunia
Satu dunia kontinu 11.000 px, 8 seksi (jurang → gelagar → sungai → pancang → selat → muai → pengaku → jadi). Kamera pan-and-hold dengan easing E.io, tanpa potongan keras (mengikuti rasa "one world" referensi, tapi gaya flat-2D bukan low-poly 3D).

## Perbaikan yang pernah dilakukan
- Kartu akhir: `pop()` memberi translateX(-50%) pada elemen full-width → blok geser keluar layar; diperbaiki dengan tx '0%'.
- Label: `.atur()` hanya dipanggil selagi jendela waktu aktif → opacity macet 1 dan label lama menumpuk; diperbaiki dengan memanggil semua `.atur(t,a,b,x,y)` tiap frame.
- Ukuran font judul akhir 104→84 px agar "LIMA MUSUH KALAH" muat.

## Brand "Semua Tentang Dunia" (dipenuhi)
- Watermark tengah y=928 px, Plus Jakarta Sans 34 px, putih alpha .62 + outline gelap 3.2 px, tanpa kotak
- Hook VO 0.3-6 s; animasi FOLLOW 27.9-32.05 s (FOLLOW→FOLLOWING di t=30, toggle-on + klik-lembut)
- CTA komentar 50.9 s+ dengan 3 gelembung contoh komentar
- Label penunjuk tanpa kotak (garis + titik), chip kuning kecil hanya untuk "KAYAK SURAMADU"
