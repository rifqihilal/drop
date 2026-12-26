# Drop

[![Microsoft Store](https://img.shields.io/badge/Microsoft_Store-Drop_Notch-0078D4)](https://apps.microsoft.com/detail/9PP4GNND8BX3)
[![Download](https://img.shields.io/github/downloads/rifqihilal/drop/total?label=download&color=2ea043)](https://github.com/rifqihilal/drop/releases)
[![Rilis terbaru](https://img.shields.io/github/v/release/rifqihilal/drop?label=rilis)](https://github.com/rifqihilal/drop/releases/latest)

Notch ringan di tepi atas layar Windows: progres AI agent, balas WhatsApp, musik,
jadwal sholat, kalender, tugas, dan notifikasi. Native Rust di atas Win32, tanpa
webview, memakai sekitar 20–25 MB memori.

**[Microsoft Store](https://apps.microsoft.com/detail/9PP4GNND8BX3)** · **[Unduh Drop 0.4.0](https://github.com/rifqihilal/drop/releases/download/v0.4.0/Drop-0.4.0.0-Setup.exe)** (2,7 MB) · [Halaman Drop](https://rifqihilal.github.io/drop/) · [Semua rilis](https://github.com/rifqihilal/drop/releases)

[![Drop: notch ringan untuk Windows](assets/og.jpg)](https://rifqihilal.github.io/drop/)

## Baru di 0.4.0

- **Kirim dan terima lewat HP (kode QR):** pindai kode QR di kartu Shelf untuk
  bertukar berkas dan teks lewat jaringan lokal tanpa aplikasi di HP.
- **Tampilan baru Shelf:** satu baris ikon besar dengan nama dan ukuran berkas,
  halaman Shelf sendiri di Settings, dan konfirmasi sebelum mengosongkan.
- **Microsoft Store:** Drop Notch kini tersedia di
  [Microsoft Store](https://apps.microsoft.com/detail/9PP4GNND8BX3) dengan tanda
  tangan Microsoft. Catatan lengkap ada di
  [rilis 0.4.0](https://github.com/rifqihilal/drop/releases/tag/v0.4.0).

## Baru di 0.3.3

- **Antigravity** bisa dihubungkan dari Settings → AI agent, dan progresnya
  tampil di notch.
- Garis tugas di ubin "Berikutnya" pada Home tidak lagi keluar dari ubinnya.
  Catatan lengkap ada di [rilis 0.3.3](https://github.com/rifqihilal/drop/releases/tag/v0.3.3).

## Baru di 0.3.2

- **Balas dari kartu Notifikasi:** klik pesan WhatsApp untuk membuka kolom balas
  di bawahnya.
- **Jam di samping baterai** di notch tertutup, pilihan Settings di ujung kanan.
- **Ganti lagu tanpa banner** saat strip agent atau timer tampil.
- Ikon tampil di Windows 10, dan CPU lebih rendah saat notch diam. Catatan
  lengkap ada di [rilis 0.3.2](https://github.com/rifqihilal/drop/releases/tag/v0.3.2).

## Baru di 0.3.1

- **Hubungkan dari Settings → AI agent:** Claude Code, OpenCode, Gemini CLI,
  Codex, Cursor, dan Hermes Agent, masing-masing sekali klik. Catatan lengkap
  ada di [rilis 0.3.1](https://github.com/rifqihilal/drop/releases/tag/v0.3.1).

## Baru di 0.3.0

- **AI agent di notch:** progres Claude Code, OpenCode, Gemini, Codex, Cursor,
  Hermes, OpenClaw, GLM, dan DeepSeek, masing-masing dengan warna dan tandanya
  sendiri. Izinkan atau tolak perintah, dan jawab pertanyaan agent langsung dari
  notch.
- **Balas WhatsApp dari notch**, tanpa membuka aplikasinya (WhatsApp Desktop resmi).
- **Home bento**, **Mixer**, **Droplate** (`Alt+C`), **Teleprompter** (`Alt+P`),
  **Istirahat**, **Pomodoro** baru, dan agenda harian di **Kalender**.
- Tema **Hitam, Kaca, atau Kaca warna**, pilihan isi kanan jam, strip unduhan,
  dan Settings baru yang gelap.

Catatan lengkap ada di [rilis 0.3.0](https://github.com/rifqihilal/drop/releases/tag/v0.3.0).

## Fitur

- **Notch tertutup:** baterai, jam, dan isi kanan pilihanmu (suhu, tanggal,
  agenda, tugas, jam kedua, Screen Time), plus strip langsung untuk agent,
  timer, acara, unduhan, dan musik.
- **AI agent:** hubungkan sekali dari Settings → AI agent, tanpa mengubah hook
  lain yang sudah ada. Beberapa agent sekaligus tampil sebagai satu strip.
- **Notifikasi:** pesan Windows di notch, klik untuk membuka tujuannya, dan
  balas WhatsApp di tempat. Volume dan kecerahan menggantikan tampilan bawaan
  Windows.
- **Kartu:** Home bento, Musik dengan lirik, Sholat (Kemenag RI), Kalender `.ics`
  dengan agenda harian, Tugas, Pomodoro, Istirahat, Mixer, Droplate,
  Teleprompter, Screen Time, dan Shelf.
- **Tampilan:** Classic atau Floating, tiga ukuran, tiga tema, sembunyi otomatis
  jadi bar tipis, bahasa Indonesia atau Inggris.
- **Tanpa akun:** semua tersimpan di komputermu sebagai berkas teks.

## Pasang

- **Microsoft Store (disarankan, bertanda tangan):** pasang
  [Drop Notch di Microsoft Store](https://apps.microsoft.com/detail/9PP4GNND8BX3).
- **Installer GitHub:**
  1. Unduh `Drop-0.4.0.0-Setup.exe` dari [rilis terbaru](https://github.com/rifqihilal/drop/releases/latest).
  2. Jalankan. Versi lama langsung ditimpa; pengaturan, tugas, dan Screen Time
     tetap tersimpan.
  3. Installer GitHub belum ditandatangani, jadi Windows SmartScreen bisa memberi
     peringatan. Pilih **More info**, lalu **Run anyway**.

Untuk Windows 10 dan 11. SHA-256 installer 0.4.0:
`e4af53b5f3bf14e91d4435bd4666ab9dd91dfe8c48e2b2b8ad68dbaba3b2c7e3`

## Lisensi

Drop adalah freeware buatan Hilal: gratis dipakai dan dibagikan tanpa diubah,
tidak untuk dijual atau dimodifikasi. Lihat [LICENSE](LICENSE). Repo ini hanya
berisi installer dan halaman Drop.

---

## English

Drop is a light notch for the top of the Windows screen: AI agent progress,
WhatsApp replies, music, prayer times, calendar, tasks and notifications. Native
Rust on Win32 with no webview, using about 20–25 MB of memory. The interface is
in Indonesian or English.

New in 0.4.0: trade shelf files and text with your phone by scanning a QR code
over your local network, redesigned Shelf with large icons and its own Settings
page, confirmation before clearing the Shelf, and Microsoft Store availability.

New in 0.3.3: connect Antigravity from Settings → AI agent, and the task dashes
on Home's "Up next" tile stay inside the tile.

New in 0.3.2: reply to WhatsApp from the notification card, the clock beside the
battery on the closed notch, song changes without a banner while an agent or a
timer shows, icons on Windows 10, and less CPU while the notch rests.

New in 0.3.1: connect Claude Code, OpenCode, Gemini CLI, Codex, Cursor and Hermes
Agent from Settings → AI agent in one click.

New in 0.3.0: your AI agents in the notch (Claude Code, OpenCode, Gemini, Codex,
Cursor, Hermes, OpenClaw, GLM and DeepSeek; allow or deny commands and answer
their questions there), replying to WhatsApp from the notch, a bento
Home, a per-app volume Mixer, Droplate (`Alt+C` colour picker), a Teleprompter
under the camera (`Alt+P`), break reminders, a new Pomodoro, a day's agenda on
the calendar, glass themes and a download strip.

**[Microsoft Store](https://apps.microsoft.com/detail/9PP4GNND8BX3)** (signed,
recommended) · **[Download Drop 0.4.0](https://github.com/rifqihilal/drop/releases/download/v0.4.0/Drop-0.4.0.0-Setup.exe)**
(2.7 MB, Windows 10 and 11). The GitHub installer is unsigned, so SmartScreen
may warn: choose **More info**, then **Run anyway**. Freeware by Hilal, see
[LICENSE](LICENSE).
