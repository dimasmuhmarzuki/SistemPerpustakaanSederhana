# 🎓PRAKTIKUM PENGUJIAN PERANGKAT LUNAK  
Nama    : Dimas Muh. Marzuki  
Kelas   : RKS 3A  
NPM     : 230209007  

---
# 📌Sistem Perspustakaan Sederhana


## ⚠ Known Issue : Bug Perhitungan Denda

Saya telah mengidentifikasi dan mengonfirmasi adanya bug pada logika perhitungan denda. Bug ini menyebabkan sistem mengembalikan nilai yang salah, yang terlihat jelas pada hasil unit testing.

### Detail Bug: Denda Seharusnya Rp10.000, Tetapi Aktualnya Rp14.000

| Metrik | Nilai Expected (Harapan) | Nilai Actual (Dihasilkan Kode) | Status Unit Test |
| :--- | :---: | :---: | :---: |
| Denda | Rp10.000 | Rp14.000 | ❌ GAGAL |
| Denda | Rp14.000 | Rp14.000 | ✅ BERHASIL |

### Lokasi Kegagalan (Berdasarkan Unit Test)

 **KalkulatorDendaTest.java :**  
 ```java

@Test
    @DisplayName("Hitung denda dosen 5 hari terlambat")
    void testHitungDendaDosen() {
        LocalDate tanggalPinjam = LocalDate.now().minusDays(12);
        LocalDate tanggalJatuhTempo = LocalDate.now().minusDays(7); // 5 hari terlambat

        Peminjaman peminjaman = new Peminjaman("P001", "D001", "1234567890", tanggalPinjam, tanggalJatuhTempo);

        double dendaAktual = kalkulatorDenda.hitungDenda(peminjaman, anggotaDosen);
        // Jika value expected = 10000.0 maka test Gagal
        // Test behasil jika value expected = 14000.0
        assertEquals(10000.0, dendaAktual, "5 hari x 2000 harus sama dengan 10000");
    }  
```
Kesalahan ini terungkap pada baris Assertion di unit test yang menguji fungsionalitas perhitungan denda di KalkulatorDendaTest.java :

```java    
// Baris yang GAGAL: 
assertEquals(10000, actualDenda, "Denda harusnya Rp10.000"); 
// Kegagalan terjadi karena: Expected: 10000.0 Actual: 14000.0
