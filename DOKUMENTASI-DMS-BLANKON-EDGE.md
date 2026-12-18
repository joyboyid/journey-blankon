# Catatan Instalasi & Perbaikan DMS (Dux Modular Shell) di BlankOn Linux Edge

Dokumen ini mencatat langkah yang berhasil dipakai untuk menjalankan **Dux Modular Shell (DMS)** di **BlankOn Linux 26.0 Sinambung (Edge)** pada arsitektur `amd64`.

## 1. Informasi sistem

- OS: `BlankOn Linux 26.0 (Sinambung)`
- ID distro: `blankon`
- Basis: Debian (`ID_LIKE=debian`)
- Kernel: `7.1.12+deb14-amd64`
- Arsitektur: `x86_64` / `amd64`
- Repo aktif: `arsip.blankonlinux.id/sinambung`
- Sesi awal: TTY (`XDG_SESSION_TYPE=tty`, `WAYLAND_DISPLAY` kosong)
- Akun user: `mdx` (anggota grup `sudo`)
- Akses VM yang dipakai: `ssh -p 1111 mdx@127.0.0.1`

## 2. Ringkasan masalah yang ditemui

### 2.1 Installer resmi gagal

Perintah:

```bash
curl -fsSL https://install.duxlabs.dev | sh
```

gagal dengan:

```text
ErrUnknown: Unsupported distribution: blankon
```

**Penyebab:** `duxinstall` belum mengenali `ID=blankon`, meskipun BlankOn berbasis Debian.

**Solusi:** instal DMS manual dari rilis GitHub.

### 2.2 Error Qt platform plugin

Saat menjalankan:

```bash
dms run
```

dari TTY/SSH, muncul:

```text
FATAL: This application failed to start because no Qt platform plugin could be initialized.
Available platform plugins are: linuxfb, minimal, offscreen, vkkhrdisplay, xcb, eglfs,
minimalegl, wayland-brcm, wayland-egl, wayland, vnc.
```

**Penyebab:** DMS/Quickshell adalah aplikasi Wayland. Tidak ada `WAYLAND_DISPLAY` karena perintah dijalankan di luar sesi compositor.

### 2.3 Error modul QML setelah environment Wayland benar

Setelah `dms run` dijalankan dengan environment Niri yang benar, muncul error bertahap:

```text
module "QtQuick.Effects" is not installed
module "QtCore" is not installed
module "Qt.labs.folderlistmodel" is not installed
```

**Penyebab:** paket QML runtime DMS belum terpasang di BlankOn.

### 2.4 Compositor belum aktif / socket Wayland belum ada

Awalnya tidak ada socket:

```text
/run/user/1000/wayland-1
```

Setelah Niri berjalan dari sesi grafis/tty1, socket muncul:

```text
/run/user/1000/wayland-1
/run/user/1000/niri.wayland-1.2224.sock
```

## 3. Instalasi dependensi dasar

 Jalankan sebagai user biasa; gunakan `sudo` hanya untuk `apt`.

```bash
sudo apt update
sudo apt install -y accountsservice curl git make pkg-config
```

Compositor dan terminal yang dipakai:

```bash
sudo apt install -y niri alacritty
```

Verifikasi:

```bash
niri --version
which alacritty
```

Contoh hasil:

```text
niri 26.04 (v26.04-365-g0cc53dd7)
/usr/bin/alacritty
```

## 4. Instalasi DMS manual (karena duxinstall tidak mendukung `blankon`)

Ambil rilis terbaru, lalu pasang binary `dms`:

```bash
VER=$(curl -sI https://github.com/duxlabs-dev/dux-shell/releases/latest \
  | tr -d '\r' \
  | awk 'tolower($1)=="location:"{sub(".*/tag/","",$2); print $2}')

curl -fL -o /tmp/dms-full-amd64.tar.gz \
  "https://github.com/duxlabs-dev/dux-shell/releases/download/$VER/dms-full-amd64.tar.gz"

mkdir -p /tmp/dmsfull
tar -xzf /tmp/dms-full-amd64.tar.gz -C /tmp/dmsfull

sudo install -m 755 /tmp/dmsfull/bin/dms /usr/local/bin/dms
sudo install -m 644 /tmp/dmsfull/completions/completion.bash \
  /usr/share/bash-completion/completions/dms
```

Verifikasi:

```bash
dms version
```

Hasil:

```text
dms v2.1.2
```

## 5. Instalasi xwayland-satellite

Niri memakai `xwayland-satellite` untuk aplikasi X11. Di BlankOn, paket ini belum tersedia di repo, jadi dibangun dari source.

Dependensi build/runtime:

```bash
sudo apt install -y xwayland \
  libxcb1-dev libxcb-cursor-dev libxcb-util-dev libxcb-icccm4-dev \
  libclang-dev libwayland-dev libxkbcommon-dev pkg-config
```

Build paket `.deb`:

```bash
git clone --branch v0.8.3 https://github.com/Supreeeme/xwayland-satellite.git
cd xwayland-satellite
cargo deb
sudo apt install ./target/debian/xwayland-satellite_*.deb
```

Catatan:

- Gunakan wildcard `xwayland-satellite_*.deb` karena versi file mengikuti source yang dibuild.
- Di mesin ini terpasang `xwayland-satellite 0.8.3-1`.
- Dependensi build yang sudah ada: `cargo`, `rustc`, `clang`, `cargo-deb`.

Verifikasi:

```bash
which xwayland-satellite
dpkg -l | grep xwayland-satellite
```

## 6. Paket QML yang wajib tambahan di BlankOn

Ini yang perlu dipasang agar DMS tidak crash saat memuat shell QML:

```bash
sudo apt install -y \
  qml6-module-qtquick-effects \
  qml6-module-qt5compat-graphicaleffects \
  qml6-module-qtcore \
  qml6-module-qt-labs-folderlistmodel \
  qml6-module-qtmultimedia
```

Verifikasi:

```bash
dpkg -l | grep qml6-module
```

Paket penting yang harus ada:

```text
qml6-module-qtcore
qml6-module-qtquick-effects
qml6-module-qt5compat-graphicaleffects
qml6-module-qt-labs-folderlistmodel
qml6-module-qtmultimedia
qml6-module-qtquick
qml6-module-qtquick-controls
qml6-module-qtquick-layouts
qml6-module-qtquick-shapes
qml6-module-qtquick-window
qml6-module-qtqml
```

Catatan: repo BlankOn kadang lambat saat mengunduh paket Qt Multimedia dan dependensinya.

## 7. Konfigurasi Niri

File:

```text
~/.config/niri/config.kdl
```

Sudah berisi autostart DMS:

```kdl
spawn-at-startup "dms" "run"
```

DMS juga punya include config di:

```text
~/.config/niri/dms/
```

Berisi antara lain:

- `binds.kdl`
- `layout.kdl`
- `input.kdl`
- `outputs.kdl`
- `windowrules.kdl`
- `alttab.kdl`
- `colors.kdl`
- `cursor.kdl`

## 8. Cara menjalankan DMS

### Cara normal

Masuk ke sesi **Niri** dari display manager, atau dari TTY:

```bash
dbus-run-session niri
```

atau:

```bash
niri-session
```

Setelah sesi Niri aktif, DMS akan otomatis jalan karena `spawn-at-startup`.

### Menyalakan ulang Niri setelah reboot, dari SSH

Jika VM sudah reboot dan hanya ada sesi `tty1`, tapi tidak ada proses/socket Niri, sesi bisa di-start lagi dari SSH dengan memakai environment sesi `tty1`.

Cek session ID tty1:

```bash
loginctl list-sessions --no-legend
```

Pastikan ada sesi dengan seat `seat0`, type `tty`, VTNR `1`, dan active. Lalu jalankan:

```bash
echo amelia | sudo -S -p '' bash -c '
  export HOME=/home/mdx USER=mdx LOGNAME=mdx SHELL=/bin/bash \
    PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin \
    TERM=linux XDG_SESSION_ID=1 XDG_SESSION_TYPE=tty \
    XDG_SESSION_CLASS=user XDG_SEAT=seat0 XDG_VTNR=1 \
    XDG_RUNTIME_DIR=/run/user/1000 \
    DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus
  setsid -f runuser -u mdx --preserve-environment -- \
    dbus-run-session niri < /dev/tty1 > /dev/tty1 2>&1
'
```

Verifikasi setelah beberapa detik:

```bash
pgrep -af 'niri|dms run|xwayland-satellite'
ls -l /run/user/1000/wayland-1 /run/user/1000/niri.wayland-1.*.sock
```

Contoh hasil benar:

```text
786 niri
789 dms run
840 xwayland-satellite :0 -listenfd 54 -listenfd 40
```

DMS otomatis ikut jalan karena config Niri sudah punya `spawn-at-startup "dms" "run"`.

### Cara uji manual dari terminal di dalam Niri

```bash
dms run
```

### Cara menjalankan dari SSH ke VM yang sedang ada sesi Niri

Environment harus disesuaikan:

```bash
export NIRI_SOCKET=/run/user/1000/niri.wayland-1.2224.sock
export WAYLAND_DISPLAY=wayland-1
export XDG_RUNTIME_DIR=/run/user/1000
export XDG_SESSION_TYPE=wayland
export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus
```

Lalu jalankan lewat Niri:

```bash
niri msg action spawn -- dms run
```

Atau uji langsung:

```bash
timeout 12 dms run
```

## 9. Verifikasi akhir

Cek socket Wayland:

```bash
ls -l $XDG_RUNTIME_DIR/wayland-1
```

Cek versi Niri:

```bash
export NIRI_SOCKET=/run/user/1000/niri.wayland-1.2224.sock
niri msg version
```

Cek proses DMS:

```bash
pgrep -af 'dms run|quickshell'
```

Contoh hasil akhir yang benar:

```text
3051 dms run
```

Cek versi DMS:

```bash
dms version
```

Hasil:

```text
dms v2.1.2
```

## 10. Penting: VirtualBox harus mengaktifkan 3D acceleration

Niri **tidak mendukung software rendering**. Jika 3D acceleration di VirtualBox mati, Niri tetap bisa jalan sebagai proses, tetapi **tidak punya output** sehingga layar/desktop tetap kosong:

```text
INFO  niri::backend::tty: using as the render node: "/dev/dri/renderD128"
DEBUG niri::backend::tty: failed to initialize renderer, falling back to primary gpu: software EGL renderers are skipped
WARN  niri::backend::tty: error adding primary node device: no allocator available for device
```

Ciri khasnya:

```bash
export NIRI_SOCKET=$(ls /run/user/1000/niri.wayland-1.*.sock | head -1)
niri msg outputs     # hasilnya kosong
lspci | grep -i vga  # VMware SVGA II Adapter
```

Solusinya:

1. Matikan VM (**Power off**, bukan reboot).
2. VirtualBox Manager → VM → **Settings → Display → Screen**:
   - Graphics Controller: **VMSVGA**
   - Video Memory: **128 MB**
   - Centang **Enable 3D Acceleration**
3. Nyalakan VM, login di `tty1` sebagai `mdx`.
4. Jalankan sesi grafis dari tty1:

```bash
niri-session
# atau
dbus-run-session niri
```

5. Verifikasi:

```bash
niri msg outputs
```

Harus muncul output seperti `VGA-1` / `Virtual-1`. DMS akan otomatis tampil karena `spawn-at-startup "dms" "run"`.

Catatan: men-start Niri lewat SSH saja menghasilkan sesi **headless** (proses jalan, tapi tidak ada output di layar VM). Itu hanya berguna untuk uji IPC/verifikasi, bukan untuk melihat desktop.

## 11. Warning yang tidak fatal

Saat DMS jalan di VM, warning berikut masih muncul tetapi tidak membuat DMS crash:

```text
[W][pw.conf] can't load config client.conf: No such file or directory
Failed to create pipewire context.
Could not launch service org.freedesktop.UPower.PowerProfiles
Could not start PowerProfilesDaemon
Could not launch service org.freedesktop.UPower
Could not start UPower
Read of /home/mdx/.cache/dms/cache.json failed: File does not exist.
Read of /home/mdx/.cache/dms/launcher_cache.json failed: File does not exist.
[WlrOutputService] Received empty outputs list
[NiriService] Loaded 0 outputs
Tailscale daemon not running
```

Artinya:

- DMS sudah tidak crash.
- Beberapa fitur saja yang belum aktif karena layanan pending/VM tidak punya output nyata.
- Cache akan dibuat sendiri saat dipakai.

## 12. Catatan penting

- Jangan menjalankan `dms run` dengan `sudo`/root.
- Jangan menjalankan DMS dari TTY/SSH tanpa environment `WAYLAND_DISPLAY`.
- `curl -fsSL https://install.duxlabs.dev | sh` belum bisa dipakai di BlankOn karena distro terdeteksi sebagai `blankon`.
- Jika autostart sudah memakai `spawn-at-startup "dms" "run"` di Niri, jangan juga mengaktifkan `dms systemd enable`, karena bisa menyebabkan DMS double-start.
- Jika GitHub API kena rate limit saat mengambil versi terbaru, tunggu atau pakai versi rilis yang sudah diketahui, misalnya `v2.1.2`.
- Nama socket Niri bisa berubah mengikuti PID. Cari dengan:

```bash
ls /run/user/1000/niri.wayland-1.*.sock
```

## 13. Status akhir

Konfigurasi berhasil dengan kondisi:

- `dms v2.1.2`
- `niri 26.04`
- `xwayland-satellite 0.8.3-1`
- QML dependencies lengkap
- DMS berjalan sebagai proses user `mdx`
- Tidak ada lagi error Qt platform plugin
- Tidak ada lagi `UI exited: exit status 255`
