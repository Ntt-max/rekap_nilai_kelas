#Anggota kelompok:
#Angisia Tuauni (26084000017)
#Wiliams Nik Jovi (26084000013)
#Natanael Bayu Pamungkas (26084000023)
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
ranking = 0
    nilai_sebelumnya = None
    for posisi, siswa in enumerate(daftar_urut, start=1):
        if siswa["rata_rata"] != nilai_sebelumnya:
            ranking = posisi
            nilai_sebelumnya = siswa["rata_rata"]

        print(
            f"{ranking:<7}{siswa['nama']:<20}"
            f"{siswa['tugas']:>9.2f}{siswa['uts']:>9.2f}"
            f"{siswa['uas']:>9.2f}{siswa['rata_rata']:>13.2f}"
            f"{siswa['grade']:>9}{siswa['status']:>17}"
        )

    print("=" * 100)


def tampilkan_statistik(daftar_siswa):
    jumlah_siswa = len(daftar_siswa)
    rata_rata_kelas = sum(
        siswa["rata_rata"] for siswa in daftar_siswa
    ) / jumlah_siswa

    jumlah_lulus = sum(
        siswa["status"] == "LULUS" for siswa in daftar_siswa
    )
    jumlah_tidak_lulus = jumlah_siswa - jumlah_lulus
    persentase_lulus = jumlah_lulus / jumlah_siswa * 100

    print("\n========== STATISTIK KELAS ==========")
    print(f"Jumlah siswa        : {jumlah_siswa}")
    print(f"Rata-rata kelas     : {rata_rata_kelas:.2f}")
    print(f"Jumlah lulus        : {jumlah_lulus}")
    print(f"Jumlah tidak lulus  : {jumlah_tidak_lulus}")
    print(f"Persentase kelulusan: {persentase_lulus:.2f}%")
    print("=====================================")


def main():
    print("=" * 42)
    print("         PROGRAM REKAP NILAI KELAS")
    print("=" * 42)

    daftar_siswa = input_data_siswa()
    tampilkan_rekap(daftar_siswa)
    tampilkan_statistik(daftar_siswa)


if __name__ == "__main__":
    main()
