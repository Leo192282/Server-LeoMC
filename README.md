# Server-LeoMC

Server Minecraft Java Edition vanilla yang dapat diakses dari internet melalui tunnel Playit.gg. **Tidak perlu VPS:** jalankan Docker Compose di PC/laptop sendiri, lalu Playit.gg meneruskan koneksi pemain ke PC tersebut. PC, Docker, dan koneksi internet harus tetap menyala selama server ingin bisa dimainkan. Playit.gg menyediakan tunnel, bukan tempat menjalankan dunia/server Minecraft. Data dunia tersimpan persisten di folder `data/`.

## Yang dibutuhkan

- Docker Engine dengan Docker Compose v2 (`docker compose`)
- Akun Playit.gg
- Koneksi internet keluar dari mesin yang menjalankan Docker

## Menjalankan

1. Buat agent di dashboard Playit.gg, lalu salin **secret key agent**. Jangan bagikan secret ini atau commit file `.env`.
2. Salin `.env.example` menjadi `.env`, lalu isi `PLAYIT_SECRET`:

   ```sh
   cp .env.example .env
   ```

   Buka `.env` dan ganti `PASTE_PLAYIT_AGENT_SECRET_HERE` dengan secret dari Playit. Di Windows, file bisa disalin lewat File Explorer atau gunakan `Copy-Item .env.example .env` di PowerShell.
3. Jalankan stack dari folder proyek:

   ```sh
   docker compose up -d
   ```

   Saat pertama kali berjalan, image akan diunduh dan server membuat dunia baru. Tunggu beberapa menit.
4. Di dashboard Playit.gg, buat tunnel **Minecraft Java** untuk agent yang online. Arahkan destination/local address tunnel ke `minecraft:25565` (port `25565`, TCP) pada jaringan Docker ini.
5. Ambil alamat publik yang ditampilkan Playit, lalu masukkan alamat tersebut di Minecraft Java: **Multiplayer → Add Server**.

Tidak perlu membuka atau meneruskan port router. Port Minecraft hanya tersedia di jaringan internal Compose dan diteruskan melalui agent Playit. Pastikan tunnel dibuat untuk agent dari project ini dan destination-nya `minecraft:25565`, bukan `localhost`.

## Perintah berguna

```sh
docker compose logs -f minecraft   # log server Minecraft
docker compose logs -f playit      # status/koneksi agent Playit
docker compose restart            # restart kedua container
docker compose down               # hentikan container; data dunia tetap ada
docker compose up -d              # jalankan kembali setelah dihentikan
```

Dunia dan konfigurasi Minecraft berada di `data/`. Jangan hapus folder tersebut jika ingin mempertahankan dunia. Untuk backup, hentikan server dahulu lalu salin folder `data/`.

## Pengaturan opsional

Ubah `.env` sebelum menjalankan ulang container:

- `MC_VERSION=LATEST` — versi Minecraft Java; misalnya `1.21.4` untuk versi tertentu yang didukung image.
- `MC_MEMORY=2G` — memori maksimum server. Sesuaikan dengan RAM mesin host.

Server menggunakan mode online (`online-mode` default Minecraft aktif). Untuk keamanan, gunakan whitelist dari console server sebelum membagikan alamat publik. Contoh:

```sh
docker exec -i leomc-minecraft rcon-cli whitelist on
docker exec -i leomc-minecraft rcon-cli whitelist add NAMA_PEMAIN
```

Jika agent tidak tersambung, periksa `PLAYIT_SECRET`, lalu lihat `docker compose logs -f playit`. Jika Playit online tetapi server belum bisa dimasuki, pastikan Minecraft sudah selesai startup di log `minecraft`, dan tunnel menggunakan destination `minecraft:25565` dengan protokol TCP.
