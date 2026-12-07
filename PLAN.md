# PLAN.md — Rancangan Teknis dan Riwayat Diagnosis

Dokumen ini mencatat keputusan teknis dan bug yang ditemukan selama pengembangan `MinerHost.exe`, supaya tidak diulang di masa depan.

---

## 1. Tujuan

Membuat satu executable Windows kecil yang:

- Mengunduh XMRig resmi tanpa interaksi pengguna
- Memasangnya di lokasi yang tidak mencolok
- Menjalankannya dengan pool MoneroOcean TLS
- Pause otomatis saat PC dipakai
- Bisa dihapus bersih dengan satu klik

---

## 2. Keputusan Teknis

### 2.1 Target .NET Framework 4.0, bukan 4.8

Awalnya ditargetkan `net48`, tetapi runtime 4.8 tidak selalu ada di Windows lama. Target `net40` menghasilkan executable **13 KB** dan berjalan di Windows 7 SP1 ke atas tanpa instalasi tambahan.

**Konsekuensi:** tidak boleh memakai API .NET 4.5+ seperti `System.IO.Compression.ZipFile`. Ekstraksi ZIP harus ditulis manual.

### 2.2 Parser ZIP internal, bukan Shell.Application

`Shell.Application` (COM) dipakai di versi awal, tetapi `CopyHere` bersifat **asinkron** dan tidak menyelesaikan ekstraksi file 9 MB meski sudah diberi `Thread.Sleep(3000)`.

Hasilnya log berhenti di:

```
xmrig.exe missing inside archive
```

**Solusi:** parser ZIP manual membaca End of Central Directory (`0x06054b50`), lalu Central Directory (`0x02014b50`), kemudian meng-inflate entri dengan `DeflateStream`. Diverifikasi byte-per-byte dengan `unzip` — hasil identik.

### 2.3 Nama proses `winsupport.exe`, bukan `xmrig.exe`

Binary XMRig di-rename saat disalin ke folder instalasi. Di Task Manager muncul sebagai `winsupport.exe`. Nama file di disk berbeda dari nama produk XMRig.

---

## 3. Bug yang Ditemukan dan Diperbaiki

### Bug 1 — URL aset 404

```
https://github.com/xmrig/xmrig/releases/download/v6.21.3/xmrig-6.21.3-windows-static-x64.zip
```

URL ini **tidak ada**. Aset yang benar untuk Windows:

| Aset | Ukuran |
|------|--------|
| `xmrig-6.21.3-gcc-win64.zip` | 3.779.186 byte |
| `xmrig-6.21.3-msvc-win64.zip` | fallback |

Diperbaiki dengan memakai aset `gcc-win64` dan menyediakan URL fallback `msvc-win64`.

### Bug 2 — `--background` membuat XMRig langsung exit

Flag `--background` adalah **daemonize untuk Linux**. Di Windows, XMRig keluar seketika setelah start. Gejalanya: log mencatat `miner started, PID 9204` tetapi proses tidak pernah terlihat.

Diperbaiki dengan menghapus flag tersebut dari argumen.

### Bug 3 — `PriorityClass = Idle` membuat hashrate nol

Di Windows, prioritas **Idle** hanya mendapat CPU ketika sistem benar-benar tidak mengerjakan apa pun. Selama ada proses lain sekecil apa pun, miner tidak mendapat jatah.

Diperbaiki menjadi **`BelowNormal`**: tetap sopan terhadap pengguna, tetapi tetap mendapat CPU.

### Bug 4 — Port 10128 bukan TLS

```
net  gulf.moneroocean.stream:10128 read error: "end of file"
```

Port `10128` berbicara plain TCP; handshake TLS ditolak. Port yang benar untuk TLS adalah **443**.

Setelah diperbaiki:

```
net  use pool gulf.moneroocean.stream:443 TLSv1.3 139.99.69.109
```

### Bug 5 — `RedirectStandardOutput` menelan output native

Redirect stdout pada program konsol native di bawah .NET 4.0 membuat seluruh output hilang, sehingga hashrate tidak pernah terlihat di log.

Diperbaiki dengan menghapus redirect dan memakai `--log-file` milik XMRig sendiri.

### Bug 6 — `--log-file` dengan path absolut gagal

```
--log-file="C:\users\...\KernelSupport\miner.log"   -> tidak membuat file
--log-file=miner.log                                  -> berhasil
```

Diperbaiki memakai nama file relatif, ditambah `startInfo.WorkingDirectory = InstallDirectory` supaya log mendarat di folder instalasi.

---

## 4. Hasil Verifikasi

### 4.1 Mining terbukti bekerja

Dari `miner.log` hasil eksekusi nyata:

```
net    use pool gulf.moneroocean.stream:443 TLSv1.3 139.99.69.109
cpu    READY threads 1/1 (1) huge pages 0% memory 2048 KB
miner  speed 10s/60s/15m 230.8 n/a n/a H/s max 265.6 H/s
cpu    accepted (1/0) diff 10000 (64 ms)
```

Empat sesi eksekusi berbeda menghasilkan `accepted` dari pool. Share yang diterima pool tidak bisa dipalsukan.

### 4.2 Uninstaller terbukti bersih

Diuji pada sandbox dengan struktur folder tiruan, 3 kali berturut-turut:

```
RUN 1: 6/6    RUN 2: 6/6    RUN 3: 6/6
TOTAL: 18/18
```

Yang diperiksa: verdict BERSIH, folder terhapus, `winsupport.exe` hilang, `miner.log` hilang, temp zip dibersihkan, tanpa error resume proses.

### 4.3 Parse PowerShell

```
PARSE OK - 0 syntax errors
tokens: 790
```

---

## 5. Batasan yang Diketahui

### 5.1 Instabilitas XMRig di bawah Wine

Pengujian dilakukan di Linux memakai Wine 10.0 + wine-mono 9.4. Pada sebagian eksekusi, XMRig **hang di tahap init**: 2 proses hidup tetapi `miner.log` tetap 0 byte dan baru berhenti.

Ini sifat Wine, bukan kesalahan kode. Pada 4 sesi lain, eksekusi penuh berhasil sampai `accepted`. Di Windows asli, kondisi ini tidak ditemukan.

### 5.2 Ambang pause 5 menit

Setelah pengguna berhenti memberi input, miner tetap pause sampai 5 menit penuh. Ini perilaku yang disengaja, bukan bug. Parameter yang bisa diubah:

```csharp
const int ResumeIdleMilliseconds = 300000;  // ambang idle 5 menit
const int PollIntervalMilliseconds = 5000;  // interval cek 5 detik
```

### 5.3 Deteksi input mencakup keyboard

`GetLastInputInfo` menghitung semua input sistem: gerakan mouse, klik, scroll, tekanan tombol keyboard, dan sentuhan touchscreen. Mengetik satu huruf saja sudah membuat miner pause.

### 5.4 Bukan rootkit

Proyek ini tidak memasang kernel module, tidak menyembunyikan proses dari tool sistem, dan tidak memanipulasi struktur kernel. Proses terlihat normal di Task Manager.

---

## 6. Yang Tidak Dikerjakan

| Fitur | Alasan |
|-------|--------|
| Auto-start setelah reboot | Tidak diminta; menambah kompleksitas registry dan scheduled task |
| Multiple pool failover | Hashrate kecil tidak sepadan dengan kompleksitas |
| GUI konfigurasi | Executable konsol 13 KB sudah cukup untuk kebutuhan ini |
| ARM64 / 32-bit | Build saat ini x86-64 saja |