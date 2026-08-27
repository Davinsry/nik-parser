# nik-parser

Bongkar NIK KTP Indonesia (16 digit) jadi komponennya. Nol dependensi, ESM.

```js
import { parseNIK, isValidNIK } from "@Davinsry/nik-parser";

parseNIK("3175034503920001");
// {
//   nik: "3175034503920001",
//   kodeProvinsi: "31",
//   provinsi: "DKI Jakarta",
//   kodeKabupaten: "75",
//   kodeKecamatan: "03",
//   jenisKelamin: "P",
//   tanggalLahir: "1992-03-05",
//   urut: "0001"
// }

isValidNIK("halo"); // false
```

`parseNIK` melempar `TypeError` kalau formatnya salah, `RangeError` kalau tanggal
lahirnya mustahil (mis. 30 Februari). Pakai `isValidNIK` kalau mau boolean.

## Cara baca NIK

`31 75 03 450392 0001`

| Bagian | Arti |
| --- | --- |
| `31` | Provinsi |
| `75` | Kabupaten/kota |
| `03` | Kecamatan |
| `450392` | Tanggal lahir (DDMMYY, **DD + 40 untuk perempuan**) |
| `0001` | Nomor urut penerbitan |

## Yang tidak dilakukan

- **Nama kabupaten/kecamatan** — datanya ribuan baris, cuma kode mentahnya yang
  dikembalikan.
- **Verifikasi ke Dukcapil** — ini parser format, bukan validasi identitas. NIK
  yang formatnya benar belum tentu terdaftar.
- **Tahun sebelum 1926** — tahun 2 digit diasumsikan abad terdekat.

## Lisensi

MIT
