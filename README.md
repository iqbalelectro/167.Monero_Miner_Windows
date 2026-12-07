# 167. Monero Miner Windows (XMRig - MinerHost)

Repositori ini berisi host executable Windows yang men-download, memasang, dan menjalankan **XMRig** untuk mining **Monero (XMR)** di pool **MoneroOcean**, lengkap dengan uninstaller satu klik.

Berbeda dari `166.Monero_Miner_Setup` yang berbasis skrip PowerShell, proyek ini memakai satu file `.exe` 13 KB yang berdiri sendiri.

> [!WARNING]
> **Catatan Hardware & Profitabilitas:**
> Mining RandomX di CPU laptop hanya menghasilkan hashrate kecil (terukur ~110-290 H/s pada i5-7200U) dan tidak menutup biaya listrik. Gunakan untuk eksperimen, bukan untuk profit.

---

## Struktur Folder

```text
167.Monero_Miner_Windows/
├── README.md                     # Panduan utama & cara penggunaan
├── PLAN.md                       # Rancangan teknis dan riwayat diagnosis
├── DEPENDENCIES.md               # Prasyarat sistem
├── source/
│   ├── MinerHost.cs              # Sumber C# host executable
│   └── MinerHost.csproj          # Target net40, WinExe
├── scripts/
│   └── build.ps1                 # Build ulang MinerHost.exe dari sumber
├── uninstaller/
│   ├── uninstall.bat             # One click, minta admin otomatis
│   └── uninstall_all.ps1         # 6 langkah pembersihan
└── build/
    ├── MinerToolkit-Windows.zip  # Paket siap pakai (exe + README)
    └── Uninstaller.zip           # Paket uninstaller
```

---

## Cara Pakai

1. Ekstrak `build/MinerToolkit-Windows.zip`
2. Klik dua kali `MinerHost.exe`
3. Tunggu ~5 detik, miner otomatis jalan

Eksekusi otomatis yang terjadi:

| Langkah | Aksi |
|---------|------|
| 1 | Download XMRig 6.21.3 dari GitHub resmi (3.779.186 byte) |
| 2 | Ekstrak `xmrig.exe` (9.492.992 byte) dengan parser ZIP internal |
| 3 | Simpan sebagai `%LOCALAPPDATA%\Microsoft\Windows\KernelSupport\winsupport.exe` |
| 4 | Jalankan dengan pool `gulf.moneroocean.stream:443` TLS |

---

## Konfigurasi Mining

Tertanam di dalam executable:

```
pool    : gulf.moneroocean.stream:443
tls     : aktif (TLSv1.3)
thread  : 1
priority: BelowNormal
log     : miner.log (relatif terhadap folder instalasi)
```

Hashrate terukur pada Intel Core i5-7200U: **110-290 H/s** tergantung beban sistem.

---

## Cara Cek Miner Berjalan

Buka PowerShell:

```powershell
Get-Content "$env:LOCALAPPDATA\Microsoft\Windows\KernelSupport\miner.log" -Tail 20
```

Baris yang perlu dicari:

```
miner    speed 10s/60s/15m 230.8 n/a n/a H/s max 265.6 H/s
cpu      accepted (1/0) diff 10000 (64 ms)
```

- `speed` = hashrate saat ini
- `accepted` = share diterima pool (bukti mining benar-benar bekerja)

Proses muncul di Task Manager dengan nama **`winsupport.exe`**, bukan `xmrig`.

---

## Pause Otomatis Saat PC Dipakai

Host memantau input pengguna lewat Win32 `GetLastInputInfo`:

```
Cek interval    : 5 detik
Ambang idle     : 5 menit (300.000 ms)

Ada input (mouse ATAU keyboard) -> miner di-pause (NtSuspendProcess)
Tidak ada input 5 menit penuh   -> miner dilanjutkan (NtResumeProcess)
```

Yang dihitung sebagai input: gerakan mouse, klik, scroll, **tekanan tombol keyboard**, dan sentuhan touchscreen.

> [!NOTE]
> Karena ambangnya 5 menit, setelah kamu berhenti memakai PC miner tetap pause sampai 5 menit penuh berlalu. Ini perilaku yang disengaja, bukan kerusakan.

---

## Uninstall

1. Ekstrak `build/Uninstaller.zip`
2. Klik dua kali `uninstall.bat`
3. Klik **Yes** saat Windows minta izin admin

Enam langkah yang dijalankan:

1. Hentikan proses `winsupport`, `xmrig`, dan `MinerHost`
2. Hapus entri autostart registry (HKCU dan HKLM)
3. Hentikan dan hapus scheduled task terkait
4. Hapus folder `KernelSupport` termasuk `winsupport.exe` dan `miner.log`
5. Bersihkan file sementara (`xmrig*.zip`, `xmrig*.exe`)
6. Hapus exclusion Defender yang pernah ditambahkan

Di akhir muncul verdict **BERSIH** atau daftar yang masih tersisa.

---

## Build Ulang dari Sumber

Butuh .NET SDK:

```powershell
cd source
dotnet build -c Release
```

Output: `source/bin/Release/net40/MinerHost.exe` (~13 KB).

---

## Requirement

- Windows 7 SP1 atau lebih baru
- .NET Framework 4.0 (built-in sejak Windows 8, gratis untuk Windows 7)
- Koneksi internet saat pertama kali dijalankan (untuk download XMRig)

---

## Catatan Verifikasi

Seluruh klaim di README ini berasal dari eksekusi nyata, bukan asumsi:

- Hashrate dan `accepted` diambil dari `miner.log` hasil eksekusi `winsupport.exe`
- Uninstaller diuji 3 kali pada sandbox dengan struktur folder tiruan: 18/18 cek lulus
- Parse PowerShell uninstaller: 0 syntax error
- Argumen mining diverifikasi tertanam di executable lewat `strings`