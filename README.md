# Reel: Cara Manusia Bikin Jembatan — Semua Tentang Dunia

Reel edukasi 56 detik (1080x1920, 24 fps) produksi sendiri dengan pipeline motion-format
(canvas 2D di Chromium headless + GSAP + ffmpeg). Versi autentik, BUKAN salinan video
referensi: struktur cerita diganti jadi "5 musuh jembatan", gaya flat-2D orisinal,
VO + musik + SFX buatan sendiri, lengkap dengan beat brand (FOLLOW & komentar).

## Isi repo
| Berkas | Isi |
|---|---|
| `short-bikin-jembatan.mp4` | Video final (<5 MB, loudness -13.7 LUFS) |
| `poster.jpg` | Cover thumbnail |
| `contact-sheet.jpg` | 12 tile ringkasan animasi |
| `naskah.md` | Naskah VO + timing + peta visual |
| `caption.md` | Caption IG/TikTok siap tempel |
| `catatan-produksi.md` | Spesifikasi, pipeline, keputusan produksi |
| `reel-semutdunia.zip` | Skill "reel-semutdunia" untuk dipasang di Today |
| `scene.html` | Source scene (template yang bisa dimodifikasi) |

## Cara pakai skill
1. Unduh `reel-semutdunia.zip`, ekstrak ke folder skill Today:
   `~/.today/skills/community/reel-semutdunia/`
2. Butuh: Chromium headless, ffmpeg, Python 3 + numpy, edge-tts (opsional ElevenLabs).
3. Alur: tulis naskah 10 baris → `edge-tts` per baris → taruh di `assets/audio/` →
   edit `scene.html` (durasi, teks VO, seksi visual) → `mf.py rakit` →
   `mf.py kata` → `mf.py render --fps 24 --crf 23` → remux loudnorm -13 LUFS.
