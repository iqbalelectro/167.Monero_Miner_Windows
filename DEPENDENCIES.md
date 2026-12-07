# DEPENDENCIES.md — Prasyarat Sistem

## Untuk Menjalankan (End User)

| Kebutuhan | Versi | Keterangan |
|-----------|-------|------------|
| Windows | 7 SP1 / 8 / 10 / 11 | x86-64 |
| .NET Framework | 4.0 | Built-in sejak Windows 8. Windows 7 perlu instal manual |
| Koneksi internet | — | Hanya saat pertama dijalankan, untuk unduh XMRig 3.7 MB |

Tidak ada instalasi lain. Tidak perlu Python, PowerShell 7, Node.js, atau Visual C++ Redistributable.

---

## Untuk Build dari Sumber

| Kebutuhan | Versi | Keterangan |
|-----------|-------|------------|
| .NET SDK | 8.0 atau lebih baru | `dotnet build` |
| Windows targeting pack | `net40` | Diunduh otomatis saat build pertama |

Perintah:

```powershell
cd source
dotnet build -c Release
```

Output: `source/bin/Release/net40/MinerHost.exe`

---

## Untuk Menjalankan Uninstaller

| Kebutuhan | Versi | Keterangan |
|-----------|-------|------------|
| Windows PowerShell | 5.1 | Built-in sejak Windows 10 |
| Hak administrator | — | Diminta otomatis oleh `uninstall.bat` |

`uninstall.bat` memanggil PowerShell 5.1 yang sudah tersedia bawaan Windows. Tidak perlu PowerShell 7.

---

## Komponen Pihak Ketiga

| Komponen | Versi | Lisensi | Sumber |
|----------|-------|---------|--------|
| XMRig | 6.21.3 | GPL-3.0 | `github.com/xmrig/xmrig` |

XMRig diunduh saat runtime dari GitHub releases resmi, bukan dibundel di repositori ini. Ukuran unduhan 3.779.186 byte, isi arsip 11 entri, `xmrig.exe` 9.492.992 byte.

Paket `gcc-win64` dipakai sebagai sumber utama, dengan `msvc-win64` sebagai fallback bila yang pertama gagal diunduh.

---

## Pool

| Item | Nilai |
|------|-------|
| Pool | MoneroOcean |
| Alamat | `gulf.moneroocean.stream:443` |
| Protokol | TLS 1.3 |
| Algoritma | RandomX (rx/0) |
| Donate level | 1% (ke pengembang XMRig) |

---

## Tidak Ada Dependensi Runtime Tambahan

`MinerHost.exe` memakai hanya API Windows bawaan dan BCL .NET Framework 4.0:

- `System.Net.WebClient` — unduh arsip
- `System.IO.Compression.DeflateStream` — inflate entri ZIP
- `System.Diagnostics.Process` — jalankan miner
- `user32.dll` `GetLastInputInfo` — deteksi input pengguna
- `ntdll.dll` `NtSuspendProcess` / `NtResumeProcess` — pause dan resume

Tidak ada paket NuGet. Tidak ada DLL yang perlu disertakan.