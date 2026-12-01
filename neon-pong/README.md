# Neon Pong

Neon cyberpunk Pong untuk [Game Vibes](https://github.com/basecamp/omarchy) di Omarchy. Kamu menggerakkan paddle di bawah, AI menggerakkan paddle di atas. Bola pertama yang melewati paddle lawan menghasilkan poin; pertama ke 7 poin menang.

- **File game:** `~/Games/vibes/neon-pong/index.html`
- **Ikon:** `~/Games/vibes/neon-pong/icon.svg`
- **three.js:** dimuat dari `~/Games/vibes/three.min.js` (bukan CDN, jadi bisa main offline)
- **Kontrol:** `←` `→` atau `A` `D` untuk bergerak, `Space` untuk mulai, `R` untuk restart, `Esc`/`P` untuk pause, `M` untuk suara, `?` untuk bantuan

## Prompt AI yang dipakai

Prompt berikut adalah prompt lengkap yang membangun game ini. Salin ke agen AI kamu (OpenCode, Claude Code, dan sejenisnya) yang berjalan di Omarchy dan punya akses ke skill `omarchy-make-game`.

```text
Role:
Kamu adalah game developer expert yang spesialis membuat game arcade kecil menggunakan three.js. Kamu bekerja di dalam sistem Omarchy dan harus menggunakan skill omarchy-make-game.

Goal:
Buatkan game Neon Pong yang lengkap dan langsung bisa dimainkan, berupa single HTML file menggunakan three.js, lalu simpan ke folder ~/Games/vibes/neon-pong/.

Context:
- Sistem operasi: Omarchy
- Game dijalankan lewat Game Vibes
- Aesthetic neon cyberpunk dengan warna yang mengikuti tema Omarchy
- Paddle bawah dikontrol pemain, paddle atas adalah AI

Constraint:
- Single HTML file
- Wajib three.js
- Kontrol keyboard (Left/Right atau A/D)
- Ada skor untuk kedua sisi
- Ada trail neon pada bola
- Ada efek partikel saat bola kena paddle
- Bisa restart dengan menekan R
- Tidak boleh butuh build process

Tools:
- omarchy-make-game
- three.js CDN
- Web Audio API untuk sound sederhana

Done When:
- File tersimpan di ~/Games/vibes/neon-pong/
- Game langsung bisa dimainkan
- Ada judul "Neon Pong"
- Ada instruksi kontrol
- AI paddle terasa cukup menantang tapi masih bisa dikalahkan
- Visualnya bagus dan sesuai tema Omarchy
```

## Cara membuatnya di Omarchy

### 1. Pakai skill `omarchy-make-game`

Jalankan agen AI dari terminal di Omarchy, lalu minta ia memakai skill tersebut:

```bash
opencode
```

Contoh perintah di dalam agen:

```text
pakai skill omarchy-make-game, lalu buat game Neon Pong sesuai prompt ini: <tempel prompt di atas>
```

Skill `omarchy-make-game` memberi agen kerangka kerja yang benar: mulai dari `template.html` resmi (bukan file kosong), memakai `three.min.js` lokal, mengikuti tema Omarchy lewat `PALETTE`, menyediakan title screen, pause, restart, bantuan, best score, dan audio Web Audio.

### 2. Struktur folder

Game buatan sendiri disimpan di `~/Games/vibes/<nama>/`:

```text
~/Games/vibes/
├── three.min.js          # three.js bersama, dipakai semua game
└── neon-pong/
    ├── index.html        # seluruh game dalam satu file
    ├── icon.svg          # ikon untuk daftar Game Vibes
    └── README.md
```

three.js harus ada di folder induk (`~/Games/vibes/three.min.js`) karena halaman yang dibuka lewat `file://` tidak bisa `import` atau `fetch` file tetangga, tapi bisa memuat `<script>` di folder induknya.

### 3. Aturan penting saat membuat game

- **Satu file HTML.** Semua logika, visual, dan suara ada di `index.html`; tidak ada build process.
- **three.js global `THREE`.** Dimuat lewat `<script src="../three.min.js"></script>`, bukan CDN, agar tetap jalan offline.
- **Warna dari tema.** Semua warna diambil dari `PALETTE` yang diberikan Game Vibes, supaya game ikut tema desktop (termasuk tema terang).
- **Frame Game Vibes jangan diubah.** Title, pause (`Esc`), restart (`R`), help (`?`), mute (`M`), dan jalan keluar ke daftar game (`Q` saat pause) sudah disediakan kerangka.
- **Kontrol keyboard dulu.** Panah dan WASD untuk gerak, `Space` untuk aksi utama.
- **Efek secukupnya.** Trail bola, partikel saat tumbukan, camera shake, dan suara tunggal di momen penting — jangan membuat objek baru di dalam loop render.

### 4. Cek sebelum dibuka

Render headless dan lihat hasilnya, termasuk versi tema terang:

```bash
omarchy agent look page ~/Games/vibes/neon-pong/index.html#seed=1 \
  --keys "Space ArrowLeft ArrowLeft" --after 3000

omarchy agent look page ~/Games/vibes/neon-pong/index.html#seed=1 \
  --keys "Space ArrowLeft" --theme catppuccin-latte
```

Perbaiki semua error console, pastikan area main penuh, paddle dan bola jelas, skor terbaca, dan tema terang tetap enak dilihat.

### 5. Buka di Game Vibes

```bash
omarchy-games-vibes-launch neon-pong
```

Game juga muncul di app launcher lewat **Game Vibes** (`Super + Space`). Daftar game di-refresh setiap Game Vibes dibuka, jadi judul atau ikon yang berubah langsung terlihat.

### 6. Bagikan lewat Git

Folder ini bisa dibagikan sebagai repo Git berisi `index.html` dan `icon.svg` di root (seperti repo `natedekaka/vibes` ini). Orang lain di Omarchy bisa memasangnya lewat menu **Install > Gaming > Game Vibes** atau:

```bash
omarchy games vibes install <git-repo-url>
```
