# Rilis FW_PQM

BIN untuk OTA MQTT disimpan di folder `FW_PQM` pada repository publik
`energie-co-id/firmware`. Nama file mengikuti `FW_PQM_v<versi>.bin`.

| Versi | Tanggal rilis | File | SHA-256 |
|---|---|---|---|
| 01.00.33 | 2026-12-16 | `FW_PQM_v01.00.33.bin` | `4a2c8f458d1cc639bad049183dcaacb17af2fbce7bef9c2a68c98082d93ad292` |
| 01.00.32 | 2026-12-16 | `FW_PQM_v01.00.32.bin` | `cfdfb9f48c9752e499f8c482d19092adb7a1a9862c758c32d0534e5f44cc9797` |
| 01.00.23 | 2026-12-16 | `FW_PQM_v01.00.23.bin` | `979eaa9d4b8bd54ef6c78eee448b1f9819e5a6feed6a07a8ec98868cd56448e5` |
| 01.00.22 | 2026-12-16 | `FW_PQM_v01.00.22.bin` | `1b9d26ff16fa86c167a100bece4c98569dbd38741d5a3c9593d2966f5b699beb` |
| 01.00.21 | 2026-12-15 | `FW_PQM_v01.00.21.bin` | `03bd5a37a136988d322a248f0352e167b0e3e7c341633605c4b6cc0d7cc0f3e5` |
| 01.00.20 | 2026-12-15 | `FW_PQM_v01.00.20.bin` | `e9ca79e95a3f55e26e3c8380d176bb4553f945187b164fe838118ef7cc5a4ed9` |
| 01.00.19 | 2026-12-15 | `FW_PQM_v01.00.19.bin` | `01735b0ca53a47c931d792211be72301a4773984f833dbcbe5a92f6c7bb861db` |
| 01.00.18 | 2026-12-15 | `FW_PQM_v01.00.18.bin` | `23df47972362dd82d4ccdf577514cfc5093c46fb4499eb09f743431768450b2b` |
| 01.00.17 | 2026-12-15 | `FW_PQM_v01.00.17.bin` | `c1ef5b4eedbea392063efa758f2dce55fe374e8f7b8a59b7406a6903ffa5e76b` |

Hash dihitung dari BIN final. Setiap build menghasilkan file `.bin.sha256`
di folder `.pio/build/<environment>/`. Saat menerbitkan versi baru, unggah BIN
dan file checksum bersama, lalu tambahkan satu baris ke tabel ini.

Payload perintah OTA adalah `<versi> <sha256>` ke topic
`smart-trafo/TF<SN>/ota/command` dengan QoS 0 dan retain false.
Contoh untuk rilis `01.00.33`:

```text
01.00.33 4a2c8f458d1cc639bad049183dcaacb17af2fbce7bef9c2a68c98082d93ad292
```

Untuk mengecek versi yang sedang terpasang, publish JSON
`{"cmd":"cek_versi"}` ke topic command yang sama. Perangkat dengan firmware
`01.00.18` atau lebih baru membalas di `smart-trafo/TF<SN>/ota/status`.
Contoh jawaban setelah update ke `01.00.22`:

```json
{"version":"01.00.22","state":"versi_saat_ini"}
```


## FW_PQM v01.00.32

BIN ini memakai konfigurasi flash 8 MB. Sinkronisasi waktu CSV/MQTT memakai
NTP dan waktu browser dashboard jika jam perangkat belum valid. Format waktu
UTC+07:00. BIN dan checksum dipublikasikan dari hasil build yang sama;
pengujian perangkat fisik tetap diperlukan.


## FW_PQM v01.00.33

BIN flash 8 MB. Dashboard AP wajib login dengan cookie sesi per browser;
login satu klien tidak lagi membuka akses untuk klien lain. API dashboard
memerlukan sesi valid. Login OTA tetap terpisah. Pengujian browser pada
perangkat fisik tetap diperlukan.
