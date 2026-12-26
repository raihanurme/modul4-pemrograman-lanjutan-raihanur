# Modul Praktikum 4: Modul dan Paket Python

Project ini berisi contoh-contoh Python untuk belajar menggunakan **modul** dan **paket**. Modul membantu kita menyimpan kode dalam file terpisah agar program lebih rapi dan kode dapat digunakan kembali.

## Materi yang dipelajari

- Menggunakan modul dari standard library Python, seperti `math` dan `datetime`.
- Membuat dan menggunakan modul sendiri.
- Memberi nama singkat (alias) pada modul.
- Mengelompokkan modul ke dalam sebuah paket.
- Memasang dan menggunakan paket tambahan dengan `pip`.

## Isi folder

| File atau folder | Keterangan |
| --- | --- |
| `ImportModul_BuiltIn.py` | Contoh dasar mengimpor modul `math`. |
| `ImportModul_math.py` | Contoh akar kuadrat menggunakan `math`. |
| `PaketModulBawaan.py` | Contoh penggunaan `math` dan `datetime`. |
| `LatihanImportMath.py` | Latihan akar kuadrat, sinus, dan faktorial. |
| `LatihanImportDateTime.py` | Latihan membaca tanggal dan menghitung selisih hari. |
| `matematika.py` | Modul buatan sendiri berisi operasi hitung. |
| `main.py` | Program kalkulator yang menggunakan `matematika.py`. |
| `AliasingModul.py` | Contoh mengimpor modul dengan nama alias. |
| `my_package/` | Contoh paket Python sederhana. |
| `main_package.py` | Contoh menggunakan modul dari `my_package`. |
| `InstalPaketPIP.py`, `TestRequest.py` | Contoh mengirim permintaan web menggunakan paket `requests`. |
| `expl.py` | Contoh pendekatan Newton–Raphson untuk menghitung akar kuadrat. |
| `ContohTipeData.py` | Contoh beberapa tipe data dasar Python. |

## Persiapan

1. Pasang Python 3 di komputer.
2. Buka terminal di folder project ini.
3. Untuk menjalankan contoh yang menggunakan `requests`, pasang paket tersebut:

   ```bash
   python -m pip install requests
   ```

Contoh lain yang hanya menggunakan modul bawaan Python tidak memerlukan instalasi paket tambahan.

## Menjalankan contoh

Jalankan file dari terminal menggunakan perintah `python` diikuti nama file. Contohnya:

```bash
python ImportModul_math.py
python main.py
python main_package.py
```

Beberapa file akan meminta masukan dari pengguna. Ikuti petunjuk yang muncul di terminal. Contoh yang memakai `requests` juga memerlukan koneksi internet, dan hasilnya bergantung pada layanan web yang dituju.

## Istilah penting

- **Modul**: file Python (`.py`) yang berisi kode, misalnya `matematika.py`.
- **Paket**: folder yang mengelompokkan modul, misalnya `my_package/`.
- **`import`**: perintah untuk menggunakan modul atau paket di file lain.
- **Standard library**: modul yang tersedia bersama Python, seperti `math` dan `datetime`.
- **`pip`**: alat untuk memasang paket Python tambahan, seperti `requests`.

Selamat belajar dan mencoba mengubah contoh-contoh di dalam project ini!
