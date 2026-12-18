# Cara Install Steam di BlankOn Linux 26.0 "Sinambung"

> Catatan praktis hasil instalasi Steam di BlankOn 26.0 (amd64) pada 29 November 2026.
> Fokus utama: mengatasi error **"You are missing the following 32-bit libraries"** dan
> `steam: cannot execute: required file not found`.

---

## Ringkasan masalah

BlankOn 26.0 adalah distribusi turunan Debian yang **hanya menyediakan paket `amd64`**.
Berkas `/var/lib/apt/lists/..._InRelease` shows `Architectures: amd64`, sehingga `apt`
tidak punya kandidat untuk paket `:i386` apa pun.

Padahal client Steam (folder `ubuntu12_32`) adalah program 32-bit dan membutuhkan:

- `/lib/ld-linux.so.2` (interpreter ELF 32-bit, berasal dari `libc6:i386`)
- `libc.so.6`, `libegl1`, `libgbm1`, `libgl1`, `libgl1-mesa-dri` versi 32-bit
- paket meta `steam-libs-i386:i386`

Menambahkan `dpkg --add-architecture i386` **saja tidak cukup** — repositori BlankOn tetap
tidak bisa mengisi paket i386 tersebut.

---

## Informasi sistem yang dipakai

| Item | Nilai |
|---|---|
| Distribusi | BlankOn Linux 26.0 (Sinambung), `ID_LIKE=debian` |
| Arsitektur | `amd64` (i386 sudah aktif sebagai foreign arch) |
| `libc6` | `2.43-5` |
| Mesa (`libgbm1`, `libgl1-mesa-dri`) | `26.1.6-1` |
| libglvnd (`libgl1`, `libegl1`) | `1.7.0-3+b1` |
| `libudev1` | `262~rc1-2` |
| Sesi grafis | GNOME Wayland + Xwayland `:0`, dua monitor |

Versi-versi di atas **persis sama** dengan Debian **sid snapshot 2026-09-08 00:00 UTC**.
Ini kunci keberhasilan: paket i386 harus diambil dari snapshot tanggal itu supaya
tidak ada konflik `Breaks: ... (!= versi)` ant-ar-siteksi.

---

## Langkah 1 — Pastikan arsitektur i386 aktif

```bash
dpkg --add-architecture i386
sudo apt update
```

Cek:

```bash
dpkg --print-foreign-architectures
# harus menampilkan: i386
```

---

## Langkah 2 — Pasang launcher Steam

Jika belum terpasang, cara paling mudah:

```bash
wget -O /tmp/steam_latest.deb https://repo.steampowered.com/steamarchive/steam_latest.deb
sudo apt install /tmp/steam_latest.deb
```

Paket ini juga menambahkan `/etc/apt/sources.list.d/steam-stable.list` berisi:

```deb
deb [arch=amd64,i386 signed-by=/usr/share/keyrings/steam.gpg] https://repo.steampowered.com/steam/ stable steam
deb-src [arch=amd64,i386 signed-by=/usr/share/keyrings/steam.gpg] https://repo.steampowered.com/steam/ stable steam
```

Cek bahwa `steam-libs-i386:i386` tersedia:

```bash
apt-cache policy steam-libs-i386:i386
```

---

## Langkah 3 — Tambahkan sumber i386 yang cocok (snapshot Debian)

Buat direktori kerja dan file sumber:

```bash
mkdir -p /tmp/steam-i386/lists/partial
cat > /tmp/steam-i386/sources.list <<'EOF'
deb [arch=i386 check-valid-until=no signed-by=/usr/share/keyrings/debian-archive-keyring.gpg] https://snapshot.debian.org/archive/debian/20260908T000000Z/ sid main
deb [arch=amd64,i386 signed-by=/usr/share/keyrings/steam.gpg] https://repo.steampowered.com/steam/ stable steam
EOF
```

Penjelasan opsi:

- `arch=i386` → apt **hanya** mengambil indeks i386 dari snapshot; paket `amd64`
  Anda tidak akan tersentuh sama sekali.
- `check-valid-until=no` → snapshot sudah "kedaluwarsa", perlu dinonaktifkan.
- `signed-by=...debian-archive-keyring.gpg` → memakai kunci Debian yang sudah ada.

> **Kenapa 2026-09-08?** Pada tanggal itu `libc6 2.43-5`, mesa `26.1.6-1`,
> `libglvnd 1.7.0-3+b1`, dan `libudev1 262~rc1-2` semuanya berada di Debian sid
> secara bersamaan — identik dengan paket yang dipakai BlankOn 26.0.
> Tanggal lain (mis. 2026-09-15 atau 2026-09-25) punya mesa/udev versi berbeda
> dan akan menimbulkan konflik dependensi.

---

## Langkah 4 — Instal pustaka 32-bit

Simulasi dulu untuk memastikan aman:

```bash
apt-get -s \
  -o Dir::Etc::sourcelist=/tmp/steam-i386/sources.list \
  -o Dir::Etc::sourceparts=- \
  -o Dir::State::lists=/tmp/steam-i386/lists \
  install libc6:i386 libegl1:i386 libgbm1:i386 libgl1:i386 \
          libgl1-mesa-dri:i386 steam-libs-i386:i386
```

Output yang diharapkan:

```
0 upgraded, 155 newly installed, 0 to remove and 0 not upgraded.
```

Artinya **tidak ada paket 64-bit yang di-upgrade atau dihapus**.

Jalankan instalasi sebenarnya:

```bash
sudo apt-get \
  -o Dir::Etc::sourcelist=/tmp/steam-i386/sources.list \
  -o Dir::Etc::sourceparts=- \
  -o Dir::State::lists=/tmp/steam-i386/lists \
  -o APT::Get::List-Cleanup=0 \
  update

sudo apt-get \
  -o Dir::Etc::sourcelist=/tmp/steam-i386/sources.list \
  -o Dir::Etc::sourceparts=- \
  -o Dir::State::lists=/tmp/steam-i386/lists \
  install libc6:i386 libegl1:i386 libgbm1:i386 libgl1:i386 \
          libgl1-mesa-dri:i386 steam-libs-i386:i386
```

> Cara ini **tidak mengubah `/etc/apt/sources.list.d/`** — semua konfigurasi
> hanya ada di `/tmp/steam-i386/`.

---

## Langkah 5 — Verifikasi

```bash
ls -l /lib/ld-linux.so.2
ldd ~/.local/share/Steam/ubuntu12_32/steam | head -25
dpkg-query -W -f='${Package}:${Architecture} ${Version}\n' \
  libc6:i386 libegl1:i386 libgbm1:i386 libgl1:i386 \
  libgl1-mesa-dri:i386 steam-libs-i386:i386
```

Contoh hasil:

```
libc6:i386            2.43-5
libegl1:i386          1.7.0-3+b1
libgbm1:i386          26.1.6-1
libgl1:i386           1.7.0-3+b1
libgl1-mesa-dri:i386  26.1.6-1
steam-libs-i386:i386  1:1.0.0.87
```

Log Steam (`~/.local/share/Steam/logs/console-linux.txt`) harus menampilkan:

```
steam.sh: Steam client's requirements are satisfied
```

dan **tidak lagi** menampilkan `missing the following 32-bit libraries`.

---

## Langkah 6 — Jalankan Steam

```bash
steam
```

Biasanya Steam akan langsung mengunduh update client besar (~500 MB) dan
kemudian update runtime 64-bit (~480 MB). **Tunggu sampai selesai** — selama proses
ini jendela yang muncul hanya progress kecil, dan GUI utama belum terlihat.

Setelah `Update complete, launching...`, jendela "Sign in to Steam" akan muncul.

---

## Skrip siap pakai

Disimpan sebagai `/tmp/steam-i386/install.sh` saat instalasi:

```bash
#!/usr/bin/env bash
set -euo pipefail

CONF_DIR=/tmp/steam-i386
REAL_USER="${SUDO_USER:-$USER}"
REAL_HOME="$(getent passwd "$REAL_USER" | cut -d: -f6)"
STEAM_BIN="$REAL_HOME/.local/share/Steam/ubuntu12_32/steam"

mkdir -p "$CONF_DIR/lists/partial"

APT_ARGS=(
  -o Dir::Etc::sourcelist="$CONF_DIR/sources.list"
  -o Dir::Etc::sourceparts=-
  -o Dir::State::lists="$CONF_DIR/lists"
  -o APT::Get::List-Cleanup=0
)

apt-get "${APT_ARGS[@]}" update
apt-get "${APT_ARGS[@]}" install \
  libc6:i386 libegl1:i386 libgbm1:i386 libgl1:i386 \
  libgl1-mesa-dri:i386 steam-libs-i386:i386

ls -l /lib/ld-linux.so.2
ldd "$STEAM_BIN" | head -25
```

Cara pakai:

```bash
sudo bash /tmp/steam-i386/install.sh
```

---

## Troubleshooting

### 1. Peringatan "Target ... configured multiple times" saat `apt update`

Ada dua file sumber Steam yang sama:

- `/etc/apt/sources.list.d/steam-stable.list` (milik paket `steam-launcher`)
- `/etc/apt/sources.list.d/steam.sources` (file tambahan, tidak dimiliki paket mana pun)

Hapus yang kedua:

```bash
sudo rm /etc/apt/sources.list.d/steam.sources
sudo apt update
```

### 2. "Steam is already running, exiting (command line was forwarded)"

Ini normal — ada proses Steam yang sudah jalan dan perintah diteruskan ke sana.
Cek dengan `ps -ef | grep [s]team`. Jangan membuka Steam berulang kali saat update.

### 3. GUI tidak terlihat padahal proses jalan

Dua kemungkinan:

- **Masih update** → lihat `tail -f ~/.local/share/Steam/logs/console-linux.txt`.
- **Jendela di monitor lain** → cek posisi:

  ```bash
  DISPLAY=:0 xwininfo -root -tree | grep -i steam
  ```

  Pada sistem ini jendela awalnya berada di HDMI-1 (x ≈ 1366–3286),
  sedangkan layar laptop adalah eDP-1 (1366×768). Pindahkan dengan
  **`Super+Shift+Left`** (atau `Super+Shift+Right`), lalu cek `Alt+Tab`.

### 4. Log ada `assert_*.dmp`

Biasanya crash-report internal Valve yang berakhir dengan `Discarded=1`.
Selama Steam tetap berjalan dan jendela login muncul, ini bisa diabaikan.

### 5. Ingin menghemat unduhan

Tambahkan `--no-install-recommends` pada perintah `apt-get install`:
jumlah paket turun dari 155 menjadi 54. Namun beberapa pustaka opsional
(`libxss1`, `libva-*`, `libasound2-plugins`) tidak ikut terpasang.

---

## Catatan pembersihan

Folder `/tmp/steam-i386/` hanya berisi konfigurasi sementara dan bisa dihapus
setelah Steam berjalan. Namun simpan dulu artikel ini bila sewaktu-waktu
perlu menginstal ulang.
