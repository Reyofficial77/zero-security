# Zero Security

<img src="zero/zero.png"></img>

**Zero Security** adalah skill untuk AI agent yang mengaudit keamanan codebase dan me-review perubahan kode, dengan temuan yang disertai bukti, prioritas, dan saran perbaikan.

## Fitur Utama

- **Audit Seluruh Codebase:** Membagi kode menjadi unit, me-review tiap unit, lalu menggabungkan hasil menjadi satu laporan.
- **Review Perubahan (Diff/PR):** Memeriksa risiko yang dibawa oleh satu perubahan atau branch.
- **Mode Panduan:** Menjawab pertanyaan keamanan atau review terfokus tanpa membuat file audit.
- **Verifikasi Temuan:** Pemeriksaan kedua oleh agent terpisah untuk menyaring *false positive*.
- **Draf Threat Model:** Menyusun `THREAT-MODEL.md` untuk repositori.

## Struktur Proyek

```text
zero-security/
├── SKILL.md           # Instruksi utama skill untuk AI agent
├── README.md          # Dokumentasi proyek
├── CONTRIBUTING.md    # Panduan kontribusi
├── LICENSE            # Lisensi MIT
├── audit/             # Dokumen & script pendukung audit
├── licenses/          # Lisensi pihak ketiga
└── zero/              # Aset visual proyek
    └── zero.png
```

## Cara Penggunaan

1. Siapkan Node.js 18+, git, dan agent yang mendukung sub-agent (untuk audit penuh).
2. Pasang atau arahkan AI coding agent Anda (seperti Antigravity, Claude Code, Cursor, atau agent lain yang mendukung format `SKILL.md`) ke folder `zero-security/` ini. Jalankan di container atau VM, di luar repositori yang diaudit.
3. Minta AI, misalnya: `audit keamanan codebase ini` atau `review keamanan branch ini terhadap main`.
4. AI akan menyampaikan rencana dan perkiraan biaya, lalu melaporkan temuan setelah Anda menyetujui.

## Sumber

Diadaptasi dari [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) (MIT, Cloudflare, Inc.). Lihat `licenses/`.

## Kontribusi

Kontribusi sangat terbuka. Silakan baca [CONTRIBUTING.md](CONTRIBUTING.md) sebelum mengirim Pull Request.

## Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE).
