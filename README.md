# LEAK — Terminal Hacking Toolkit untuk Grey Hack

![LEAK](leak-banner.jpg)

> **Khusus untuk game [Grey Hack](https://greyhackgame.com/).** Semua fungsi berjalan di dunia dalam game. Bukan alat untuk dunia nyata.

**LEAK** adalah tool hacking berbasis terminal full-screen yang ditulis dalam **GreyScript**, dengan tema topeng **Leak** Bali (hitam · emas · merah) dan navigasi berbasis tombol F. Tool ini menyatukan recon, eksploitasi, dan penyelesaian misi ke dalam satu antarmuka.

![LEAK — layar login](preview-login.png)

---

## ✨ Fitur

| Panel | Tombol | Fungsi |
|---|---|---|
| **Dashboard** | `F1` | Ringkasan status: IP publik, kartu jaringan, CryptoLib, status online |
| **WiFi** | `F2` | Scan jaringan WiFi di sekitar, lihat sinyal & keamanan |
| **Mail** | `F3` | Baca mailbox misi, parse target (IP/WAN/LAN), tampilkan port & **Dev ports** |
| **Tools** | `F4` | Mesin utama (lihat di bawah) |
| **Settings** | `F11` | Toggle *Auto clear logs*, mode tampilan, dll. |
| **Compact mode** | `F5` | Tampilan ringkas untuk layar kecil |

### Menu Tools (F4)

| Key | Aksi | Keterangan |
|---|---|---|
| `1` | **Get Credential** | Exploit target, dump `/etc/passwd`, decipher password, + recon user SMTP |
| `2` | **Change Record** | Misi Police record / Academic / Bank — retas mesin lalu buka GUI record-nya |
| `3` | **Get / Delete File** | Ambil atau hapus file target. Mendukung **pivot** bila target tidak di-forward langsung |
| `4` | **Corrupt / Sabotage** | Brick mesin target: hapus file boot lalu reboot |

---

## 🧠 Cara kerja (teknis)

- **Mesin eksploitasi:** `metaxploit.so` — scan library target, cari vulnerability, overflow untuk shell/akses tulis.
- **Vuln cache:** exploit yang berhasil disimpan ke `LeakData/cache/vulns.txt` (key = `wan:port`) agar run berikutnya tidak perlu scan ulang (jauh lebih cepat).
- **Pivot grabber** (`leak_grab.src`): bila file berada di mesin yang tidak di-forward router, LEAK meretas tetangga satu subnet, menyalin `metaxploit.so` + grabber ke sana, build & launch, lalu menyerang target **dari dalam** memakai `device_ports`.
- **Trace guard:** cek apakah ada admin online sebelum operasi untuk menilai risiko trace.
- **Clear logs:** opsi otomatis menghapus `/var/system.log` setelah operasi (file log bersifat biner, jadi dihapus, bukan dikosongkan).

---

## 📂 Isi repo

| File | Keterangan |
|---|---|
| `leak.src` | Program utama LEAK (UI + semua fitur) |
| `leak_grab.src` | **Companion wajib** — pivot grabber yang di-deploy LEAK ke mesin perantara |
| `preview-*.png` | Tangkapan layar antarmuka |

> ⚠️ **Kedua file (`leak.src` + `leak_grab.src`) harus ada di home folder** dalam game. Fitur Get/Delete File via pivot tidak jalan tanpa `leak_grab.src`.

---

## 🚀 Instalasi (dalam game)

### Opsi A — CodeEditor dalam game
1. Buka **CodeEditor**, buat file `leak.src`, tempel isi `leak.src`.
2. Buat juga `leak_grab.src`, tempel isinya.
3. Build keduanya (`Ctrl+B`) lalu jalankan binary `leak` di Terminal.

### Opsi B — Greybel toolchain (dari luar game)
```sh
greybel import leak.src --ingame-directory /home/<user> --port 7777
greybel import leak_grab.src --ingame-directory /home/<user> --port 7777
```

---

## 🔧 Kebutuhan

- Grey Hack (versi beta terbaru)
- `/lib/metaxploit.so` dan `/lib/crypto.so` terpasang di mesin pemain
- Hak akses sesuai misi (beberapa aksi butuh root)

---

## 🎭 Tema

Nama & estetika terinspirasi **Leak** — makhluk mitologi Bali yang bisa menyamar. Palet hitam-emas-merah dengan ornamen topeng Barong/Rangda sebagai latar.

---

## ⚖️ Disclaimer

Proyek ini **hanya** untuk game **Grey Hack**, sebuah simulator hacking. Tidak ada bagian dari kode ini yang berfungsi atau ditujukan untuk sistem dunia nyata.
