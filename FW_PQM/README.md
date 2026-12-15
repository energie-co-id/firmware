# Rilis FW_PQM

BIN untuk OTA MQTT disimpan di folder `FW_PQM` pada repository publik
`energie-co-id/firmware`. Nama file mengikuti `FW_PQM_v<versi>.bin`.

| Versi | Tanggal rilis | File | SHA-256 |
|---|---|---|---|
| 01.00.18 | 2026-12-15 | `FW_PQM_v01.00.18.bin` | `23df47972362dd82d4ccdf577514cfc5093c46fb4499eb09f743431768450b2b` |
| 01.00.17 | 2026-12-15 | `FW_PQM_v01.00.17.bin` | `c1ef5b4eedbea392063efa758f2dce55fe374e8f7b8a59b7406a6903ffa5e76b` |

Hash dihitung dari BIN final. Setiap build menghasilkan file `.bin.sha256`
di folder `.pio/build/<environment>/`. Saat menerbitkan versi baru, unggah BIN
dan file checksum bersama, lalu tambahkan satu baris ke tabel ini.

Payload perintah OTA adalah `<versi> <sha256>` ke topic
`smart-trafo/TF<SN>/ota/command` dengan QoS 0 dan retain false.
