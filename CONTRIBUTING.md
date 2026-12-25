# Panduan Kontribusi

Terima kasih atas minat Anda untuk berkontribusi pada **Zero Security**. Panduan ini menjelaskan cara menyempurnakan instruksi skill, alur audit, script pendukung, dan dokumentasi dengan rapi.

## Cara Berkontribusi

Anda dapat berkontribusi dalam beberapa bentuk:

1. **Memperbaiki atau memperkaya panduan** di [`SKILL.md`](SKILL.md) atau dokumen di `audit/`.
2. **Memperbaiki script audit** di `audit/` beserta penjelasan cara mengujinya.
3. **Melaporkan masalah** seperti tautan rusak, typo, atau instruksi yang ambigu melalui Issues.

## Standar Penulisan

- Gunakan bahasa Indonesia yang jelas, ringkas, dan konsisten dengan gaya penulisan di [`SKILL.md`](SKILL.md).
- Jaga agar instruksi tetap **hemat token** bagi AI agent—hindari paragraf bertele-tele atau pengulangan.
- Bungkus nama file, perintah CLI, properti CSS, dan istilah teknis dengan backtick (`` `...` ``).
- Pastikan seluruh tautan relatif valid sebelum mengirim perubahan.

## Alur Pull Request

1. **Fork** repositori ini dan buat branch baru dari branch utama (contoh: `feat/kelas-serangan` atau `docs/perbaikan-skill`).
2. Lakukan perubahan sesuai panduan di atas.
3. Verifikasi bahwa struktur markdown dan tautan di [`SKILL.md`](SKILL.md) serta [`README.md`](README.md) valid.
4. Buat commit dengan pesan yang singkat dan deskriptif.
5. Buka **Pull Request** dengan penjelasan ringkas mengenai perubahan yang dibuat.
