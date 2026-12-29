# Modul 8 - Enkapsulasi dan Access Modifier Python

Repository ini berisi latihan dan studi kasus tentang **enkapsulasi** dan **access modifier** menggunakan bahasa pemrograman Python. Materi ini cocok untuk pemula yang baru belajar Object-Oriented Programming (OOP).

## Tentang Project

Enkapsulasi adalah cara untuk melindungi data di dalam suatu class. Dengan enkapsulasi:

- Data tidak dapat diubah sembarangan.
- Perubahan data dapat diberi aturan atau validasi.
- Program menjadi lebih aman dan mudah dipelihara.

## Materi yang Dipelajari

### 1. Konsep Enkapsulasi

File: [KonsepEnkapsulasi.py](KonsepEnkapsulasi.py)

Contoh penggunaan:

- Attribute `public`
- Attribute `protected`
- Attribute `private`
- Akses private melalui method

### 2. Access Modifier

File: [AccessModifiers.py](AccessModifiers.py)

Contoh penggunaan `public`, `_protected`, dan `__private`.

Python menggunakan penamaan sebagai berikut:

- `nama` adalah public dan dapat diakses dengan bebas.
- `_nilai` adalah protected dan sebaiknya hanya digunakan oleh class turunannya.
- `__jurusan` adalah private dan tidak dapat diakses langsung dari luar class.

### 3. Protected dan Private dengan Double Underscore

File: [SingleDoubleUnderscore.py](SingleDoubleUnderscore.py)

File ini menunjukkan perbedaan protected dan private, serta contoh *name mangling* pada attribute private.

Private dapat diakses secara teknis menggunakan:

```python
objek._NamaClass__attribute
```

Namun cara tersebut tidak dianjurkan dalam penggunaan biasa.

### 4. Property Decorator

File: [PropertyDecorators.py](PropertyDecorators.py)

Contoh penggunaan:

- `@property` sebagai getter
- `@nilai.setter` sebagai setter
- Validasi sebelum nilai diubah

Contoh:

```python
mahasiswa1.nilai = 95
print(mahasiswa1.nilai)
```

### 5. Latihan Access Modifier

File: [LatihanAccessModifiers.py](LatihanAccessModifiers.py)

Latihan memahami public attribute dan protected attribute melalui class `Mahasiswa`.

### 6. Studi Kasus Enkapsulasi

File: [StudiKasusEnkapsulasi.py](StudiKasusEnkapsulasi.py)

Studi kasus class `Pengguna` dengan nomor telepon private:

- Nomor telepon hanya dapat dibaca melalui getter.
- Nomor telepon baru harus terdiri dari 12 digit angka.
- Setter akan menolak nomor yang tidak sesuai.

### 7. Tugas Access Modifier

File: [TugasAccessModifiers.py](TugasAccessModifiers.py)

Tugas membuat class `Student` dan class turunan `GraduateStudent`:

- Nilai disimpan sebagai private attribute.
- Nilai hanya dapat diubah jika berada pada rentang 0 sampai 100.
- Program menerima input jenis mahasiswa, nama, nilai, dan judul tesis.
- Program dapat menjalankan input berulang.

## Struktur Folder

```text
Modul8_Elis/
|-- AccessModifiers.py
|-- KonsepEnkapsulasi.py
|-- LatihanAccessModifiers.py
|-- PropertyDecorators.py
|-- SingleDoubleUnderscore.py
|-- StudiKasusEnkapsulasi.py
|-- TugasAccessModifiers.py
`-- README.md
```

## Persyaratan

- Python 3.x
- Terminal atau Command Prompt
- Text editor, misalnya Visual Studio Code

Tidak ada library Python tambahan yang diperlukan.

## Cara Menjalankan

1. Pastikan Python sudah terpasang:

   ```bash
   python --version
   ```

2. Buka terminal di folder project.

3. Jalankan salah satu file. Contoh:

   ```bash
   python PropertyDecorators.py
   ```

   atau:

   ```bash
   python TugasAccessModifiers.py
   ```

4. Ikuti instruksi yang muncul di terminal.

## Contoh Hasil

Menjalankan `StudiKasusEnkapsulasi.py` akan menampilkan perubahan nomor telepon milik pengguna.

Menjalankan `TugasAccessModifiers.py` akan meminta pengguna memasukkan jenis mahasiswa, nama, nilai, dan judul tesis jika memilih mahasiswa S2.

## Konsep Penting

| Istilah | Penjelasan |
|---|---|
| Enkapsulasi | Cara melindungi dan mengatur akses terhadap data class |
| Public | Dapat diakses langsung dari luar class |
| Protected | Diawali satu underscore dan sebaiknya digunakan oleh class turunannya |
| Private | Diawali dua underscore dan disembunyikan dari akses luar biasa |
| Getter | Digunakan untuk membaca nilai private attribute |
| Setter | Digunakan untuk mengubah nilai dengan validasi |
| Property | Menghubungkan getter dan setter dengan nama attribute yang mudah digunakan |

## Catatan

- Attribute protected masih dapat diakses secara teknis di Python, tetapi sebaiknya tidak digunakan sembarangan.
- Attribute private sebaiknya diakses melalui getter dan setter.
- Validasi pada setter membantu mencegah data yang tidak sesuai masuk ke dalam objek.
