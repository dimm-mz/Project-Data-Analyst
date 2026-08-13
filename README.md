# 📖 Dokumentasi Pekan 1 - Basic Excel & Logika

## 📌 Identitas
- **Nama:** [isi namamu]
- **Tanggal Mulai:** [isi tanggal]
- **Topik:** Basic Excel & Logika (SUM, AVERAGE, MAX, MIN, IF)

---

## 1. Business Question
> "Siapa saja karyawan yang sudah bekerja >5 tahun dan berhak bonus tahunan?"

---

## 2. Dataset yang Digunakan

### Struktur Tabel
| Kolom | Tipe Data | Contoh |
|-------|-----------|--------|
| Nama | Text | Budi Santoso |
| Umur | Number | 32 |
| Kota | Text | Jakarta |
| Gaji | Number (Rupiah) | 8.500.000 |
| Lama Kerja | Number (Tahun) | 6 |
| Status Bonus | Text (Hasil IF) | BERHAK / TIDAK BERHAK |

### Sumber Data
Data dibuat secara **fiktif** untuk keperluan pembelajaran.

---

## 3. Rumus yang Digunakan

### a. Status Bonus (Kolom F)
```excel
=IF(E2>5, "BERHAK", "TIDAK BERHAK")
