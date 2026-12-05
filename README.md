# SuaraStudio

Aplikasi web sederhana untuk mengubah teks menjadi suara (text-to-speech) dengan Google Gemini 3.8 TTS.

## Cara pakai

1. Unduh file `index.html`, lalu buka di browser (klik dua kali).
2. Masukkan API key Gemini milik Anda (buat gratis di https://aistudio.google.com/apikey).
3. Tempel naskah, pilih model, bahasa, suara, emosi, dan kecepatan, lalu klik **Buat Suara**.
4. Dengarkan hasilnya dan klik **Unduh** untuk menyimpan file WAV.

## Catatan

- API key disimpan hanya di browser Anda (localStorage), tidak ikut tersimpan di repo ini.
- Naskah panjang dipecah per ±450 karakter. Setiap potongan dihitung satu request ke API, jadi kuota gratis bisa cepat habis.
- Model yang tersedia: `gemini-3.8-flash-tts` (kualitas terbaik) dan `gemini-3.8-flash-lite-tts` (lebih cepat dan hemat).
