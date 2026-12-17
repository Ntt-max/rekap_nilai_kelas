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
