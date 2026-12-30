# Modul 4 - Modul dan Paket Python

Repositori ini berisi kumpulan contoh program Python untuk mempelajari **modul, package, import, modul bawaan, dan penggunaan paket dari pihak ketiga**.

Materi ini cocok untuk pemula yang baru belajar Python.

## Materi yang Dipelajari

1. Menggunakan modul bawaan Python, seperti `math` dan `datetime`.
2. Membuat modul sendiri.
3. Membuat dan menggunakan package.
4. Menggunakan alias saat mengimpor modul.
5. Menggunakan modul dari luar dengan paket `requests`.
6. Menguji fungsi perhitungan matematika sederhana.

## Persyaratan

Pastikan komputer Anda sudah memiliki:

- Python versi 3.10 atau lebih baru
- Terminal atau Command Prompt
- Internet saat menggunakan contoh paket `requests`

Untuk memeriksa Python:

```bash
python --version
```

## Menjalankan Project

1. Buka terminal atau Command Prompt.
2. Masuk ke folder project:

```bash
cd "Modul4_Azril"
```

3. Jalankan salah satu file Python:

```bash
python main.py
```

Contoh file lain:

```bash
python LatihanImportMath.py
python LatihanImportDateTime.py
python main_package.py
python PaketModulBawaan.py
```

## Instalasi Paket Requests

Beberapa file menggunakan paket `requests`. Instal paket tersebut dengan perintah:

```bash
python -m pip install requests
```

File yang menggunakan `requests` antara lain:

- `TestRequest.py`
- `InstalPaketPIP.py`

## Contoh Hasil Program

Program `main.py` akan menanyakan dua angka dan operasi matematika. Pilih operasi `1` untuk tambah, `2` untuk kurang, `3` untuk kali, atau `4` untuk bagi.

```text
Pilih operasi:
1. Tambah
2. Kurang
3. Kali
4. Bagi
Masukkan pilihan Anda (1/2/3/4):
```

Program `main_package.py` akan memanggil fungsi dari package buatan sendiri dan menampilkan:

```text
Halo dari modul1!
```

## Struktur Folder

```text
Modul4_Azril/
|-- AliasingModul.py
|-- ContohTipeData.py
|-- ImportModul_BuiltIn.py
|-- ImportModul_math.py
|-- InstalPaketPIP.py
|-- LatihanImportDateTime.py
|-- LatihanImportMath.py
|-- PaketModulBawaan.py
|-- TestRequest.py
|-- expl.py
|-- main.py
|-- main_package.py
|-- matematika.py
|-- my_package/
|   |-- __init__.py
|   `-- modul1.py
`-- README.md
```

## Penjelasan Singkat File Utama

### `main.py`

Program kalkulator sederhana. Program ini mengimpor file `matematika.py` lalu menjalankan fungsi tambah, kurang, kali, atau bagi berdasarkan pilihan pengguna.

### `matematika.py`

Berisi fungsi-fungsi dasar untuk menghitung:

- Penjumlahan
- Pengurangan
- Perkalian
- Pembagian

### `AliasingModul.py`

Contoh menggunakan alias saat mengimpor modul. Pada file ini, modul `matematika` diberi nama alias `m`.

### `LatihanImportDateTime.py`

Contoh menggunakan modul `datetime` untuk menampilkan tanggal, waktu, dan menghitung selisih hari.

### `LatihanImportMath.py`

Contoh menggunakan modul `math` untuk menghitung akar kuadrat, sinus, dan faktorial.

### `main_package.py`

Contoh mengimpor dan menggunakan fungsi dari package `my_package`.

### `TestRequest.py`

Contoh mengirim permintaan HTTP ke sebuah website menggunakan paket `requests`.

## Cara Kerja Import Modul

Python dapat menggunakan kode dari file lain dengan perintah `import`.

Contoh:

```python
import matematika

hasil = matematika.tambah(5, 7)
print(hasil)
```

Artinya, program mengimpor file `matematika.py`, kemudian memanggil fungsi `tambah()` yang ada di dalamnya.

## Tips untuk Pemula

- Jalankan file satu per satu agar memahami fungsi setiap program.
- Baca komentar dan baris kode secara perlahan.
- Coba ubah nilai angka atau fungsi untuk melihat hasil yang berbeda.
- Jika muncul `ModuleNotFoundError`, instal paket yang diminta atau pastikan file modul berada pada folder yang sama.
- Jalankan terminal pada folder project agar Python dapat menemukan file yang diimpor.
