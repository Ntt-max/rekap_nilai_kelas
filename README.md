# ==========================================
# PROGRAM REKAP NILAI KELAS
# ==========================================
# Prompt AI:
# Buat program Python untuk rekap nilai kelas.
# Program harus memiliki fitur:
# 1. Menghitung rata-rata nilai seluruh siswa.
# 2. Menentukan grade berdasarkan rata-rata:
#    A = 90-100, B = 80-89, C = 70-79,
#    D = 60-69, E = di bawah 60.
# 3. Menentukan ranking siswa dari nilai tertinggi.
# 4. Menentukan status LULUS jika nilai >= 70
#    dan TIDAK LULUS jika nilai < 70.
# 5. Menampilkan jumlah siswa yang lulus
#    dan tidak lulus.
# 6. Menampilkan rata-rata keseluruhan kelas.
# Gunakan fungsi Python, perulangan, percabangan,
# list, dan dictionary.
# Buat kode yang lengkap, benar, dan mudah dipahami.
def hitung_rata_rata(nilai):
    return sum(nilai) / len(nilai)


def tentukan_grade(rata_rata):
    if rata_rata >= 90:
        return "A"
    elif rata_rata >= 80:
        return "B"
    elif rata_rata >= 70:
        return "C"
    elif rata_rata >= 60:
        return "D"
    else:
        return "E"


def tentukan_status(rata_rata):
    return "LULUS" if rata_rata >= 70 else "TIDAK LULUS"


def input_data_siswa():
    daftar_siswa = []

    while True:
        try:
            jumlah = int(input("Masukkan jumlah siswa: "))
            if jumlah > 0:
                break
            print("Jumlah siswa harus lebih dari 0.")
        except ValueError:
            print("Masukkan bilangan bulat yang benar.")
for i in range(jumlah):
        print(f"\nData Siswa ke-{i + 1}")
        nama = input("Nama siswa: ").strip()

        nilai = []
        for komponen in ("Tugas", "UTS", "UAS"):
            while True:
                try:
                    skor = float(input(f"Nilai {komponen} (0-100): "))
                    if 0 <= skor <= 100:
                        nilai.append(skor)
                        break
                    print("Nilai harus berada antara 0 sampai 100.")
                except ValueError:
                    print("Masukkan angka yang benar.")

        rata_rata = hitung_rata_rata(nilai)

        daftar_siswa.append({
            "nama": nama,
            "tugas": nilai[0],
            "uts": nilai[1],
            "uas": nilai[2],
            "rata_rata": rata_rata,
            "grade": tentukan_grade(rata_rata),
            "status": tentukan_status(rata_rata),
        })

    return daftar_siswa


def tampilkan_rekap(daftar_siswa):
    # Urutkan berdasarkan rata-rata tertinggi.
    # Siswa dengan nilai sama memperoleh ranking yang sama.
    daftar_urut = sorted(
        daftar_siswa,
        key=lambda siswa: siswa["rata_rata"],
        reverse=True
    )

    print("\n" + "=" * 100)
    print("                         REKAP NILAI SISWA KELAS")
    print("=" * 100)
    print(
        f"{'Rank':<7}{'Nama':<20}{'Tugas':>9}{'UTS':>9}"
        f"{'UAS':>9}{'Rata-rata':>13}{'Grade':>9}{'Status':>17}"
    )
    print("-" * 100)
