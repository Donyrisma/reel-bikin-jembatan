# Catatan Produksi — "Proses Menyempurnakan Jembatan" (low-poly 3D)

## Spesifikasi
- 1080x1920, 24 fps, 59.6 dtk, H.264 CRF26 maxrate 950k, yuv420p, faststart.
- Ukuran final 3.99 MB (<10 MB), loudness integrated -13.6 LUFS, true peak -1.0 dBTP.
- VO: edge-tts id-ID-ArdiNeural rate +15%, trim senyap -38 dB.
- Musik: orisinal (numpy), progresi G-D-Em-C 104 BPM, vol .17, duck saat VO.
- Caption: karaoke per kata (gaya polos, maks 4 kata, aksen #FFD400, y 79.5%).
- Watermark: "Semua Tentang Dunia" tengah (y 928/1920), putih alpha .62, tanpa kotak.

## Alur (proses menyempurnakan)
papan kayu melendut → gelagar huruf I → pilar beton (sungai lebar) → tiang pancang
(tanah lunak) → [FOLLOW card] → dek gantung kabel ala Suramadu → kabel belakang →
celah muai → rangka pengaku + pagar + marka → vista final + CTA komentar.

## Sumber klaim
- Nama Suramadu: contoh umum jembatan surampana/kabel di Indonesia (fakta kualitatif, bukan angka).
- Tidak ada angka spesifik di VO → tidak butuh sumber angka.

## Catatan jujur
- Waktu kata subtitle perkiraan dari durasi/jeda suara (±0.15 dtk), bukan timestamp ElevenLabs.
- True peak -1.0 dBTP sedikit di atas target -1.1 (limiter linear diaktifkan; aman untuk platform).
- Frame diaudit via potret + ekstraksi ffmpeg pada 7 titik (2.2, 13.5, 21, 27.5, 33, 43.5, 56 dtk).
