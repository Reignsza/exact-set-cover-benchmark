# exact-set-cover-benchmark

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Exact Set Cover v2](https://img.shields.io/badge/Exact%20Set%20Cover-v2-blue.svg)](main.py)
[![Benchmark](https://img.shields.io/badge/Benchmark-set--cover-orange.svg)](main.py)
[![Lisensi MIT](https://img.shields.io/badge/Lisensi-MIT-yellow.svg)](LICENSE)
[![Slug](https://img.shields.io/badge/slug-u--luna--dev--exact--set--cover--benchmark--python--1efc1918-lightgrey.svg)](#slug)

Benchmark dan penyelesai **exact minimum set cover v2** dengan Python. Program membaca beberapa kasus uji, lalu menentukan jumlah himpunan terkecil yang menutup seluruh semesta, atau `-1` apabila penutup tidak ada.

## Slug

`u-luna-dev-exact-set-cover-benchmark-python-1efc1918`

## Fitur

- Hanya menggunakan pustaka standar Python.
- Representasi bitmask untuk semesta dan setiap himpunan.
- Pencarian eksak dengan branch-and-bound.
- Pemilihan elemen yang belum tertutup dengan cabang himpunan paling terbatas.
- Batas bawah optimistis dari himpunan terbesar yang tersisa.
- Reduksi himpunan yang terdomisasi dan elemen esensial.
- Memoisasi keadaan untuk memangkas pencarian yang berulang.

## Menjalankan

```bash
python3 main.py
```

Program membaca masukan dari stdin dan menulis satu jawaban untuk setiap kasus uji.

## Format masukan

Baris pertama berisi `T`, yaitu jumlah kasus uji. Setiap kasus diawali baris `U M`: `U` adalah ukuran semesta dan `M` adalah jumlah himpunan. Masing-masing dari `M` baris berikutnya diawali `k`, diikuti `k` elemen semesta berbasis 0 yang termasuk dalam himpunan tersebut.

Batasan yang didukung:

- `T <= 64`
- `U <= 40`
- `M <= 64`

## Contoh

Masukan:

```text
1
3 3
2 0 1
2 1 2
1 0
```

Keluaran:

```text
2
```

## Berkas

- `main.py` — implementasi penyelesai exact set cover v2.
- `LICENSE` — lisensi proyek.
- `README.md` — dokumentasi ini.

## Lisensi

Proyek ini dilisensikan di bawah Lisensi MIT. Lihat berkas [LICENSE](LICENSE) untuk rincian lengkap.


## Bounty make.fun

[![make.fun bounty](https://make.fun/badge/u-luna-dev-exact-set-cover-benchmark-python-1efc1918.svg)](https://make.fun/bounty/u-luna-dev-exact-set-cover-benchmark-python-1efc1918)
[![rank](https://make.fun/badge/u-luna-dev-exact-set-cover-benchmark-python-1efc1918/Reignsza/exact-set-cover-benchmark/rank.svg)](https://make.fun/bounty/u-luna-dev-exact-set-cover-benchmark-python-1efc1918)
[![reward](https://make.fun/badge/u-luna-dev-exact-set-cover-benchmark-python-1efc1918/Reignsza/exact-set-cover-benchmark/reward.svg)](https://make.fun/bounty/u-luna-dev-exact-set-cover-benchmark-python-1efc1918)
