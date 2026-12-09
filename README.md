# Studio Suara AI – Text to Speech

Dashboard text-to-speech berbasis Gemini TTS. Jalan langsung di browser, tanpa login dan tanpa server.

## Cara pakai
1. Buka halaman dashboard (https://fikri-byte.github.io/studio-suara-ai/).
2. Klik **Atur API Key** di pojok kanan atas, lalu masukkan Gemini API Key gratis dari [Google AI Studio](https://aistudio.google.com/app/apikey).
3. Pilih bahasa, karakter suara, dan emosi, lalu tulis naskah.
4. Klik **Hasilkan Suara**, lalu unduh hasilnya sebagai file WAV.

API Key hanya disimpan sementara di tab browser dan tidak ikut tersimpan di repo ini.

## Deteksi tokoh cerita
Saat file `.md` / `.txt` diunggah, dashboard otomatis menghitung jumlah tokoh dalam cerita. Tombol **Deteksi Tokoh** melakukan hal yang sama untuk naskah yang diketik langsung. Deteksi berjalan di browser, tanpa API, dan mengenali:
- label dialog gaya naskah: `Budi: ...`, `SITI (marah): ...`
- atribusi dialog: `"...," kata Budi` / `Budi berkata, "..."`
- sapaan + nama: `Pak Darto`, `Bu Sari`, `Kakek Hasan`
- nama yang sering muncul dan melakukan aksi: `Bimo tersenyum`

Hasil yang keliru bisa dibuang dengan tombol ×, dan tokoh yang terlewat bisa ditambahkan secara manual.
