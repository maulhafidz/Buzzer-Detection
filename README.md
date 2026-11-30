# Deteksi Akun Terkoordinasi pada Komentar TikTok

Mencari akun yang kemungkinan berkoordinasi: dua akun berbeda menulis komentar yang mirip
(embedding IndoBERT, cosine tinggi) dalam jeda waktu pendek. Pasangan akun dijadikan graph,
lalu dikelompokkan dengan Leiden. Kualitas konfigurasi diukur dengan null model (FDR).

## Struktur

| Path | Isi |
|---|---|
| `analisis.ipynb` | Seluruh pipeline analisis |
| `data/comments.csv` | Data mentah: 34,499 komentar dari 46 video (`video_idx` = nomor video) |
| `hasil/` | Ringkasan akhir: tabel ranking dan gambar. Mulai dari `hasil/README.md` |
| `outputs/` | Dibuat oleh notebook, tidak ikut Git |

## Cara run

Python 3.12.

```
pip install -r requirements.txt
```

Buka `analisis.ipynb`, lalu *Run All*. Tanpa cache di `outputs/`, embedding dihitung ulang
(lama kalau tidak ada GPU).

## Privasi

Data berisi username TikTok asli. Simpan repository ini sebagai **private**.
