START

  __Deklarasi variabel__
  DECLARE jenis_pengguna : STRING
  DECLARE jumlah_sks : INTEGER

  __Meminta input jenis pengguna__
  INPUT "Masukkan jenis pengguna (dosen/mahasiswa/lainnya): ", jenis_pengguna

  __Pengecekan pertama: jenis pengguna__
  IF jenis_pengguna EQUALS "dosen" THEN
    OUTPUT "Akses WiFi diberikan (dosen)."

  ELSE IF jenis_pengguna EQUALS "mahasiswa" THEN
    __Pengecekan kedua: jumlah SKS (hanya jika mahasiswa)__
    INPUT "Masukkan jumlah SKS yang diambil: ", jumlah_sks
    IF jumlah_sks >= 12 THEN
      OUTPUT "Akses WiFi diberikan (mahasiswa aktif)."
    ELSE
      OUTPUT "Akses ditolak, SKS kurang dari 12."
    ENDIF

  ELSE
    __Jika bukan dosen atau mahasiswa__
    OUTPUT "Akses ditolak."
  ENDIF

END