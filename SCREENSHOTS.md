# Screenshots — REQUIRED, 3-4 asli

Status 2026-12-02: **BELUM ADA screenshot asli.**
Percobaan headless Chrome di VM ini gagal: `/opt/meta-chromium/chrome`
menolak start dengan error "Hatch WebGL domain policy is required for
browser startup". Playwright tidak terpasang. Jadi TIDAK ada screenshot
palsu / hasil render tiruan di folder ini — jangan buat yang palsu.

## Yang harus diambil (di Chrome desktop, setelah bounty buka)
Buka `game/index.html` di Chrome desktop, mainkan dengan keyboard,
ambil 3-4 screenshot PNG asli (1280x800 disarankan):

1. `01-start.png` — Start: trek terlihat jelas, mobil merah di trek
   dekat garis finish, HUD Lap 1/3, Speed 0 km/h, Time 0.0s
2. `02-mid-race.png` — Mid-race: mobil sedang di trek (bukan di rumput),
   Speed > 0, Lap 1/3 atau 2/3, trek + mobil + HUD semua terlihat
3. `03-lap-2.png` — Lap 2: HUD Lap 2/3, speed readout terlihat,
   mobil di tikungan / di trek
4. `04-finish.png` — Finish: setelah 3 lap, pesan FINISH + total time
   dan Best Lap terlihat di layar

Setiap screenshot harus menangkap game yang sedang berjalan di browser
desktop, bukan mockup, bukan gambar hasil edit. File-file itu yang
nantinya masuk ke `screenshots/` di commit yang di-submit, karena
check `entry_pictures` di requirements: "the pictures your program
hands in for judging must be the ones under screenshots/ in your commit".

## Cara mengambil (Chrome desktop)
- Buka file `game/index.html` (atau serve lokal, lalu buka di Chrome)
- Mainkan: Up/W gas, Left/Right steer
- Screenshot: Chrome menu / Ctrl+Shift+S / tool screenshot OS,
  simpan dengan nama di atas ke folder ini
- Verifikasi: buka tiap PNG, pastikan trek, mobil, lap counter,
  speed readout, dan finish line terlihat jelas
